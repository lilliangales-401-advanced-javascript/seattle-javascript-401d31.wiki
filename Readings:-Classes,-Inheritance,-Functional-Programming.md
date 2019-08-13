# Functional Programming

What it is: A style of writing programs by composing lots of small reusable functions and then simply call them one after the other ex. _func1(func2(func3()))_. It produces abstraction through combining functions.

Tools:
1. Monads - classes or constructor functions that store data and implements map, ap, of, and chain methods that do something with the stored data.
1. Currying - helps deal with global data and param functions

# Prototypal Inheritance

What it is: JavaScript has the ability to create an inherit from objects without classes and class inheritance.

Types:

1. Delegation/Differential Inheritance - object that serves as a base for another object using Object.prototype.
1. Concatenative Inheritance/Cloning/Mixins - copying the proporties of one object to another using Object.assign() or Object.extend()
1. Functional Inheritance - makes use of factory function and tacks on new properties using concatenative inheritance.

# Objects
Functions and arrays are object sub-types.

syntax:
var myObj = {
	key: value
	// ...
};
newly constructed:
var myObj = new Object();
myObj.key = value;


# JavaScript Context

What it is: Context is the value of the this keyword which is a reference to the object that owns the currently executing code or functions.

context === this 