## Intro
* Midterm - it's due November 15th. More information [below](https://github.com/mimetaur/code-1-fall-2019/wiki/Week-8:-Objects-I#midterm-criteria).
* Homework - get it in! If it's messed up, take the 3 out of 5 and move on with your life!

## Topics
* Objects in JavaScript: Part I
* Today we're using "object literals" - sometimes called "dictionaries" in other programming languages.
* Our objects are still kind of "dumb" - they can hold information but they can't DO anything themselves.
* Using object literals in arrays
* Next week we'll look at classes and instances of classes (which are ALSO called objects in JavaScript - confusing!)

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
// drawing a bubble using a bunch of variables
let bubbleX;
let bubbleY;
let bubbleRadius;
let bubbleRed;
let bubbleGreen;
let bubbleBlue;

function setup() {
  createCanvas(400, 400);

  bubbleX = width / 2;
  bubbleY = height / 2;
  bubbleRadius = 150;
  bubbleRed = 200;
  bubbleGreen = 220;
  bubbleBlue = 0;
}

function draw() {
  background(240);
  drawBubble();
}

function drawBubble() {
  stroke(40);
  strokeWeight(2);
  fill(bubbleRed, bubbleGreen, bubbleBlue);
  ellipse(bubbleX, bubbleY, bubbleRadius);
}
```

```javascript
// week 8 example 4.5
// drawing a bubble using a bunch of variables
// uses for..of loop

let bubbles = [];

function setup() {
  createCanvas(400, 400);
  setupBubbles();
}

function draw() {
  background(240);

  for (let bubble of bubbles) {
    fill(bubble.c)
    ellipse(bubble.x, bubble.y, bubble.r)
  }
}

function setupBubbles() {
  // make some bubbles
  for (let i = 0; i < 5; i++) {
    bubbles[i] = {
      x: floor(random(width)),
      y: floor(random(height)),
      r: floor(random(25, 75)),
      c: color("#c87800")
    }
  }
}
```

```javascript
// week 8 example 5
// drawing a bubble using an object
let bubble = {};

function setup() {
  createCanvas(400, 400);

  bubble.x = width / 2;
  bubble.y = height / 2;
  bubble.r = 150;
  bubble.red = 220;
  bubble.green = 200;
  bubble.blue = 0;
}

function draw() {
  background(240);
  drawBubble();
}

function drawBubble() {
  stroke(40);
  strokeWeight(2);
  fill(bubble.red, bubble.green, bubble.blue);
  ellipse(bubble.x, bubble.y, bubble.r);
}
```

```javascript
// week 8 example 6
// drawing a bubble using an object
// and the p5 color type
let bubble = {};

function setup() {
  createCanvas(400, 400);

  bubble.x = width / 2;
  bubble.y = height / 2;
  bubble.r = 150;

  // you could also use bubble.color = color("#c87800");
  bubble.color = color(220, 160, 0);
}

function draw() {
  background(220);
  drawBubble();
}

function drawBubble() {
  stroke(40);
  strokeWeight(2);
  fill(bubble.color);
  ellipse(bubble.x, bubble.y, bubble.r);
}
```

```javascript
// week 8 example 7
// an array of bubbles

let bubbles = [];

function setup() {
  createCanvas(400, 400);

  // this for loop is
  // MAKING the circles
  // there are no circle objects until this runs
  for (let i = 0; i < 10; i++) {
    bubbles[i] = {
      x: random(width),
      y: random(height),
      r: random(25, 75),
      color: color(random(180,255),random(180,255),random(0,100),random(80,220))
    };
  }
}

function draw() {
  background(240);

  for (let i = 0; i < bubbles.length; i++) {
    drawBubble(bubbles[i].x, bubbles[i].y, bubbles[i].r, bubbles[i].color);
  }
}

function drawBubble(x, y, r, c) {
  stroke(40);
  strokeWeight(2);
  fill(c);
  ellipse(x, y, r);
}
```

```javascript
// week 8 example 8
// a bubble maker

let bubbles = [];
let counter = 0;

function setup() {
  createCanvas(400, 400);
  frameRate(25);
}

function draw() {
  background(240);

  if (counter > 25) {
    createBubble();
    counter = 0;
  }

  for (let i = 0; i < bubbles.length; i++) {
    drawBubble(bubbles[i]);
    moveBubble(bubbles[i])
  }
  counter++;
}

function createBubble() {
  // we made a new bubble
  // but it isn't getting drawn anywhere yet!
  // it isn't part of the bubbles array
  let myNewBubble = {
    x : random(width * 0.2, width * 0.8),
    y : height + 50,
    r: random(25, 50),
    c: color(random(180,255),random(0,100),random(180,255),random(80,120))
  }
  // we haven't looked at push yet
  // it adds the bubble to the end of the array
  bubbles.push(myNewBubble);
}

function drawBubble(aBubble) {
  stroke(100);
  fill(aBubble.c);
  ellipse(aBubble.x, aBubble.y, aBubble.r);
}

function moveBubble(aBubble) {
  aBubble.y = aBubble.y - 1;
  aBubble.x = aBubble.x + random(-2,2);
}
```

```javascript
// week 8 example 9
// a player object
// for the start of a Pac Man game

