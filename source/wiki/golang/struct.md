---
title: 结构体与接口
categories: [Go, Golang]
tags: [Go, Golang]
date: 2026-12-03 21:52
updated: 2026-12-05 02:50
---
## 结构体

结构体定义，本质是对 `struct{...}` 类型取别名

```go
type User struct {
    Name string
    Age int
}
```

当结构体名或字段名是小写字母开头时，表示该结构体或该字段是包私有的

```go
type User struct {
    Name     string // 其他包可以访问
    password string // 仅当前包可以直接访问
}
```

在定义结构体字段时，可以添加 tag。tag 本质是一个字符串字面量，内部可以包含多个空格分隔的键值对，键值对的约定格式是 `key:"value"`，tag 本身不具有功能，具体功能由各个库解析 tag 后实现

```go
type User struct {
    Name string `json:"name" db:"user_name"`  // 为了方便，最外层用反引号
    Age int `json:"age" db:"user_age"`
}
```

当 struct 中的所有字段都是可比较的（字段不包含切片、map、函数），则 struct 也是可比较的，可使用 `==` 判断相等，也可作为 map 的 key

初始化结构体

```go
// 零值初始化：Name 为 ""，Age 为 0。
var u1 User

// 按字段名初始化，未指定的字段保持零值。
u2 := User{
    Name: "Alice",
    Age:  20,
}

// 按字段顺序初始化，需要提供所有字段，依赖字段顺序。
u3 := User{"Bob", 25}
```

访问结构体字段，使用指针访问字段时可忽略解引用

```go
u1 := User{
    Name: "Alice",
    Age:  20,
}
u1.Age = 21
fmt.Println(u1.Name)

u2 := &User{
    Name: "John",
    Age: 30,
}
u2.Age = 31  // 不需要写(*u2).Age
fmt.Println(u2.Name)
```

结构体本身是值类型，进行赋值和传参时是浅拷贝

```go
func modify(u User) {
    u.Name = "Bob"
    u.Age = 30
}

func main() {
    u := User{Name: "Alice", Age: 20}

    modify(u)

    fmt.Println(u) // {Alice 20}
}
```

### 方法

可以为结构体定义方法，方法可以具有值接收者或指针接收者，方法的定义必须与接收者类型定义位于同一个包

具有值接收者的方法中操作的是结构体的浅拷贝副本，具有指针接收者的方法中可以通过指针修改结构体字段

```go
type User struct {
    Name string
    Age  int
}

// 值接收者
func (u User) SayHello() {
    // u是浅拷贝副本
    fmt.Println("Hello,", u.Name)
}

// 指针接收者
func (u *User) SetName(name string) {
    // u是结构体指针，可修改字段值
    u.Name = name
}
```

在调用方法时，无论变量是结构体的值类型还是指针类型，所有定义的方法都可以调用

```go
func main() {
    u1 := User{}
    u2 := &User{}
    
    u1.SetName("u1")  // 值类型调用指针接收者方法，不需要取地址
    u2.SayHello()  // 指针类型调用值接收者方法，不需要解引用
}
```

> 当结构体指针为 nil 时也可以调用方法，但是若方法中访问了结构体字段，会产生 panic
>
> ```go
> func (u *User) Say() {
>     fmt.Println("Hello")
> }
> 
> func main() {
>     var u1 *User  // u1 = nil
>     u1.Say()  // 成功调用
>     u1.SetName("John")  // panic
> }
> ```

**为内置类型定义方法**

由于 go 规定方法定义必须与接收者类型定义位于同一个包，因此不能直接为 int、string 等内置类型定义新方法。但可以通过定义一个底层类型是内置类型的新类型来间接定义方法（类似于 Rust 的 newtype 模式）

```go
type MyInt int  // 定义一个新类型，底层类型是int

func (n *MyInt) Increment() {
    (*n)++
}

func main() {
    n := MyInt(10)
    n.Increment()
    fmt.Println(n) // 11
}
```

### 方法集

go 引入了方法集的概念来支持接口实现，方法集是一个方法集合。设 T 是一个非指针类型，方法集定义如下

- 对于类型 `T`，其方法集包含了所有接收者类型是 `T` 的方法
- 对于类型 `*T`，其方法集包含了所有接收者类型是 `T` 和 `*T` 的方法

示例如下

