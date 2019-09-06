## Topics

* Questions from last week?

### Variables
* What is a variable?
* Assigning variables with `=`
* Types of variables
* Built-in variables versus variables YOU make
* Adding (`+`), subtracting (`-`), multiplying (`*`), and dividing (`/`)
* Incrementing/decrementing variables
* Using `print(myVariableName)` to see your results
* Why variables are better than "magic numbers"

### Math
* Making random numbers with `random()`, `random(max)`, and `random(min, max)`
* Remapping values with `map(value, currentMin, currentMax, desiredMin, desiredMax)`
* The creative power of `random()` and `map()`

### Animation
* We can use our new techniques (variables and math) to make things move!
* Notice however that setting values directly with `random()` over and over in the draw loop is not aesthetically appealing.

### In-class exercise
* Draw five shapes, each made of a random color.
* Make each one of those five shapes move with addition or subtraction.

### Bonus content (if there's time)
* Working locally on your own computer with VS Code, Brackets, Sublime Text or others. (See [get started](https://p5js.org/get-started/))

## Resources and Further Learning
* [Animation using p5.js on CourseScript](http://coursescript.com/notes/interactivecomputing/animation/)
* [The Nature of Code: Introduction](https://natureofcode.com/book/introduction/)

### More Dan Shiffman Videos
* [Variables in P5.js](https://youtu.be/Bn_B3T_Vbxs)
* [map() in P5.js](https://youtu.be/nicMAoW6u1g)
* [random() in P5.js](https://youtu.be/nfmV2kuQKwA)

### P5.js types:

* [var or let](https://p5js.org/examples/data-variables.html)
* [variable scope](https://p5js.org/examples/data-variable-scope.html)

`var` and `let` aren't interchangeable, but it's fine to use either right now.


## Reading

Read section 2 of *Form + Code* and post a short (~100 word) reading response to the discussion board in Canvas. I will link to the PDF and the discussion board in the Canvas assignment page.

All of the readings are available [here](https://github.com/mimetaur/code-1-fall-2019/tree/master/readings).

## Homework

Check out some example code [here](https://github.com/mimetaur/code-1-fall-2019/blob/master/week02/week02_variables.js).

Make sure you can follow what's going on. Ask questions in the Canvas discussion board or go back and review the reference if you see anything you don't understand.

Once you've read through that code, create your own interactive scene. Like the example, your scene should:

* draw a scene with Processing's drawing functions _(the example uses ellipses, arcs, lines and more)_
* store data pertinent to your drawing functions in named variables _(the example uses variables like `faceX` and `faceY` to store x and y coordinates)_
* change the value of variables based on mouse or other input _(the example uses a variable called `mouseIsPressed` to change some variables used for drawing size and color, and you've already learned about mouseX and mouseY)_

The scene doesn't strictly need to be obviously representational like the example, but it shouldn't look just random. Keep going with some algorithmic art references as a starting point. Check out artist [Vera Molnar](https://en.wikipedia.org/wiki/Vera_Moln%C3%A1r) for some new ideas. Otherwise, think about doing a character, a landscape, a still life, or something abstract.

Use either Processing or P5.js again and paste your code directly into Canvas again.

------

Some Vera Molnar works from this tweet by Zach Lieberman: [https://twitter.com/zachlieberman/status/1169746686958174208](https://twitter.com/zachlieberman/status/1169746686958174208)

![](https://github.com/whoisbma/Code_1_FA19/blob/master/assets/w2/vm1.jpeg?raw=true)

![](https://github.com/whoisbma/Code_1_FA19/blob/master/assets/w2/vm2.jpeg?raw=true)

![](https://github.com/whoisbma/Code_1_FA19/blob/master/assets/w2/vm3.jpeg?raw=true)

#### old
Use your week 1 homework (or another Sol LeWitt wall drawing if you want to throw it out and start again!) and:
1. Use variables instead of "[magic numbers](https://en.wikipedia.org/wiki/Magic_number_(programming))" in your code.
2. Make some element animate when you move the mouse. (It's okay if it just falls off the screen, we don't know the techniques for bouncing and boundaries yet)

You can paste your code directly into the Canvas assignment when you're done. 