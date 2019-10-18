## Intro

### Assignments and Grading
* I'm catching up on grading - I'll be grading everything up to tonight's assignment on Monday/Tuesday (October 21st/22nd)
* Some of you are **still missing** Assignment 4 and Assignment 5. Get those in by Monday!
* **DO NOT** get caught with missing assignments when I grade on Monday. Missing an assignment is a ZERO - if you hand in something that partially works, you will get at least partial credit!
* If you're stuck on something in one of those assignments: 1) Email me for an extension ASAP, then 2) Go to DT Study! (you don't need to be a DT student, you are enrolled in a DT class)

### Midterm Project

#### Assigned - Friday, October 24th
#### Due - Friday November 22nd

What you **will** be using in your midterm projects:
* Variables
* Functions
* If and else statements (conditionals)
* Loops
* **Arrays** (today's topic)
* **Objects** (next week's topic)

What you **don't** need to use in your midterm projects:
* Coordinate systems (`translate()`, `rotate()`, etc)
* Specific drawing functions (you can use anything you want - `rect()`, `ellipse()`, and so on)

### Review
This week we're going right into it, because we'll be reviewing for loops as part of arrays (as you will see they are connected.)

If you need review on a past topic (functions, if statements) — *please* stop by DT Study, they can help! And if you haven't watched the associated Coding Train videos I link to, please do! And of course, you can also email me.

## Topics
* [Array syntax in P5.js](https://p5js.org/examples/arrays-array.html)
* Why use arrays?
* Array variables and indexes (**without** for loops)
* Trying to use an index that doesn't exist means **error** time
* The `.length` property
* Using arrays with loops (**with** for loops)
* Using `map()` and `random()` with arrays
* [HSB color mode in P5.js](https://p5js.org/reference/#/p5/colorMode) reference)

## Summary

#### Arrays

Arrays are simply lists of data, and allow you to use techniques like loops to access and modify large collections of data without creating individual variables for each one. Just like loops, the main thing you should be thinking about arrays is that they are tools for you to avoid doing repetitive work.

You access the values stored at the different positions in the array with an index value inside square brackets. This can be very useful in loops - this way you can loop through all the positions of an array and access the contained values:

```javascript
// create an empty array
myArray = [];

// decide how big you want the array to be, (10 in this case)
// when you initialize it in the for loop
for (int i = 0; i < 10; i++) {
  // each item in the array gets assigned a random number
  myArray[i] = random(100);
}
```

Also remember that arrays have the property `length` that can be accessed with the "dot operator." This returns the total size of the array, making determining loop ranges very convenient. We'll see more of the dot operator when we talk about objects next week.

```javascript
// create an array of 10 letters
myArray = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j'];

// now you can use the length property
// when you write your for loop
for (int i = 0; i < myArray.length; i++) {
    print(myArray[i]);
}
```

## Resources
* [What is an array? (Dan Shiffman with P5.js)](https://youtu.be/VIQoUghHSxU)
* [Arrays and loops (Dan Shiffman with P5.js)](https://youtu.be/RXWO3mFuW-I)
* [Javascript array guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)

## Examples

### Example 1: An Array of diameters

![example 01](https://github.com/mimetaur/code-1-fall-2019/blob/master/week07/examples/example01_diameters.png)
```javascript
// example01_diameters.js
// draw 5 circles, each one of a different size

let diameters = [20, 95, 65, 89, 37];

function setup() {
    createCanvas(600, 400);
}

function draw() {
    background(40);
    fill(255);

    circle(100, height / 2, diameters[0]);
    circle(200, height / 2, diameters[1]);
    circle(300, height / 2, diameters[2]);
    circle(400, height / 2, diameters[3]);
    circle(500, height / 2, diameters[4]);
}
```

### Example 2: An array of diameters (using a for loop)
![example 02](https://github.com/mimetaur/code-1-fall-2019/blob/master/week07/examples/example02_diameters_with_loop.png)

```javascript
// example02_diameters_with_loop.js
// draw 5 circles, each one of a different size
// using a for loop

let diameters = [20, 95, 65, 89, 37];

function setup() {
    createCanvas(600, 400);
}

function draw() {
    background(40);
    fill(255);

    for (let i = 0; i < diameters.length; i++) {

        // note how we had to add 100 to start here
        // because otherwise, when i is equal to zero
        // the first circle is half off the screen
        circle(100 + (i * 100), height / 2, diameters[i]);
    }
}
```

### Example 3: Random diameters

![example 3](https://github.com/mimetaur/code-1-fall-2019/blob/master/week07/examples/example_03_random_diameters.png)

```javascript
// example03_random_diameters.js
// makes 5 circles of random sizes

let diameters = [];

function setup() {
    createCanvas(600, 400);

    let numCircles = 5;
    for (let i = 0; i < numCircles; i++) {
        diameters[i] = random(10, 100);
    }
}

function draw() {
    background(40);
    fill(255);

    for (let i = 0; i < diameters.length; i++) {
        circle(100 + (i * 100), height / 2, diameters[i]);
    }
}
```

### Example 4: Random diameters with mouse input
![example 3](https://github.com/mimetaur/code-1-fall-2019/blob/master/week07/examples/example_03_random_diameters.png)

```javascript
// example04_random_diameters_mouse.js
// makes 8 circles of random sizes
// they increase or decrease randomly when
// the mouse is pressed

let diameters = [];

function setup() {
  createCanvas(600, 400);

  for (let i = 0; i < 8; i++) {
    diameters[i] = random(10, 110);
  }
}

function draw() {
    background(40);
    fill(255);

    for (let i = 0; i < diameters.length; i++) {
      circle(i * 100, height/2, diameters[i]);
    }
}

function mousePressed() {
  let randomIndex = floor(random(diameters.length));

  if (random() < 0.5) {
    diameters[randomIndex] += 50;
  } else {
    diameters[randomIndex] -= 50;
  }

}
```

### Example 5: An Array of Words

![example 5](https://github.com/mimetaur/code-1-fall-2019/blob/master/week07/examples/example_05_random_words.png)

```javascript
// example05_word_array.js
// a collection of words
// pressing the mouse shows a different word
// loops back around to the beginning

let nounIndex = 0;
let nouns = ["cat", "television", "subway", "javascript", "computers"];

function setup() {
  createCanvas(600, 400);
}

function draw() {
  background(100);
  fill(210);

  textSize(64);
  text(nouns[nounIndex], 100, height/2);
}

function mousePressed() {
  nounIndex++;


  if (nounIndex >= nouns.length) {
    nounIndex = 0;
  }

}
```


### Example 6: Random boxes using HSB

![example 6](https://github.com/mimetaur/code-1-fall-2019/blob/master/week07/examples/example_06_boxes_hue_sat_bright.png)

```javascript
let numBoxes = 6;
let boxXLocations = [];
let boxHues = [];

function setup() {
  createCanvas(600, 400);

  for (let i = 0; i <= numBoxes; i++) {
    boxXLocations[i] = floor(random(50, width - 50));
    boxHues[i] = floor(random(280,320));
  }
}

function draw() {
  colorMode(RGB);
  background(240);

  fill(100);
  noStroke();
  rectMode(CENTER);

  colorMode(HSB);
  for (let i = 0; i < boxXLocations.length; i++) {
    fill(boxHues[i],80,80);
    rect(boxXLocations[i],height/2,50,50);
  }

  print(boxHues);
  noLoop();
}
```

## Reading

Read chapter 5 of FORM + CODE and post a short (~100 word) reading response to [the discussion board](https://canvas.newschool.edu/courses/1460205/discussion_topics/5510385) in Canvas. I will link to the PDF and the discussion board in the Canvas assignment page.

## Homework
Put the code for each of your sketches in a GitHub gist (or similar) and paste the URLs into your Canvas assignment.

### Reading: Chapter 5 of Form and Code
Post a short response to the discussion board in Canvas [here](https://canvas.newschool.edu/courses/1460205/discussion_topics/5510385).

### Sketch #1: Random circles
I wrote a sketch that made pictures like these each time it runs:
![homework example 1](https://github.com/mimetaur/code-1-fall-2019/blob/master/week07/homework/homework01_example01.png)
![homework example 2](https://github.com/mimetaur/code-1-fall-2019/blob/master/week07/homework/homework01_example02.png)
![homework example 3](https://github.com/mimetaur/code-1-fall-2019/blob/master/week07/homework/homework01_example03.png)

Make your own version of this sketch, that produces similar results. You can start with this example code:

```javascript
let numCircles = 10;
// you'll need to make some arrays here

function setup() {
  createCanvas(600, 400);

  for (let i = 0; i < numCircles; i++) {
    // fill those arrays with random values
  }
}

function draw() {
  background(180);
  for (let i = 0; i < numCircles; i++) {
    // use the numbers in your arrays to draw random circles
  }
}
```

### Sketch #2: Randomly colored/sized circles
I improved my first sketch to use different colors and sizes:

![homework 2 example 1](https://github.com/mimetaur/code-1-fall-2019/blob/master/week07/homework/homework02_example01.png)
![homework 2 example 2](https://github.com/mimetaur/code-1-fall-2019/blob/master/week07/homework/homework02_example02.png)
![homework 2 example 3](https://github.com/mimetaur/code-1-fall-2019/blob/master/week07/homework/homework02_example03.png)

Make a copy of your first sketch, and improve it to give similar results.

### Sketch #3: Your own idea using arrays
I took my ideas from the first two and made something with more interesting results here:

![homework 3 example 1](https://github.com/mimetaur/code-1-fall-2019/blob/master/week07/homework/homework03_example01.png)
![homework 3 example 2](https://github.com/mimetaur/code-1-fall-2019/blob/master/week07/homework/homework03_example02.png)
![homework 3 example 3](https://github.com/mimetaur/code-1-fall-2019/blob/master/week07/homework/homework03_example03.png)

Try something different from my solution, but use arrays, for loops, if statements, and `random()` in your code, and make an artistic sketch of your own.


## Extra Credit

There is currently a [Manfred Mohr exhibition at Bitforms](https://mailchi.mp/bitforms/i-can-trust-the-machine?e=8b4e4fd428). Check out the exhibition, take a quick picture or a video of a work you saw there, and create and submit a p5 sketch based on it / inspired by it.

* [Exhibition page](https://bitforms.art/exhibitions/mohr-2019)
* [I can trust the machine video](https://vimeo.com/360846945)

If you haved missed any homework assignments or readings, this is a good opportunity to make up some of the points!