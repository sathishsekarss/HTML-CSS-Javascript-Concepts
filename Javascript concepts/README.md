Table of contents
1. [Variable declaration](#variable-declaration)
2. [Number objects](#number-objects)
3. [String in Javascript](#string-in-javascript)
    - [Common string methods](#common-string-methods)
4. [Arrays in javascript](#arrays-in-javascript)
	- [Adding items to the array](#adding-items-to-the-array)
	- [Removing items from the array](#removing-items-from-the-array)
	- [Loops for arrays](#loops-for-arrays)
5. [Functions in javascript](#functions-in-javascript)
6. [Classes in Javascript](#classes-in-javascript)
7. [public fields in javascript](#public-fields-in-javascript)
8. [Diamond problem in Javascript](#diamond-problem-in-javascript)
9. [promises in javascript](#promises-in-javascript)
10. [async and await in javascript](#async-and-await-in-javascript)
11. [promise chaining in javascript](#promise-chaining-in-javascript)
12. [Composition in promises](#composition-in-promises)
13. [Cancelling promises in javascript](#cancelling-promises-in-javascript)
14. [Web workers in javascript](#web-workers-in-javascript)
15. [Progressive web apps in javascript](#progressive-web-apps-in-javascript)
16. [constructor functions in javascript](#constructor-functions-in-javascript)
17. [i18n - internationalization](#i18n-internationalization)
18. [Iterators and Generators in javascript](#iterators-and-generators-javascript)
19. [User defined iterators example](#user-defined-iterators)
20. [Resource management in Javascript](#resource-management-in-javascript)
21. [Using keyword in javascript](#using-keyword-in-javascript)
22. [Disposable stack in javascript](#disposable-stack-in-javascript)
23. [Maps and Sets in javascript](#maps-and-sets-in-javascript)
24. [Structured clone in javascript](#structured-clone-in-javascript)
25. [Navigator.language in javascript](#navigator.language-in-javascript)
26. [Collation in javascript](#collation-in-javascript)
27. [Segmentation in javascript](#segmentation-in-javascript)
28. [Import maps in javasccript](#import-maps-in-javascript)

## Variable declaration
Types of variable declaration: let, var, and const

it is always preferred to use the “let” keyword instead of the “var” keyword for declaring variables.

Variables hoisting: It means calling the variable even before it is declared. It will throw “undefined” message.

## Number objects

Everything that deals with numbers in javascript is of type “number”. For example, you either declare var with 200 or 200.24 with floating digits type.  It is of type number.

some common methods with number object:

numberobject.tofixed(2) -> it rounds the number to decimal places.

Number(“23423”) -> we pass the number as string and returns the number in digits.  It is not a method, it is a constructor.

>[!NOTE]
>In javascript is exponent.  It raised the number to its power. (eg. 5 **2 -> 25 ).  Also there is other method named “Math.pow(5,2)” which returns the same 25 value.

**Comparison operators:**
		“===” or “!==” are strict versions of comparison operators.  It is always best to use them.  Because, they used to compare both data and datatype.  The normal “==” or “!=” compares only the data.

## String in Javascript

Strings enclosed within backticks (\`) are called template litereals.  As the name itself describes that, we can include variable names inside the string.  (eg. “hi, my name is ${name}.”).
We can also include expression in template literals. (eg. \`The value of 20/5 is ${20/5}.\`).

### Common string methods:

Includes() method take one input parameter and check’s whether the given input string is present in the original string as a substring or not.  (eg. “googlechrome” -> str.includes(“chrome”) returns true, since it is present in the string”.)

To find the position of substring use the indexof() method which takes to two input parameters. It returns the start index of the substring if found, else it will return -1 as return number.  For more  information, refer mdn docs. Note: the indexof() method has two input parameters, one is the string and the other is the index number, from where the search should start from.  If the second parameters is omitted it’ll start the search from the first index.

Slice(): The slice() method returns the substring from the string.  It takes two input parameters one is the start index and the other is end index.  If the second parameter is not provided it’ll return the remaining characters from the string.

Replace(): The replace() method replace the substring with new substring. (eg. “mozilla” , str.replace(“moz”,”van”), “vanilla”).  Also refere replaceall in mdn docs (it replaces all the occurrence of the substring.)


## Arrays in javascript:

NOTE: YOU CAN DECLARE ARRAY TYPE AS CONSTANT AND MAKE MODIFICATIONS. IT’LL WORK, BECAUSE THAT VARIABLE IS ONLY POINTING TO THE OBJECT LOCATION.  
Index() method in array like we have for string.  We pass the input value to find the index position of that value in the array.

### Adding items to the array

Push() – to add new items to the end of the array. It returns the new length of array which can be stored in a variable if required.

Unshift() – to add new items to the start of the array.

### Removing items from the array

Pop() – to remove the last item from the array.  It also returns the removed item from the array incase if we want to store it.

Shift() – to remove the first item from the array.

Splice() – if we know the index of the element we can remove the item by specifying the index directly.  This method takes two input parameters, one is index and the other number of items to remove.

### Loops for arrays

Map() -> takes a callback function as an argument and executes for every item in the array

For eg.
const numbers=[2,3,4,5];
Const newNumbers=numbers.map((n)=>{ return n*2}};
It returns every number present in the numbers array multiplied by 2 and stores it in the newNumbers array.

Filter() – The filter() is useful if you want filter array based on certain conditions. (eg. Where you want to store the elements of the array, if the element length is only greater than 8 ).  For more info, refer mdn docs.

## Functions in javascript

**btn.addEventListener('click',displayMessage);**

You might be wondering why we haven't included the parantheses after the function name.  This is because we don't want to call the function immediately - only after the button has been clicked.  If you try changing the line to

**btn.addEventListener('click',displayMessage());**

and saving and realoading, you'll see that the message box appears without the button being clicked!  The parantheses in this context are sometimes called the "function invocation operator".  You only use them when you want to run the function immediately in the current scope.  In the same respect, the code inside the anonymous function is not run immediately, as it is inside the function scope.

## Classes in Javascript
Classes are a template for creating objects.  They encapsulate data with code to work on that data.  Classes in javascript are built on prototypes but also have some syntax and semantics.  They are similar to classes in other object-oriented programming languages such Java and C++.

>Private fields in Javascript can also be created using the hash (#) prefix before the field name.  This makes the field truly private and inaccessible from outside the class.

## public fields in javascript
Private fields also have their public counterparts, which allow every instance to have a property. Fields are usually designed to be independent of the constructor's parameters. For example:
Public fields are almost equivalent to assigning a property to this. For example, the above example can also be converted to:
```Javascript
class MyClass {
  constructor() {
    this.luckyNumber = Math.random();
  }
}
```
## Diamond problem in Javascript
The diamond problem is a common issue in multiple inheritance scenarios where a class inherits from two classes that both inherit from a common superclass. This can lead to ambiguity about which inherited properties or methods should be used.

[Click here to know more about diamond problem in Javascript.](https://en.wikipedia.org/wiki/Multiple_inheritance#The_diamond_problem)

## promises in javascript
A Promise is an object representing the eventual completion or failure of an asynchronous operation. It allows you to associate handlers with an asynchronous action's eventual success value or failure reason.

A Promise is in one of these states:
- Pending: Initial state, neither fulfilled nor rejected.
- Fulfilled: The operation completed successfully.
- Rejected: The operation failed.

## async and await in javascript
The async function declaration defines an asynchronous function, which returns an AsyncFunction object. An async function is a function that is declared with the async keyword, and the await keyword is permitted within it.
The await operator is used to wait for a Promise. It can only be used inside an async function. The await expression causes async function execution to pause until a Promise is settled (that is, fulfilled or rejected), and to resume execution of the async function after fulfillment. When resumed, the value of the await expression is that of the fulfilled Promise.

Example:
```Javascript
async function fetchData() {
  try {
    let response = await fetch('https://api.example.com/data');
    let data = await response.json();
    console.log(data);
  } catch (error) {
    console.error('Error fetching data:', error);
  }
}
```
In this example, the fetchData function is declared as async, allowing the use of await to pause execution until the fetch operation and subsequent JSON parsing are complete.

## promise chaining in javascript
Promise chaining is a technique that allows you to chain multiple asynchronous operations together. Each operation returns a Promise, and the next operation in the chain waits for the previous one to complete before executing.

Example:
```Javascript
fetch('https://api.example.com/data')
  .then(response => response.json())
  .then(data => {
    console.log(data);
    return fetch('https://api.example.com/other-data');
  })
  .then(response => response.json())
  .then(otherData => {
    console.log(otherData);
  })
  .catch(error => {
    console.error('Error:', error);
  });
```
[Refer here for more information on promise chaining in Javascript.](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises#chaining)

## composition in promises

There are four composition tools for running asynchronous operations concurrently: Promise.all(), Promise.allSettled(), Promise.any(), and Promise.race().

**All()** - The promises settles when all the promises are completed.
**allSettled()** - This returned promise fulfills when all of the input's promises settle (including when an empty iterable is passed), with an array of objects that describe the outcome of each promise.
**Any()** - This promise settles when any one of the promise gets completed.
**Race()** - The promises settles when the promise passed in the array which gets completed first.

## Cancelling promises in javascript
In JavaScript, there is no built-in way to cancel a Promise once it has been initiated. But you may be able to directly cancel the underlying asynchronous operation, typically using AbortController.  For more details about abort controller, refer mdn docs.

## Web workers in javascript
Web Workers are a way to run JavaScript code in the background, separate from the main execution thread of a web application. This allows for performing tasks that are computationally intensive or time-consuming without blocking the user interface.
Web Workers are created using the Worker constructor, which takes a JavaScript file as an argument. The code in this file will be executed in a separate thread. Communication between the main thread and the worker thread is done through message passing using the postMessage() method.

## Progressive web apps in javascript
Progressive Web Apps (PWAs) are web applications that use modern web technologies to provide a user experience similar to native apps. They are designed to work on any platform that uses a standards-compliant browser, including both desktop and mobile devices.
PWAs leverage features such as service workers, which allow for offline functionality and background syncing, and web app manifests, which enable users to install the app on their home screen. They also utilize responsive design to ensure a seamless experience across different screen sizes and orientations.

## constructor functions in javascript
In JavaScript, a constructor function is a regular function used with the new keyword to create and initialize multiple objects of a similar type. It acts as a blueprint for creating objects, defining their properties and methods. By convention, constructor function names start with a capital letter (PascalCase).In JavaScript, a constructor function is a regular function used with the new keyword to create and initialize multiple objects of a similar type. It acts as a blueprint for creating objects, defining their properties and methods. By convention, constructor function names start with a capital letter (PascalCase).

## i18n-internationalization

Internationalization is the process of developing software, websites, or applications so they can be easily adapted to various languages, regions, and cultures without engineering changesthe process of developing software, websites, or applications so they can be easily adapted to various languages, regions, and cultures without engineering changes.

One example of  i18n-internationalization is angulars built-in multi language support through their built in library.

## iterators-and-generators-javascript
Iterator - An iterator is an object that lets you go through a collection one value at a time.

eg.

```
const iterator = {
  data: [10, 20, 30],
  index: 0,

  next() {
    if (this.index < this.data.length) {
      return {
        value: this.data[this.index++],
        done: false
      };
    }

    return {
      done: true
    };
  }
};

console.log(iterator.next()); // { value: 10, done: false }
console.log(iterator.next()); // { value: 20, done: false }
console.log(iterator.next()); // { value: 30, done: false }
console.log(iterator.next()); // { done: true }
```

examples are Arrays, Strings, Maps, Sets.

Generators - A generator is a special function that can pause and resume execution.

eg.

```
function* numbers() {
  yield 1;
  yield 2;
  yield 3;
}

const gen = numbers();

console.log(gen.next());
console.log(gen.next());
console.log(gen.next());
console.log(gen.next());
```
yeild pauses the function

Some real world examples include Lazy loading, Infinite Data Streams, Custom loops

## user-defined-iterators
You can make your own iterables like this:

```
const myIterable = {
  *[Symbol.iterator]() {
    yield 1;
    yield 2;
    yield 3;
  },
};
```
this iterables can be iterated using the for of loop.

## resource-management-in-javascript
Resource management in JavaScript means controlling and cleaning up things your program uses so memory, CPU, files, network connections, and browser resources don’t get wasted.

Think of it like:

“If you open or create something, you should properly close, stop, or release it.”

eg:
```
const fs = require("fs");

const stream = fs.createReadStream("file.txt");

stream.close();
```
Opening and closing streams after use.

## using-keyword-in-javascript
using in JavaScript is part of the Explicit Resource Management feature.
It helps automatically clean up resources when they go out of scope.

Similar to:

1. Python → with
2. C# → using
3. Java → try-with-resources

With using, cleanup happens automatically.

## disposable-stack-in-javascript
DisposableStack is a modern JavaScript feature used for automatic resource cleanup.

It helps manage things like:
    -file handles
    -database connections
    -timers
    -streams
    -locks
    -temporary resources

example without disposable stack
```
const file = openFile();
const connection = connectDb();

try {
  // work
} finally {
  connection.close();
  file.close();
}
```

example by using disposable stack
```
const stack = new DisposableStack();

const resource = acquireResource();

stack.use(resource);

// later
stack.dispose();
```
*A resource becomes disposable if it implements: [Symbol.dispose]()*

## maps-and-sets-in-javascript

Maps: A Map is a collection of key-value pairs where keys can be of any data type.

eg:
```
const user = new Map();

user.set("name", "Sathish");
user.set("age", 28);
user.set(1, "one");

console.log(user);
//some of the common methods acquireResource
user.set("city", "Bangalore");
console.log(user.has("age")); // true
console.log(user.size);
user.clear();
```

Sets: A Set is a collection of unique values.  Duplicates are automatically removed.

eg:
```
const numbers = new Set([1, 2, 3, 3, 4, 4]);

console.log(numbers);

// output: Set(4) {1, 2, 3, 4}
```

## structured-clone-in-javascript
The Structured Clone Algorithm is a built-in mechanism used by JavaScript to deep copy complex objects safely and efficiently.  It can be used for arrays, objects.

Example:
```
const obj = {
  name: "John",
  address: {
    city: "Chennai"
  }
};

const copy = { ...obj };

copy.address.city = "Mumbai";

console.log(obj.address.city); // Mumbai
```

## navigator.language-in-javascript
The Navigator interface represents the state and the identity of the user agent. It allows scripts to query it and to register themselves to carry on some activities.

Navigator.language:
Returns a string representing the preferred language of the user, usually the language of the browser UI. The null value is returned when this is unknown.

## collation-in-javascript
In JavaScript, collation refers to how strings are compared and sorted according to the rules of a specific language (locale).

JavaScript provides the Intl.Collator object for this purpose.
Why not use sort()?
suppose we have
```
const fruits = ["banana", "apple", "Orange"];

console.log(fruits.sort()); // ["Orange", "apple", "banana"]
//Because sort() compares strings based on their Unicode values, not according to language rules.
```

But using Intl.Collator

```
const fruits = ["banana", "apple", "Orange"];

const collator = new Intl.Collator("en");

fruits.sort(collator.compare);

console.log(fruits); //["apple", "banana", "Orange"]
```

## segmentation-in-javascript
Segmentation in JavaScript means breaking text into meaningful pieces, such as sentences, words, or individual characters, while respecting language-specific rules.

Eg:
```
const segmenter = new Intl.Segmenter("en", {
    granularity: "word"
});

const text = "Hello world! How are you?";

const segments = segmenter.segment(text);

for (const segment of segments) {
    console.log(segment.segment);
}

Output:
Hello
world
!
How
are
you
?
```
Types of granularity are: grapheme, word, sentence.

## import-maps-in-javascript
Import maps allow developers to instead specify almost any text they want in the module specifier when importing a module; the map provides a corresponding value that will replace the text when the module URL is resolved.

eg:
```
    import { name as circleName } from "https://example.com/shapes/circle.js";
    import { name as squareName, draw } from "./shapes/square.js;
```
