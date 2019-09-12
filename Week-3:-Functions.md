## Topics:

* What is a function? Why use them?
* Built in P5.js functions vs. user-defined functions
* Arguments and parameters
* Return values
* Function scope
* Function overloading
* dist()

## Review

Just as creating variables can help prevent us from needing to hard-code values all over our application, writing functions can also help us avoid repeating writing the same code, by _encapsulating_ a piece of code that we want to re-use.

Functions have three important features:
1. a name
2. a set of arguments (optional)
3. a return value (optional)

```
function doNothing() {

}
```

This is a valid but useless function, it has a name, no arguments, no return value.

```
function doSideEffects() {
  var num = 10;
  console.log("same as above, for P5.js");
}
```
This function only has side effects - it takes no arguments and returns no value.
```
function printSomeNums(a, b, c) {
  console.log(a + " " + b + " " + c);
}
```

This function takes three arguments. It doesn't make any assumptions about what those arguments are, because JavaScript is *loosely typed* meaning it does not require variables to be an integer, float, string, etc - they can be anything and JavaScript will work with it the best it can.

1. Call `printSomeNums(1,2,3)` and the result is: `1 2 3`.
2. Call `printSomeNums(0.5,1.25,0.25)` and the result is `0.5 1.25 0.25`.
3. You could even call `printSomeNums("hello", "every", "one");` and p5 would print `Hello every one`. Because printSomeNums is just a name you are using to describe the functions, it doesn't guarantee numbers!

```
function addTwoNumbers(n1, n2) {
  return n1 + n2;
}
```

This function has two arguments and it returns their sum. Call `addToNumbers(1,2)` and you will get the result `3`.

## Examples

## Reading

## Homework
- button example
- function for drawing encapsulation
- using map() and random() with functions
