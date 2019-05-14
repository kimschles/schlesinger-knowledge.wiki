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
* `fmt.Println` writes texts to standard output (`Stdout`)


## [golangbot Variables](https://golangbot.com/variables/)
* syntax: `var name type` 
* example: `var name string` 
* `%T` prints the type 
* `int`'s default value is 0! 

### Type Inference 
* if you initialize the value of your variable, you can skip the type declaration
    * For example: `var name = "Kim"` does not need the type "string" 

### Multiple Variables 
* If they have the same type, you can separate variable names with a comma during the declaration
    * For example: `var first_name, last_name string = "Kim", "Schlesinger"` 
* type inference works here, too

### Short hand declaration 
* `:=` 
    * for example: `name, age := "Kim", 34`
    * no `var` 
* Only works for newly declared variables 

## Types 
(come back to this)

## Functions 
* golang syntax for functions: 

```go
func functionname(parametername type) returntype {
    \\ function body
}
```
* parameters and parametertypes are optional, so a function can look like this: `func functionname(){}`


Start at Multiple return values







## Misc. 

* `%s` is for string interpolation 
* `rune` is a 32-bit integer value
* `template` directory 
* a `struct` is a data structure that holds information that will be displayed in our HTML file 
* `http.FileServer(http.Dir("static"))`