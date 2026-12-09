---
title: 协程
categories: [Go, Golang]
tags: [Go, Golang]
date: 2026-12-06 17:11
updated: 2026-12-09 00:24
---
## 开始

goroutine 是由 go runtime 调度的并发执行单元，使用 `go` 关键字开启一个 goroutine

```go
func work() {
    fmt.Println("执行任务")
}

func main() {
    go work()

    fmt.Println("main 执行")
}
```

`go` 只负责启动 goroutine，调用后不会阻塞当前 goroutine，当前 goroutine 也不会等待 `work` 完成，当前 goroutine 结束也不会影响 `work` 执行。换句话说，**每个 goroutine 具有独立的生命周期，不具有父子关系**

> `main` 本身也是一个 goroutine，当整个程序退出时，会将所有 goroutine 停止

goroutine 启动时会计算参数值，与 defer 规则相同

```go
func prepare() int {
    fmt.Println("准备参数")
    return 42
}

func work(id int) {
    fmt.Println("执行任务：", id)
}

func main() {
    go func(id int) {
        work(id)
        // work(prepare())  // 若放到goroutine中调用，则在运行时执行
    }(prepare())  // 先执行prepare计算参数值，再启动goroutine

    fmt.Println("main 继续")
}
```

goroutine 本身并不具备等待、取消、数据传递等功能，必须依靠其他工具才能实现，总结如下

| 需求            | 常用机制              |
| ------------- | ----------------- |
| 等待一组任务完成      | `sync.WaitGroup`  |
| 通知任务取消        | `context.Context` |
| 保护共享数据        | `sync.Mutex`      |
| 在任务间传递结果      | channel           |
| 汇总并发任务错误并协作取消 | `errgroup`        |

## 协程等待

使用 `WaitGroup` 等待 goroutine 完成

- `wg.Add`：增加待完成计数
- `wg.Donw`：将待完成计数减一
- `wg.Wait`：阻塞当前 goroutine，直到计数为零

```go
package main

import (
    "fmt"
    "sync"
)

func main() {
    var wg sync.WaitGroup  // WaitGroup可以零值使用

    wg.Add(1)

    go func() {
        defer wg.Done()
        fmt.Println("执行任务")
    }()

    wg.Wait()
    fmt.Println("所有任务完成")
}
```

## 上下文取消

context 是 go 内置的执行上下文机制，可在执行上下文之间传递取消信号、临时数据等，通常用于 goroutine 协作式取消

Context 本身是一个接口类型

```go
type Context interface {
    Deadline() (deadline time.Time, ok bool)
    Done() <-chan struct{}
    Err() error
    Value(key any) any
}
```

| 方法           | 作用                          |
| ------------ | --------------------------- |
| `Deadline()` | 获取截止时间；没有截止时间时 `ok` 为 false |
| `Done()`     | 返回取消通知通道，取消时关闭              |
| `Err()`      | 获取取消原因；未取消时返回 `nil`         |
| `Value(key)` | 读取上下文范围的数据                  |

Context 之间具有父子关系，通常先创建一个根 context，后续在函数之间传递或派生该 context

**创建与派生**

创建根 context

```go
ctx1 := context.Background()
ctx2 := context.TODO()
```

`Background` 通常用于根 context，没有截止时间，不会被取消，也不携带数据。`TODO` 通常用于表示 context 参数占位

派生子 context，主要用到以下方法

- `context.WithCancel`：派生可取消的 context，由主动调用触发取消

    ```go
    ctx, cancel := context.WithCancel(context.Background())
    defer cancel()
    ```

- `context.WithTimeout`：派生超时取消的 context，由主动调用和超时触发取消

    ```go
    ctx, cancel := context.WithTimeout(context.Background(), 2 * time.Second)
    defer cancel()
    ```

- `context.WithDeadline`：派生截止时间取消的 context，由主动调用和超时触发取消

    ```go
    ctx, cancel := context.WithDeadline(context.Background(), time.Now().Add(2*time.Second))
    defer cancel()
    ```

`cancel` 函数用于主动取消 context，重复调用不会 panic。父 context 取消后，子 context 也会取消

取消是协作式的，不会让当前执行被动停止，而是需要通过通道监听 `ctx.Done()`，让当前执行主动结束，因此 cancel 函数调用不代表取消完成

**获取取消原因**

通过 `ctx.Err()` 获取特定取消异常

| 状态                    | `ctx.Err()`                |
| --------------------- | -------------------------- |
| 尚未取消                  | `nil`                      |
| 主动取消，或父 Context 被主动取消 | `context.Canceled`         |
| 截止时间到达                | `context.DeadlineExceeded` |

**添加数据**

使用 `context.WithValue` 方法添加仅在当前 context 中有效的数据

