## Topics
* Classes and Objects in Javascript
* What is "object-oriented programming?"
* Adapting last week's sketches
* Useful tools for the midterm

## Review
Classes are like "templates" or "blueprints" - a class doesn't really exist, it's a decription. An OBJECT (not an object literal like we looked at last week!) is an instance of a class, an actual thing.

Object literals had **properties** but they couldn't **do** anything.

Now we can write properly encapsulated code that contains both **data** and **behavior**.

Here's how a dog in JavaScript would have looked last week, using an object literal:
```javascript
let dog = {
  age: 11,
  barkSound: "yip"
};

function setup() {
  createCanvas(400, 400);
}

function draw() {
  background(220);
  print("Age: " + dog.age);
  makeDogBark(dog)
  print(dog);

  noLoop();
}

function makeDogBark(dog) {
  print(dog.barkSound);
}
```

Now we can have a `Dog` class, and **everything** dog related is **inside** that class.

We create an instance of the `Dog` class called `dog`, which has an `age` and a `barkSound`. We can also make it `bark()`.

```javascript
let dog;

function setup() {
  createCanvas(400, 400);
  dog = new Dog();
}

function draw() {
  background(220);
  print("Age: " + dog.age);
  dog.bark();
  print(dog);

  noLoop();
}

class Dog {
  constructor() {
    this.age = 11;
    this.barkSound = "yip!";
  }

  bark() {
    print(this.barkSound);
  }
}
```

You can also use arguments to set the **properties** of the object:

```javascript
let dog;

function setup() {
  createCanvas(400, 400);
  dog = new Dog(34, "hello");
}

function draw() {
  background(220);
  print("Age: " + dog.age);
  dog.bark();
  print(dog);

  noLoop();
}

class Dog {
  constructor(age, barkSound) {
    this.age = age;
    this.barkSound = barkSound;
  }

  bark() {
    print(this.barkSound);
  }
}
```

We can also set **default values** for our constructors:

```javascript
let dog;

function setup() {
  createCanvas(400, 400);
  dog = new Dog();
}

function draw() {
  background(220);
  print("Age: " + dog.age);
  dog.bark();
  print(dog);

  noLoop();
}

class Dog {
  constructor(age = 2, barkSound = "yip!") {
    this.age = age;
    this.barkSound = barkSound;
  }

  bark() {
    print(this.barkSound);
  }
}
```

## Examples

#### Week 9 Example 1: Drawing a bubble

```javascript
// week 9 example 1
// drawing a bubble
let bubble;

function setup() {
  createCanvas(400, 400);
  bubble = new Bubble();
}

function draw() {
  background(240);
  bubble.draw();
}

class Bubble {
  constructor() {
    this.x = width / 2;
    this.y = height / 2;
    this.r = 150; // radius
    this.color = color("#ffcc00");
    this.strokeColor = color("#222222");
  }

  draw() {
    stroke(this.strokeColor);
    strokeWeight(2);
    fill(this.color);
    ellipse(this.x, this.y, this.r);
  }
}
```

#### Week 9 Example 2: Drawing a bubble with arguments

```javascript
// week 9 example 2
// drawing a bubble with arguments
let bubble;

function setup() {
  createCanvas(400, 400);
  bubble = new Bubble(width/2,height/2,150);
}

function draw() {
  background(240);
  bubble.draw();
}

class Bubble {
  constructor(x, y, r) {
    this.x = x;
    this.y = y;
    this.r = r; // radius
    this.color = color("#ffcc00");
    this.strokeColor = color("#222222");
  }

  draw() {
    stroke(this.strokeColor);
    strokeWeight(2);
    fill(this.color);
    ellipse(this.x, this.y, this.r);
  }
}
```

#### Week 9 Example 3: Drawing a bubble with rollover

```javascript
// week 9 example 3
// drawing a bubble with a rollover
let bubble;

function setup() {
  createCanvas(400, 400);
  bubble = new Bubble(width / 2, height / 2, 150);
}

function draw() {
  background(240);
  bubble.draw();

  if (bubble.contains(mouseX,mouseY)) {
    bubble.brighten();
  } else {
    bubble.darken();
  }
}

class Bubble {
  constructor(x, y, r) {
    this.x = x;
    this.y = y;
    this.r = r; // radius
    this.strokeColor = color("#222222");
    this.darkColor = color("#ffcc00");
    this.brightColor = color("#ffee22");
    this.color = this.darkColor;
  }

  draw() {
    stroke(this.strokeColor);
    strokeWeight(2);
    fill(this.color);
    ellipse(this.x, this.y, this.r);
  }

  contains(otherX, otherY) {
    if (dist(this.x, this.y, otherX, otherY) < this.r) {
      return true;
    } else {
      return false
    }
  }

  brighten() {
    this.color = this.brightColor;
  }

  darken() {
    this.color = this.darkColor;
  }
}
```

