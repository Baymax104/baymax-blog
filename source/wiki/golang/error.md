---
title: 异常处理
categories: [Go, Golang]
tags: [Go, Golang]
date: 2026-12-05 02:57
updated: 2026-12-08 23:51
---
## 开始

在 go 中，异常被定义为一个接口类型，实现了 Error 方法的类型都可以作为错误类型

```go
type error interface {
    Error() string
}
```

通常在函数的最后一个返回值返回 error

```go
func divide(a, b int) (int, error) {
    if b == 0 {
        return 0, errors.New("除数不能为零")
    }
    return a / b, nil  // 应直接返回nil表示无异常，避免typed nil问题
}
```

## 创建异常

使用 `errors.New` 方法创建简单异常

```go
err := errors.New("message")
```

使用 `fmt.Errorf` 方法可以以格式化信息创建异常

```go
err := fmt.Errorf("端口必须为正数，实际为 %d", port)
```

使用 `%w` 占位符，可以包装底层异常，添加更多上下文信息，形成异常包装链

```go
err1 := fmt.Errorf("读取失败：%w", err)
```

## 哨兵异常

定义包级的特定异常变量，后续可用于识别特定异常，变量通常以 Err 开头

```go
var ErrNotFound = errors.New("用户不存在")
```

使用 `errors.Is` 方法可以检查异常包装链上是否有特定异常

```go
err := fmt.Errorf("查询用户失败：%w", ErrNotFound)

fmt.Println(err == ErrNotFound)  // false
fmt.Println(errors.Is(err, ErrNotFound))  // true
```

## 自定义异常

为自定义类型实现 Error 方法即可定义自定义异常

```go
type ValidationError struct {
    Field   string
    Message string
}

func (e *ValidationError) Error() string {
    return fmt.Sprintf("%s：%s", e.Field, e.Message)
}

func validateAge(age int) error {
    if age < 0 {
        return &ValidationError{
            Field:   "age",
            Message: "不能小于零",
        }
    }
    return nil
}
```

使用 `errors.As` 方法可以从异常包装链中提取特定异常类型

```go
err := validateAge(-1)
if err != nil {
    err = fmt.Errorf("创建用户失败：%w", err)
}

// 从err链中提取ValidationError
// 若异常包装链中存在ValidationError，则提取第一个ValidationError
var validationErr *ValidationError
if ok := errors.As(err, &validationErr); ok {
    fmt.Println(validationErr.Field)  // age
    fmt.Println(validationErr.Message)  // 不能小于零
}
```

## panic

panic 会中断当前执行，不断向上执行 defer，若 defer 中不恢复，则程序终止

panic 可以用 `panic` 函数主动触发，也可能在运行时触发

`panic` 函数可传入一个 any 类型的参数，使用 `recover` 函数可以捕获当前 goroutine 中的 panic，使程序恢复执行，其返回值就是传入 `panic` 函数的参数，类型是 any

```go
func safeWork() {
    // panic后向上执行defer，因此recover在defer中调用
    defer func() {
        if r := recover(); r != nil {
            // 恢复执行结束会结束当前函数，不会从panic处继续执行
            fmt.Println("捕获 panic:", r)
        }
    }()

    fmt.Println("开始工作")
    panic("任务失败")
    fmt.Println("工作完成")  // 不会执行
}

func main() {
    safeWork()
    fmt.Println("main 继续执行")
}

// 输出
/**
开始工作
捕获 panic: 任务失败
main 继续执行
**/
```

`recover` 必须放在 defer 的最外层函数中

```go
func handlePanic() {
    if value := recover(); value != nil {
        fmt.Println("捕获：", value)
    }
}

func work() {
    defer func() {
        handlePanic()  // 多了一层调用，recover 不生效
    }()

    panic("失败")
}
```

可以在执行 recover 时，将 panic 转换为 error

```go
func runSafely(fn func()) (err error) {
    defer func() {
        if value := recover(); value != nil {
            if cause, ok := value.(error); ok {
                // 注意，return只能返回当前匿名函数，不能返回外层任务函数
                err = fmt.Errorf("任务发生 panic：%w", cause)
            } else {
                err = fmt.Errorf("任务发生 panic：%v", value)
            }
        }
    }()

    fn()
    return nil
}

func main() {
    err := runSafely(func() {
        panic("任务内部异常")
    })

    fmt.Println(err)  // 任务发生 panic：任务内部异常
}
```
