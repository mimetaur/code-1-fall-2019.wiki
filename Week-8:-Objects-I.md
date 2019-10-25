# TODO
* Needs edits so it only reflects p5.js, no processing
* Review and simplify midterm criteria
* MORE resources for objects in p5.js
* Classes in p5.js - is this a part II thing?
* Where do arrays of objects fit in?

## Topics

* [Classes](https://processing.org/reference/class.html) and Objects (instances of classes)
* Constructors, member variables, functions/methods
* Dot operator, `this`, `new`
* Using objects in arrays
* Bouncing ball as a class vs. as a collection of independent data
* Dynamic vs. non-dynamic collections
* [ArrayLists](https://processing.org/reference/ArrayList.html)
* Particle systems
* Why use objects/classes?

## Review

#### Using classes and objects

The purpose of a class is to serve as a template used to create "instances" of objects. Objects can have their own data (i.e. class variables, AKA fields or member variables) and their own functionality (class functions, AKA methods).

All classes need to be defined before they can be used to instantiate objects. The definition of classes should at minimum establish the following:
* class name
* class variables
* class constructor
* class functions

```
// class name--------------------------------------------
class MyClass {
  // class variables-------------------------------------
  // objects get their own copy of class member variables.
  int myInt;
  float myFloat;

  // class constructor-----------------------------------
  MyClass() {
    // the special "constructor" function gets called automatically
    // whenever an object of this class is created.
    // the name of the constructor is the name of the class, and
    // there is no return type.
    // just as with any other function, constructors can take arguments
    myInt = 10;
    myFloat = 9.99;
  }

  // class functions-------------------------------------
  void myFunction() {
    // class functions are used to hold some class-specific behavior
    // that can be accessed by every object instance.
    println(myInt + myFloat);
  }
}
```

Once a class has been defined, you can use it to create object instances. These can be as individual objects defined as a single variable, or collections of objects in arrays or ArrayLists. Aside from needing to call a constructor and use the `new` keyword, this basically is the same idea as creating any variable.

```
// creating two objects of type ClassName
MyClass myObject1 = new MyClass();
MyClass myObject2 = new MyClass();

// creating an array of 5 ClassName objects
MyClass[] myArray  = new MyClass[5];
for (int i = 0; i < arrayOfObjects.length; i++) {
  myArray[i] = new MyClass();
}

// creating an ArrayList that will store ClassName objects, then add one object
ArrayList<MyClass> myArrayList = new ArrayList<MyClass>();
myArrayList.add(new MyClass());
```

In order to use objects that you've instantiated, their class methods or variables should be used in the sketch somehow.

```
void draw() {
  // calling a class method of one object
  myObject1.myFunction();

  // printing a field value of another
  println(myObject2.myInt);

  // calling a class method on all the objects in the array
  for (int i = 0; i < myArray.length; i++) {
    myArray[i].myFunction();
  }

  // calling a class method on all the objects in an ArrayList
  for (int i = 0; i < myArrayList.size(); i++) {
    MyClass temp = myArrayList.get(i);
    temp.myFunction();
  }

  // a 'range-based loop', another way to access all elements of
  // a higher level collection type like ArrayLists:
  for (MyClass temp : myArrayList) {
    temp.myFunction();
  }
}

```

The basic benefits of using classes and objects is to package both data and functionality in an abstraction, like "Ball" or "Particle". This is a very powerful tool and makes reasoning about complicated programming tasks much easier than dealing with basic data types only.

#### Using ArrayLists

In Processing, ArrayLists are a higher-level type of data structure than an array. The main difference is that we can use an ArrayList without explicitly declaring how many elements it can store - it's dynamic: it grows and shrinks according to what's been added to it.

ArrayLists are a kind of templated structure - this means that when creating them, the programmer will need to tell the computer what kind of object type it should store.

```
// create an arraylist that holds objects of class ObjectType
ArrayList<ObjectType> myArrayList = new ArrayList<ObjectType>();
```

The main ArrayList functionality can be seen in three functions:

`add(objectInstance)` - takes as an argument an instance of the class it is intended to store
`remove(index)` - takes the index of the element to remove
`get(index)` - returns the object at the index position supplied

Because arraylists are flexible in size, the programmer can use them to store dynamically increasing or decreasing amounts of object instances, making them a perfect candidate for holding the particles in a particle system, along with countless other possible uses.

## Resources

[Object-oriented programming tutorial](https://processing.org/tutorials/objects/)

Processing videos:

* [Daniel Shiffman playlist on objects and classes in Processing](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6bb7z2IJaTlzwzIg_5yvL4i)
* [Arrays of objects in Processing](https://youtu.be/-sSRHRfK2EU)
* [Particle Systems](https://youtu.be/vdgiqMkFygc)
* [ArrayLists in Processing](https://youtu.be/HnSJZ4qTcwY)
* [Deleting objects from ArrayLists](https://youtu.be/IsdZKG9wyBc)
* [Particle system class](https://youtu.be/krRpZFU6rSI)

P5.js videos:

* [Objects in P5.js](https://youtu.be/-e5h4IGKZRY)
* [Objects and javascript arrays in p5.js](https://youtu.be/fBqaA7zRO58)

## Examples

[Examples for this week](https://github.com/whoisbma/Code_1_FA19/tree/master/w07_objects)

## Reading

Read chapter 6 of FORM + CODE and post a short (~100 word) reading response to [the discussion board](#) in Canvas. I will link to the PDF and the discussion board in the Canvas assignment page.

## Homework

### Reading: Chapter 6 of Form and Code
Post a short response to the discussion board in Canvas [here](#).

There are two homework sketches due for next week. Feel free to use either Processing or P5.js as usual though if you want to use P5.js you'll need to research the use of classes/objects in Javascript, it's a little different. Check the resources above.

* Pick an old homework sketch and convert it to use classes. It's up to you to determine how to incorporate the use of classes. The bouncing ball is a little obvious at this point, so pick something from earlier and try to add some new functionality.
* Modify the particle system example to simulate some natural behavior. Think about how you could change the behavior of particles to represent something like smoke, fire, rain, or some other phenomena.

Also, the extra credit from last week is still valid. See the info in the Week 6 page.

## Midterm

The midterm is due in two weeks, October 30 at 6PM - you'll need to submit via canvas as usual. Start working on it this week, we'll have some work time in class next week, and on the due date we'll playtest in class. Use some of your ideas about a simple game from a few weeks ago as a starting point, or some of the work you've done during in-class pair work. The midterm criteria is shared between code classes.

#### Midterm criteria:

For the midterm project, you will design a minimalist, arcade-style video game.

* Character Navigator - Incorporate a character who will serve as the navigator of the game. Think about how you should be designing this character to fit the game narrative.

* Beginning / Middle / End Scenes - Incorporate three scenes in your game, each representing the beginning, the middle and the end. At the end of your game, incorporate a feature so that the player can hit a button to play again.

* Visuals - we haven't yet learned in class how to use images - you should feel free to research how to do so, or create functions that use processing drawing functions to create simple representative images (for example, remember the target example from a few weeks ago).

* Keyboard Interaction - Incorporate keyboard interaction in your game. Make it easy for the player to figure out which keys to press.

* Canvas Size - 600 pixel width * 400 pixel height