### Week 9 Example 3.5: Bubble that moves
```javascript
let b;
let c;
function setup() {
  createCanvas(400, 400);
  b = new Bubble(100,100,80, random(0,5));
  c = new Bubble(300,300,45, random(-5,0));
}

function draw() {
  background(240);
  b.display();
  c.display();
  b.move();
  c.display();
  c.move();
}

class Bubble {
  constructor(x, y, theRadius, speed) {
    this.x = x;
    this.y = y;
    this.radius = theRadius;
    this.speed = speed;
    this.color = color(200, 100, 0);
  }
  
  move() {
    this.y = this.y + this.speed;
  }
  
  display() {
    noStroke();
    fill(this.color);
    ellipse(this.x,this.y,this.radius);
  }
}
```

### Week 9 Example 4: Drawing an array of bubbles

```javascript
// week 9 example 4
// an array of bubbles (using classes)

let bubbles = [];

function setup() {
  createCanvas(400, 400);

  for (let i = 0; i < floor(random(100,500)); i++) {
    let c = color(random(255),0,80);
    let b = new Bubble(random(width*0.2,width*0.8), random(height*0.35,height*0.7), random(10,70), c, random(50, 150));
    bubbles.push(b);
  }
  noLoop();
}

function draw() {
  background(240);
  for (let i = 0; i < bubbles.length; i++) {
    bubbles[i].draw();
  }
}

class Bubble {
  constructor(x, y, r, fillColor, alpha) {
    this.x = x;
    this.y = y;
    this.r = r; // radius

    this.fillColor = fillColor;
    this.fillColor.setAlpha(alpha);

    this.strokeColor = color("#222222");
    this.strokeColor.setAlpha(alpha);
  }

  draw() {
    stroke(this.strokeColor);
    strokeWeight(2);
    fill(this.fillColor);
    ellipse(this.x, this.y, this.r);
  }
}
```

### Week 9 example 5: class-based bubble maker
```javascript
// week 9 example 5
// class-based bubble maker

let bubbles = [];

let spawnCounter = 0;
let spawnRate = 50;

function setup() {
  createCanvas(400, 400);
}

function draw() {
  background(240);
  for (let i = 0; i < bubbles.length; i++) {
    bubbles[i].move();
    bubbles[i].draw();
  }
  if (spawnCounter > spawnRate) {
    spawnCounter = 0;
    makeNewBubble();
  }
  spawnCounter++;
}

function makeNewBubble() {
  let c = color(random(255), 0, 120);
  let b = new Bubble(random(width), height + 50, random(25, 75), c, random(50, 150));
  bubbles.push(b);
}

class Bubble {
  constructor(x, y, r, fillColor, alpha) {
    this.x = x;
    this.y = y;
    this.r = r; // radius

    this.fillColor = fillColor;
    this.fillColor.setAlpha(alpha);

    this.strokeColor = color("#222222");
    this.strokeColor.setAlpha(alpha);
  }

  move() {
    this.y = this.y - 1;
    this.x = this.x + random(-1,1);
  }

  draw() {
    stroke(this.strokeColor);
    strokeWeight(2);
    fill(this.fillColor);
    ellipse(this.x, this.y, this.r);
  }
}
```

### Week 9 example 6: poppable bubbles

```javascript
// week 9 example 6
// class-based bubble maker
// poppable bubbles

let bubbles = [];

let spawnCounter = 0;
let spawnRate = 50;

function setup() {
  createCanvas(400, 400);
}

function draw() {
  background(240);
  for (let i = 0; i < bubbles.length; i++) {
    bubbles[i].move();
    bubbles[i].draw();
  }
  if (spawnCounter > spawnRate) {
    spawnCounter = 0;
    makeNewBubble();
  }
  spawnCounter++;
}

function makeNewBubble() {
  let c = color(random(255), 0, 120);
  let b = new Bubble(random(width), height + 50, random(25, 75), c, random(50, 150));
  bubbles.push(b);
}

class Bubble {
  constructor(x, y, r, fillColor, alpha) {
    this.x = x;
    this.y = y;
    this.r = r; // radius

    this.fillColor = fillColor;
    this.fillColor.setAlpha(alpha);

    this.strokeColor = color("#222222");
    this.strokeColor.setAlpha(alpha);
  }

  move() {
    this.y = this.y - 1;
    this.x = this.x + random(-1, 1);
  }

  draw() {
    stroke(this.strokeColor);
    strokeWeight(2);
    fill(this.fillColor);
    ellipse(this.x, this.y, this.r);
  }

  contains(otherX, otherY) {
    if (dist(this.x, this.y, otherX, otherY) < this.r) {
      return true;
    } else {
      return false;
    }
  }

}

function mousePressed() {
  for (let i = 0; i < bubbles.length; i++) {
    if (bubbles[i].contains(mouseX,mouseY)) {
        bubbles.splice(i,1); // remove bubble i from the array. (the second # is how many to remove)
    }
  }
}
```

