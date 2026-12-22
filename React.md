# React.js – Notes

Its is saksham Sharma notes

## 1. What is React?

React is a JavaScript library used to build user interfaces, especially for Single Page Applications (SPAs).

The main purpose of React is to make it easier to create fast, interactive, and reusable UI components for web applications.

### Key Purposes of React

#### 1. Component-Based Architecture
React allows developers to build the UI using small, reusable components.

Examples:
- Navbar
- Sidebar
- Header
- Footer
- Login Form

#### 2. Efficient UI Updates
React uses a Virtual DOM to update only the parts of the webpage that change, which improves performance.

#### 3. Better Code Organization
By dividing the UI into components, the code becomes more maintainable and scalable.

---

## 2. State Update in React

State is used to store data inside a component.

When state changes, React re-renders the component to display the updated data.

### Example: Updating an Object in State

```jsx
const [data, setData] = React.useState({
  title: "",
  description: ""
});
```

- `data` stores the current state.
- `setData` updates the state.
- `useState({})` initializes state with an object.

### Adding a New Property

```jsx
setData(prev => ({
  ...prev,
  title: "Hello"
}));
```

**How it works:**

1. `prev` represents the previous state.
2. `...prev` copies all existing properties.
3. `title: "Hello"` adds a new property or updates the existing title.

### Updating an Existing Property

```jsx
setData(prev => ({
  ...prev,
  title: "New"
}));
```

This updates the title without removing other properties.

### Updating Input Values

```jsx
setData(prev => ({
  ...prev,
  description: e.target.value
}));
```

**Why use `...prev`?**

Because React state objects should be updated immutably.

Without copying the previous object, you may accidentally lose its existing properties.

---

## 3. Event Handling in React

Event handling allows React components to respond to user actions.

Examples:
- Clicking a button
- Typing in an input
- Submitting a form
- Moving the mouse

### Function Reference vs Function Call

There is an important difference between:

- `handleClick`
- `handleClick()`

### Without Parentheses – handleClick

```jsx
function handleClick() {
  console.log("Button clicked");
}

<button onClick={handleClick}>
  Click
</button>
```

**How it works:**

1. We pass the function reference to React.
2. React does not execute the function immediately.
3. React calls the function when the click event happens.

This is the correct approach for most event handlers.

### With Parentheses – handleClick()

```jsx
function handleClick() {
  console.log("Button clicked");
}

<button onClick={handleClick()}>
  Click
</button>
```

**How it works:**

1. `handleClick()` executes immediately during rendering.
2. Its return value is assigned to `onClick`.
3. The function does not wait for the user to click.

This is usually incorrect for event handlers.

### Quick Difference

| Syntax | Meaning |
|---|---|
| `onClick={handleClick}` | Passes function reference |
| `onClick={handleClick()}` | Calls function immediately |

### When to Use Parentheses?

When you need to pass arguments, use an arrow function.

```jsx
<button onClick={() => handleClick(10)}>
  Click
</button>
```

Here, the arrow function waits until the click event happens before calling `handleClick(10)`.

---

## 4. CSS in React

In normal HTML, we use the `style` attribute with a CSS string.

### HTML

```html
<p style="color: red;">
  Hello
</p>
```

### React

In React, inline styles are passed as JavaScript objects using double curly braces.

```jsx
<p style={{ color: "blue", fontSize: "20px" }}>
  Hello
</p>
```

### Why Double Curly Braces?

- First `{ }` tells React that we are writing a JavaScript expression.
- Second `{ }` represents the JavaScript object containing CSS properties.

### Important Rules

1. CSS properties use camelCase.
2. CSS values are generally strings.
3. Numeric values for certain CSS properties are treated as pixel values.

| Normal CSS | React Inline Style |
|---|---|
| `font-size` | `fontSize` |
| `background-color` | `backgroundColor` |
| `margin-top` | `marginTop` |
| `border-radius` | `borderRadius` |

---

## 5. React Component Naming Convention

In React, component names should start with a capital letter.

### Incorrect

```jsx
export default function seReducer() {
  return <h1>Hello</h1>;
}
```

### Correct

```jsx
export default function SeReducer() {
  return <h1>Hello</h1>;
}
```

### Why Capital Letters?

React uses capitalization to distinguish between:

- Custom React components
- Normal HTML elements

Example:

```jsx
<div />
```

React understands `div` as a built-in HTML element.

```jsx
<SeReducer />
```

React understands `SeReducer` as a custom component.

**Remember:** Always start React component names with an uppercase letter.

---

## 6. preventDefault() in React

`e.preventDefault()` prevents the browser's default behavior for an event.

### Example: Form Submission

Normally, when an HTML form is submitted, the browser may reload the page.

In React, we often want to handle form submission using JavaScript without reloading the page.

### Example

```jsx
function handleSubmit(e) {
  e.preventDefault();

  console.log("Form submitted");
}

function App() {
  return (
    <form onSubmit={handleSubmit}>
      <input type="text" placeholder="Enter name" />

      <button type="submit">
        Submit
      </button>
    </form>
  );
}
```

### How Does It Work?

1. User clicks the Submit button.
2. The form triggers the submit event.
3. `handleSubmit(e)` executes.
4. `e.preventDefault()` stops the browser's default form submission.
5. JavaScript handles the form submission without a page reload.

### Common Uses

- Preventing form page reloads.
- Preventing a link from navigating to another page.
- Controlling browser default event behavior.

**Important:** `preventDefault()` does not stop event propagation. It only prevents the default browser action.

---

## 7. Quick Revision – React

| Topic | Important Point |
|---|---|
| React | JavaScript library for building user interfaces |
| SPA | Single Page Application |
| Components | Reusable UI building blocks |
| Virtual DOM | Helps React update the UI efficiently |
| useState | Used to manage component state |
| setState | Updates state |
| Spread Operator | Copies existing object properties |
| Event Handling | Handles user interactions |
| handleClick | Passes function reference |
| handleClick() | Executes function immediately |
| Inline CSS | Uses JavaScript objects |
| Component Naming | Must start with uppercase |
| preventDefault() | Prevents default browser behavior |

---

## 8. Important Interview Questions

1. What is React?
2. Why is React called a library?
3. What is a Single Page Application?
4. What is component-based architecture?
5. What is the Virtual DOM?
6. What is state in React?
7. How do you update an object in React state?
8. Why do we use the spread operator (`...`)?
9. What is the difference between `handleClick` and `handleClick()`?
10. How do you apply inline CSS in React?
11. Why should React component names start with capital letters?
12. What is `e.preventDefault()`?
13. Why do we use `e.preventDefault()` in form submission?

---

## 9. Future Topics

- [ ] Props in React
- [ ] State vs Props
- [ ] useState Hook
- [ ] useEffect Hook
- [ ] useRef Hook
- [ ] useContext Hook
- [ ] useReducer Hook
- [ ] React Router
- [ ] Conditional Rendering
- [ ] Lists and Keys
- [ ] Controlled vs Uncontrolled Components
- [ ] React Lifecycle
- [ ] Virtual DOM and Reconciliation