```go
type User struct {
    Name string
    Age  int
}

func (u User) SayHello() {
    fmt.Println("Hello,", u.Name)
}

func (u *User) SetName(name string) {
    u.Name = name
}

// 对于类型User，方法集为[SayHello]
// 对于类型*User，方法集为[SayHello, SetName]
```

## 接口

go 中使用 `type` 和 `interface` 关键字定义接口

```go
type Speaker interface {
    Speak() string
}
```

接口也有方法集概念，对于上述示例，其方法集为 `[Speak]`

多个接口可以嵌入到另一个接口以组合方法，新接口的方法集为各接口方法集取并集

对于同名方法，若签名相同，则合并成一个方法，若签名不同，则编译错误

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Closer interface {
    Close() error
}

// ReadCloser方法集为[Read, Close]
type ReadCloser interface {
    Reader
    Closer
}
```

### 实现接口

go 中实现接口采用隐式实现，没有 `implements` 关键字，当一个类型的方法集包含接口的方法集时，则称该类型实现了该接口

```go

type Speaker interface {
    Speak() string
}

type User struct {
    Name string
}

func (u *User) Speak() string {
    return "Hello, " + u.Name
}

func main() {
    u1 := &User{}  // 方法集为[Speak]
    u2 := User{}  // 方法集为[]
    var s1 Speaker = u1  // 编译通过
    var s2 Speaker = u2  // 编译错误
}
```

### typed nil

go 中的接口性质可以表示成一个三元组 `(静态类型, 动态类型, 动态值)`

对于一个接口类型的变量 `v`，只有当其动态类型和动态值都为 nil 时，`v == nil` 为 true

```go
var u1 *User = nil
var u2 *User = &User{}

var a Speaker  // a的静态类型为Speaker，动态类型和动态值为nil
fmt.Println(a == nil)  // true

var b Speaker = u1  // b的静态类型为Speaker，动态类型为*User，动态值为nil
fmt.Println(b == nil)  // false，该情况称为typed nil问题

var c Speaker = u2  // c的静态类型为Speaker，动态类型为*User，动态值为u2值
fmt.Println(c == nil)  // false
```

### 类型断言

对接口变量的动态类型进行断言并使用动态类型

```go
value := x.(T)  // x必须是接口类型，T可以是具体类型，也可以是接口类型
```

将接口断言为具体类型

```go
var s Speaker = &User{Name: "Alice"}

// 单返回值
u := s.(*User)  // 断言s的动态类型为*User，失败时 panic
u.Rename("Bob")

// 双返回值
u, ok := s.(*User)  // 断言s的动态类型为*User，失败时 ok 为 false，u 为目标类型的零值
if ok {
    fmt.Println(u.Name)
}
```

将接口断言为另一个接口类型，本质是判断动态类型是否实现了另一个接口

```go
type Renamer interface {
    Rename(string)
}

// var s Speaker
if r, ok := s.(Renamer); ok {  // 判断s的动态类型是否实现了Renamer
    r.Rename("Carol")
}
```

go 中使用 `interface{}` 来表示任意类型（该接口的方法集为空，所以所有类型都实现了该接口），别名为 `any`，可对 `any` 类型进行类型断言

```go
var x any = 42

n, ok := x.(int)  // 断言为int
fmt.Println(n, ok) // 42 true
```

### type switch

可使用 `switch` 关键字进行类型分支处理

```go
func describe(x any) {
    switch v := x.(type) {
    case nil:
        fmt.Println("nil 接口")
    case *User:
        if v == nil {
            fmt.Println("nil 的 *User")
            return
        }
        fmt.Println("用户：", v.Name)
    case int, string:
        // 该分支中v依然是any类型
        fmt.Println(v)
    default:
        fmt.Printf("其他类型：%T\n", v)
    }
}
```

### 接口比较

接口可以与 `nil` 比较；比较两个接口值时：

- 动态类型不同，结果为 `false`。
- 动态类型相同且可比较，比较动态值。
- 动态类型相同但不可比较，运行时 panic。

```go
var a any = 10
var b any = 10
fmt.Println(a == b)  // true

var c any = []int{1, 2}
var d any = []int{1, 2}

fmt.Println(c == d)  // panic：slice 不可比较
fmt.Println(c == nil)  // false，可以安全与 nil 比较
```
