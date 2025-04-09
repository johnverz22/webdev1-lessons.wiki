<head></head><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Table of Contents</h2><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><a href="#introduction-to-javascript">Introduction to JavaScript</a><ul><li><a href="#relationship-with-html-and-css">Relationship with HTML and CSS</a></li><li><a href="#development-environment">Development Environment</a></li><li><a href="#how-javascript-executes">How JavaScript Executes</a></li></ul></li><li><a href="#core-javascript-concepts">Core JavaScript Concepts</a><ul><li><a href="#syntax">Syntax</a></li><li><a href="#variables">Variables</a></li><li><a href="#data-types">Data Types</a></li><li><a href="#operators">Operators</a></li><li><a href="#functions-and-scope">Functions and Scope</a></li><li><a href="#arrays">Arrays</a></li><li><a href="#objects">Objects</a></li></ul></li><li><a href="#getting-started-with-javascript">Getting Started with JavaScript</a></li><li><a href="#resources-for-further-learning">Resources for Further Learning</a></li></ul><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Introduction to JavaScript</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">JavaScript is a lightweight, interpreted programming language primarily known for adding interactivity to web pages. Unlike Java (which is compiled and strongly typed), JavaScript is interpreted at runtime and is loosely typed. Despite the similar name, JavaScript is not related to Java - the name was chosen for marketing reasons.</p><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Relationship with HTML and CSS</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">In modern web development, we use three core technologies:</p><ol style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><strong>HTML</strong>: Provides the structure and content of a webpage</li><li><strong>CSS</strong>: Controls the presentation and styling of HTML elements</li><li><strong>JavaScript</strong>: Adds behavior and interactivity to web pages</li></ol><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Think of a webpage as a human body:</p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>HTML is the skeleton (structure)</li><li>CSS is the skin and clothes (appearance)</li><li>JavaScript is the muscles and brain (behavior and logic)</li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">JavaScript interacts with HTML and CSS through the Document Object Model (DOM) - a programming interface that represents HTML as a tree of objects that JavaScript can manipulate.</p><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Development Environment</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">To start coding in JavaScript, you need:</p><ol style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p><strong>Text editor or IDE</strong>: Popular options include:</p><ul><li>Visual Studio Code (recommended)</li><li>Sublime Text</li><li>WebStorm</li><li>Atom</li></ul></li><li><p><strong>Web Browser</strong>: Modern browsers like Chrome, Firefox, or Edge have powerful developer tools built-in</p></li><li><p><strong>Optional tools</strong>:</p><ul><li>Node.js for running JavaScript outside the browser</li><li>npm (Node Package Manager) for installing JavaScript libraries</li><li>Browser extensions like React/Redux DevTools</li></ul></li></ol><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">How JavaScript Executes</h3><ol style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p><strong>Browser environment</strong>:</p><ul><li>HTML is loaded and parsed</li><li>External JavaScript files are downloaded (from<span class="Apple-converted-space"> </span><code>&lt;script&gt;</code><span class="Apple-converted-space"> </span>tags)</li><li>JavaScript code is executed by the browser's JavaScript engine</li><li>Code interacts with the DOM to manipulate the page</li></ul></li><li><p><strong>Script placement</strong>:</p><ul><li>Scripts can be placed in the<span class="Apple-converted-space"> </span><code>&lt;head&gt;</code><span class="Apple-converted-space"> </span>section (loads before content)</li><li>Scripts can be placed at the end of the<span class="Apple-converted-space"> </span><code>&lt;body&gt;</code><span class="Apple-converted-space"> </span>(loads after content)</li><li>Modern approach: Use<span class="Apple-converted-space"> </span><code>defer</code><span class="Apple-converted-space"> </span>or<span class="Apple-converted-space"> </span><code>async</code><span class="Apple-converted-space"> </span>attributes with scripts in<span class="Apple-converted-space"> </span><code>&lt;head&gt;</code></li></ul></li></ol><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-html">&lt;!-- Basic script inclusion --&gt;
&lt;script src="script.js"&gt;&lt;/script&gt;

