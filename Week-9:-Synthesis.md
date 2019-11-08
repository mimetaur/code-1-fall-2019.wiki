## Topics
* Inter-object communication aka how objects do stuff to each other
* Midterm game cookbook ideas

## In-Class Examples

### Pacman and Food example
```javascript
// week 9 example 1
// a player class
// for the start of a Pac Man game

let player1;
let unicorn;
let pellet;

function setup() {
  createCanvas(600, 400);
  player = new Player(width / 2, height / 2, 50, color("#942a24"));
  unicorn = new Food(150, 125);
  pellet = new Food(325, 75);
}

function draw() {
  background(0);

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
  text(player.score, 30,height-40);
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
    if (dist(this.x, this.y, aFood.x, aFood.y) < this.r/2) {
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

## Cookbook

### Example 1: Collisions
```javascript
let player;
let wall;
let north = 0;
let east = 1;
let south = 2;
let west = 3;

function setup() {
    createCanvas(600, 400);
    player = new Player(width / 2, height / 2, 40, color("#05bb26"));
    wall = new Wall(80, 50, 40, 300, color("#942a24"));
}

function draw() {
    background(0);

    if (wall.contains(player)) {
        print("player is blocked");
        player.bounceBack();
    }
    wall.draw();

    player.pacman();
    player.draw();
}

function keyPressed() {
    if (keyCode == LEFT_ARROW) {
        player.move(west);
    } else if (keyCode == RIGHT_ARROW) {
        player.move(east);
    }

    if (keyCode == UP_ARROW) {
        player.move(north);
    } else if (keyCode == DOWN_ARROW) {
        player.move(south);
    }
}

class Wall {
    constructor(x, y, w, h, c) {
        this.x = x;
        this.y = y;
        this.w = w;
        this.h = h;
        this.c = c;
    }

    contains(player) {
        if (player.x > this.x &&
            player.y > this.y &&
            player.x < this.x + this.w &&
            player.y < this.y + this.h) {
            return true;
        } else {
            return false;
        }
    }

    draw() {
        rectMode(CORNER);
        noStroke();
        fill(this.c);
        rect(this.x, this.y, this.w, this.h);
    }
}

class Player {
    constructor(x, y, r, c) {
        this.x = x;
        this.y = y;
        this.r = r;
        this.c = c;
        this.speed = 15;
        this.direction = 0;
    }

    move(direction, speed = this.speed) {
        this.direction = direction;
        if (this.direction == north) {
            this.y -= speed;
        } else if (this.direction == east) {
            this.x += speed;
        } else if (this.direction == south) {
            this.y += speed;
        } else if (this.direction == west) {
            this.x -= speed;
        }
    }

    bounceBack() {
        let bounceSpeed = this.speed * -2;
        this.move(this.direction, bounceSpeed);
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
        noStroke();
        fill(this.c);
        rectMode(CENTER);
        rect(this.x, this.y, this.r, this.r);
    }
}
```

### Example 2: Paddle game
```javascript
let paddle;
let ball;
let ball2;

function setup() {
    createCanvas(600, 400);
    paddle = new Paddle(width / 2, height * 0.9, 100, 25, color("#05bb26"));
    ball = new Ball(width / 2, height * 0.1, color("#c87800"), 0.1);
    ball2 = new Ball(width / 4, height * 0.1, color("#c87800"), 0.001);
}

function draw() {
    background(0);
    paddle.move();
    paddle.draw();
    paddle.catch(ball);
    paddle.catch(ball2);

    ball.fall();
    ball2.fall();
    ball.draw();
    ball2.draw();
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

    catch(aball) {
        if (aball.x > paddle.x && aball.x < paddle.x + paddle.w && aball.y > paddle.y && aball.y < paddle.y + paddle.h) {
            aball.caught();
            paddle.w = paddle.w + 10;
        }
    }
}

class Ball {
    constructor(x, y, c, speed = 0.1) {
        this.x = x;
        this.y = y;
        this.c = c;
        this.speed = speed;
        this.r = 10;
        this.active = true;
    }

    fall() {
        this.speed = this.speed * 1.05;
        this.y = this.y + this.speed;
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
```

## Homework

Just work on your midterms.