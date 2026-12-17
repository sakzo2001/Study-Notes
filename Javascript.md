
# JavaScript Core Notes

> [!abstract] What is JavaScript?
> JavaScript is a high-level programming language mainly used to create interactive and dynamic web applications.
>
> - **HTML:** Structure of a webpage.
> - **CSS:** Styling of a webpage.
> - **JavaScript:** Behaviour and functionality of a webpage.

---

## 1. JavaScript Strings

Strings in JavaScript are **immutable**, which means we cannot change individual characters of an existing string.

Example:

```javascript
let str = "Hello";

str[0] = "Y";

console.log(str); // Hello
```

The original string remains unchanged.

If we assign a new value:

```javascript
str = "Yellow";

console.log(str); // Yellow
```

JavaScript creates a new string value and assigns it to the variable.

**Remember:** Strings cannot be modified directly, but we can assign a new string to the variable.

---

## 2. Lexical Scope

Lexical scope means a function can access variables based on where that function is written in the code.

In simple words, an inner function can access variables of its outer function.

Example:

```javascript
function outer() {
    let name = "Saksham";

    function inner() {
        console.log(name);
    }

    inner();
}

outer();

// Output: Saksham
```

**Why does it work?**

Because `inner()` is written inside `outer()`, it can access the variables declared in its outer scope.

---

## 3. Closure

A closure happens when an inner function remembers and accesses variables from its outer function, even after the outer function has finished executing.

Example:

```javascript
function outer() {
    let count = 0;

    return function inner() {
        count++;
        console.log(count);
    };
}

const counter = outer();

counter(); // 1
counter(); // 2
counter(); // 3
```

**Why does it work?**

1. `outer()` creates a variable called `count`.
2. It returns the `inner()` function.
3. Normally, we might expect the outer function's variables to disappear after it finishes.
4. But `inner()` remembers the `count` variable through closure.
5. Every time we call `counter()`, the same `count` variable is updated.

**Remember:** Closure allows a function to remember variables from its outer scope.

---

## 4. Hoisting

Hoisting is JavaScript's behaviour of processing declarations before executing the code.

In simple words, declarations behave as if they are moved to the top of their scope.

### Hoisting behaviour

| Declaration | Hoisting behaviour |
|---|---|
| `var` | Hoisted and initialized with `undefined` |
| `let` | Hoisted but cannot be accessed before initialization |
| `const` | Hoisted but cannot be accessed before initialization |
| Function Declaration | Can be called before its declaration |

### Example 1: var

```javascript
console.log(a); // undefined

var a = 10;
```

Why?

`var` is hoisted and initialized with `undefined`.

### Example 2: let and const

```javascript
console.log(a); // ReferenceError

let a = 10;
```

Why?

`let` is hoisted, but it cannot be accessed before its initialization.

### Example 3: Function Declaration

```javascript
hello(); // Hello

function hello() {
    console.log("Hello");
}
```

Why?

Function declarations are hoisted with their function definition, so they can be called before their declaration.

**Remember:** Hoisting does not literally move the code. It describes how JavaScript handles declarations before execution.

---

## 5. Temporal Dead Zone (TDZ)

TDZ stands for **Temporal Dead Zone**.

It is the period between entering a scope and initializing a `let` or `const` variable.

During this period, accessing the variable causes a `ReferenceError`.

Example:

```javascript
{
    // Temporal Dead Zone starts

    console.log(myVar); // ReferenceError

    let myVar = 10;

    // Temporal Dead Zone ends
}
```

**Why does it happen?**

1. JavaScript knows that `myVar` is declared in this scope.
2. But the variable has not been initialized yet.
3. Accessing it before initialization causes an error.

**Remember:** TDZ applies to `let` and `const`, not `var`.

---

## 6. DOM (Document Object Model)

DOM stands for **Document Object Model**.

It is a programming interface that represents an HTML document as a tree of objects.

JavaScript uses the DOM to:

- Access HTML elements.
- Change HTML content.
- Change CSS styles.
- Add new elements.
- Remove existing elements.

### Example

HTML:

```html
<h1 id="title">Hello</h1>
```

JavaScript:

```javascript
let heading = document.getElementById("title");

heading.innerText = "Hello Saksham";
```

Output:

