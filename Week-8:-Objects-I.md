## Intro
* Midterm - it's due November 15th. More information [below](https://github.com/mimetaur/code-1-fall-2019/wiki/Week-8:-Objects-I#midterm-criteria).
* Homework - get it in!

## Topics
* Objects in JavaScript
* Using objects in arrays

## Examples
```javascript
// week 8 example 1
// object intro
let player = {
  name: "Nathan",
  score: 12000,
  isPlaying: true
};

function setup() {
  createCanvas(400, 400);
}

function draw() {
  background(220);

  print(player.name);
  print(player.score);
  print(player.isPlaying);
  print(player);

  noLoop();
}
```

```javascript
// week 8 example 2
// nested objects

let player = {
  name: "Nathan",
  score: {
    highScore: 12000
  },
  isPlaying: true
};

function setup() {
  createCanvas(400, 400);
}

function draw() {
  background(220);
  print(player.score.highScore);
  print(player);

  noLoop();
}
```

```javascript
// week 8 example 3
// a random value added to an object

let player = {
  name: "Nathan",
  score: {
    highScore: 12000
  },
  isPlaying: true
};

function setup() {
  createCanvas(400, 400);
  player.score.currentScore = floor(random(0,player.score.highScore));
}

function draw() {
  background(220);
  print(player.score.currentScore);
  print(player);

  noLoop();
}
```

```javascript
// week 8 example 4
// drawing a circle using a bunch of variables
let circleX;
let circleY;
let circleDiameter;
let circleRed;
let circleGreen;
let circleBlue;

function setup() {
  createCanvas(400, 400);

  circleX = width / 2;
  circleY = height / 2;
  circleDiameter = 100;
  circleRed = 200;
  circleGreen = 120;
  circleBlue = 0;
}

function draw() {
  background(220);
  drawCircle();
}

function drawCircle() {
  strokeWeight(2);
  fill(circleRed, circleGreen, circleBlue);
  circle(circleX, circleY, circleDiameter);
}
```

```javascript
// week 8 example 5
// drawing a circle using an object
let mycircle = {};

function setup() {
  createCanvas(400, 400);

  mycircle.x = width / 2;
  mycircle.y = height / 2;
  mycircle.diameter = 100;
  mycircle.red = 200;
  mycircle.green = 120;
  mycircle.blue = 0;
}

function draw() {
  background(220);
  drawCircle();
}

function drawCircle() {
  strokeWeight(2);
  fill(mycircle.red, mycircle.green, mycircle.blue);
  circle(mycircle.x, mycircle.y, mycircle.diameter);
}
```

```javascript
// week 8 example 6
// drawing a circle using an object
// and the p5 color type
let mycircle = {};

function setup() {
  createCanvas(400, 400);

  mycircle.x = width / 2;
  mycircle.y = height / 2;
  mycircle.diameter = 100;

  // you could also use mycircle.color = color("#c87800");
  mycircle.color = color(200, 120, 0);
}

function draw() {
  background(220);
  drawCircle();
}

function drawCircle() {
  strokeWeight(2);
  fill(mycircle.color);
  circle(mycircle.x, mycircle.y, mycircle.diameter);
}
```

```javascript
// week 8 example 7
// an array of circles

let circles = [];

function setup() {
  createCanvas(400, 400);

  // this for loop is
  // MAKING the circles
  // there are no circle objects until this runs
  for (let i = 0; i < 10; i++) {
    circles[i] = {
      x: random(width),
      y: random(height),
      diameter: random(25, 75),
      color: color(random(200,255),random(200,255),random(0,100),random(100,200))
    };
  }
}

function draw() {
  background(240);

  for (let i = 0; i < circles.length; i++) {
    drawCircle(circles[i].x, circles[i].y, circles[i].diameter, circles[i].color);
  }
}

function drawCircle(x, y, d, c) {
  strokeWeight(2);
  fill(c);
  circle(x, y, d);
}
```

## Resources

Videos about objects in p5.js:

* [Objects in P5.js](https://youtu.be/-e5h4IGKZRY)
* [Objects and javascript arrays in p5.js](https://youtu.be/fBqaA7zRO58) (there's some stuff about functions in this one that may not make sense, don't worry about it)

## Reading

Read chapter 6 of FORM + CODE and post a short (~100 word) reading response to [the discussion board](#) in Canvas. I will link to the PDF and the discussion board in the Canvas assignment page.

## Homework

### Reading: Chapter 6 of Form and Code
Post a short response to the discussion board in Canvas [here](#).

### Sketches
TBD

## Midterm
The midterm is **due in three weeks**, **November 15th at 3PM** - you'll need to submit via canvas as usual.

I moved up the midterm due date. As a result, I reduced the scope for the midterm. This way you all can be guaranteed to enjoy your Thanksgiving vacations.

Each week I want to see progress alongside your homework in Canvas! That can be snippets of code (even if they don't run), or clear articulation of what it is your midterm does. It can even be some questions for me to answer! **DO NOT** start this on November 14th, I promise you that you will be sorry!

On November 15th we're going to playtest each other's projects in class. Come prepared!

We'll be spending next week increasing our knowledge of objects and classes in p5, and then on November 8th I'll do an in-class topic review and working session. I'll be pairing you up to explain your code-to-date to each other. Pair programming is a useful tool to get over problems in your code, as your classmates might see a problem you're missing.

The midterm criteria is shared between code classes.

#### Midterm criteria:

For the midterm project, you will design a minimalist, arcade-style (or Atari-style) video game. Think [Pac Man](https://www.youtube.com/watch?v=AuoH0vz3Mqk) or [Adventure](https://www.youtube.com/watch?v=I6-zN_eaRd8).

* Character Navigator - Incorporate a character who will serve as the navigator of the game. Think about how you should be designing this character to fit the game narrative. Look back at what you did for [Week 5 Assignment #4](https://github.com/mimetaur/code-1-fall-2019/wiki/Week-5:-Review#homework-sketch-4-handling-user-input) **required**

* Beginning / Middle / End Scenes - Incorporate three scenes in your game, each representing the beginning, the middle and the end. At the end of your game, incorporate a feature so that the player can hit a button to play again. **required**

* Visuals - we haven't yet learned in class how to use images - you should feel free to research how to do so, or create functions that use processing drawing functions to create simple representative images (for example, remember the target example from a few weeks ago). **required**

* Text - we haven't really talked about text besides the `text()` function, but you can certainly use text in your midterm. **not required**

* Keyboard Interaction - Incorporate keyboard interaction in your game. Make it easy for the player to figure out which keys to press. **required**

* Canvas Size - For consistancy (and so we can play them on the projector) make every midterm 600 pixels by 400 pixels wide. **required**

* **Last advice: SET A LOW BAR AND IMPROVE ON IT AS YOU GO** It's better to make something simple that works well, than design something complex that doesn't work at all. I encourage you all to experiment in different p5 files in small pieces, and pull them together as you get them working.