```go
type requestIDKey struct{}

ctx := context.WithValue(
    context.Background(),
    requestIDKey{},
    "req-123",
)

requestID, ok := ctx.Value(requestIDKey{}).(string)
```

## 通道

Channel（通道）是 go 内置的生产者 - 消费者机制，通过该机制，可以在 goroutine 之间传递数据

传递类型 T 的数据的通道类型为 `chan T`，用 `make` 函数创建通道

```go
ch1 := make(chan int)  // 无缓冲通道
ch2 := make(chan int, 2)  // 容量为2的有缓冲通道
```

### 发送与接收

使用 `<-` 操作符向通道发送数据和接收通道数据

```go
ch <- 2  // 发送数据2
value := <-ch  // 接收数据
```

当通道已满时，发送数据会被阻塞，当通道为空时，接收数据会被阻塞

对于无缓冲通道，发送和接收操作在同一个 goroutine 中执行会造成阻塞

```go
func main() {
    ch := make(chan int)
    ch <- 42  // 阻塞等待接收方
    fmt.Println(<-ch)
}
```

```go
func main() {
    ch := make(chan int)
    <-ch  // 阻塞等待发送方
    ch <- 42
}
```

需要将发送或接收放在另一个 goroutine 中执行才能正常结束

```go
func main() {
    ch := make(chan int)

    go func() {
        ch <- 42
        fmt.Println("发送完成")
    }()

    value := <-ch
    fmt.Println("收到：", value)
}
```

对于有缓冲通道，未满时可以发送，非空时可以接收

```go
ch := make(chan int, 2)

ch <- 10
ch <- 20

fmt.Println(<-ch) // 10
fmt.Println(<-ch) // 20
```

多个 goroutine 共用一个通道发送数据时，数据的发送顺序不能保证

多个 goroutine 共用一个通道接收数据时，每个数据只会被其中一个 goroutine 接收，不会进行广播中

**for-range 持续接收**

使用 for-range 循环持续接收，直到通道关闭且无数据

```go
func main() {
    ch := make(chan int)

    go func() {
        defer close(ch)

        for i := 1; i <= 3; i++ {
            ch <- i
        }
    }()

    for value := range ch {
        fmt.Println(value)
    }

    fmt.Println("接收结束")
}
```

### 关闭通道

使用内置函数 `close` 关闭通道

```go
close(ch)
```

通道关闭后具有以下性质

- 通道中的数据仍可以接收，关闭不会丢弃数据
- 通道为空后接收数据会立即返回零值，不会阻塞接收
- 向已关闭的通道发送数据会 panic
- 重复关闭通道会 panic

在接收数据时，可通过 `ok` 返回值判断通道是否关闭

```go
value, ok := <-ch
```

只有通道已关闭且为空时，`ok` 为 false

```go
ch := make(chan int, 1)
ch <- 1
close(ch)

value, ok := <-ch
fmt.Println(value, ok)  // 1 true：接收到实际发送的数据

value, ok = <-ch
fmt.Println(value, ok)  // 0 false：channel 已关闭且数据已取完
```

在单发送方场景下，通常在发送方关闭通道

```go
go func() {
    defer close(ch)

    ch <- 1
    ch <- 2
}()
```

在多发送方场景下，需要配合 `WaitGroup` 等待所有发送完成后关闭通道

```go
func main() {
    ch := make(chan int)
    var wg sync.WaitGroup

    for i := 1; i <= 3; i++ {
        wg.Add(1)

        go func(value int) {
            defer wg.Done()
            ch <- value
        }(i)
    }

    go func() {
        wg.Wait()  // 等待所有发送完成
        close(ch)
    }()

    // 阻塞并持续接收
    for value := range ch {
        fmt.Println(value)
    }
}
```

### 多路监听

使用 `select` 关键字实现多路通道操作，每个 case 对应一个发送或接收操作

```go
select {
case value := <-ch1:
    fmt.Println("从 ch1 收到：", value)
case value := <-ch2:
    fmt.Println("从 ch2 收到：", value)
case ch3 <- 10:
    fmt.Println("向 ch3 发送成功")
default:
    // pass
}
```

执行规则如下

- 只有一个分支就绪：执行该分支
- 多个分支同时就绪：从中均匀伪随机选择一个执行
- 没有分支就绪，且没有 `default`：阻塞等待
- 没有分支就绪，但有 `default`：立即执行 `default`

select 通常用于一次通道操作中附加 context 取消和超时取消

- context 取消：接收 `ctx.Done()`
- 超时取消：使用 `time` 包或派生超时 context

```go
// 接收数据
select {
case value, ok := <-ch:
    if !ok {
        // ch已关闭且无数据
        return
    }
    // 处理数据
case <-ctx.Done():
    // context取消
case <-time.After(30 * time.Second):
    // 30秒超时取消
}

// 发送数据
select {
case ch <- value:
    // 发送完成后处理
case <-ctx.Done():
    // context取消
case <-time.After(30 * time.Second):
    // 30秒超时取消
}
```

