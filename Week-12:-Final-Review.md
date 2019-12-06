## Final
We are **not** having a test. Everyone hates tests.

Instead, I'm assigning a small final sketch (due at 3pm before class on December 13th).

This sketch is very open-ended creatively, and has only a few technical requirements. I'll be going through the requirements in class, but be sure and read through them on your own as well.

### Requirements
1. Choose from one of the below elements of Form we learned about in our text, *Form + Code* to inspire a sketch:
    * [Repeat](https://github.com/mimetaur/code-1-fall-2019/raw/master/readings/FORM%2BCODE%203.pdf)
    * [Transform](https://github.com/mimetaur/code-1-fall-2019/raw/master/readings/FORM%2BCODE%204.pdf)
    * [Parameterize](https://github.com/mimetaur/code-1-fall-2019/raw/master/readings/FORM%2BCODE%205.pdf)
    * [Visualize](https://github.com/mimetaur/code-1-fall-2019/raw/master/readings/FORM%2BCODE%206.pdf)
    * [Simulate](https://github.com/mimetaur/code-1-fall-2019/raw/master/readings/FORM%2BCODE%207.pdf)

2. At the top of your sketch, include comments with your name, the element of Form that is inspiring your sketch (i.e. Repeat, Simulate), and one sentence explaining your sketch idea and how it relates to that aspect of Form.

3. The form of your sketch is anything you want - it is an open ended exercise in creative coding. It can be an image, an animation, or interactive. I encourage you to keep the scope VERY SMALL because you only have a week!


4. Use at least **three** of the following elements of code theory we learned about this semester in your final:
    * Functions
    * Conditionals
    * Arrays
    * For loops
    * Object literals
    * Classes

5. I'm **not** grading on your ideas. I love seeing your ideas, but this is about confirming you have a grasp of the fundamentals.

6. I'm also **not** looking for crazy technical innovation here. If you have the time, feel free to try new stuff, but it is fine to stick to the basics.

7. This is **due before class** on Friday the 13th. You will be showing it in class. Be prepared to answer questions.

### Example

This example uses:
* classes
* conditionals
* arrays
* functions (class methods in this case - those count!)
* for loops

```javascript
// Nathan Koch
// Repeat
// My sketch uses repetition and contrast to achieve an
// effect inspired by the artwork from the 1996 album
// "Pulse Demon" by the extreme noise artist Merzbow.
// I wanted to make viewers uncomfortable.

let rows = [];
let numRows;
let rowWidth = 5;

function setup() {
  createCanvas(400, 400);
  background(0);
  numRows = floor(width / rowWidth);

  for (let i = 0; i < numRows; i++) {
    let isWhite = false;
    if (i % 2 == 0) { // if the row is even
      isWhite = true;
    }
    let r = new Row(i * rowWidth, rowWidth, isWhite);
    rows.push(r);
  }
  frameRate(60);
}

function draw() {
  for (let i = 0; i < rows.length; i++) {
    rows[i].toggle();
    rows[i].draw();
  }
}

class Row {
  constructor(x, w, isWhite) {
    this.x = x;
    this.w = w;
    this.isWhite = isWhite;
  }

  toggle() {
    this.isWhite = !this.isWhite;
  }

  draw() {
    noStroke();
    if (this.isWhite) {
      fill(255);
    } else {
      fill(0);
    }
    rect(this.x, 0, this.w, height);
  }
}
```

## Open Review

### Example topics
* Classes
* Object literals
* Arrays
* For loops
* Functions
* Variables and scope