```text
Hello Saksham
```

**Remember:**
- HTML creates the structure.
- DOM represents that structure as objects.
- JavaScript uses the DOM to interact with the webpage.

---

## 7. Important DOM Methods and Properties

These methods and properties help JavaScript create, modify, and remove HTML elements.

| Method / Property | Purpose |
|---|---|
| `createElement()` | Creates a new HTML element |
| `appendChild()` | Adds an element inside another element |
| `remove()` | Removes an element |
| `innerText` | Gets or changes text content |
| `innerHTML` | Gets or changes HTML content |
| `style` | Changes inline CSS styles |

### Example 1: createElement()

Creates a new HTML element.

```javascript
let heading = document.createElement("h1");

heading.innerText = "Hello World";
```

### Example 2: appendChild()

Adds the newly created element inside another element.

```javascript
document.body.appendChild(heading);
```

### Example 3: remove()

Removes an element from the webpage.

```javascript
heading.remove();
```

### Example 4: innerText

Changes the text inside an element.

```javascript
document.getElementById("title").innerText = "New Heading";
```

### Example 5: innerHTML

Changes the HTML content inside an element.

```javascript
document.getElementById("box").innerHTML = "<h1>Hello</h1>";
```

### Example 6: style

Changes the CSS style of an element.

```javascript
document.getElementById("title").style.color = "red";
```

**Remember:**
- `innerText` changes text.
- `innerHTML` changes HTML content.
- `style` changes CSS.
- `appendChild()` adds an element.
- `remove()` removes an element.

---

## 8. Event Loop

JavaScript is single-threaded, which means it executes one main piece of JavaScript code at a time.

The Event Loop helps JavaScript handle asynchronous operations without blocking the main execution.

### Important parts

| Component | Purpose |
|---|---|
| Call Stack | Executes JavaScript functions |
| Web APIs | Handle operations such as timers and browser events |
| Callback Queue | Holds callbacks waiting to execute |
| Event Loop | Checks whether the Call Stack is empty and schedules callbacks |

### Example

```javascript
console.log("Start");

setTimeout(() => {
    console.log("Timeout");
}, 0);

console.log("End");
```

Output:

```text
Start
End
Timeout
```

**Why?**

1. `Start` executes first.
2. `setTimeout()` registers a timer through Web APIs.
3. `End` executes next.
4. The callback waits until the Call Stack is empty.
5. The Event Loop allows the callback to execute.

**Remember:** Even `setTimeout(..., 0)` does not mean the callback executes immediately.

---

## 9. Event Bubbling

Event bubbling means an event starts from the target element and travels upward to its parent elements.

In simple words, an event moves from **child to parent**.

### Example

HTML:

```html
<div id="parent">
    <button id="child">Click Me</button>
</div>
```

JavaScript:

```javascript
document.getElementById("parent").addEventListener("click", () => {
    console.log("Parent clicked");
});

document.getElementById("child").addEventListener("click", () => {
    console.log("Child clicked");
});
```

Output when the button is clicked:

```text
Child clicked
Parent clicked
```

**Why?**

1. We click the button.
2. The button's event listener executes first.
3. The event bubbles up to the parent `div`.
4. The parent's event listener executes.

**Remember:** Event bubbling moves from child to parent.

---

## 10. Event Delegation

Event delegation means adding a single event listener to a parent element to handle events from its child elements.

It works because of event bubbling.

### Example

HTML:

```html
<ul id="parent">
    <li>Apple</li>
    <li>Banana</li>
    <li>Mango</li>
</ul>
```

JavaScript:

```javascript
document.getElementById("parent").addEventListener("click", (event) => {

    if (event.target.tagName === "LI") {
        console.log(event.target.innerText);
    }

});
```

Output when clicking Banana:

```text
Banana
```

**Why does it work?**

1. We add only one event listener to the parent `ul`.
2. When we click a child `li`, the event bubbles up to the parent.
3. `event.target` identifies the actual element that was clicked.
4. We check whether the clicked element is an `LI`.
5. If it is, we print its text.

**Remember:** Event delegation reduces the need to attach separate event listeners to every child element.

---

## 11. JSON (JavaScript Object Notation)

> [!example] Definition
> JSON stands for **JavaScript Object Notation**.
>
> It is a lightweight data format used to exchange data between a client and a server.

