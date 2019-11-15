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