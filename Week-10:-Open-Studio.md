1. First 40-60 minutes. We'll gather questions and see what we can solve either as a group, or what I as the instructor can do at the whiteboard/live coding.
2. Break.
3. Work individually on projects, I'll come around and help and contribute to places you're stuck.

### Question 1: How do stages work?
```javascript
// week 9 example 1
// a player class
// for the start of a Pac Man game

let player1;
let unicorn;
let pellet;

// 0 is beginning
// 1 is gameplay
// 2 is "game over" screen
let stage = 0;

function setup() {
  createCanvas(600, 400);
  player = new Player(width / 2, height / 2, 50, color("#942a24"));
  unicorn = new Food(150, 125);
  pellet = new Food(325, 75);
}

function draw() {
  background(0);

  if (stage == 0) {
    drawBeginning();
  } else if (stage == 1) {
    drawGame();
  } else if (stage == 2) {
    drawEnd();
  }


}

function drawBeginning() {
  textAlign(CENTER);
  fill(255);
  textSize(32);
  text("Welcome to Eat the Food!", width / 2, height / 2);
  text("Press any key to play.", width / 2, height / 2 + 50);
}

function drawGame() {
  player.pacman();
  if (player.contains(unicorn)) {
    player.eat(unicorn);
  }
  if (player.contains(pellet)) {
    player.eat(pellet);
  }
  player.draw();
  unicorn.draw();
  pellet.draw();

  fill(255);
  textSize(36);
  text(player.score, 30, height - 40);

  if (player.score >= 2) {
    stage = 2;
  }
}

function drawEnd() {
  textAlign(CENTER);
  fill(255);
  textSize(32);
  text("CONGRATULATIONS!", width / 2, height / 2);
  text("You ate " + player.score + " food(s)", width / 2, height / 2 + 50);
}

function keyPressed() {
  if (stage == 0) {
    stage = 1;
  } else if (stage == 1) {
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

}

class Player {
  constructor(x, y, r, c) {
    this.x = x;
    this.y = y;
    this.r = r;
    this.c = c;
    this.speed = 10;
    this.score = 0;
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

  contains(aFood) {
    if (dist(this.x, this.y, aFood.x, aFood.y) < this.r / 2) {
      return true;
    } else {
      return false;
    }
  }

  eat(aFood) {
    aFood.eaten = true;
    aFood.x = -1000;
    aFood.y = -1000;
    this.score = this.score + 1;
  }

  draw() {
    stroke(180);
    strokeWeight(1);
    fill(this.c);
    ellipse(this.x, this.y, this.r);
  }
}

class Food {
  constructor(x, y) {
    this.x = x;
    this.y = y;
    this.size = random(10, 15);
    this.eaten = false;
  }

  draw() {
    if (this.eaten == false) {
      rectMode(CENTER);
      noStroke();
      fill(255);
      rect(this.x, this.y, this.size, this.size, 2);
    }
  }
}
```

### Question 2: How do you selectively clear the screen?

```javascript
let x = 100;
let y = 50;
let score = 1;

function setup() {
  createCanvas(400, 400);
  background(220);
}

function draw() {
  fill(80);
  ellipse(x, y, 50, 50);
  x = x + 1;
  y = y + 1;
  score = score + floor(random(5));
  fill(220);
  noStroke();
  rect(250, 15, 200, 50);
  fill(140);
  textSize(32);
  text(score, 250, 35);
}
```

### Question 3: How do you handle collisions with a block and a ball in a paddle game?

```javascript
let paddle;
let ball;
let myBlock;

function setup() {
  createCanvas(600, 400);

  paddle = new Paddle(width / 2, height * 0.9, 100, 25, color("#05bb26"));

  ball = new Ball(width / 2 + 25, height * 0.1, color("#c87800"), 0.75, 2.25);

  myBlock = new Block(width / 2 + 100, height - 100, 200, 50, color(200, 100, 100));
}

function draw() {
  background(0);
  paddle.move();
  paddle.draw();
  paddle.catch(ball);

  ball.move();
  ball.draw();

  if (myBlock.collide(ball)) {
    myBlock.disappear();
    ball.bounce();
  }
  myBlock.draw();
}


class Paddle {
  constructor(x, y, w, h, c) {
    this.x = x;
    this.y = y;
    this.w = w;
    this.h = h;
    this.c = c;
  }

  move() {
    let leftEdge = 0
    let rightEdge = width - paddle.w;
    this.x = constrain(mouseX, leftEdge, rightEdge);
  }

  draw() {
    noStroke();
    fill(this.c);
    rect(this.x, this.y, this.w, this.h);
  }

  catch (aball) {
    if (aball.x > paddle.x && aball.x < paddle.x + paddle.w && aball.y > paddle.y && aball.y < paddle.y + paddle.h) {
      aball.caught();
      paddle.w = paddle.w + 10;
    }
  }
}

class Block {
  constructor(x, y, w, h, c) {
    this.x = x;
    this.y = y;
    this.w = w;
    this.h = h;
    this.c = c;
    this.active = true;
  }

  draw() {
    if (this.active) {
      noStroke();
      fill(this.c);
      rect(this.x, this.y, this.w, this.h);
    }
  }

  disappear() {
    this.active = false;
  }

  collide(aBall) {
    if (aBall.x > this.x && aBall.x < this.x + this.w && aBall.y > this.y && aBall.y < this.y + this.h) {
      return true;
    } else {
      return false;
    }
  }
}

class Ball {
  constructor(x, y, c, xSpeed = 1, ySpeed = 1) {
    this.x = x;
    this.y = y;
    this.c = c;
    this.xSpeed = xSpeed;
    this.ySpeed = ySpeed;
    this.r = 10;
    this.active = true;
  }

  bounce() {
    this.xSpeed = this.xSpeed * -1;
    this.ySpeed = this.ySpeed * -1;
  }

  move() {
    this.x = this.x + this.xSpeed;
    this.y = this.y + this.ySpeed;
  }

  draw() {
    if (this.active) {
      noStroke();
      fill(this.c);
      ellipse(this.x, this.y, this.r);
    }

  }

  caught() {
    this.active = false;
  }
}
````

### Question 4: How do you make terrain? Where some blocks are lava and cause the player to get a "game over" and some aren't?

```javascript
let lava;
let goal;