&lt;!-- Modern approach --&gt;
&lt;script src="script.js" defer&gt;&lt;/script&gt;
</code></pre><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Core JavaScript Concepts</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Syntax</h3>
Feature | Java | JavaScript | Explanation
-- | -- | -- | --
Line termination | Requires semicolons | Semicolons optional (but recommended) | JavaScript has automatic semicolon insertion (ASI), but relying on it can cause bugs
Case sensitivity | Case sensitive | Case sensitive | Both languages treat myVariable and MyVariable as different identifiers
Code blocks | {} | {} | Both use curly braces to define code blocks
Comments | // Single line <br> /* Multi-line */ | // Single line <br> /* Multi-line */ | Identical commenting styles
Class declarations | public class MyClass {...} | class MyClass {...}or<br>function MyClass() {...} | JavaScript has multiple ways to create "classes"
File naming | Must match class name | Any name | Java requires file name to match public class, JavaScript has no such restriction

<h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Getting Started with JavaScript</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">To include JavaScript in an HTML page, use the<span class="Apple-converted-space"> </span><code>&lt;script&gt;</code><span class="Apple-converted-space"> </span>tag:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-html">&lt;!DOCTYPE html&gt;
&lt;html&gt;
&lt;head&gt;
    &lt;title&gt;My First JavaScript&lt;/title&gt;
    &lt;!-- External JavaScript --&gt;
    &lt;script src="script.js" defer&gt;&lt;/script&gt;
&lt;/head&gt;
&lt;body&gt;
    &lt;h1&gt;Hello World&lt;/h1&gt;
    
    &lt;!-- Inline JavaScript --&gt;
    &lt;script&gt;
        // This code runs when the page loads
        console.log("Page loaded!");
    &lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Create a file named<span class="Apple-converted-space"> </span><code>script.js</code><span class="Apple-converted-space"> </span>in the same folder:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-javascript">// Your first JavaScript code
document.addEventListener("DOMContentLoaded", function() {
    const heading = document.querySelector("h1");
    heading.addEventListener("click", function() {
        heading.textContent = "JavaScript is awesome!";
        heading.style.color = "blue";
    });
    
    console.log("JavaScript loaded successfully!");
});
</code></pre><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Resources for Further Learning</h2><ol style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><strong>MDN Web Docs</strong>: Comprehensive JavaScript reference</li><li><strong>JavaScript.info</strong>: Modern JavaScript tutorial</li><li><strong>freeCodeCamp</strong>: Free interactive JavaScript courses</li><li><strong>Eloquent JavaScript</strong>: Free online book</li><li><strong>JavaScript30</strong>: 30 days of JavaScript coding challenges</li></ol># JavaScript Wiki Guide for Beginners
## With Java Comparison for Easier Transition

