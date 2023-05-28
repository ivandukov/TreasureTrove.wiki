# Basics

## Hello World
```go
package main

import "fmt"

func main() {
    fmt.Println("Hello World)
}
```

## Variables
Variables declared without an explicit initial value are given their zero value.

The zero value is:

- ```0``` for numeric types,
- ```false``` for the boolean type, and
- ```""``` (the empty string) for strings.
```go
package main

import "fmt"

var a int

func main() {
    var b int = 1
    c := true // implicit type
}
```

## Basic Types
Go's basic types are:
```go
bool

string

int  int8  int16  int32  int64
uint uint8 uint16 uint32 uint64 uintptr

byte // alias for uint8

rune // alias for int32
     // represents a Unicode code point

float32 float64

complex64 complex128
```
The following example shows variables of several types, and also that variable declarations may be "factored" into blocks, as with import statements:
```go
package main

import "fmt"

var (
    a bool   = false
    b int    = 12
    c string = "Hello"
)

func main() {

    fmt.Printf("Type: %T, Value: %v\n", a, a)
    fmt.Printf("Type: %T, Value: %v\n", b, b)
    fmt.Printf("Type: %T, Value: %v\n", c, c)

    /** Output:
     *  Type: bool, Value: false
     *  Type: int, Value: 12
     *  Type: string, Value: Hello
     */
}
```

## Constants
Constants are declared like variables, but with the ```const``` keyword. They can be character, string, boolean, or numeric values. Constants cannot be declared using the ```:=``` syntax.
```go
const pi = 3.14
```

## Functions
```go
package main 

import "fmt"

func add(x int, y int) int {
    return x + y
}

func main() {
    fmt.Println(add(2, 3))
}
```

## Multiple Returns
```go
package main 

import "fmt"

func swap(x string, y string) (string, string) {
    return y, x
}

func main() {
    a, b := swap("hello", "world")
    fmt.Println(a, b) // output: world hello
}
```

## Naked Return
Go's return values may be named. If so, they are treated as variables defined at the top of the function. A return statement without arguments returns the named return values. This is known as a "naked" return. Naked return statements should be used only in short functions, as with the example shown here. They can harm readability in longer functions.
```go
package main

import "fmt"

func split(sum int) (x int, y int) {
    x = sum * 4 / 9
    y = sum - x
    return
}

func main() {
    fmt.Println(split(17))
}
```

## Function values
Functions are values too. They can be passed around just like other values. 
```go
package main

import (
    "fmt"
    "math"
)

func compute(fn func(float64, float64) float64) float64 {
    return fn(3, 4)
}

func main() {
    
    hypot := func(x float64, y float64) float64 {
        return math.Sqrt(x * x + y * y)
    }

    fmt.Println(hypot(5, 12)) // 13

    fmt.Println(compute(hypot)) // 5

    fmt.Println(compute(math.Pow)) // 81
}
```

# Control Statements

## for-Loop
```go
for i := 0; i < 10; i++ {
    // do something
}
```

## while-Loop
Go does not have a ```while```-keyword. Instead we use ```for```:
```go
sum := 1
for sum < 1000 {
	sum += sum
}
fmt.Println(sum)
```

## Endless Loop
```go
for {
    // do something
}
```

## if-Statement
```go
if sum > 100 {
    // do something
} else {
    // do smomething else
}
```

## switch-case
```go
switch i {
    case "A":
        // do something
    case "B":
        // do something
    case "C":
        // do something
    default: 
        // do something
}
```

## defer
A defer statement defers the execution of a function until the surrounding function returns. The deferred call's arguments are evaluated immediately, but the function call is not executed until the surrounding function returns.
```go
func main() {
    defer fmt.Println("world")
    fmt.Println("Hello")
}
```

Output:

```
Hello
World
```

## Stacked defers
Deferred function calls are pushed onto a stack. When a function returns, its deferred calls are executed in last-in-first-out order.
```go
func main() {
    fmt.Println("counting")
    for i := 0; i < 10; i++ {
        defer fmt.Println(i)
    }
    fmt.Println("done")
}
```

Output:
```
counting
done
9
8
7
6
5
4
3
2
1
0
```

# Complex Structures

## Pointeres
```go
i := 42
j := 2701

p := %i         // point to i
fmt.Println(*p) // output: 42

*p = 21        // set i through the pointer
fmt.PrintLn(i) // output: 21

p = &j         // point to j
*p = *p / 37   // manipulate the value
fmt.Println(j) // output: 73
```