let player = {};

function setup() {
  createCanvas(600, 400);
  player.x = width / 2;
  player.y = height / 2;
  player.c = color("#942a24");
  player.r = 50;
}

function draw() {
  background(0);

  drawPlayer();
  movePlayer();
}

function drawPlayer() {
  stroke(180);
  strokeWeight(1);
  fill(player.c);
  ellipse(player.x, player.y, player.r);
}

function movePlayer() {
  if (player.y < 0) {
    player.y = height;
  }
  if (player.y > height) {
    player.y = 0;
  }
  if (player.x < 0) {
    player.x = width;
  }
  if (player.x > width) {
    player.x = 0
  }
}

function keyPressed() {
  if (keyCode == LEFT_ARROW) {
    player.x = player.x - 10;
  } else if (keyCode == RIGHT_ARROW) {
    player.x = player.x + 10;
  }

  if (keyCode == UP_ARROW) {
    player.y = player.y - 10;
  } else if (keyCode == DOWN_ARROW) {
    player.y = player.y + 10;
  }
}
```

```javascript
// week 8 example 10
// a player object
// for the start of a snake game

let player = {};

function setup() {
  createCanvas(600, 400);
  player.x = width / 2;
  player.y = height / 2;
  player.c = color("#05bb26");
  player.r = 25;
  player.tail = [];
}

function draw() {
  background(30);

  drawPlayer();
  checkBounds();
  addToTail();
}

function drawPlayer() {
  noStroke();
  fill(player.c);
  rectMode(CENTER);
  rect(player.x, player.y, player.r, player.r);
  for (let i = 0; i < player.tail.length; i++) {
    rect(player.tail[i].x, player.tail[i].y, player.r, player.r);
  }
}

function checkBounds() {
  if (player.y < 0) {
    player.y = height;
  }
  if (player.y > height) {
    player.y = 0;
  }
  if (player.x < 0) {
    player.x = width;
  }
  if (player.x > width) {
    player.x = 0
  }
}

function addToTail() {
  let newTailPiece = {
    x: player.x,
    y: player.y
  }
  player.tail.push(newTailPiece);
}

function keyPressed() {
  if (keyCode == LEFT_ARROW) {
    player.x = player.x - 10;
  } else if (keyCode == RIGHT_ARROW) {
    player.x = player.x + 10;
  }

  if (keyCode == UP_ARROW) {
    player.y = player.y - 10;
  } else if (keyCode == DOWN_ARROW) {
    player.y = player.y + 10;
  }
}
```

## Resources

Videos about objects in p5.js:

* [Objects in P5.js](https://youtu.be/-e5h4IGKZRY)
* [Objects and javascript arrays in p5.js](https://youtu.be/fBqaA7zRO58) (there's some stuff about functions in this one that may not make sense, don't worry about it)

## Reading

Read chapter 6 of FORM + CODE and post a short (~100 word) reading response to [the discussion board](https://canvas.newschool.edu/courses/1460205/discussion_topics/5519783) in Canvas. I will link to the PDF and the discussion board in the Canvas assignment page.

## Homework

### Reading: Chapter 6 of Form and Code
Post a short response to the discussion board in Canvas [here](https://canvas.newschool.edu/courses/1460205/discussion_topics/5519783).

### Midterm Progress
Each week I want to see progress alongside your homework in Canvas! That can be snippets of code (even if they don't run), or clear articulation of what it is your midterm does. It can even be some questions for me to answer! **DO NOT** start this on November 14th, I promise you that you will be sorry!

### Sketches
* Take three sketches you made previously, at any point in the semester.
* Update each one to use an object somewhere you did not previously.
* Take one example that used for loops, or arrays, and update it to use arrays of objects.
* **At the top add comments showing which assignment it was** for example `// week 4, assignment 2`
* Send me links to each sketch. It can be to either a GitHub repository or a Gist (or, in extenuating circumstances, a p5.js editor link), and put a `.js` on the end of your files!
* Try out putting all your files in one Gist this week, and sending me one link.

```javascript
// here's an example that now uses objects
// DON'T JUST COPY THIS ONE

let box = {};
let lines = {};

function setup() {
  createCanvas(400, 400);
  angleMode(DEGREES);

  box.x = width / 2;
  box.y = height / 2;
  box.w = width * 0.86;
  box.h = height * 0.86;
  box.stroke = color("#887987");

  lines.x = width / 2;
  lines.y = width / 2;
  lines.size = 1.68;
  lines.stroke = color("#9D2D35");
  lines.angle = 45;
}

function draw() {
  background("#E6E0E2");
  drawBox();
  drawLines();
}

function drawBox() {
  push();
  rectMode(CENTER);
  stroke(box.stroke);
  noFill();

  translate(box.x, box.y);

  rect(0, 0, box.w, box.h);
  pop();
}

function drawLines() {
  push();
  stroke(lines.stroke);

  translate(lines.x, lines.y);
  scale(lines.size);
  rotate(lines.angle);

  line(0, -100, 0, 100);
  line(-100, 0, 100, 0);
  pop();
}
```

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
