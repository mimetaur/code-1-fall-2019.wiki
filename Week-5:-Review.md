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


## Reading

Read chapter 4 of FORM + CODE and post a short (~100 word) reading response to the discussion board in Canvas.

## Homework

The homework this week is a series of 4 short sketches. Save each one as a [Gist](https://gist.github.com) on GitHub and paste a link in your Canvas assignment. You can paste them all into one Gist (give them a `.js` extension) or put them in individual Gists.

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

### Homework Sketch #4: Handling user input
[Start here](https://github.com/mimetaur/code-1-fall-2019/blob/master/week05/homework/homework_06.js)

**Assignment:** If you run this code, it won't do anything. You need to make the player move by replacing the comments on lines 22, 24, 28, and 30 with actual code. Also, right now you can move the player off the screen. Add if statements to block the player from moving off the screen, or cause them to wrap around to the other side, pac mac style.

**Requirements:** The player should move up if you press the up arrow, down if you press the down arrow, etc. (Note, you have to click on the sketch first). The player should not disappear off the sides of the screen.