### Week 9 example 7: Pacman game character as class

```javascript
// week 9 example 7
// a player class
// for the start of a Pac Man game

let player;

function setup() {
  createCanvas(600, 400);
  player = new Player(width / 2, height / 2, 50, color("#942a24"));
}

function draw() {
  background(0);

  player.pacman();
  player.draw();
}

function keyPressed() {
  if (keyCode == LEFT_ARROW) {
    player.moveLeft();
  } else if (keyCode == RIGHT_ARROW) {
    player.moveRight();
  }

  if (keyCode == UP_ARROW) {
    player.moveUp();
  } else if (keyCode == DOWN_ARROW) {
    player.moveDown();
  }
}

class Player {
  constructor(x, y, r, c) {
    this.x = x;
    this.y = y;
    this.r = r;
    this.c = c;
    this.speed = 10;
  }

  moveUp() {
    this.y -= this.speed;
  }

  moveDown() {
    this.y += this.speed;
  }

  moveLeft() {
    this.x -= this.speed;
  }

  moveRight() {
    this.x += this.speed;
  }

  pacman() {
    if (this.y < 0) {
      this.y = height;
    }
    if (this.y > height) {
      this.y = 0;
    }
    if (this.x < 0) {
      this.x = width;
    }
    if (this.x > width) {
      this.x = 0
    }
  }

  draw() {
    stroke(180);
    strokeWeight(1);
    fill(this.c);
    ellipse(this.x, this.y, this.r);
  }
}
```

### Week 9 example 8: class-based snake game starter
```javascript
// week 9 example 8
// class-based version of snake

let snake = {};

function setup() {
  createCanvas(600, 400);
  snake = new Snake(width / 2, height / 2, 25, color("#05bb26"));
}

function draw() {
  background(30);

  snake.checkBounds();
  snake.draw();
  snake.addToTail();
}

function keyPressed() {
  if (keyCode == LEFT_ARROW) {
    snake.moveLeft();
  } else if (keyCode == RIGHT_ARROW) {
    snake.moveRight();
  }

  if (keyCode == UP_ARROW) {
    snake.moveUp();
  } else if (keyCode == DOWN_ARROW) {
    snake.moveDown();
  }
}

class Snake {
  constructor(x, y, r, c) {
    this.x = x;
    this.y = y;
    this.r = r;
    this.c = c;
    this.tail = [];
    this.speed = 10;
  }

  moveUp() {
    this.y -= this.speed;
  }

  moveDown() {
    this.y += this.speed;
  }

  moveLeft() {
    this.x -= this.speed;
  }

  moveRight() {
    this.x += this.speed;
  }

  addToTail() {
    let newTailPiece = {
      x: this.x,
      y: this.y
    }
    this.tail.push(newTailPiece);
  }

  checkBounds() {
    if (this.y < 0) {
      this.y = height;
    }
    if (this.y > height) {
      this.y = 0;
    }
    if (this.x < 0) {
      this.x = width;
    }
    if (this.x > width) {
      this.x = 0
    }
  }

  draw() {
    noStroke();
    fill(this.c);
    rectMode(CENTER);
    rect(this.x, this.y, this.r, this.r);
    for (let i = 0; i < this.tail.length; i++) {
      rect(this.tail[i].x, this.tail[i].y, this.r, this.r);
    }
  }
}
```

## Resources
### Coding Train videos on Classes and Objects
1. [Intro to Object Oriented Programming with ES6](https://www.youtube.com/watch?v=xG2Vbnv0wvg&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA&t=0s)
2. [Classes in JavaScript with ES6](https://www.youtube.com/watch?v=T-HGdc8L-7w&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA&t=0s)
3. [Constructor arguments in classes with ES6](https://www.youtube.com/watch?v=rHiSsgFRgx4&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA&t=0s)
4. [Adding additional JavaScript files in the p5.js editor](https://www.youtube.com/watch?v=5nf41qLeagU&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA&t=0s)

### Some other useful Coding Train videos (for your midterms)
* [Arrays of Objects](https://www.youtube.com/watch?v=fBqaA7zRO58&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA&t=1s)
* [Mouse interaction with objects](https://www.youtube.com/watch?v=TaN5At5RWH8&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA&t=0s)
* [Removing objects from arrays](https://www.youtube.com/watch?v=tA_ZgruFF9k&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA&t=0s)
* [The for...of loop](https://www.youtube.com/watch?v=Y8sMnRQYr3c&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA&t=0s)

## Homework

### NO READING this week.

### Midterm Progress
I want to see more midterm progress alongside your homework in Canvas! That can be snippets of code (even if they don't run), or clear articulation of what it is your midterm does. It can even be some questions for me to answer.

### Convert your sketches from last week to use classes
Use classes (like in the example above) instead of object literals. Paste links to Gists or similar in Canvas.
