## Intro / Logistics
* Look for the midterm to be introduced next week. At that point you'll have all the (non-object oriented) tools, but we'll keep learning. You'll have time and resources for it, so don't worry about it yet.

## Review

### Coordinate Systems
* There was some confusion about `push()` and `pop()` versus `applyMatrix()` and `resetMatrix()`
* `push()` and `pop()` do everything `applyMatrix()` and `resetMatrix()` do, but they **also** do more. You can use them to manage the state of p5.js pen functions like `fill()` and `stroke()`.
* If you don't get it, don't worry about it! But in that case, don't use `push()` and `pop()`!

## New Topics
* [For](https://p5js.org/examples/control-iteration.html) loops
* Using Loops with Processing drawing functions
* [While loops](https://learntocodetogether.com/greeting-javascript-while-do-while-loops/) (and how you probably shouldn't use them)
* Using `map()` and `random()` with loops
* Nesting loops for 2 and 3 dimensional drawing
* Keyboard input with the [`keyIsPressed` boolean variable](https://p5js.org/reference/#/p5/keyIsPressed)
* Keyboard input with the [`keyPressed()` function](https://p5js.org/reference/#/p5/keyPressed)
* ASCII, [`key`](https://processing.org/reference/key.html) and [`keyCode`](https://processing.org/reference/keyCode.html)

## Review: Loops

Loops are similar to if statements in that they contain an expression that will resolve to true or false. For example,

`if (x < 10) {}` and `while (x < 10) {}` both contain `x < 10`, which will resolve to a boolean because of the `<` symbol. Review last week's class material if you're unsure about how this works.

The difference between if statements and loops is that if statements will branch based on the resolution of the conditional, then continue on with the program. Loops however will repeatedly re-run the code inside its enclosing scope until the boolean expression resolves false.

```javascript
// a conditional:
if (true) {
  println("i will print once");
}

// a while loop:
while (true) {
  println("i will print FOREVER");
}
```

This means that you will need to carefully control the execution of your loop with an iterating variable (usually).

```javascript
int i = 0;
while (i < 10) {
  println("i will print ten times");
  i++;
}
```

So there are three components to creating a basic loop:
1. creating a variable to track and setting its initial value, e.g. `int i = 0;`
2. setting a conditional expression based on that variable's value, e.g. `while (i < 10)`
3. opening a scope and iterating the variable inside so that the condition will eventually resolve false, e.g. `i++;`

As discussed in class, this is precisely what using a **for loop** organizes for us. Instead of having separate lines of code to accomplish each of the above, we can do it in a single line with a **for loop**:

```javascript
for (int i = 0; i < 10; i++) {
  println("this will print 10 times");
}
```

In parentheses, the **for loop** creates the iterator variable and sets an initial value (`int i = 0;`), sets a condition (`i < 10;`), and increments the value so that the condition will eventually resolve to false (`i++`). Notice the semicolons separating each section.

#### Using the loop step inside the enclosing scope

An incredibly important concept to get is how to use the iterator value inside the loop's enclosing scope. This is how you can keep track of what step the loop is on, which means you can pass different values based on the progress of the loop to whatever is inside.

```javascript
for (int i = 0; i < 10; i++) {
  println("loop step " + i);
}
```

#### Nested loops

Like with any scope in programming, you can have loops inside of loops inside of loops. This is an incredibly useful technique when you're using loops in ways related to things that are multidimensional, such as for example the canvas that we use to draw on - it has x and y dimensions. The loop step increment variables can therefore be used for each dimension correspondingly, for example x dimension for i and y dimension for y. See the examples in the link below.

```javascript
for (int i = 0; i < 10; i++) {
  for (int j = 0; j < 10; j++) {
    println("this will print 100 times");
  }
}
```

#### Other topics covered

See the reference list for a review of sine and cosine, more very important concepts.

## Reference
* [Iteration (aka: loops) in P5.js](https://p5js.org/examples/control-iteration.html)
* [Interaction tutorial for P5.js](https://p5js.org/learn/interactivity.html) (including mouse and key events)

Related videos by Daniel Shiffman:
* [While and for loops](https://youtu.be/cnRD9o6odjk)
* [Nested loops](https://youtu.be/1c1_TMdf8b8)

## Homework

**Previous Homework** if you want to see some of the solutions to previous homework that we talked about in class, check out [this example code](https://github.com/mimetaur/code-1-fall-2019/tree/master/week05/homework-review).

The homework this week is a series of short sketches. Save each one as a [Gist](https://gist.github.com) on GitHub and paste a link in your Canvas assignment. You can paste them all into one Gist (give them a `.js` extension) or put them in individual Gists.

You can see the in-class examples of loops I coded [here](https://github.com/mimetaur/code-1-fall-2019/tree/master/week06/examples).

### Homework Sketch #1: Drawing a bullseye
[Start here](https://github.com/mimetaur/code-1-fall-2019/blob/master/week06/homework/homework_01.js)

**Assignment:** The for loop is missing. Write a for loop that draws five concentric circles.

**Requirements:** The result should look (generally - don't worry if you can't get the numbers exactly right!) like the below image.

![hw 1 requirements](https://github.com/mimetaur/code-1-fall-2019/blob/master/week06/homework/images/homework_01_requirements.png)

### Homework Sketch #2: Drawing a row of with a loop
[Start here](https://github.com/mimetaur/code-1-fall-2019/blob/master/week06/homework/homework_02.js)

**Assignment:** The function definition for `drawSquares()` is missing. Write a function definition that uses a `for` loop to draw squares on the screen using the `rect()` function. Notice that there is an argument called `numSquares`.

**Requirements:** The result should look (generally - don't worry if you can't get the numbers exactly right!) like the below image.

![hw 2 requirements](https://github.com/mimetaur/code-1-fall-2019/blob/master/week06/homework/images/homework_02_requirements.png)

### Homework Sketch #3: Drawing a grid
[Start here](https://github.com/mimetaur/code-1-fall-2019/blob/master/week06/homework/homework_03.js)

**Assignment:** The function definition for `drawGrid()` exists but there's nothing in it! Add two `for` loops, one nested inside the other, to create the grid.

**Requirements:** The result should look (generally - don't worry if you can't get the numbers exactly right!) like the below image.

![hw 3 requirements](https://github.com/mimetaur/code-1-fall-2019/blob/master/week06/homework/images/homework_03_requirements.png)

### Homework Sketch #4: Drawing a spiral
[Start here](https://github.com/mimetaur/code-1-fall-2019/blob/master/week06/homework/homework_04.js)

**Assignment:** There's no function definition for `drawSpiral()` — write one.

**Requirements:** The results should be visually inspired by the below image. Any sort of spiral is acceptable.

![hw 4 requirements](https://github.com/mimetaur/code-1-fall-2019/blob/master/week06/homework/images/homework_04_requirements.png)