function setup() {
  createCanvas(400, 400);
  lava = new Terrain(50, 50, 75, 50, 0); // 0 means lava
  goal = new Terrain(250, 250, 75, 50, 1); // 1 means goal
}

function draw() {
  background(20);

  if(lava.checkInside(mouseX,mouseY)) {
    print("You lose");
  }

  if(goal.checkInside(mouseX,mouseY)) {
    print("You win");
  }
  lava.draw();
  goal.draw();
}

class Terrain {
  constructor(x, y, w, h, property) {
    this.x = x; // x
    this.y = y; // y
    this.w = w; // width
    this.h = h; // height

    // property is what property the terrain has
    // 0 means lava (you die)
    // 1 means goal (you win)
    // 2 means a simple block (nothing happens)
    this.property = property;
    if (this.property == 0) {
      this.color = "#e30000"; // lava color
    } else if (this.property == 1) {
      this.color = "#00e300"; // goal color
    } else {
      this.color = "#7fbfe8"; // block color
    }
  }

  draw() {
    noStroke();
    fill(this.color);
    rect(this.x, this.y, this.w, this.h);
  }

  checkInside(otherX, otherY) {
    if (otherX > this.x && otherX < this.x + this.w && otherY > this.y && otherY < this.y + this.h) {
      return true;
    }
  }
}
```

### Question 5: How do you make a scroller where the background moves but the player doesn't?

Watch [this video by Dan Shiffman](https://www.youtube.com/watch?v=Ouza_4SsbLc).

```javascript
let player;

function setup() {
  createCanvas(600, 400);
  player = new Player(100, height - 100, 25, 40, 150); // this last number is how far the player appears from the left edge of the screen
}

function draw() {
  background(20);
  translate(-player.x + player.xOffset,0);

  player.draw();
  player.move();

  // draw obstacles
  noStroke();
  fill(150,0,150);
  rect(width-100,100,50,50);
  rect(width-200,200,25,25);
}

class Player {
  constructor(x, y, w, h, xOffset) {
    this.x = x;
    this.xOffset = xOffset;
    this.y = y;
    this.w = w;
    this.h = h;
    this.color = color(200, 100, 0);
  }

  move() {
    // unless you want this game
    // to autoscroll like canabalt
    // you would want there to be some control here / left + right arrows
    this.x = this.x + 1;
  }


  draw() {
    noStroke();
    fill(this.color);
    rect(this.x, this.y, this.w, this.h);
  }
}
 ```

### Question 6: How do you spawn new items over time?
```javascript
let balls = []; // array of bouncing balls

let spawnRate = 120; // this is how many frames go by between spawning balls
let spawnCounter = 0;

function setup() {
  createCanvas(400, 400);
  frameRate(60);
}

function draw() {
  background(220);

  if (spawnCounter > spawnRate) {
    spawnBall();
    spawnCounter = 0; // reset back to zero
  }

  for (let i = 0; i < balls.length; i++) {
    balls[i].move();
    balls[i].draw();
    let isOffscreen = balls[i].isOffscreen();
    if (isOffscreen) {
      // we delete it from the array:
      // https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/splice
      balls.splice(i, 1);
    }
  }

  spawnCounter++;
}

function spawnBall() {
  // first we make a new ball
  let b = new Ball(random(width * 0.4, width * 0.6), random(height * 0.4, height * 0.6), random(25, 50), color(200, 100, 0));

  // then we add it on to the end of the balls array
  // https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/push
  balls.push(b);
}

class Ball {
  constructor(x, y, r, c) {
    this.x = x;
    this.y = y;
    this.r = r; // radius
    this.c = c; // color'
    this.xSpeed = random(-1, 1);
    this.ySpeed = random(-1, 1);
    this.xAcceleration = random(-0.2,0.2);
    this.yAcceleration = random(-0.2,0.2);
  }

  draw() {
    noStroke();
    fill(this.c);
    ellipse(this.x, this.y, this.r);
  }

  move() {
    this.xSpeed = this.xSpeed + this.xAcceleration;
    this.ySpeed = this.ySpeed + this.yAcceleration;
    this.x = this.x + this.xSpeed;
    this.y = this.y + this.ySpeed;
  }

  isOffscreen() {
    let padding = 250;
    if (this.x < -padding || this.x > width + padding || this.y < -padding || this.y > height + padding) {
      return true;
    } else {
      return false;
    }
  }
}
```