### Why do we use JSON?

Suppose a frontend application needs user information from a backend server.

The process works like this:

1. Frontend sends a request to the backend.
2. Backend processes the request.
3. Backend sends data in JSON format.
4. Frontend receives the JSON data and displays it.

### Example of JSON data

```json
{
    "name": "Saksham",
    "age": 26,
    "role": "Frontend Developer"
}
```

### JavaScript Object vs JSON

JavaScript object:

```javascript
const user = {
    name: "Saksham",
    age: 26
};
```

JSON:

```json
{
    "name": "Saksham",
    "age": 26
}
```

### Important JSON Methods

JavaScript provides two important methods to work with JSON.

#### 1. JSON.stringify()

Converts a JavaScript object into a JSON string.

```javascript
const user = {
    name: "Saksham",
    age: 26
};

const jsonData = JSON.stringify(user);

console.log(jsonData);
```

Output:

```json
{"name":"Saksham","age":26}
```

#### 2. JSON.parse()

Converts a JSON string into a JavaScript object.

```javascript
const jsonData = '{"name":"Saksham","age":26}';

const user = JSON.parse(jsonData);

console.log(user.name); // Saksham
```

### Difference

| Method | Purpose |
|---|---|
| `JSON.stringify()` | JavaScript Object → JSON String |
| `JSON.parse()` | JSON String → JavaScript Object |

**Remember:**
- `stringify()` converts an object into a string.
- `parse()` converts a JSON string into an object.
- JSON property names and string values use double quotes.

---

## 12. JavaScript DOM Selectors

DOM selectors are used to select or access HTML elements through JavaScript.

They help us find HTML elements so that we can change their content, styles, or behaviour.

### 1. getElementById()

Selects an element using its ID.

HTML:

```html
<h1 id="title">Hello</h1>
```

JavaScript:

```javascript
let element = document.getElementById("title");

console.log(element);
```

**Remember:** We do not use `#` before the ID.

### 2. getElementsByClassName()

Selects all elements having the given class name.

HTML:

```html
<p class="text">Hello</p>
<p class="text">World</p>
```

JavaScript:

```javascript
let elements = document.getElementsByClassName("text");

console.log(elements);
```

**Remember:** We do not use `.` before the class name.

It returns an **HTMLCollection**.

### 3. getElementsByTagName()

Selects all elements having the given tag name.

HTML:

```html
<p>Hello</p>
<p>World</p>
```

JavaScript:

```javascript
let elements = document.getElementsByTagName("p");

console.log(elements);
```

It returns an **HTMLCollection**.

### 4. querySelector()

Selects the first element that matches the given CSS selector.

HTML:

```html
<p class="text">Hello</p>
<p class="text">World</p>
```

JavaScript:

```javascript
let element = document.querySelector(".text");

console.log(element);
```

Output:

```text
Hello
```

**Remember:** It selects only the first matching element.

### 5. querySelectorAll()

Selects all elements that match the given CSS selector.

HTML:

```html
<p class="text">Hello</p>
<p class="text">World</p>
```

JavaScript:

```javascript
let elements = document.querySelectorAll(".text");

console.log(elements);
```

It returns a **NodeList**.

### Difference Between DOM Selectors

| Selector | Selects | Return Type |
|---|---|---|
| `getElementById()` | One element by ID | Element |
| `getElementsByClassName()` | All elements by class | HTMLCollection |
| `getElementsByTagName()` | All elements by tag | HTMLCollection |
| `querySelector()` | First matching element | Element |
| `querySelectorAll()` | All matching elements | NodeList |

### Important Difference: HTMLCollection vs NodeList

| HTMLCollection | NodeList |
|---|---|
| Returned by `getElementsByClassName()` and `getElementsByTagName()` | Returned by `querySelectorAll()` |
| Live collection | `querySelectorAll()` returns a static collection |
| Automatically updates when matching elements change in the DOM | Does not automatically update when the DOM changes |

**Remember:**

- `getElementById("title")` → ID
- `getElementsByClassName("text")` → Class
- `getElementsByTagName("p")` → Tag
- `querySelector(".text")` → First matching element
- `querySelectorAll(".text")` → All matching elements


 Made by Saksham Sharma