**可取消的持续接收/发送**

select 配合 for 循环，可实现可取消的持续接收/发送

```go
for {
    select{
    case value, ok := <-ch:
        if !ok {
            return
        }
        // 处理数据
    case <-ctx.Done():
        return
    }
}
```

取消后若退出整个函数，使用 `return`，若需要仅退出 for 循环，则需要用标签 break

```go
loop:
    for {
        select{
        case value, ok := <-ch:
            if !ok {
                break loop  // 仅break只能退出select
            }
            // 处理数据
        case <-ctx.Done():
            break loop  // 仅break只能退出select
        }
    }
```

**实现扇入**

for 循环和 select 可以实现扇入：将多个来源的数据合并到一个通道中

```go
// a、b、out是同类型的通道
go func() {
    defer close(out)

    for a != nil || b != nil {
        select {
        case v, ok := <-a:  // a=nil后，接收持续阻塞
            if !ok {
                a = nil  // a已关闭且无数据，用nil表示关闭
                continue
            }
            out <- v
        case v, ok := <-b:  // b=nil后，接收持续阻塞
            if !ok {
                b = nil  // b已关闭且无数据，用nil表示关闭
                continue
            }
            out <- v
        }
    }
}()
```

### 单向通道

类型 `chan T` 为双向通道，在向函数传递通道时，可以通过函数签名将通道限制为单向通道，单向通道不能转换方向，也不能赋值给双向通道

```go
func send(out chan<- int) {
    out <- 42  // 仅发送
}

func receive(in <-chan int) {
    fmt.Println(<-in)  // 仅接收
}
```

| 类型         | 可以发送 | 可以接收 | 可以关闭 |
| ---------- | ---- | ---- | ---- |
| `chan T`   | 是    | 是    | 是    |
| `chan<- T` | 是    | 否    | 是    |
| `<-chan T` | 否    | 是    | 否    |

使用单向通道实现单生产者 - 单消费者

```go
package main

import "fmt"

func produce(out chan<- int) {
    defer close(out)

    for i := 1; i <= 3; i++ {
        out <- i
    }
}

func sum(in <-chan int) int {
    total := 0

    for value := range in {
        total += value
    }
    return total
}

func main() {
    ch := make(chan int)

    go produce(ch)

    total := sum(ch)
    fmt.Println(total)  // 6
}
```

## 锁保护

在以下示例中，存在数据竞争的情况，需要使用锁来保护共享数据的读写

```go
count := 0
var wg sync.WaitGroup

for i := 0; i < 100; i++ {
    wg.Add(1)

    go func() {
        defer wg.Done()
        count++  // 存在数据竞争
    }()
}

wg.Wait()
fmt.Println(count)
```

**互斥锁**

go 中提供了互斥锁 `sync.Mutex`

```go
var mu sync.Mutex  // 可零值使用
count := 0
var wg sync.WaitGroup

for i := 0; i < 100; i++ {
    wg.Add(1)

    go func() {
        defer wg.Done()

        mu.Lock()  // 获取锁
        count++
        mu.Unlock()  // 释放锁
    }()
}

wg.Wait()
fmt.Println(count)  // 100
```

可将锁作为类型字段，实现并发安全操作，需要注意

- 通常通过指针来使用同一个对象，避免因浅拷贝导致内部依然共享底层数据
- 方法应使用指针接收者，保证使用同一个锁实例

```go
type Counter struct {
    mu    sync.Mutex
    value int
}

func (c *Counter) Increment() {
    c.mu.Lock()
    defer c.mu.Unlock()

    c.value++
}

func (c *Counter) Value() int {
    c.mu.Lock()
    defer c.mu.Unlock()

    return c.value
}
```

**读写锁**

go 中还提供了读写锁 `sync.RWMutex`，可分别获取读锁和写锁

- 读锁和读锁之间不互斥
- 读锁和写锁之间互斥
- 写锁和写锁之间互斥

```go
var mu sync.RWMutex

mu.RLock()   // 获取读锁
mu.RUnlock() // 释放读锁

mu.Lock()    // 获取写锁
mu.Unlock()  // 释放写锁
```

**并发初始化**

go 中提供了 `sync.Once` 来实现多次并发调用只执行一次，常用于进行初始化操作

```go
var once sync.Once

func setup() {
    once.Do(func() {
        fmt.Println("初始化")  // 多次调用setup只会执行一次，panic不会重试
    })
}
```

对于一个 once 实例保证只执行一次函数，即使执行的函数不同

```go
var once sync.Once

once.Do(func() {
    fmt.Println("A")  // 只执行A
})

once.Do(func() {
    fmt.Println("B")
})
```

## 并发安全容器

