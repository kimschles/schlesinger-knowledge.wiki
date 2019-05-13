# golang

## [golangbot Hello World](https://golangbot.com/hello-world)
```go
package main

import "fmt"

func main () {
    fmt.Println("Hello World")
}
``` 

* Every `go` file starts with a `package name` statement. This forces you to write modular code. 
* `import "fmt"` means to import the `fmt` package, short for formatted. The package allows the developer to use formatted i/o.
*  `func main` is where the program begins. The main function always lives in the main package.
* `fmt.Prinlin` writes texts to standard output (`Stdout`)
--- 
## [golangbot Variables](https://golangbot.com/variables/)
* syntax: `var name type` 
* example: `var name string` 
* `%T` prints the type 
* `int`'s default value is 0! 



* `%s` is for string interpolation 
* `rune` is a 32-bit integer value


* `template` directory 
* a `struct` is a data structure that holds information that will be displayed in our HTML file 
* `http.FileServer(http.Dir("static"))`