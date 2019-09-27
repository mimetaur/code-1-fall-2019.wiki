## Intro / Logistics
* NO CLASS next Friday (October 4th)
* I'm working on catching up with grading, but expect grades and comments on your homework by next week. (Be sure and check back on the comments, it will help you see what to change moving forward.)
* Some syllabus changes to Code 1 (all sections):
    * The final exam is NO LONGER an exit exam; you can fail the exam but still pass the class.
    * The midterm project (due first week of November) will be worth a little more to your overall grade, but the final exam will be worth a little less.


## Review
* Functions (see our in class review of functions [here](https://github.com/mimetaur/code-1-fall-2019/tree/master/week05/review)
* Conditionals with `if` and `else`, and (`&&`) and or (`||`)
* Coordinate transforms with `applyMatrix()`, `resetMatrix()`, `translate()`,`rotate()`,`scale()`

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

```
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

```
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

```
for (int i = 0; i < 10; i++) {
  println("this will print 10 times");
}
```

In parentheses, the **for loop** creates the iterator variable and sets an initial value (`int i = 0;`), sets a condition (`i < 10;`), and increments the value so that the condition will eventually resolve to false (`i++`). Notice the semicolons separating each section.

#### Using the loop step inside the enclosing scope

An incredibly important concept to get is how to use the iterator value inside the loop's enclosing scope. This is how you can keep track of what step the loop is on, which means you can pass different values based on the progress of the loop to whatever is inside.

```
for (int i = 0; i < 10; i++) {
  println("loop step " + i);
}
```

#### Nested loops

Like with any scope in programming, you can have loops inside of loops inside of loops. This is an incredibly useful technique when you're using loops in ways related to things that are multidimensional, such as for example the canvas that we use to draw on - it has x and y dimensions. The loop step increment variables can therefore be used for each dimension correspondingly, for example x dimension for i and y dimension for y. See the examples in the link below.

```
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

## Reading

Read chapter 4 of FORM + CODE and post a short (~100 word) reading response to the discussion board in Canvas.

## Homework

The homework this week is a series of 6 short sketches. Save each one as a [Gist](https://gist.github.com) on GitHub and paste a link in your Canvas assignment. You can paste them all into one Gist (give them a `.js` extension) or put them in individual Gists.

If **you are not caught up with reading**, be sure and do that this week. There are discussion posts for Chapters [one](https://canvas.newschool.edu/courses/1460205/discussion_topics/5439816), [two](https://canvas.newschool.edu/courses/1460205/discussion_topics/5450315), [three](https://canvas.newschool.edu/courses/1460205/discussion_topics/5460352), and [four](https://canvas.newschool.edu/courses/1460205/discussion_topics/5481675) in Canvas.

### Homework Sketch #1: Function Review
[Start here](https://github.com/mimetaur/code-1-fall-2019/blob/master/week05/homework/homework_01.js)

**Assignment:** There are two functions specified in the sketch's `draw()` function, `drawRedCircle()`, and `drawBlueCircle()` that currently cause errors because they are not defined. Write the function definitions.

**Requirements:** The sketch should draw a blue circle, 100 pixels in diameter, at the center of the screen. If you press the mouse, it should turn red.

### Homework Sketch #2: Conditionals Review
[Start here](https://github.com/mimetaur/code-1-fall-2019/blob/master/week05/homework/homework_02.js)

**Assignment:** On line 12, there is the code `let clickedInsideButton = true;` Everything after the assignment operator (the `=` or equals sign) needs to be replaced with a combination of variables like `mouseX`, `mouseY`, and `mouseIsPressed`, as well as the and (`&&`) or or (`||`) operators.

**Requirements:** The button should be green `(100,200,0)` unless the user presses the mouse inside the the button, and then it should be orange `(200,100,0)`

### Homework Sketch #3: Matrix Math Review
[Start here](https://github.com/mimetaur/code-1-fall-2019/blob/master/week05/homework/homework_03.js)

**Assignment:** There are several lines of code that need to be filled in, on lines 9, 11, 12, and 17.

The functions to be used are `applyMatrix()`, `resetMatrix()`, `rotate()`, and `translate()`. Each one can only be used once, but you can use them in any order.

**Requirements:** The result should look like the below image. (If you can't get the numbers exactly right, don't worry about it!)

![requirements image](https://github.com/mimetaur/code-1-fall-2019/blob/master/week05/homework/images/homework_03_requirements.png)

### Homework Sketch #4: Drawing with a Loop
[Start here](https://github.com/mimetaur/code-1-fall-2019/blob/master/week05/homework/homework_04.js)

**Assignment:** The function definition for `drawSquares()` is missing. Write a function definition that uses a `for` loop to draw squares on the screen using the `rect()` function. Notice that there is an argument called `numSquares`.

**Requirements:** The result should look like the below image. (If you can't get the numbers exactly right, don't worry about it!)

![hw 4 requirements](https://github.com/mimetaur/code-1-fall-2019/blob/master/week05/homework/images/homework_04_requirements.png)

### Homework Sketch #5: Drawing a grid
[Start here](https://github.com/mimetaur/code-1-fall-2019/blob/master/week05/homework/homework_05.js)

**Assignment:** The function definition for `drawGrid()` exists but there's nothing in it! Add two `for` loops, one nested inside the other, to create the grid.

**Requirements:** The result should look like the below image. (if you can't get the numbers exactly right, don't worry about it!)

![hw 5 requirements](https://github.com/mimetaur/code-1-fall-2019/blob/master/week05/homework/images/homework_05_requirements.png)

### Homework Sketch #6: Handling user input
[Start here](https://github.com/mimetaur/code-1-fall-2019/blob/master/week05/homework/homework_06.js)

**Assignment:** If you run this code, it won't do anything. You need to make the player move by replacing the comments on lines 22, 24, 28, and 30 with actual code. Also, right now you can move the player off the screen. Add if statements to block the player from moving off the screen, or cause them to wrap around to the other side, pac mac style.

**Requirements:** The player should move up if you press the up arrow, down if you press the down arrow, etc. (Note, you have to click on the sketch first). The player should not disappear off the sides of the screen.