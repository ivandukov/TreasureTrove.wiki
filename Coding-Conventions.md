> *Any fool can write code that a computer can understand.  
> Good programmers write code that humans can understand.*   
> ~ Martin Fowler

# Comment Style

## Go
Unfortunately, Golang does not have a commenting style similar to that of javadoc.
```go
// Functionname: foo
//
// Description: This is an example description
// 
// Parameter(s):
//   - p1: an integer variable
//   - p2: another integer variable
// 
// Returns: the sum of both parameters
func foo(p1 int, p2 int) {

    return p1 + p2
}
```

## TypeScript

### Functions

When documenting Typescript code, we use the javadoc style: 
```typescript
/**
 * This is a description.
 * @param {string} p1 - a string containing something
 * @param {string} p2 - a string containing something
 * @returns {string} a string containing the result
 */
function foo(p1, p2) {

    return p1;
}
```
# Indentation Style

For single line ```if``` and ```while``` statements, we use brackets.
```typescript
// Bad
if(something)
    // Do something

// Good
if(something) {
    // Do something
}
```

# Naming Conventions
We strongly recommend to use descriptive variable names. A single letter variable for example is not clear enough (except for cases such as ```i``` in ```for``` loops). 


# Commit messages
For further information, please see read the <a href="https://www.conventionalcommits.org/en/v1.0.0/">Conventional Commits Specification</a>

Each commit message consists of a **header**, a **body** and a **footer**. The header has a special format that includes a type, a scope and a short description:
```
<type>(<scope>): <description>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```

## Types
- **build:**
- **fix:** a bug fix in our codebase
- **feat:** introduction of a new feature to our codebase
- **refactor:**
- **test:**
