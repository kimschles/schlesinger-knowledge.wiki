All info is from [this fabulous](https://www.digitalocean.com/community/tutorials/understanding-variables-scope-hoisting-in-javascript#difference-between-var,-let,-and-const) tutorial by

[fun fun function video](https://www.youtube.com/watch?v=sjyJBL5fkp8)

## Variables

* A way to store a value
* In JavaScript, variable identifiers can contain the letters `a-z`, numbers `0-9`, underscores `_` and the dollar sign `$`

## Explanations and Use Cases

`let`

* Used when the value of the variable will be reassigned
* Most commonly used in `for` loops
* Block scope: can see/access what is inside the curly braces. can be a function, loop or conditional.

`const`

* Used when the value of the variable will stay the same
* Throws an error if there is an attempt at updating the value
* Block scope: can see/has access to only what is inside the curly braces. Can be a function, loop or conditional
* Use `const` as often as possible to minizimize mutable state

`var`

* In `ES5` and prior versions of ECMAScript, `var` was the only variable declaration keyword
* Avoid `var`
* When is `var` used in ES6?
* function scope: can see/has access to anything within the curly braces of a function