## Struct
```go
package main
import "fmt"

type MyStruct struct {
    x int
    y int
}

func main() {

    myStruct := MyStruct{1, 2}
    myStruct.x = 4
    fmt.Println(myStruct.x) // output: 4

    p : = &myStruct
    p.x = 123
}
```

Struct fields can be accessed through a struct pointer.
To access the field ```x``` of a struct when we have the struct pointer ```p``` we could write ```(*p).x```. However, that notation is cumbersome, so the language permits us instead to write just p.x, without the explicit dereference:

# Arrays
```go
var arr [2]string
arr[0] = "Hello"
arr[1] = "World"

primes := [6]int{2, 3, 5, 7, 11, 13}
```

# Slices
An array has a fixed size. A slice, on the other hand, is a dynamically-sized container. 

```go
mySlice := make([]int, 0, 3)
```

## Slices and Arrays
Slices provide a flexible view into the elements of an array.
A slice returns a range of elements within an array and excludes the last one:

```go
primes := [6]int{2, 3, 5, 7, 11, 13} // Array

var mySlice[]int = primes[1:4] // Slice

fmt.Println(mySlice) // Output: [3 5 7]
```

Changing the elments of a slice modifies the corresponding elements of its underlying aray:
```go
// Array with 4 strings:
pokemons := [4]string {
    "Pikachu",
    "Glumanda",
    "Schiggy",
    "Bisasam"
}

// Declare 2 Slices:
a := pokemons[0:2]
b := pokemons[1:3]
fmt.Println(a, b)     // Output: [Pikachu Glumanda] [Glumanda Schiggy]

b[0] = "Glutexo"

fmt.Println(a, b)     // Output: [Pikachu Glutexo] [Glutexo Schiggy]
fmt.Println(pokemons) // Output: [Pikachu Glutexo Schiggy Bisasam]
```

## Slice literals
```go
mySlice := []struct {
    i int
    b bool
} {
    {2, true},
	{3, false},
	{5, true},
	{7, true},
	{11, false},
	{13, true}
}

fmt.Println(mySlice) // Output: [{2 true} {3 false} {5 true} {7 true} {11 false} {13 true}]
```

## Slice defaults
When slicing, you may omit the high or low bounds to use their defaults instead. 

The default is zero for the low bound and the length of the slice for the high bound.

For the array
```go
var a[10]int
```
these slice expressions are equivalent:
```go
a[0:10]
a[:10]
a[0:]
a[:]
```

## Slice length and capacity
A slice has both a length and a capacity.

The length of a slice is the number of elements it contains.

The capacity of a slice is the number of elements in the underlying array, counting from the first element in the slice.

```go

```

## Creating Slices with make

```go
mySlice := make([]int, 5)
```

## Map
```go
var myMap map[string]int
myMap["foo"] = 42

// check if myMap["foo"] exists
value, ok := myMap["foo"]
if ok {
    delete(myMap, "foo")
}
```

# Methods

## Methods
Go does not have classes. However, you can define methods on types. A method is a function with a special receiver argument. 
```go
type Vertex struct {
    x float64
    y float64
}

func (v Vertex) abs() float64 {
    return math.Sqrt(v.x * v.x + v.y * v.y)
}

func main() {
    v := Vertex{3, 4}
    fmt.Println(v.abs()) // 5
}
```

Remember: a method is just a function with a receiver argument. Here's Abs written as a regular function with no change in functionality. 
```go
func abs(v Vertex) float64 {
    return math.Sqrt(v.x * v.x + v.y * v.y)
}
```

## Pointer receivers
We can declare methods with pointer receivers. This means the receiver type has the literal syntax ```*T``` for some type ```T```. (Also, ```T``` cannot itself be a pointer such as ```*int```.) 

Methods with pointer receivers can modify the value to which the receiver points (as scale does here). Since methods often need to modify their receiver, pointer receivers are more common than value receivers. 

With a value receiver, the scale method would operate on a copy of the original Vertex value. (This is the same behavior as for any other function argument.) The scale method must have a pointer receiver to change the Vertex value declared in the main function. 

```go
type Vertex struct {
    x float64
    y float64
}

func (v Vertex) abs() float64 {
   return math.Sqrt(v.x * v.x + v.y * v.y)
}

/**
 * without the "*", the output would change to 5
 * because of pass-by-copy
 */
func (v *Vertex) scale(f float64) {
    v.x = v.x * f
    v.y = v.y * f
}

func main() {
    v := Vertex{3, 4}
    v.scale(10)
    fmt.Println(v.abs()) // 50
}
```

