# Hello World
```go
package main

import "fmt"

func main() {
    fmt.Println("Hello World")
}
```

# Variables
Variables declared without an explicit initial value are given their zero value.
 
The zero value is:

- ```0``` for numeric types
- ```false``` for boolean type
- ```""``` (empty string) for strings

```go
// explicit type
var a int = 1

// implicit type
b := 2     

// declare multiple variables in one block
var (
    x bool   = false
    y int    = 12
    z string = "Hello"
)
```

### Basic Types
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

### Type Conversion
```go
var a int = 42
var b float64 = float64(a)
```

### Accessing type of variable

```go
var (
    a bool   = false
    b int    = 12
    c string = "Hello"
)

fmt.Printf("Type: %T, Value: %v\n", a, a)
fmt.Printf("Type: %T, Value: %v\n", b, b)
fmt.Printf("Type: %T, Value: %v\n", c, c)
/** Output:
 *  Type: bool, Value: false
 *  Type: int, Value: 12
 *  Type: string, Value: Hello
 */
```

### Constants
Constants cannot be declared using the ```:=``` syntax.
```go
const pi = 3.14
```

# Functions
```go
func add(x int, y int) int {
    return x + y
}

func main() {
    fmt.Println(add(2, 3))
}
```

### Multiple Returns
```go
func swap(x string, y string) (string, string) {
    return y, x
}

func main() {
    a, b := swap("hello", "world")
    fmt.Println(a, b) // output: world hello
}
```

### Naked Return
Go's return values may be named. 
If so, they are treated as variables defined at the top of the function. A return statement without arguments returns these named return values (Naked Return). Naked return statements should be used only in short functions, as with the example shown here as they can harm readability in longer functions.

```go
func split(sum int) (x int, y int) {
    x = sum * 4 / 9
    y = sum - x
    return
}

func main() {
    fmt.Println(split(17))
}
```

### Function values
Functions are values too. They can be passed around just like other values. 
```go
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

### for loop
```go
for i := 0; i < 10; i++ {
    // do something
}
```

### while loop
Go does not have a ```while```-keyword. Instead we use ```for```:
```go
sum := 1
for sum < 1000 {
	sum += sum
}
fmt.Println(sum)
```

### Endless loop
```go
for {
    // do something
}
```

### if-Statement
```go
if sum > 100 {
    // do something
} else {
    // do smomething else
}
```

### switch case
```go
// normal switch case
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

// you can also make comparisons in switch cases
var num = 42
switch {
    case num < 42:
        // do something
    case num == 42: 
        // do something
    case num > 42:
        // do semthing
}
```

### defer
A defer statement defers the execution of a function until the surrounding function returns. The deferred call's arguments are evaluated immediately, but the function call is not executed until the surrounding function returns.
```go
defer fmt.Println("world")
fmt.Println("Hello")
```

Output:

```
Hello
World
```

### Stacked defers
Deferred function calls are pushed onto a stack. When a function returns, its deferred calls are executed in last-in-first-out order.
```go
fmt.Println("counting")
for i := 0; i < 10; i++ {
    defer fmt.Println(i)
}
fmt.Println("done")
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

# Pointers
```go
var i int = 42
var j int = 12

var p *int = &i // point to i
fmt.Println(*p) // output: 42
*p = 21         // access i by pointer
fmt.PrintLn(i)  // output: 21

p = &j         // point to j
*p /= 2        // access j by pointer
fmt.Println(j) // output: 6
```

# Arrays & Slices

### Array
```go
var arr [3]int // declare array with length 3
arr[0] = 1     // set first element
var i int = arr[0] // read first element

// declare and initialize
var primes = [6]int {2, 3, 5, 7, 11, 13}
```

### Slice
Unlike Arrays, which have a fixed length, slices have a dynamic length.

```go
// declare an empty slice
var mySlice = []int

// declare an empty slice using make 
// with 0 as initial length 
// and 3 as max. number of elements the slice can hold without allocating more memory (capacity)
var mySlice = make([]int, 0, 3)
```

Slices provide a flexible view into the elements of an array.
A slice returns a range of elements within an array and excludes the last one:

```go
var primes = [6]int {2, 3, 5, 7, 11, 13} // Array

var mySlice[]int = primes[1:4] // get 1st to 4th elements and save it as a slice

fmt.Println(mySlice) // Output: [3 5 7]
```

Changing the elments of a slice modifies the corresponding elements of its underlying aray:
```go
// Declare array with 4 strings:
var pokemons = [4]string {
    "Pikachu",
    "Glumanda",
    "Schiggy",
    "Bisasam"
}

// Declare 2 Slices:
var a = pokemons[0:2]
var b = pokemons[1:3]
fmt.Println(a, b)     // Output: [Pikachu Glumanda] [Glumanda Schiggy]

b[0] = "Glutexo"

fmt.Println(a, b)     // Output: [Pikachu Glutexo] [Glutexo Schiggy]
fmt.Println(pokemons) // Output: [Pikachu Glutexo Schiggy Bisasam]
```

### Slice literals
```go
var mySlice = []struct {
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

### Slice defaults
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

### Creating Slices with make

```go
mySlice := make([]int, 5)
```

# Map
```go
var myMap map[string]int
myMap["foo"] = 42

// check if myMap["foo"] exists
value, ok := myMap["foo"]
if ok {
    delete(myMap, "foo")
}
```

# Struct
```go
package main
import "fmt"

type MyStruct struct {
    x int
    y int
}

func main() {

    var myStruct = MyStruct{1, 2}
    myStruct.x = 4
    fmt.Println(myStruct.x) // output: 4

    var p = &myStruct
    p.x = 42
}
```

Struct fields can be accessed through a struct pointer.
To access the field ```x``` of a struct when we have the struct pointer ```p``` we could write ```(*p).x```. However, that notation is cumbersome, so the language permits us instead to write just p.x, without the explicit dereference:

### Methods
Go does not have classes. We can define methods on types. A method is a function with a special receiver argument. 
```go
type Person struct {
    firstName string
    lastName string
}

func (person Person) toString() string {
    return person.firstName + " " + person.lastName
}

func main() {
    var person = Person{"Gordon", "Freeman"}
    fmt.Println(person.toString())
}
```

> 💡 **Tip:** A method is just a function with a receiver argument. Here's ```toString``` written as a regular function with no change in functionality:
```go
func toString(person Person) string {
    return person.firstName + " " + person.lastName
}
```

### Pointer receivers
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