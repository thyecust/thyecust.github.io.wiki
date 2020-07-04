A Tour of Go 是 PingCap University 提供的一个课程。

## Hello, world

我使用 MSI 在 Windows 10 安装了 Go。

`hello.go`

```go
package main

import "fmt"

func main() {
	fmt.Printf("hello, world\n")
}
```

```shell
> go build hello.go
> .\hello.exe
hello, world
```

## 函数

`functions.go`

```go
package main

import "fmt"

func add(x int, y int) int {
	return x + y
}

func main() {
	fmt.Println(add(42, 13))
}
```

