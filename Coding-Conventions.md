> *Any fool can write code that a computer can understand.  
> Good programmers write code that humans can understand.*   
> ~ Martin Fowler

# Go

### Comments
Unfortunately, Golang does not have a commenting style similar to that of javadoc.
```go
// [Functionname] does this and that... 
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

# TypeScript

### Documentation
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

### Comments
- Write comments in English
- Do not add empty comments
- Begin single-line comments with a single space

Good:
```typescript
// single-line comment
```

Bad:
```typescript
//single-line comment
//  single-line comment
```

- Do not write embedded comments
  - Do not write comments between declaration of statement and opening curly brackets.
  - Place comments above statements, or within statement body.

Good:
```typescript
// This method does something..
public method() {
}
```

Bad:
```typescript
public method() { // This method does something..
}
```
```typescript
public method() {
// This method does something..
}
```

### Indentation
For single line ```if``` and ```while``` statements, we use brackets.

Bad:
```typescript
if(something)
    // Do something
```

Good:
```typescript
if(something) {
    // Do something
}
```

### Variables

Always use ```const``` or ```let``` to declare variables. Use const by default, unless a variable needs to be reassigned. Never use ```var```.
```const``` and ```let``` are block scoped, like variables in most other languages. ```var``` in JavaScript is function scoped, which can cause difficult to understand bugs. Don't use it.


### Naming Conventions
We strongly recommend to use descriptive variable names. A single letter variable for example is not clear enough (except for cases such as ```i``` in ```for``` loops). 

### Comments

# Git

### Commit messages
For further information, please see read the <a href="https://www.conventionalcommits.org/en/v1.0.0/">Conventional Commits Specification</a>

Each commit message consists of a **header**, a **body** and a **footer**. The header has a special format that includes a type, a scope and a short description:
```
<type>(<scope>): <description>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```

### Commit Types
- **build:**
- **fix:** a bug fix in our codebase
- **feat:** introduction of a new feature to our codebase
- **refactor:**
- **test:**
