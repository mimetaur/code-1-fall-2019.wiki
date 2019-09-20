## Topics

#### Review: Functions
* Brief whiteboard review of functions
* **In-class exercise:** bring up [this code](https://github.com/mimetaur/code-1-fall-2019/blob/master/week04/in-class-exercises/circles_function.js) in the p5.js web editor and add the necessary lines of code to get it to work.

#### Conditionals
* Conditional expressions with [if statements](https://p5js.org/examples/control-conditionals-1.html)
* Advanced conditional expressions with [if...else](https://p5js.org/examples/control-conditionals-2.html)
* Comparsions using [logical and relational operators](https://p5js.org/examples/control-logical-operators.html)

#### Coordinate Systems
* Canvas [translation](https://p5js.org/reference/#/p5/translate), [rotation](https://p5js.org/reference/#/p5/rotate), [scaling](https://p5js.org/reference/#/p5/scale), [push](https://p5js.org/reference/#/p5/push) and [pop](https://p5js.org/reference/#/p5/pop)

## Review
#### Conditionals

* `if (condition) {}` (checks a condition),
* `else if {}` (checks a subsequent condition after `if` - can have as many as you like),
* `else {}` (if no `if` conditions are met)

A simple example and how it might look in code:

```
// question: should i take an umbrella to work today?
// - if its raining, i should take an umbrella.
// - or, if it looks cloudy, i should an umbrella.
// - otherwise, don't take an umbrella.

if (isRaining == true || looksCloudy == true) {
  takeUmbrella();
  goToWork();
} else {
  goToWork();
}
```

Note - `if (isRaining)` is the same as `if (isRaining == true)` and `if (!isRaining)` is the same as `if (isRaining != true)`

#### Coordinate System Translation

* `translate(x, y)` moves the whole coordinate system. x, y becomes the new 0, 0.
* `scale(n)` scales up/down the coordinate system. 1 is default.
* `rotate(t)` rotates the coordinate system around its origin (0,0). it takes an angle value in radians (PI based), which can be converted from degrees with `radians()`
* `push()` - telling computer to remember the current coordinate translation.
* `pop()` - restores the last remembered coordinate translation (every `push()` needs a corresponding `pop()` and you can 'nest' pushes and pops inside one another)


## Reference

Dan Shiffman videos on conditionals and booleans. **Please review if you're feeling unsure about the key material.**

* Introduction to Conditional Statements - [https://youtu.be/1Osb_iGDdjk](https://youtu.be/1Osb_iGDdjk)
* The Bouncing Ball - [https://youtu.be/LO3Awjn_gyU](https://youtu.be/LO3Awjn_gyU)
* Else and Else if, AND and OR - [https://youtu.be/r2S7j54I68c](https://youtu.be/r2S7j54I68c)
* Transformations Pt.1 (Translate, Rotate, Push/Pop) - [https://youtu.be/o9sgjuh-CBM](https://youtu.be/o9sgjuh-CBM)
* Transformations Pt.2 (Scale) - [https://youtu.be/pkHZTWOoTLM](https://youtu.be/pkHZTWOoTLM)
* Transformations Pt.3 - [https://youtu.be/IVMvq9rd8dA](https://youtu.be/IVMvq9rd8dA)

## Reading

Read chapter 4 of FORM + CODE and post a short (~100 word) reading response to the discussion board in Canvas. I will link to the PDF and the discussion board in the Canvas assignment page.

## Homework
tbd