## Table of Contents
- [[Introduction to JavaScript](https://github.com/johnverz22/webdev1-lessons/wiki/_new#introduction-to-javascript)](#introduction-to-javascript)
  - [[Relationship with HTML and CSS](https://github.com/johnverz22/webdev1-lessons/wiki/_new#relationship-with-html-and-css)](#relationship-with-html-and-css)
  - [[Development Environment](https://github.com/johnverz22/webdev1-lessons/wiki/_new#development-environment)](#development-environment)
  - [[How JavaScript Executes](https://github.com/johnverz22/webdev1-lessons/wiki/_new#how-javascript-executes)](#how-javascript-executes)
- [[Core JavaScript Concepts](https://github.com/johnverz22/webdev1-lessons/wiki/_new#core-javascript-concepts)](#core-javascript-concepts)
  - [[Syntax](https://github.com/johnverz22/webdev1-lessons/wiki/_new#syntax)](#syntax)
  - [[Variables](https://github.com/johnverz22/webdev1-lessons/wiki/_new#variables)](#variables)
  - [[Data Types](https://github.com/johnverz22/webdev1-lessons/wiki/_new#data-types)](#data-types)
  - [[Operators](https://github.com/johnverz22/webdev1-lessons/wiki/_new#operators)](#operators)
  - [[Functions and Scope](https://github.com/johnverz22/webdev1-lessons/wiki/_new#functions-and-scope)](#functions-and-scope)
  - [[Arrays](https://github.com/johnverz22/webdev1-lessons/wiki/_new#arrays)](#arrays)
  - [[Objects](https://github.com/johnverz22/webdev1-lessons/wiki/_new#objects)](#objects)
- [[Getting Started with JavaScript](https://github.com/johnverz22/webdev1-lessons/wiki/_new#getting-started-with-javascript)](#getting-started-with-javascript)
- [[Resources for Further Learning](https://github.com/johnverz22/webdev1-lessons/wiki/_new#resources-for-further-learning)](#resources-for-further-learning)

## Introduction to JavaScript

JavaScript is a lightweight, interpreted programming language primarily known for adding interactivity to web pages. Unlike Java (which is compiled and strongly typed), JavaScript is interpreted at runtime and is loosely typed. Despite the similar name, JavaScript is not related to Java - the name was chosen for marketing reasons.

### Relationship with HTML and CSS

In modern web development, we use three core technologies:

1. **HTML**: Provides the structure and content of a webpage
2. **CSS**: Controls the presentation and styling of HTML elements
3. **JavaScript**: Adds behavior and interactivity to web pages

Think of a webpage as a human body:
- HTML is the skeleton (structure)
- CSS is the skin and clothes (appearance)
- JavaScript is the muscles and brain (behavior and logic)

JavaScript interacts with HTML and CSS through the Document Object Model (DOM) - a programming interface that represents HTML as a tree of objects that JavaScript can manipulate.

### Development Environment

To start coding in JavaScript, you need:

1. **Text editor or IDE**: Popular options include:
   - Visual Studio Code (recommended)
   - Sublime Text
   - WebStorm
   - Atom

2. **Web Browser**: Modern browsers like Chrome, Firefox, or Edge have powerful developer tools built-in

3. **Optional tools**:
   - Node.js for running JavaScript outside the browser
   - npm (Node Package Manager) for installing JavaScript libraries
   - Browser extensions like React/Redux DevTools

### How JavaScript Executes

1. **Browser environment**: 
   - HTML is loaded and parsed
   - External JavaScript files are downloaded (from `<script>` tags)
   - JavaScript code is executed by the browser's JavaScript engine
   - Code interacts with the DOM to manipulate the page

2. **Script placement**:
   - Scripts can be placed in the `<head>` section (loads before content)
   - Scripts can be placed at the end of the `<body>` (loads after content)
   - Modern approach: Use `defer` or `async` attributes with scripts in `<head>`

```html
<!-- Basic script inclusion -->
<script src="script.js"></script>

<!-- Modern approach -->
<script src="script.js" defer></script>
```

## Core JavaScript Concepts

### Syntax

| Feature | Java | JavaScript | Explanation |
|---------|------|------------|-------------|
| Line termination | Requires semicolons | Semicolons optional (but recommended) | JavaScript has automatic semicolon insertion (ASI), but relying on it can cause bugs |
| Case sensitivity | Case sensitive | Case sensitive | Both languages treat `myVariable` and `MyVariable` as different identifiers |
| Code blocks | `{}` | `{}` | Both use curly braces to define code blocks |
| Comments | `// Single line` <br> `/* Multi-line */` | `// Single line` <br> `/* Multi-line */` | Identical commenting styles |
| Class declarations | `public class MyClass {...}` | `class MyClass {...}` or<br>`function MyClass() {...}` | JavaScript has multiple ways to create "classes" |
| File naming | Must match class name | Any name | Java requires file name to match public class, JavaScript has no such restriction |

### Variables

| Feature | Java | JavaScript | Explanation |
|---------|------|------------|-------------|
| Declaration | `int num = 10;`<br>`String text = "Hello";` | `let num = 10;`<br>`const text = "Hello";`<br>`var oldWay = true;` | JavaScript uses `let` (changeable), `const` (unchangeable), and `var` (older style, less recommended) |
| Typing | Statically typed | Dynamically typed | Java requires type declaration, JavaScript infers types |
| Scope | Block scope | Block scope for `let`/`const`<br>Function scope for `var` | `let`/`const` (introduced in ES6) behave more like Java variables |
| Hoisting | No hoisting | `var` is hoisted, `let`/`const` are not | Variables declared with `var` can be used before declaration (as undefined) |
| Constants | `final int MAX = 100;` | `const MAX = 100;` | Both use constants that can't be reassigned |

### Data Types

| Type | Java | JavaScript | Explanation |
|------|------|------------|-------------|
| Numeric | `int`, `float`, `double`, etc. | `Number` (includes integers and floats)<br>`BigInt` (for large integers) | JavaScript doesn't distinguish between integer and floating-point types |
| Text | `char`, `String` | `String` | JavaScript only has strings, no separate character type |
| Boolean | `boolean` (true/false) | `boolean` (true/false) | Similar concept in both languages |
| Null | `null` | `null` | Similar concept, but in JavaScript `typeof null` returns "object" (a historic bug) |
| Empty | N/A | `undefined` | JavaScript-specific value for variables that haven't been assigned a value |
| Arrays | Typed arrays<br>`int[] numbers = {1, 2, 3};` | Dynamic arrays<br>`let numbers = [1, 2, 3];` | JavaScript arrays can hold mixed types and resize dynamically |
| Objects | Class instances | Objects `let obj = {key: "value"};` | JavaScript objects are more like HashMaps and don't require classes |
| Type checking | Compile-time | Runtime using `typeof` operator | JavaScript checks types at runtime |

### Operators

| Operator Type | Java | JavaScript | Explanation |
|---------------|------|------------|-------------|
| Arithmetic | `+`, `-`, `*`, `/`, `%` | `+`, `-`, `*`, `/`, `%`, `**` (exponentiation) | JavaScript adds `**` for power operations |
| Assignment | `=`, `+=`, `-=`, etc. | `=`, `+=`, `-=`, etc. | Almost identical in both languages |
| Comparison | `==`, `!=`, `>`, `<`, `>=`, `<=` | `==`, `===`, `!=`, `!==`, `>`, `<`, `>=`, `<=` | JavaScript adds `===` and `!==` for strict equality without type conversion |
| Logical | `&&`, `\|\|`, `!` | `&&`, `\|\|`, `!` | Identical in both languages |
| Bitwise | `&`, `\|`, `^`, `~`, `<<`, `>>`, `>>>` | `&`, `\|`, `^`, `~`, `<<`, `>>`, `>>>` | Identical in both languages |
| Conditional | `condition ? expr1 : expr2` | `condition ? expr1 : expr2` | Identical ternary operator |
| Type checking | `instanceof` | `typeof`, `instanceof` | JavaScript adds `typeof` for primitive type checking |
| String concatenation | `+` | `+` or `` `${variable}` `` (template literals) | JavaScript adds template literals for easier string interpolation |

### Functions and Scope

| Feature | Java | JavaScript | Explanation |
|---------|------|------------|-------------|
| Declaration | `public void myMethod() {...}` | `function myFunction() {...}`<br>or<br>`const myFunction = () => {...}` | JavaScript offers traditional and arrow function syntax |
| Return type | Must be declared<br>`public String getName() {...}` | Inferred, no declaration<br>`function getName() {...}` | JavaScript functions return `undefined` by default if no value returned |
| Parameters | Typed<br>`void add(int a, int b)` | Untyped<br>`function add(a, b)` | JavaScript doesn't require type declarations for parameters |
| Default parameters | Not supported directly | Supported<br>`function greet(name = "Guest")` | JavaScript allows default parameter values |
| Variable arguments | `void method(String... args)` | Rest parameters<br>`function sum(...numbers)` | Both allow handling variable number of arguments |
| Function scope | Block scope | Function scope | JavaScript creates a new scope for each function |
| Method overloading | Supported | Not supported | JavaScript functions can handle different argument counts but not true overloading |
| Anonymous functions | Limited (lambdas) | Common<br>`element.addEventListener('click', function() {...})` | JavaScript heavily uses anonymous functions |
| Hoisting | Not relevant | Functions declared with `function` are hoisted | Function declarations are moved to the top of their scope during execution |

### Arrays

| Feature | Java | JavaScript | Explanation |
|---------|------|------------|-------------|
| Declaration | `int[] numbers = new int[5];`<br>`int[] nums = {1, 2, 3};` | `let numbers = new Array(5);`<br>`let nums = [1, 2, 3];` | JavaScript array literals are more common |
| Type restriction | Homogeneous (same type) | Heterogeneous (mixed types) | JavaScript arrays can hold different types of elements |
| Length | `numbers.length` | `numbers.length` | Identical property name |
| Access | `numbers[0]` | `numbers[0]` | Identical indexing |
| Methods | Limited built-ins | Rich built-in methods<br>`map()`, `filter()`, `reduce()`, etc. | JavaScript arrays have many functional methods |
| Size | Fixed size | Dynamic size<br>`push()`, `pop()`, etc. | JavaScript arrays can grow and shrink |
| Multi-dimensional | `int[][] matrix = new int[3][3];` | `let matrix = [[1,2,3], [4,5,6]];` | JavaScript uses nested arrays |
| Iteration | `for (int num : numbers)`<br>`for (int i = 0; i < numbers.length; i++)` | `for (let num of numbers)`<br>`numbers.forEach(num => {...})`<br>`for (let i = 0; i < numbers.length; i++)` | JavaScript offers more iteration options |

### Objects

| Feature | Java | JavaScript | Explanation |
|---------|------|------------|-------------|
| Creation | `Person p = new Person();` | `let person = {name: "John", age: 30};`<br>`let p = new Person();` | JavaScript objects can be created with literals or constructors |
| Properties | Defined in class | Dynamic<br>`person.job = "Developer";` | JavaScript can add/remove properties at runtime |
| Access | `person.getName()`<br>`person.name` | `person.name`<br>`person["name"]` | JavaScript offers dot and bracket notation |
| Methods | Defined in class | `person.greet = function() {...}`<br>`let person = {greet() {...}}` | JavaScript methods are just properties holding functions |
| Inheritance | Class-based<br>`class Student extends Person` | Prototype-based<br>`Student.prototype = Object.create(Person.prototype);` | JavaScript uses prototypal inheritance (though class syntax exists) |
| `this` context | Always refers to current instance | Depends on calling context | JavaScript's `this` changes based on how function is called |
| Constructors | Class constructor<br>`public Person(String name)` | Function constructor<br>`function Person(name) {this.name = name;}`<br>Class constructor<br>`class Person {constructor(name) {this.name = name;}}` | JavaScript has multiple ways to create "classes" |
| JSON | Requires serialization | Native format<br>`JSON.stringify(obj)`<br>`JSON.parse(str)` | JavaScript objects are close to JSON format |

## Getting Started with JavaScript

To include JavaScript in an HTML page, use the `<script>` tag:

```html
<!DOCTYPE html>
<html>
<head>
    <title>My First JavaScript</title>
    <!-- External JavaScript -->
    <script src="script.js" defer></script>
</head>
<body>
    <h1>Hello World</h1>
    
    <!-- Inline JavaScript -->
    <script>
        // This code runs when the page loads
        console.log("Page loaded!");
    </script>
</body>
</html>
```

Create a file named `script.js` in the same folder:

```javascript
// Your first JavaScript code
document.addEventListener("DOMContentLoaded", function() {
    const heading = document.querySelector("h1");
    heading.addEventListener("click", function() {
        heading.textContent = "JavaScript is awesome!";
        heading.style.color = "blue";
    });
    
    console.log("JavaScript loaded successfully!");
});
```

## Resources for Further Learning

1. **MDN Web Docs**: Comprehensive JavaScript reference
2. **JavaScript.info**: Modern JavaScript tutorial
3. **freeCodeCamp**: Free interactive JavaScript courses
4. **Eloquent JavaScript**: Free online book
5. **JavaScript30**: 30 days of JavaScript coding challenges