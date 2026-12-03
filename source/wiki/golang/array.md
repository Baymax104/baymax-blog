---
title: 数组与切片
categories: [Go, GoLang]
tags: [Go, GoLang]
date: 2026-03-20 16:13
updated: 2026-12-03 21:42
---
## 数组

数组的声明格式如下

```go
var array [len]type

// e.g.
var intArray [10]int
var stringArray [10]string

// 多维数组
var multiArray [10][5]int
```

### 遍历

```go
for i := 0; i < len(arr1); i++ {
	arr1[i] = i * 2
}

for i := 0; i < len(arr1); i++ {
	fmt.Printf("Array at index %d is %d\n", i, arr1[i])
}

for i, value := range arr1 {
    // ...
}
```

### 初始化

go 中有多种形式的数组初始化方法

```go
// 基本形式
var arr1 = [5]int{1, 2, 3, 4, 5}

// 自动推导长度
var arr2 = [...]int{1, 2, 3, 4, 5}

// 指定索引赋值，默认为零值
var arr3 = [3]string{
    0: "a",
    1: "b",
    2: "c",  // 最后必须有一个尾随逗号
}
```

### 参数传递

go 数组是值类型，传递时默认进行拷贝，但这会占用大量内存，通常使用以下两种方式传递数组

1. 传递数组指针
2. 传递数组切片

```go
func Sum(a *[3]float64) (sum float64) {
	for _, v := range a {
		sum += v
	}
	return
}

func main() {
    array := [3]float64{7.0, 8.5, 9.1}
    // 传递数组指针
	x := Sum(&array)
	fmt.Printf("The sum of the array is: %f", x)
}
```

## 切片

切片是数组的一个动态窗口，可以看做一个大小可变的数组，切片是一个引用类型

对于同一个数组的多个切片，他们之间是共享数据的

声明格式如下，默认零值为 `nil`

```go
var slice []type
```

### 创建切片

有两种形式来创建切片

- 从已有数组创建切片
- 同时声明并初始化

```go
var arr = [5]int{1, 2, 3, 4, 5}

// 创建已有数组的切片
var s1 = arr[start:end]  // 切片表达式，左闭右开

// 同时声明并初始化
var s2 = []int{1, 2, 3}  // 与数组创建的区别在于[]中是否指定了长度
var s3 = []string{
    0: "a",
    1: "b",
    2: "c",
}
```

切片本质上是一个描述符结构体，字段示意如下

```go
type slice struct {
    array unsafe.Pointer
    len   int
    cap   int
}
```

切片的大小永远小于等于原始数组的大小，因此 `0 <= len(slice) <= cap(slice)` 总是成立

### 切片表达式

切片表达式可以创建一个指定范围的新切片，基本格式如下

```go
arr1 = arr[low:high:max]
```

要求 `0 <= low <= high <= max <= cap(arr)`，即使底层数组还有空间，新切片的 len 和 cap 计算为

```
arr1_len = high - low
arr1_cap = max - low
```

**字符串切片**

字符串本质是一个字节数组，可以通过切片表达式获取子串

```go
var s = "Hello"
var s1 = s[1:3]
```

### 切片操作

**扩展或收缩**

在原始数组的范围内，切片可以重新指定范围进行扩展或收缩

```go
var nums = make([]int, 5, 10)
fmt.Printf("%d %d\n", len(nums), cap(nums))  // 5 10
nums = nums[:7]
fmt.Printf("%d %d\n", len(nums), cap(nums))  // 7 10
```

**复制**

使用 `copy` 函数实现切片复制（浅拷贝），只能复制源切片和目标切片相同长度的部分

```go
func main() {
    src := []int{10, 20, 30, 40} // 源切片 len=4, cap=4
    dst := make([]int, 4) // 目标切片 len=4, cap=4（初始零值 [0,0,0,0]）

    copyCount := copy(dst, src)

    fmt.Println("源切片:", src)  // 输出：源切片: [10 20 30 40]
    fmt.Println("目标切片:", dst)  // 输出：目标切片: [10 20 30 40]
    fmt.Println("实际复制个数:", copyCount) // 输出：实际复制个数: 4
}
```

**追加**

使用 `append` 函数可以将多个元素追加到切片中，若超出了切片的容量，则会分配一个新的底层数组并赋值内容到新数组

```go
sl := []int{1, 2, 3}
sl = append(sl, 4, 5, 6)

sl1 := []int{7, 8, 9}
sl = append(sl, sl1...)  // 将切片扩展为多个参数，追加到sl后
```

### 参数传递

通常向函数传递数组时，都是传递数组的切片

```go
func sum(a []int) int {
	s := 0
	for i := 0; i < len(a); i++ {
		s += a[i]
	}
	return s
}

func main() {
	var arr = [5]int{0, 1, 2, 3, 4}
	sum(arr[:])
}
```

传递的切片依然是值传递，函数内修改切片本身，外部切片变量不会同步修改

```go
package main

import "fmt"

func modify(s []int) {
    // 修改共享底层数组中的元素，函数外可以看到。
    s[0] = 100

    // 改变函数内描述符的长度，函数外的长度不变。
    s = s[:3]
    s[2] = 300

    fmt.Printf("函数内：s=%v len=%d cap=%d\n", s, len(s), cap(s))
}

func main() {
    s := make([]int, 2, 4)
    s[0], s[1] = 10, 20

    fmt.Printf("调用前：s=%v len=%d cap=%d\n", s, len(s), cap(s))

    modify(s)

    fmt.Printf("调用后：s=%v len=%d cap=%d\n", s, len(s), cap(s))
    fmt.Printf("扩展后：s[:3]=%v\n", s[:3])
}

// 输出如下
/**
调用前：s=[10 20] len=2 cap=4
函数内：s=[100 20 300] len=3 cap=4
调用后：s=[100 20] len=2 cap=4
扩展后：s[:3]=[100 20 300]
**/
```

原理图示如下

```mermaid
flowchart TB
    subgraph main["main 中的 s"]
        direction TB
        M["切片描述符<br/>数组引用<br/>len = 2<br/>cap = 4"]
    end

    subgraph modify["modify 中的 s"]
        direction TB
        F["切片描述符（副本）<br/>数组引用<br/>len = 2 → 3<br/>cap = 4"]
    end

    A["同一个底层数组<br/>[100, 20, 300, 0]"]

    M -->|引用| A
    F -->|引用| A
```

## map

go 可以创建 map 存储键值对，主要操作是查询、插入和删除

**创建**

创建 map 返回的是 map 的引用值

```go
m1 := make(map[string]int)  // 创建空的map
m2 := map[string]int{"first": 0}  // 创建map字面量
var m3 map[string]int  // 仅声明map，零值为nil，可读不可写
```

**插入/删除**

```go
m := make(map[string]int)
m["a"] = 1
fmt.Println(m["a"])  // 1

delete(m, "a")  // 删除key
```

**读取**

```go
m := map[string]int{"a": 1}

// 返回ok判断key是否存在
a, ok := m["a"]  // 1 true
b, ok := m["b"]  // 0 false key不存在时返回零值

// 获取map大小
l := len(m)

// 遍历map
for key, value := range m {
    fmt.Println(key, value)
}
```

map 中的元素不能取地址，因此当 map 中存储结构体值时，必须取出后修改再写回

```go
type User struct {
    Age int
}

m := map[string]User{"alice": {Age: 20}}

// m["alice"].Age++ 编译错误，若map类型为map[string]*User，则合法
u := m["alice"]
u.Age++
m["alice"] = u
```