go 中提供了一个并发安全的 Map 容器 `sync.Map`，具有以下特性

- 单个方法可以并发安全执行
- key 和 value 的类型都是 any，取值需要类型断言
- 通常通过指针传递，保证内部状态一致

基本操作

- `m.Store`：覆盖写入
- `m.Load`：读取数据，通过 `ok` 判断 key 是否存在
- `m.Delete`：删除 key

```go
var m sync.Map  // 可零值使用

m.Store("score", 90)  // 写入，已有 key 时覆盖

value, ok := m.Load("score")
fmt.Println(value, ok)  // 90 true

m.Delete("score")  // 删除，key 不存在也可以调用

value, ok = m.Load("score")
fmt.Println(value, ok)  // <nil> false
```

并发安全的组合操作

- `m.LoadOrStore`：存在则读取，不存在则写入
- `m.CompareAndSwap`：比较当前值，匹配才替换，不存在则不修改
- `m.Swap`：读取旧值并写入新值，不存在则创建
- `m.LoadAndDelete`：读取并删除

```go
package main

import (
    "fmt"
    "sync"
)

func main() {
    var tasks sync.Map

    // 1. LoadOrStore：存在则读取，不存在则写入
    actual, loaded := tasks.LoadOrStore(1001, "queued")
    fmt.Println(actual, loaded)  // queued false：首次写入

    actual, loaded = tasks.LoadOrStore(1001, "pending")
    fmt.Println(actual, loaded)  // queued true：读取已有值，不覆盖

    // 2. CompareAndSwap：当前值等于旧值时，才替换
    swapped := tasks.CompareAndSwap(1001, "queued", "running")
    fmt.Println(swapped)  // true：queued → running

    swapped = tasks.CompareAndSwap(1001, "queued", "canceled")
    fmt.Println(swapped)  // false：当前为 running，不修改

    // 3. Swap：直接写入新值，同时返回旧值
    previous, loaded := tasks.Swap(1001, "succeeded")
    fmt.Println(previous, loaded)  // running true
    // 此时保存的值为 succeeded。

    // 4. LoadAndDelete：取出当前值，同时删除条目
    value, loaded := tasks.LoadAndDelete(1001)
    fmt.Println(value, loaded)  // succeeded true

    value, loaded = tasks.LoadAndDelete(1001)
    fmt.Println(value, loaded)  // <nil> false：条目已不存在
}
```

## 并发异常处理

`sync.WaitGroup` 只负责等待，不接收任务返回的异常，go 的扩展包中提供了 `errgroup.Group`，允许任务返回异常，并通过 `Wait` 方法获取

`errgroup` 位于扩展包中，需要引入

```go
import "golang.org/x/sync/errgroup"
```

基本用法如下

```go
var g errgroup.Group  // 可零值使用

// 启动goroutine执行任务
g.Go(func() error {
    fmt.Println("执行任务 A")
    return nil
})

g.Go(func() error {
    return errors.New("任务 B 失败")
})

// 等待任务完成
err := g.Wait()
fmt.Println(err)  // 任务 B 失败
```

- `g.Go`：启动 goroutine 执行函数，函数类型为 `func() error`
- `g.Wait`：等待所有任务结束，返回第一个异常，任务返回异常不会影响其他正在执行的任务。若所有任务成功，则返回 nil

panic 不会作为 error 返回，恢复必须在任务 goroutine 内进行

```go
g.Go(func() (err error) {
    defer func() {
        if value := recover(); value != nil {
            if cause, ok := value.(error); ok {
                err = fmt.Errorf("任务发生 panic：%w", cause)
            } else {
                err = fmt.Errorf("任务发生 panic：%v", value)
            }
        }
    }()

    panic("任务内部异常")
})
```

`errgroup` 可配合 context 实现协作式取消

```go
g, ctx := errgroup.WithContext(parentCtx)
```

在以下情况下，`ctx` 会被取消

- `parentCtx` 取消
- 某个任务返回了非 nil 异常
- `g.Wait` 返回

```go
package main

import (
    "context"
    "errors"
    "fmt"
    "time"

    "golang.org/x/sync/errgroup"
)

func main() {
    g, ctx := errgroup.WithContext(context.Background())

    g.Go(func() error {
        return errors.New("任务 A 失败")
    })
    
    // 不响应ctx取消，执行不受影响
    g.Go(func() error {
        time.Sleep(3 * time.Second)
        return nil
    })

    g.Go(func() error {
        select {
        case <-time.After(3 * time.Second):
            fmt.Println("任务 B 完成")
            return nil
        case <-ctx.Done():  // 响应ctx取消
            fmt.Println("任务 B 收到取消通知")
            return ctx.Err()
        }
    })

    if err := g.Wait(); err != nil {
        fmt.Println("任务组失败：", err)
    }
}
```
