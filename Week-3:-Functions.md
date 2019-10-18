## Topics
* Review: P5js and JavaScript so far
* What is a function? Why use them?
* Built in P5.js functions vs. user-defined functions
* Arguments and parameters
* Return values
* Function scope
* Function overloading
* Break
* Sidebar: Creative Coding contexts
* in-class work on Week 3 Assignment, 1-on-1 help.

## Resources
* [The Coding Train: Basics](https://thecodingtrain.com/Tutorials/5-functions/5.1-basics.html)
* [The Coding Train: Parameters and Arguments](https://thecodingtrain.com/Tutorials/5-functions/5.2-parameters-arguments.html)
* [The Coding Train: Functions and Return](https://thecodingtrain.com/Tutorials/5-functions/5.3-return.html)

## Review

Just as creating variables can help prevent us from needing to hard-code values all over our application, writing functions can also help us avoid repeating writing the same code, by _encapsulating_ a piece of code that we want to re-use.

Functions have three important features:
1. a name
2. a set of arguments (related: parameters) (optional)
3. a return value (optional)

```javascript
function doNothing() {

}
```

This is a valid but useless function, it has a name, no arguments, no return value.

```javascript
function doSideEffects() {
  let num = 10;
  print("This just prints something. It made a variable but didn't use it");
}
```
This function only has side effects - it takes no arguments and returns no value.

```javascript
function printSomeNums(a, b, c) {
  print(a + " " + b + " " + c);
}
```

This function takes three arguments. It doesn't make any assumptions about what those arguments are, because JavaScript is *loosely typed* meaning it does not require variables to be an `integer`, `float`, `string`, like you might find in Processing, Java, or C - variables can be anything and JavaScript will work with it the best it can.

1. Call `printSomeNums(1,2,3)` and the result is: `1 2 3`.
2. Call `printSomeNums(0.5,1.25,0.25)` and the result is `0.5 1.25 0.25`.
3. You can even call `printSomeNums("hello", "every", "one");` and p5 would print `Hello every one`. Because printSomeNums is just a name you are using to describe the functions, it doesn't guarantee numbers!

```javascript
function addTwoNumbers(n1, n2) {
  return n1 + n2;
}
```

This function has two arguments and it returns their sum. Call `addTwoNumbers(1,2)` and you will get the result `3`.

```javascript
function addTwoNumbers(numberOne=100,numberTwo=200) {
  return numberOne + numberTwo;
}
```
This function uses default parameters, so that your function has a *default behavior*
If you call `addTwoNumbers()` you'll get the result `300`.
If you call `addTwoNumbers(1)` you'll get the result `201`.

## Reading

Read section 3 of *Form + Code* and post a short (~100 word) reading response to the discussion board in Canvas. I will link to the PDF and the discussion board in the Canvas assignment page.

All of the readings are available [here](https://github.com/mimetaur/code-1-fall-2019/tree/master/readings).

## Homework
Take your Week 2 homework and use functions to _encapsulate_ code and reuse it more easily.

Take a look at [this example code](https://github.com/mimetaur/code-1-fall-2019/blob/master/week03/week03_functions.js) when creating your sketch. You'll see how I took the Week 2 example code, and moved it into functions. This was easy because we already had comments letting us know what code what drawing what shapes!

An example drawing function:
```
function drawEye(eyeX, eyeY, eyeRadius) {
    fill(255);
    stroke(0);
    ellipse(eyeX, eyeY, eyeRadius, eyeRadius);
    fill(0);
    noStroke();
    ellipse(eyeX, eyeY, eyeRadius / 2, eyeRadius / 2)
}
```