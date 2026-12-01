# React Custom Hooks and Context API — Conversation History

## User

explain custom Hook and implementation of custom hook with Context api in React as mentor all the terminology from start techincal basics based on react for a beginner who is learning react.

## Assistant

# React Custom Hooks + Context API — from fundamentals to implementation

We’ll learn this through a practical example: a **theme switcher** for your React application.

The goal is not just to copy the code. It is to understand what each React concept means, why we use it, how the pieces communicate, and how to decide when to use a custom Hook with Context API.

We’ll build the explanation in this order:

1. Components, state, Hooks, and the problem of sharing data.
2. What a custom Hook is and why we create one.
3. What Context API is and how it works.
4. How `useContext()` connects a component to Context.
5. How to combine Context API and a custom Hook.
6. A complete implementation, file by file.
7. How the data travels through the application.

## 1. First, understand the problem we are solving

Imagine your application has several components:

<box border radius="lg" padding={3} gap={3}>
  <box background="surface-secondary" radius="md" padding={3} align="center">
    **App**
    <text color="secondary" size="xs">Main application component</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <box background="surface" border radius="md" padding={3} align="center">
    **Navbar**
    <text color="secondary" size="xs">Contains the theme switcher</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <grid columns={2} gap={2}>
    <grid-item>
      <box background="surface" border radius="md" padding={3} align="center">
        **Sidebar**
        <text color="secondary" size="xs">Needs the current theme</text>
      </box>
    </grid-item>
    <grid-item>
      <box background="surface" border radius="md" padding={3} align="center">
        **Dashboard**
        <text color="secondary" size="xs">Needs the current theme</text>
      </box>
    </grid-item>
  </grid>
</box>

Suppose the user selects **dark mode** in the Navbar.

The Navbar, Sidebar, and Dashboard may all need to know that the current theme is now `dark`.

This introduces an important question:

**How can multiple components access and update the same piece of data without passing it manually through every component?**

To understand the solution, we first need a few React fundamentals.

## 2. React fundamentals you need before custom Hooks

### 2.1 What is a React component?

A **component** is a reusable piece of the user interface (UI).

For example:

```jsx id="x4502r"
function Button() {
  return <button>Click Me</button>;
}

export default Button;
```

Here:

- `function` declares a JavaScript function.
- `Button` is the function's name.
- `()` holds the function's parameters.
- `{}` contains the function's body.
- `return` specifies what the component outputs.
- `<button>` is JSX describing an HTML button element.
- `export default Button` makes the component available to other files.

In React, components normally return JSX, which React uses to describe what should appear on the screen.

### 2.2 What is state?

**State is data that a component remembers between renders.**

For example, a theme switcher needs to remember whether the current theme is light or dark.

We can use React's built-in `useState()` Hook:

```jsx id="cx9vl1"
import { useState } from "react";

function ThemeToggle() {
  const [theme, setTheme] = useState("light");

  return (
    <button onClick={() => setTheme("dark")}>
      Current theme: {theme}
    </button>
  );
}

export default ThemeToggle;
```

Let's break down the terminology.

| Code | Meaning |
|---|---|
| `useState()` | A built-in React Hook for managing state |
| `"light"` | Initial state value |
| `theme` | Variable that contains the current state value |
| `setTheme` | State setter function |
| `onClick` | React event handler for a click |
| `setTheme("dark")` | Requests a state update |

The syntax:

```jsx id="2qkbkj"
const [theme, setTheme] = useState("light");
```

uses **JavaScript array destructuring**.

React's `useState()` returns an array containing two elements:

1. The current state value.
2. A function used to update that value.

We extract those two elements into separate variables.

When you call:

```jsx id="co1oe5"
setTheme("dark");
```

React schedules a state update and renders the component again with the updated state.

This is important because React manages state updates. You should not directly change the state variable:

```jsx id="cdr13b"
theme = "dark"; // Incorrect
```

Use the setter instead.

### 2.3 What is a Hook?

A **Hook** is a special function provided by React that allows function components to use React features.

For example:

| React Hook | Purpose |
|---|---|
| `useState()` | Manage component state |
| `useEffect()` | Synchronize with external systems |
| `useContext()` | Read values from Context |
| `useRef()` | Keep a reference to a value or DOM element |
| `useMemo()` | Cache a calculated value |
| `useCallback()` | Cache a function definition |

Notice that these functions begin with `use`.

This is not just a naming preference. React uses the Hook naming convention, alongside its Rules of Hooks, to identify Hook usage.

**Rules of Hooks:**

- Call Hooks at the top level of a function component or another custom Hook.
- Do not call Hooks inside loops, conditions, or nested functions.
- Do not call Hooks from ordinary JavaScript functions that are neither React components nor custom Hooks.

For example:

```jsx id="gzp7kg"
function Example() {
  const [count, setCount] = useState(0); // Correct

  return <button onClick={() => setCount(count + 1)}>Add</button>;
}
```

But:

```jsx id="bu38tv"
function Example() {
  if (true) {
    const [count, setCount] = useState(0); // Incorrect
  }

  return <div>Hello</div>;
}
```

---

## 3. What is a custom Hook?

Let's start with the word *custom*.

React provides built-in Hooks such as:

```jsx id="2fl6je"
useState()
useEffect()
useContext()
```

But sometimes, when developing an application, you repeatedly need to perform a particular set of operations using Hooks.

Instead of writing the same Hook-related logic repeatedly, you can create your own reusable function.

That function is called a **custom Hook**.

### Technical definition

A custom Hook is a JavaScript function that:

- Has a name beginning with `use`.
- Can call built-in React Hooks.
- Can call other custom Hooks.
- Encapsulates reusable stateful logic.
- Can be called by React function components or other custom Hooks.

Let's understand this through an example.

### Example 1: Without a custom Hook

Imagine two components need to maintain their own theme state.

`ComponentA.jsx`

```jsx id="adlgmf"
import { useState } from "react";

function ComponentA() {
  const [theme, setTheme] = useState("light");

  return (
    <button onClick={() => setTheme("dark")}>
      {theme}
    </button>
  );
}

export default ComponentA;
```

`ComponentB.jsx`

```jsx id="b709jb"
import { useState } from "react";

function ComponentB() {
  const [theme, setTheme] = useState("light");

  return (
    <button onClick={() => setTheme("dark")}>
      {theme}
    </button>
  );
}

export default ComponentB;
```

Both components have similar state-management logic.

We can extract that logic into a custom Hook.

### Example 2: Creating a custom Hook

Create a new file:

`useTheme.js`

```jsx id="2x4uyk"
import { useState } from "react";

function useTheme() {
  const [theme, setTheme] = useState("light");

  return {
    theme,
    setTheme
  };
}

export default useTheme;
```

Now use it inside another component:

```jsx id="rfpjl1"
import useTheme from "./useTheme";

function ComponentA() {
  const { theme, setTheme } = useTheme();

  return (
    <button onClick={() => setTheme("dark")}>
      {theme}
    </button>
  );
}

export default ComponentA;
```

And ComponentB can use the same custom Hook:

```jsx id="00x05k"
import useTheme from "./useTheme";

function ComponentB() {
  const { theme, setTheme } = useTheme();

  return (
    <button onClick={() => setTheme("dark")}>
      {theme}
    </button>
  );
}

export default ComponentB;
```

**But there is an important problem here!**

Although both components use the same custom Hook, they do not share the same state.

Why?

Because calling a custom Hook in two different components creates separate Hook state for each component.

Think about it:

<box border radius="lg" padding={3} gap={2}>
  **Component A**
  <box background="surface-secondary" radius="md" padding={3} gap={1}>
    `useTheme()`
    <title color="default" size="xl">light</title>
    <text color="secondary" size="xs">Its own state</text>
  </box>
  **Component B**
  <box background="surface-secondary" radius="md" padding={3} gap={1}>
    `useTheme()`
    <title color="default" size="xl">light</title>
    <text color="secondary" size="xs">A separate state</text>
  </box>
</box>

Changing Component A's theme does not automatically change Component B's theme.

This teaches us a very important distinction:

**A custom Hook reuses logic. It does not automatically share state between components.**

So, how do we share the same state between multiple components?

This is where Context API comes in.

---

## 4. What is Context API in React?

### First, understand the problem: prop drilling

Normally, React components communicate by passing data through **props**.

For example:

```jsx id="yfbr0i"
function App() {
  const theme = "dark";

  return <Navbar theme={theme} />;
}

function Navbar({ theme }) {
  return <Sidebar theme={theme} />;
}

function Sidebar({ theme }) {
  return <Dashboard theme={theme} />;
}

function Dashboard({ theme }) {
  return <h1>Current theme: {theme}</h1>;
}
```

Let's understand what happens:

1. `App` has the `theme` variable.
2. `App` passes it to `Navbar` through props.
3. `Navbar` passes it to `Sidebar`.
4. `Sidebar` passes it to `Dashboard`.
5. `Dashboard` finally uses it.

What if you have 15 components between App and Dashboard?

You might have to pass the same data through components that do not even need to use it.

This is called **prop drilling**.

### Technical definition: Prop drilling

Prop drilling is the process of passing data through multiple layers of components using props, even when some intermediate components do not need that data themselves.

### The solution: Context API

React provides a feature called **Context API**.

Context allows a parent component to make data available to components deeper in its component tree without manually passing that data through every intermediate component.

In our theme example, we can make the theme available to Navbar, Sidebar, and Dashboard through a Context.

<box border radius="lg" padding={3} gap={3}>
  <box background="surface-secondary" radius="md" padding={3} align="center">
    **ThemeProvider**
    <badge color="success">Shares theme data</badge>
    <text color="secondary" size="xs">Owns the theme state</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="success" size="lg"/>
    <text color="success" size="xs" weight="medium">Context makes data available</text>
  </box>
  <grid columns={3} gap={2}>
    <grid-item>
      <box border radius="md" padding={2} align="center">
        **Navbar**
        <text color="secondary" size="xs">Reads theme</text>
      </box>
    </grid-item>
    <grid-item>
      <box border radius="md" padding={2} align="center">
        **Sidebar**
        <text color="secondary" size="xs">Reads theme</text>
      </box>
    </grid-item>
    <grid-item>
      <box border radius="md" padding={2} align="center">
        **Dashboard**
        <text color="secondary" size="xs">Reads theme</text>
      </box>
    </grid-item>
  </grid>
</box>

The intermediate components do not need to forward the theme as a prop.

### Technical definition

Context is a React feature that provides a way to pass data through a component tree without explicitly passing props at every level.

**Important:** Context API is not itself a state-management Hook.

Context distributes data. The data can come from `useState`, `useReducer`, or another source.

In our implementation, we will use `useState` inside a Context Provider to create and manage the shared state.

---

## 5. Understand the three main parts of Context API

Before writing our implementation, let's understand three important terms:

1. `createContext()`
2. Context Provider
3. `useContext()`

### 5.1 `createContext()`

`createContext()` is a built-in React API.

It creates a Context object.

Syntax:

```jsx id="mb0n17"
import { createContext } from "react";

const MyContext = createContext(null);
```

Let's break it down.

| Term | Meaning |
|---|---|
| `createContext` | React API used to create a Context |
| `MyContext` | JavaScript variable storing the Context object |
| `null` | Default value of the Context |
| `=` | JavaScript assignment operator |

Notice something important:

```jsx id="sfbjkk"
createContext(null);
```

It does not create a Provider component.

It creates a **Context object** that we can use to connect a Provider with components that consume the Context.

Also, `MyContext` is not the actual theme state. It is the Context object through which the theme value will be made available to its descendant components.

### Why do we pass `null`?

The value inside `createContext()` is called the **default value**.

For example:

```jsx id="cw2jwe"
const ThemeContext = createContext(null);
```

Here, `null` means:

"When a component tries to read this Context and there is no matching Provider above it, return `null`."

If there is a matching Provider above the component, the Provider's supplied value is used instead.

For our theme example, `null` is useful because we want to detect whether a component is trying to access the theme outside its Provider.

### 5.2 Context Provider

Now we have a Context object.

But how do we share the actual theme data?

We use a **Provider**.

A Provider is the part of Context API that makes a value available to components inside its subtree.

Example:

```jsx id="n6dgr3"
<ThemeContext.Provider value="dark">
  <App />
</ThemeContext.Provider>
```

Let's break down the syntax:

| Syntax | Meaning |
|---|---|
| `ThemeContext` | Our Context object |
| `.Provider` | The Provider associated with that Context |
| `value` | The prop through which we supply data |
| `"dark"` | The value being shared |
| `<App />` | The child component receiving access to the Context |

Now, the most important question:

**Why is the prop called `value`?**

Because the Context Provider API expects a prop named `value` to receive the data that it will make available to its descendant components.

It is not a special JavaScript keyword.

It is not a variable that React automatically creates.

It is not the same thing as `useState()`.

It is simply the prop name used by the Context Provider.

We can pass a string, number, object, function, or other JavaScript value.

For example:

```jsx id="hvm9t8"
<ThemeContext.Provider value="dark">
```

Or:

```jsx id="c6bun4"
<ThemeContext.Provider value={theme}>
```

Or:

```jsx id="2gxl73"
<ThemeContext.Provider
  value={{ theme, setTheme }}
>
```

The last example is particularly useful.

We can share multiple related values and functions together by passing a JavaScript object.

### 5.3 `useContext()`

We have created a Context and a Provider.

Now, how does a child component access the shared value?

We use another built-in React Hook:

```jsx id="bq62rj"
useContext()
```

Example:

```jsx id="xhog26"
import { useContext } from "react";
import { ThemeContext } from "./ThemeContext";

function Navbar() {
  const theme = useContext(ThemeContext);

  return <h1>{theme}</h1>;
}
```

What is happening?

```jsx id="71aexa"
useContext(ThemeContext);
```

We are telling React:

"Find the closest matching ThemeContext Provider above this component and give me the value it provides."

Suppose the Provider is:

```jsx id="3tj6sc"
<ThemeContext.Provider value="dark">
  <Navbar />
</ThemeContext.Provider>
```

Then:

```jsx id="75fv9k"
const theme = useContext(ThemeContext);
```

will return:

```js id="zs2irf"
"dark"
```

**Remember the difference:**

| React API / Hook | Responsibility |
|---|---|
| `createContext()` | Creates a Context object |
| `.Provider` | Makes a value available to descendants |
| `useContext()` | Reads the value from the nearest matching Provider |

---

# 6. Now combine Context API and a custom Hook

This is the main implementation we want.

We are going to create:

- A Context object.
- A Provider component.
- A state inside the Provider.
- A custom Hook that allows other components to access the Context.

Let's first understand the architecture.

<box border radius="lg" padding={3} gap={3}>
  <title size="lg">How the pieces work together</title>
  <box background="surface-secondary" radius="md" padding={3} gap={1}>
    **1. ThemeContext.jsx**
    <text size="sm" color="secondary">Creates the Context object and Provider component. The Provider owns the theme state and supplies its value.</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <box background="surface-secondary" radius="md" padding={3} gap={1}>
    **2. useTheme.js**
    <text size="sm" color="secondary">Defines our custom Hook. It uses useContext() to read the Context value and makes it convenient to access.</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <box background="surface-secondary" radius="md" padding={3} gap={1}>
    **3. Components**
    <text size="sm" color="secondary">Navbar, Sidebar, Dashboard, and other components call useTheme() to access shared theme data.</text>
  </box>
</box>

## 6.1 Step 1 — Create the Context and Provider

Create this file:

`src/context/ThemeContext.jsx`

```jsx id="a9lux8"
import { createContext, useState, useEffect } from "react";

// 1. Create the Context object
export const ThemeContext = createContext(null);


// 2. Create the Provider component
export function ThemeProvider({ children }) {

  // 3. Create the theme state
  const [theme, setTheme] = useState("light");


  // 4. Create a function to toggle the theme
  function toggleTheme() {
    setTheme((currentTheme) =>
      currentTheme === "light" ? "dark" : "light"
    );
  }


  // 5. Apply the theme to the HTML document
  useEffect(() => {
    document.documentElement.setAttribute("data-theme", theme);
  }, [theme]);


  // 6. Prepare the data to share
  const contextValue = {
    theme,
    setTheme,
    toggleTheme
  };


  // 7. Provide the data to child components
  return (
    <ThemeContext.Provider value={contextValue}>
      {children}
    </ThemeContext.Provider>
  );
}
```

Let's understand each section carefully.

### Part A — Creating the Context

```jsx id="p7iygm"
export const ThemeContext = createContext(null);
```

We already discussed `createContext()`.

Here:

- `const` declares a JavaScript variable.
- `ThemeContext` is the variable name.
- `createContext(null)` creates the Context object.
- `export` allows other files to import it.

We use `export` because our custom Hook file will need access to this Context object.

### Part B — Creating the Provider component

```jsx id="2etfba"
export function ThemeProvider({ children }) {
```

This is a normal React function component.

Why is the name `ThemeProvider`?

Because this component provides theme data to its descendants.

But what is `children`?

### Technical term: children prop

In React, `children` is a special prop used to represent the content placed between a component's opening and closing tags.

Consider:

```jsx id="dqhyp3"
<ThemeProvider>
  <App />
</ThemeProvider>
```

Here:

- `ThemeProvider` is the parent component.
- `App` is the child element.
- React passes that nested content to the Provider through the `children` prop.

The following syntax:

```jsx id="hmm86f"
function ThemeProvider({ children }) {
```

uses JavaScript object destructuring to extract the `children` property from the component's props object.

Conceptually, the function receives an object similar to:

```js id="ciz7fu"
{
  children: <App />
}
```

We extract `children` directly instead of writing:

```jsx id="79948e"
function ThemeProvider(props) {
  const children = props.children;
}
```

Both approaches are valid.

### Part C — Creating the shared state

```jsx id="fio7im"
const [theme, setTheme] = useState("light");
```

This is where the actual theme state is created.

Remember our previous example where two components independently called `useTheme()` and created separate states?

We are avoiding that problem here.

Instead, we create the state once, inside the Provider.

That means the Provider owns the state.

All components using this Provider will be able to access the same theme state.

### Part D — Creating the toggle function

```jsx id="ixi3x0"
function toggleTheme() {
  setTheme((currentTheme) =>
    currentTheme === "light" ? "dark" : "light"
  );
}
```

This is a JavaScript function.

It uses the functional update form of the state setter.

Let's break down this part:

```jsx id="c0xavk"
setTheme((currentTheme) => ...)
```

Instead of supplying a fixed value, we pass a function to `setTheme`.

React supplies that function with the previous state value.

`currentTheme` is simply the parameter name we chose.

Then we use a JavaScript conditional (ternary) operator:

```jsx id="n6aij3"
currentTheme === "light" ? "dark" : "light"
```

Meaning:

- If the current theme is `"light"`, return `"dark"`.
- Otherwise, return `"light"`.

This is a convenient way to toggle between two values.

### Part E — Applying the theme to the HTML document

```jsx id="ih98tg"
useEffect(() => {
  document.documentElement.setAttribute("data-theme", theme);
}, [theme]);
```

This part connects our React state to the CSS theme system.

Remember: changing a React state variable does not automatically change your CSS variables.

We need to apply the current theme to the HTML document.

Let's explain the terminology.

| Term | Meaning |
|---|---|
| `useEffect()` | React Hook for synchronizing with external systems |
| `document` | Browser's representation of the current HTML document |
| `document.documentElement` | The root HTML element (`<html>`) |
| `setAttribute()` | JavaScript DOM method for setting an HTML attribute |
| `data-theme` | A custom HTML data attribute |
| `[theme]` | Effect dependency array |

The effect runs after React commits the render. It runs again when `theme` changes.

For example, the HTML document will have:

```html id="fevyqb"
<html data-theme="dark">
```

Your CSS can respond to that attribute:

```css id="co8gba"
:root[data-theme="light"] {
  --background: #F0E9DA;
  --surface: #FFFFFF;
  --text: #222222;
}

:root[data-theme="dark"] {
  --background: #1E1E1E;
  --surface: #2A2A2A;
  --text: #FFFFFF;
}

body {
  background: var(--background);
  color: var(--text);
}
```

So the data flow is:

1. User clicks the theme switcher.
2. `toggleTheme()` updates the React state.
3. React renders the updated components.
4. `useEffect()` applies the theme to the HTML root.
5. CSS selectors detect the `data-theme` attribute.
6. The corresponding CSS variables are applied.

The DOM means **Document Object Model**. It is the browser's structured representation of the HTML document.

### Part F — Preparing the Context value

```jsx id="9c1jyl"
const contextValue = {
  theme,
  setTheme,
  toggleTheme
};
```

This is a normal JavaScript object.

We are grouping three related things into one object:

| Property | What it contains |
|---|---|
| `theme` | Current theme value |
| `setTheme` | State setter function |
| `toggleTheme` | Function for switching the theme |

Why use an object?

Because the Provider's `value` prop can receive an object, allowing us to share multiple things through one Context.

Notice the syntax:

```jsx id="yq7d6a"
{
  theme,
  setTheme,
  toggleTheme
}
```

This uses JavaScript **object property shorthand**.

It is equivalent to:

```jsx id="xzaq30"
{
  theme: theme,
  setTheme: setTheme,
  toggleTheme: toggleTheme
}
```

### Part G — Providing the value

```jsx id="plbfsz"
return (
  <ThemeContext.Provider value={contextValue}>
    {children}
  </ThemeContext.Provider>
);
```

This is the most important part of the Context implementation.

Let's break it down:

`ThemeContext.Provider`

This is the Provider associated with our previously created Context.

`value={contextValue}`

We are passing our JavaScript object through the Provider's `value` prop.

`{children}`

We are rendering whatever components were placed inside the ThemeProvider.

For example:

```jsx id="fnbmcy"
<ThemeProvider>
  <App />
</ThemeProvider>
```

The `App` component becomes the Provider's child content.

Because `App` is inside the Provider, components rendered beneath it can access the theme Context.

---

## 6.2 Step 2 — Create the custom Hook

Now create:

`src/hooks/useTheme.js`

```jsx id="gw4vxt"
import { useContext } from "react";
import { ThemeContext } from "../context/ThemeContext";


function useTheme() {

  const context = useContext(ThemeContext);

  if (context === null) {
    throw new Error("useTheme must be used inside a ThemeProvider");
  }

  return context;
}


export default useTheme;
```

This is our custom Hook.

Let's examine it.

### Part A — Importing useContext

```jsx id="tafqmq"
import { useContext } from "react";
```

We import React's built-in `useContext` Hook because we need it to read the value from our Context.

### Part B — Importing ThemeContext

```jsx id="j8ihbv"
import { ThemeContext } from "../context/ThemeContext";
```

We import the Context object we created earlier.

Why?

Because `useContext()` needs to know which Context we want to read.

For example:

```jsx id="f5bpye"
useContext(ThemeContext);
```

Without the Context object, React would not know which Context's value we want.

### Part C — Calling useContext

```jsx id="ga4rc1"
const context = useContext(ThemeContext);
```

This line is the actual connection between our custom Hook and Context API.

React searches for the nearest matching `ThemeContext.Provider` above the component that called this Hook.

It then returns the value supplied by that Provider.

Remember our previous code?

```jsx id="hl65pt"
<ThemeContext.Provider value={contextValue}>
```

The object inside `contextValue` is what we get back.

Conceptually:

```jsx id="kfpmp8"
const context = {
  theme: "light",
  setTheme: setThemeFunction,
  toggleTheme: toggleThemeFunction
};
```

The actual functions are references to the functions we supplied. They are not strings or copied descriptions.

### Part D — The `if` condition

```jsx id="nhemdf"
if (context === null) {
  throw new Error("useTheme must be used inside a ThemeProvider");
}
```

Why do we need this?

Remember:

```jsx id="sbrexk"
createContext(null);
```

We set the default Context value to `null`.

If a component uses our custom Hook without being placed inside a matching Provider, `useContext()` returns that default value.

So this condition checks whether our component has access to the Provider.

If it does not, we throw a descriptive error.

**Technical term: Error handling**

Error handling is the process of detecting and responding to situations where code cannot operate as expected.

Here, the error message tells us exactly what went wrong.

This is not a mandatory part of every custom Hook, but it is a useful safety check when building a Context-based custom Hook.

### Part E — Returning the Context value

```jsx id="rpxckd"
return context;
```

This returns the object we received from `useContext()`.

As a result, any component that calls `useTheme()` can access:

```jsx id="30qz6e"
theme
setTheme
toggleTheme
```

That's it!

Our custom Hook does not create another theme state.

It simply provides a convenient way for components to access the shared Context value.

---

## 6.3 Step 3 — Wrap the application with ThemeProvider

We have created the Context and custom Hook.

But there is one critical step left.

**The components must be placed inside the Provider.**

In a Vite React project, you can do this in `src/main.jsx`.

```jsx id="s94snx"
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";

import App from "./App.jsx";
import { ThemeProvider } from "./context/ThemeContext.jsx";

import "./index.css";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <ThemeProvider>
      <App />
    </ThemeProvider>
  </StrictMode>
);
```

Let's understand this carefully.

### What does wrapping mean?

Look at this:

```jsx id="6skis1"
<ThemeProvider>
  <App />
</ThemeProvider>
```

We are placing `App` inside `ThemeProvider`.

This makes `App` a descendant of the Provider.

Every component rendered underneath `App` can now access the Context, provided it is part of the same React component tree.

For example:

```text id="g0lw4h"
ThemeProvider
    |
    App
    |
    Navbar
    |
    Sidebar
    |
    Dashboard
```

This is called a **component tree**.

The Provider makes its value available down the tree.

**Important:** A Context Provider only provides its value to components below it, not to its parent or to its own ancestors.

---

## 6.4 Step 4 — Use the custom Hook inside components

Now comes the part where all the pieces connect.

Imagine we have a theme switcher button inside the Navbar.

Create:

`src/components/Navbar.jsx`

```jsx id="9eh6fw"
import useTheme from "../hooks/useTheme";

function Navbar() {

  const { theme, toggleTheme } = useTheme();

  return (
    <nav>
      <h2>Nilus Kitchen</h2>

      <button onClick={toggleTheme}>
        Switch to {theme === "light" ? "dark" : "light"} mode
      </button>
    </nav>
  );
}

export default Navbar;
```

What is happening here?

First:

```jsx id="65l86d"
import useTheme from "../hooks/useTheme";
```

We import our custom Hook.

Then:

```jsx id="328u3b"
const { theme, toggleTheme } = useTheme();
```

We call it.

Remember that our custom Hook returns the Context object:

```jsx id="qpmyvt"
{
  theme,
  setTheme,
  toggleTheme
}
```

We use JavaScript object destructuring to extract the two properties we need.

We do not need `setTheme` in this particular component, so we do not extract it.

Then:

```jsx id="419dp9"
<button onClick={toggleTheme}>
```

When the user clicks this button, the `toggleTheme` function is called.

That function changes the state inside the Provider.

React then updates the Context value, and components consuming that Context receive the updated value.

### What about other components?

Let's create another component:

`src/components/Dashboard.jsx`

```jsx id="orw0ts"
import useTheme from "../hooks/useTheme";

function Dashboard() {

  const { theme } = useTheme();

  return (
    <div>
      <h1>Dashboard</h1>

      <p>Current theme: {theme}</p>
    </div>
  );
}

export default Dashboard;
```

Notice something.

Dashboard never received `theme` through props.

It does not need to know which component created the theme state.

It simply calls:

```jsx id="2c3gf5"
const { theme } = useTheme();
```

And it gets the current theme.

That is the benefit of using Context API with a custom Hook.

---

## 7. The complete data flow — how does everything actually work?

This is the part you should understand most carefully.

Let's follow one complete interaction.

<box border radius="lg" padding={3} gap={3}>
  <title size="lg">Theme switcher: complete data flow</title>
  <list connector="solid" marker="number" gap={3}>
    <list-item>
      **ThemeProvider creates the state**

      `useState("light")` stores the original theme value.
    </list-item>
    <list-item>
      **ThemeProvider shares the state**

      `value={contextValue}` makes the theme, setter, and toggle function available through Context.
    </list-item>
    <list-item>
      **Navbar calls useTheme()**

      The custom Hook internally calls `useContext(ThemeContext)`.
    </list-item>
    <list-item>
      **React returns the Context value**

      Navbar receives the current theme and the toggle function.
    </list-item>
    <list-item>
      **User clicks the button**

      `toggleTheme()` calls `setTheme()` inside the Provider.
    </list-item>
    <list-item>
      **React updates the state**

      The Provider renders with the new theme value. Components consuming this Context receive the updated value.
    </list-item>
    <list-item>
      **The UI and CSS update**

      Consumers render using the new theme, and the effect updates the HTML `data-theme` attribute.
    </list-item>
  </list>
</box>

Here's another way to visualize the relationship:

<box border radius="lg" padding={3} gap={2}>
  <box background="surface-secondary" radius="md" padding={3} align="center">
    **ThemeProvider**
    <title size="xl" color="default">theme = "light"</title>
    <text color="secondary" size="xs">useState() owns the state</text>
  </box>
  <box align="center" gap={1}>
    <icon name="arrow-down" size="lg" color="success"/>
    <badge color="success">Context Provider value</badge>
  </box>
  <box border radius="md" padding={3} align="center">
    **ThemeContext**
    <text size="sm" color="secondary">theme + setTheme + toggleTheme</text>
  </box>
  <box align="center" gap={1}>
    <icon name="arrow-down" size="lg" color="success"/>
    <text color="secondary" size="xs">useContext() reads the value</text>
  </box>
  <box border radius="md" padding={3} align="center">
    **useTheme()**
    <text size="sm" color="secondary">Your custom Hook</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="success" size="lg"/>
  </box>
  <grid columns={2} gap={2}>
    <grid-item>
      <box background="surface-secondary" radius="md" padding={3} align="center">
        **Navbar**
        <text color="secondary" size="xs">Reads and updates theme</text>
      </box>
    </grid-item>
    <grid-item>
      <box background="surface-secondary" radius="md" padding={3} align="center">
        **Dashboard**
        <text color="secondary" size="xs">Reads theme</text>
      </box>
    </grid-item>
  </grid>
</box>

The key relationship is:

- `useState()` creates and manages the state.
- Context Provider distributes the state and related functions.
- `useContext()` reads the distributed value.
- `useTheme()` is our custom Hook that simplifies accessing that value.
- Components use the custom Hook.

---

# 8. Why use a custom Hook if we already have Context API?

This is an excellent question.

We could access Context directly inside every component.

For example:

```jsx id="tf86us"
import { useContext } from "react";
import { ThemeContext } from "../context/ThemeContext";

function Navbar() {

  const { theme, toggleTheme } = useContext(ThemeContext);

  return (
    <button onClick={toggleTheme}>
      {theme}
    </button>
  );
}
```

This works perfectly.

So why create `useTheme()`?

Because it makes our code cleaner and centralizes Context-related logic.

Compare:

| Without custom Hook | With custom Hook |
|---|---|
| Import `useContext` | Import `useTheme` |
| Import `ThemeContext` | No need to import Context directly |
| Call `useContext(ThemeContext)` | Call `useTheme()` |
| Add a missing-Provider check in each component if desired | Keep the check inside one custom Hook |
| More implementation details in consumers | Simpler component code |

Without a custom Hook:

```jsx id="nz5rf4"
const { theme, setTheme } = useContext(ThemeContext);
```

With a custom Hook:

```jsx id="4n0ono"
const { theme, setTheme } = useTheme();
```

The second version hides the implementation details.

This is an example of **abstraction**.

### Technical term: Abstraction

Abstraction means hiding unnecessary implementation details and exposing a simpler way to use a feature.

For example, a component does not need to know:

- Which Context object is used.
- How `useContext()` is called.
- What error should be thrown if the Provider is missing.
- Where the Context file is located.

It only needs:

```jsx id="ouqlq2"
const { theme, setTheme } = useTheme();
```

This makes our components easier to maintain.

---

# 9. Important terminology recap

Let's collect the technical terms we have discussed.

| Term | Simple technical meaning |
|---|---|
| Component | Reusable piece of React UI |
| State | Data React remembers between renders |
| Hook | React function that lets components use React features |
| Built-in Hook | Hook provided by React |
| Custom Hook | Reusable function that uses Hooks |
| `useState()` | Hook for managing state |
| `useContext()` | Hook for reading Context values |
| `createContext()` | API for creating a Context object |
| Context | Mechanism for making data available through a component tree |
| Provider | Component that supplies a Context value |
| Consumer | A component that reads a Context value |
| Props | Data passed from a parent component to a child component |
| Prop drilling | Passing props through multiple intermediate components |
| `children` | Nested content passed inside a component |
| Destructuring | JavaScript syntax for extracting values from objects or arrays |
| Abstraction | Hiding implementation details behind a simpler interface |
| Component tree | Hierarchical structure of React components |
| DOM | Browser's representation of the HTML document |
| `useEffect()` | Hook for synchronizing with external systems |
| Re-render | React rendering a component again to reflect updated data |

---

# 10. Common beginner misunderstandings

These distinctions are worth memorizing.

**1. Is a custom Hook the same as Context API?**

No. A custom Hook is a reusable function. Context API is a mechanism for sharing values through a component tree.

**2. Does a custom Hook automatically share state?**

No. Calling the same custom Hook in two different components can create separate state instances. To share state in our example, the state belongs to the shared Provider.

**3. Does `createContext()` create state?**

No. It creates a Context object. We create the actual state with `useState()` inside the Provider.

**4. Does `useContext()` create a Provider?**

No. It reads a value from an existing Provider.

**5. Is `ThemeContext` the same as `ThemeProvider`?**

No.

- `ThemeContext` is the Context object.
- `ThemeContext.Provider` is its Provider.
- `ThemeProvider` is our own React component that manages and provides the theme.

**6. Is `value` a React Hook?**

No. It is the prop used by the Context Provider to receive the value being shared.

**7. Can a component use `useTheme()` without being inside the Provider?**

Not safely in our implementation. Our custom Hook deliberately throws an error when the Context value is `null`.

**8. Does every component need to import ThemeContext?**

No. With our custom Hook, consumer components only need to import `useTheme()`.

---

# 11. When should you use this pattern in a real application?

For your Nilus Kitchen dashboard, a theme is a good example of state that many unrelated components may need.

Other potential examples include:

| Context | Data you might share |
|---|---|
| ThemeContext | Light, dark, soothing, accessible theme |
| AuthContext | Logged-in owner information and authentication status |
| LanguageContext | Current application language |
| CartContext | Shopping cart data |
| NotificationContext | Application-wide notifications |

For example, imagine your dashboard has:

```text id="oadhf8"
App
 ├── Navbar
 ├── Sidebar
 └── Dashboard
      ├── Overview
      ├── Orders
      └── Customers
```

You might have an `AuthProvider` that makes the currently authenticated owner's information available to several components.

The same basic architecture applies:

```text id="oadhf8"
AuthProvider
    |
    ├── owns authentication-related state
    |
    └── provides a Context value
             |
             └── useAuth() custom Hook
                       |
                       ├── Navbar
                       ├── Sidebar
                       └── Protected components
```

One security distinction: frontend Context can help manage authentication-related UI state, but it does not replace backend authentication or authorization. Your backend must still verify JWTs and permissions.

---

# 12. Test your understanding

Try answering these questions before looking at the answers.

{@body const questions = [{q:"Which React API creates a Context object?",options:["useState()","createContext()","useContext()"],answer:"createContext()",why:"createContext() creates the Context object. It does not create state or read a Context value."},{q:"Where does the shared theme state live in our implementation?",options:["Inside Navbar","Inside useTheme()","Inside ThemeProvider"],answer:"Inside ThemeProvider",why:"ThemeProvider owns the useState() instance. All components under the Provider access that same state."},{q:"What does useContext(ThemeContext) return?",options:["The Context object itself","The value from the nearest matching Provider","A new state variable"],answer:"The value from the nearest matching Provider",why:"useContext reads the nearest matching Provider's supplied value. If there is no Provider, it returns the Context default value."},{q:"Why did we create useTheme()?",options:["To create a second theme state","To make Context access reusable and simpler","To replace createContext()"],answer:"To make Context access reusable and simpler",why:"The custom Hook wraps useContext() and centralizes the missing-Provider check."},{q:"What is the purpose of the Provider's value prop?",options:["To set the initial state","To pass data to descendant consumers","To render JSX"],answer:"To pass data to descendant consumers",why:"The Provider's value prop is what useContext() reads from the matching Provider."}]}
{@body const [answers,setAnswers] = DIL.useState({})}
{@body const [checked,setChecked] = DIL.useState(false)}
<box border radius="lg" padding={3} gap={3}>
  <row justify="between" align="center">
    **Knowledge check**
    <badge color="info">{Object.keys(answers).length} / {questions.length} answered</badge>
  </row>
  {#each questions as q,i}
    <box gap={2}>
      **{i+1}. {q.q}**
      <radio-group direction="col" value={answers[i] || ""} disabled={checked} onChange={v=>setAnswers(a=>({...a,[i]:v}))}>
        {#each q.options as opt}
          <radio value={opt}>{opt}</radio>
        {/each}
      </radio-group>
      {#if checked}
        <box background="surface-secondary" radius="md" padding={2} gap={1}>
          <row align="center" gap={2}>
            {#if answers[i]===q.answer}
              <icon name="check-circle-filled" color="success"/>
              <text color="success" weight="medium" size="sm">Correct</text>
            {:else}
              <icon name="x-circle" color="danger"/>
              <text color="danger" weight="medium" size="sm">Correct answer: {q.answer}</text>
            {/if}
          </row>
          <text size="sm">{q.why}</text>
        </box>
      {/if}
    </box>
    {#if i!==questions.length-1}
      <divider color="subtle"/>
    {/if}
  {/each}
  {#if checked}
    <title size="lg" color="default" tabularNums>Score: {questions.filter((q,i)=>answers[i]===q.answer).length} / {questions.length}</title>
    <button block color="secondary" variant="outline" onClick={()=>{setAnswers({});setChecked(false);}}>Try again</button>
  {:else}
    <button block disabled={Object.keys(answers).length!==questions.length} onClick={()=>setChecked(true)}>Check answers</button>
  {/if}
</box>

## Final mental model

Remember this relationship:

- **Context API** solves the problem of passing shared data through many component layers.
- **useState()** creates the actual state inside the Provider.
- **Provider** makes that state available to descendant components.
- **useContext()** reads the value provided by that Provider.
- **Custom Hook** packages the Context access into a reusable, simpler function.
- **Components** call the custom Hook whenever they need to read or update the shared data.

The most important thing to remember is that **the Provider owns the shared state; the custom Hook gives components a convenient way to access it.**

That is the fundamental pattern behind Context API + custom Hooks in React. <MemoryCite />

---

## User

# Selected text:

## Selection 1
6.4 Step 4 — Use the custom Hook inside components
Now comes the part where all the pieces connect.

Imagine we have a theme switcher button inside the Navbar.

Create:

src/components/Navbar.jsx
JavaScript



import useTheme from "../hooks/useTheme";

function Navbar() {

  const { theme, toggleTheme } = useTheme();

  return (
    <nav>
      <h2>Nilus Kitchen</h2>

     

## My request:
why use useEffect()? is it professionally correct not to use useEffect()? why useRef() isnt used to set the attribute in HTML element?

Why createContext() isnt inside the function component?

Willl the the theme context available in all child components of App if i use "useTheme() in a common layout. and wrap the app inside that layout?


why does&#x20;
```
Switch to {theme === "light" ? "dark" : "light"} mode
```
needed here? isnt this option already given in toggleTheme function?

import useTheme from "../hooks/useTheme";\
\
function Navbar() {\
\
&#x20; const { theme, toggleTheme } = useTheme();\
\
&#x20; return (\
&#x20;   \<nav>\
&#x20;     <h2>Nilus Kitchen</h2>\
\
&#x20;     <button onClick={toggleTheme}>\
&#x20;       Switch to {theme === "light" ? "dark" : "light"} mode\
&#x20;     </button>\
&#x20;   </nav>\
&#x20; );\
} \
\
export default Navbar;

## Assistant

# 1. Why use `useEffect()`? Is it professionally correct not to use it?

Yes. The original implementation using `useEffect()` is professionally correct.

However, **whether you need `useEffect()` depends on where you want to apply the theme.**

Let's revisit the original code:

```jsx id="vw2exb"
useEffect(() => {
  document.documentElement.setAttribute("data-theme", theme);
}, [theme]);
```

There is an important React concept behind this.

### 1.1 What are we trying to achieve?

We have two separate things:

1. React state: `theme`
2. HTML attribute: `data-theme`

React manages the state:

```jsx id="c07fd8"
const [theme, setTheme] = useState("light");
```

The browser manages the actual HTML document.

Our intention is to keep these two synchronized.

For example, when React state changes:

```js id="fevyqb"
theme = "dark";
```

We want the browser's HTML element to become:

```html id="fevyqb"
<html data-theme="dark">
```

But changing React state does not automatically modify an attribute on the HTML document's root element.

We therefore need to synchronize React state with something outside the component's rendered UI.

This is precisely one of the intended uses of `useEffect()`.

React describes `useEffect()` as a Hook for synchronizing a component with an external system. <Cite refs={["turn502015search3"]}/>

### 1.2 What exactly does `document.documentElement` mean?

Consider this HTML structure:

```html id="3y5bup"
<!DOCTYPE html>
<html>
  <head>
    <title>Nilus Kitchen</title>
  </head>

  <body>
    <div id="root">
      <!-- React application renders here -->
    </div>
  </body>
</html>
```

Let's understand the JavaScript:

```js id="s15p73"
document.documentElement
```

| Part | Meaning |
|---|---|
| `document` | The browser's current HTML document |
| `documentElement` | The root HTML element |
| `setAttribute()` | A JavaScript method to add or change an HTML attribute |

Therefore:

```js id="a6vsjp"
document.documentElement.setAttribute("data-theme", theme);
```

means:

"Find the root HTML element and set its `data-theme` attribute to the current React theme value."

### 1.3 Is there a professional way to do it without `useEffect()`?

Absolutely. There is another approach, and it is worth learning because it demonstrates an important React principle: **declarative rendering**.

Instead of manually modifying the HTML element through JavaScript, you can let React render the attribute directly.

For example, inside your common layout:

```jsx id="rd91jt"
import useTheme from "../hooks/useTheme";

function AppLayout() {
  const { theme } = useTheme();

  return (
    <div className="app-shell" data-theme={theme}>
      {/* Your application components */}
    </div>
  );
}

export default AppLayout;
```

Notice this:

```jsx id="hebzfj"
<div data-theme={theme}>
```

We are using React's JSX to tell React what the attribute should be.

When `theme` changes, React updates the attribute during rendering.

No `useEffect()` is needed for this particular operation.

Your CSS would change accordingly:

```css id="co8gba"
.app-shell[data-theme="light"] {
  --background: #F0E9DA;
  --surface: #FFFFFF;
  --text: #222222;
}

.app-shell[data-theme="dark"] {
  --background: #1E1E1E;
  --surface: #2A2A2A;
  --text: #FFFFFF;
}

.app-shell {
  min-height: 100vh;
  background: var(--background);
  color: var(--text);
}
```

The CSS custom properties defined on `.app-shell` are inherited by its descendants.

**Approach A**

- Global HTML root
- `useEffect()`
- Updates `<html data-theme="...">` directly.
- Useful when the entire document, including global page styling, must follow the theme.

**Approach B**

- React declarative
- JSX attribute
- Updates `<div data-theme={theme}>`.
- Useful when the application shell is the theme boundary.

**My recommendation:** For a dashboard such as Nilus Kitchen, I would seriously consider the second approach: put `data-theme={theme}` on the main application wrapper in your common layout.

It avoids manually manipulating the DOM and keeps the theme attribute synchronized through React rendering.

One limitation: if you use the wrapper approach, CSS selectors such as `:root[data-theme="dark"]` must be changed to `.app-shell[data-theme="dark"]`. Also, the wrapper must cover the whole area you want themed, including its background.

The first approach remains perfectly valid when you specifically want to modify the document's `<html>` element.

---

## 2. Why isn't `useRef()` used to set the HTML attribute?

This is a very good question because it shows you're trying to understand the difference between React Hooks rather than simply memorizing their names.

Let's start with the actual purpose of `useRef()`.

### 2.1 What is `useRef()`?

`useRef()` is a built-in React Hook that lets you retain a reference to a value between renders.

Syntax:

```jsx id="xq1v8k"
const myRef = useRef(initialValue);
```

It returns an object:

```js id="y75uon"
{
  current: initialValue
}
```

The important property is:

```js id="s15p73"
myRef.current
```

You can use `useRef()` for two common purposes:

**Purpose A: Referencing a DOM element**

For example, suppose you have an input field and want to focus it programmatically.

```jsx id="7w6krm"
import { useRef } from "react";

function Login() {
  const inputRef = useRef(null);

  function handleFocus() {
    inputRef.current.focus();
  }

  return (
    <>
      <input ref={inputRef} />

      <button onClick={handleFocus}>
        Focus input
      </button>
    </>
  );
}

export default Login;
```

What happens?

1. `useRef(null)` creates a reference object.
2. We attach that reference to the input using `ref={inputRef}`.
3. React assigns the actual DOM element to `inputRef.current`.
4. We call `.focus()` on that DOM element.

**Purpose B: Storing a value without causing a re-render**

For example:

```jsx id="cm6xs8"
const countRef = useRef(0);
```

We can update:

```jsx id="3yrcl5"
countRef.current = countRef.current + 1;
```

But changing `.current` does not trigger a React re-render.

This is the major difference between state and ref. <Cite refs={["turn502015search1","turn502015search4"]}/>

### 2.2 Then why not useRef for our theme?

Because we are not trying to store a DOM element reference for later interaction.

We are trying to synchronize a React state value with the HTML document.

Consider:

```jsx id="rd91jt"
const htmlRef = useRef(document.documentElement);
```

This technically gives us a reference to the HTML element.

We could then write:

```jsx id="hb9si0"
htmlRef.current.setAttribute("data-theme", theme);
```

But there are problems with this approach.

**Problem 1: useRef does not automatically update HTML attributes.**

You still need to execute:

```jsx id="rwrvkr"
htmlRef.current.setAttribute("data-theme", theme);
```

whenever the theme changes.

Just having a reference does not synchronize anything.

**Problem 2: It adds unnecessary complexity.**

We can already access the root HTML element directly:

```jsx id="a6vsjp"
document.documentElement
```

Why create another variable to hold a reference to an element we can already access?

**Problem 3: The HTML root is outside the normal React component tree.**

In a Vite application, React normally manages the content inside:

```html id="q6bnfl"
<div id="root"></div>
```

The outer `<html>` element is not rendered by your React component.

Therefore, attaching a normal JSX ref to the HTML root is not part of the usual component workflow.

### 2.3 Remember this distinction

| Hook | Main purpose |
|---|---|
| `useState()` | Store data that affects rendering |
| `useEffect()` | Synchronize with external systems |
| `useRef()` | Keep a persistent reference or mutable value that doesn't itself cause rendering |

For our theme switcher:

- `useState()` stores the theme.
- `useEffect()` can synchronize the state with `<html data-theme>`.
- `useRef()` is not necessary.

There is no rule that says every DOM-related operation requires `useRef()`.

<Cite refs={["turn502015search1","turn502015search3","turn502015search4"]}/>

---

# 3. Why is `createContext()` outside the function component?

This is another important React architecture question.

Look at our original code:

```jsx id="vw2exb"
import { createContext, useState } from "react";

// Create Context outside the component
export const ThemeContext = createContext(null);


// Create Provider component
export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("light");

  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}
```

Why do we create `ThemeContext` outside `ThemeProvider`?

There are three important reasons.

### 3.1 `createContext()` is not a Hook

Remember the distinction:

```jsx id="xu8yf4"
useState()
useEffect()
useContext()
useRef()
```

These are React Hooks.

But:

```jsx id="y75uon"
createContext()
```

is a React API for creating a Context object.

It does not need to be called inside a component.

React specifically recommends calling `createContext()` outside components. <Cite refs={["turn502015search2"]}/>

### 3.2 We want one stable Context object

Consider:

```jsx id="59fanr"
export const ThemeContext = createContext(null);
```

This creates our Context object once when the module is initialized.

We can import this same Context object into different files:

```jsx id="eozwuw"
import { ThemeContext } from "./ThemeContext";
```

The Provider and consumer are referencing the same object.

Think of `ThemeContext` as a common connection point between the Provider and consumers.

### 3.3 What happens if we put it inside the component?

Consider this incorrect architecture:

```jsx id="frbfqf"
function ThemeProvider({ children }) {

  const ThemeContext = createContext(null);

  const [theme, setTheme] = useState("light");

  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}
```

What's the problem?

Every time `ThemeProvider` renders again, `createContext()` gets called again, creating another Context object.

For example:

<box border radius="lg" padding={3} gap={2}>
  **First render**
  <box background="surface-secondary" radius="md" padding={2}>
    `ThemeContext A`
    <text color="secondary" size="xs">Context object created</text>
  </box>
  <icon name="arrow-down" color="secondary"/>
  **Next render**
  <box background="surface-secondary" radius="md" padding={2}>
    `ThemeContext B`
    <text color="secondary" size="xs">A different Context object created</text>
  </box>
  <badge color="danger">Unstable Context identity</badge>
  <text color="secondary" size="xs">The Context identity changes between renders, so consumers referring to the original Context cannot reliably match the newly created Provider.</text>
</box>

There is also a practical issue: a separately imported `ThemeContext` cannot refer to a variable that exists only inside the `ThemeProvider` function.

### The correct mental model

Keep the Context object at the module level:

```jsx id="ml1dbp"
export const ThemeContext = createContext(null);
```

Keep the actual state inside the Provider:

```jsx id="gvewdh"
export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("light");

  // ...
}
```

These are two different responsibilities.

| Context object | Provider component |
|---|---|
| Created with `createContext()` | Created by you as a React component |
| Identifies the Context | Provides the Context value |
| Usually declared outside components | Contains Hooks such as `useState()` |
| Does not own changing state | Can own changing state |

---

# 4. Will Context be available to all child components if I use `useTheme()` in a common layout?

**Yes, provided the common layout and its children are inside the `ThemeProvider`.**

This is particularly useful for your Nilus Kitchen dashboard.

Let's understand the component structure.

### 4.1 Imagine this application architecture

```text id="bhca5q"
ThemeProvider
    |
    AppLayout
       |
       ├── Navbar
       |
       ├── Sidebar
       |
       └── Main Content
               |
               ├── Overview
               |
               ├── Orders
               |
               └── Customers
```

Suppose `AppLayout` is your common layout component.

You can call `useTheme()` inside it:

`AppLayout.jsx`

```jsx id="udbgwn"
import useTheme from "../hooks/useTheme";
import Navbar from "./Navbar";
import Sidebar from "./Sidebar";

function AppLayout() {
  const { theme } = useTheme();

  return (
    <div className="app-shell" data-theme={theme}>

      <Navbar />

      <Sidebar />

      <main>
        {/* Page content */}
      </main>

    </div>
  );
}

export default AppLayout;
```

Here:

```jsx id="dwommf"
const { theme } = useTheme();
```

allows the layout itself to access the shared theme.

And:

```jsx id="gzwghu"
<div className="app-shell" data-theme={theme}>
```

applies that theme to the entire layout and its descendants.

But what about Navbar, Sidebar, Orders, Customers, and other components?

They can also call:

```jsx id="zgs18g"
const { theme, toggleTheme } = useTheme();
```

They will receive the same shared Context value.

Why?

Because the `ThemeProvider` is above them in the component tree.

### 4.2 Where should ThemeProvider be placed?

For this architecture, I recommend wrapping your common layout with the Provider at the application entry point.

`main.jsx`

```jsx id="ems6sa"
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";

import App from "./App";
import { ThemeProvider } from "./context/ThemeContext";

import "./index.css";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <ThemeProvider>
      <App />
    </ThemeProvider>
  </StrictMode>
);
```

Then your `App` can render the common layout:

```jsx id="wsjt2q"
import AppLayout from "./components/AppLayout";

function App() {
  return (
    <AppLayout>
      {/* Your application pages or routes */}
    </AppLayout>
  );
}

export default App;
```

In this structure:

- `ThemeProvider` supplies the theme.
- `AppLayout` consumes the theme.
- Navbar and Sidebar can consume the theme.
- All components rendered inside the layout can consume the theme.
- All nested route pages can consume the theme, too.

### 4.3 One important distinction: Layout versus Provider

There is something you must be careful about.

Calling `useTheme()` in a layout does not make that layout a Context Provider.

`useTheme()` is a consumer of Context, not a Provider.

For example, consider this:

```jsx id="57m7gl"
function AppLayout({ children }) {

  const { theme } = useTheme();

  return (
    <ThemeProvider>
      <div>{children}</div>
    </ThemeProvider>
  );
}
```

This is problematic when there is no other `ThemeProvider` above `AppLayout`.

Why?

1. React starts rendering `AppLayout`.
2. `AppLayout` calls `useTheme()`.
3. `useTheme()` searches for a Provider above `AppLayout`.
4. It cannot find one.
5. Your custom Hook throws its missing-Provider error.
6. The Provider returned later by `AppLayout` cannot provide a value to `AppLayout` itself.

**A component cannot consume a Provider that it returns below itself.**

The Provider must be an ancestor of the component consuming it.

React's `useContext()` searches upward through the component tree for the closest matching Provider. <Cite refs={["turn502015search0","turn502015search2"]}/>

Remember this:

<box border radius="lg" padding={3} gap={2}>
  <badge color="success">Correct</badge>
  ```jsx
  <ThemeProvider>
    <AppLayout>
      <App />
    </AppLayout>
  </ThemeProvider>
  ```
  <divider color="subtle"/>
  <badge color="danger">Incorrect for AppLayout's own useTheme()</badge>
  ```jsx
  <AppLayout>
    <ThemeProvider>
      <App />
    </ThemeProvider>
  </AppLayout>
  ```
</box>

In the second example, `App` can access the Context, but `AppLayout` cannot access that inner Provider's value.

---

# 5. Why do we need the ternary operator in the button text?

Let's revisit your question:

> Isn't this option already given in the toggleTheme function?

You are referring to these two pieces:

**Inside ThemeProvider:**

```jsx id="v48irw"
function toggleTheme() {
  setTheme((currentTheme) =>
    currentTheme === "light" ? "dark" : "light"
  );
}
```

**Inside Navbar:**

```jsx id="hqbf5j"
<button onClick={toggleTheme}>
  Switch to {theme === "light" ? "dark" : "light"} mode
</button>
```

You noticed that both contain:

```jsx id="pufg8w"
theme === "light" ? "dark" : "light"
```

Why repeat the condition?

Because these two pieces have different responsibilities.

### 5.1 Understand the responsibility of toggleTheme()

```jsx id="4w9m8a"
function toggleTheme() {
  setTheme((currentTheme) =>
    currentTheme === "light" ? "dark" : "light"
  );
}
```

This function determines **what should happen to the theme state when the user clicks the button**.

It handles the state update.

For example:

| Current state | New state |
|---|---|
| `light` | `dark` |
| `dark` | `light` |

It does not determine what text should appear on the button.

### 5.2 Understand the responsibility of the ternary inside JSX

```jsx id="aw1peb"
Switch to {theme === "light" ? "dark" : "light"} mode
```

This is not changing the state.

It is determining **what text should appear on the button**.

Let's examine the two situations.

<grid columns={2} gap={2}>
  <grid-item>
    <box border radius="lg" padding={3} gap={2}>
      <badge color="warning">Current theme: light</badge>
      <title size="xl">Light mode</title>
      <box background="surface-secondary" padding={2} radius="md" align="center">
        **Switch to dark mode**
      </box>
      <text color="secondary" size="xs">The button tells the user what will happen next.</text>
    </box>
  </grid-item>
  <grid-item>
    <box theme="dark" background="surface" border radius="lg" padding={3} gap={2}>
      <badge color="success">Current theme: dark</badge>
      <title size="xl">Dark mode</title>
      <box background="surface-secondary" padding={2} radius="md" align="center">
        **Switch to light mode**
      </box>
      <text color="secondary" size="xs">The button label changes after the state update.</text>
    </box>
  </grid-item>
</grid>

The ternary operator is simply checking the current state to display the opposite theme's name.

### 5.3 What happens when the user clicks?

Let's follow the sequence:

**Initial state:**

```js id="0yg4m7"
theme = "light";
```

The JSX expression evaluates to:

```jsx id="gk4763"
Switch to dark mode
```

The user clicks the button.

```jsx id="pes6se"
onClick={toggleTheme}
```

The toggle function updates the state:

```js id="2ny37o"
theme = "dark";
```

React renders the updated component again.

Now the ternary expression is evaluated again:

```jsx id="afevo4"
theme === "light" ? "dark" : "light"
```

Because the theme is now `"dark"`, it returns `"light"`.

The button displays:

```jsx id="qrfxd4"
Switch to light mode
```

Notice that the ternary is evaluated again because React renders the component with the new state.

**The ternary controls the displayed text. The toggle function controls the state update.**

### 5.4 Can we remove the ternary?

Yes! Absolutely.

Suppose you don't need the button to tell the user which theme will be applied next.

You can simplify the Navbar:

```jsx id="eevkkk"
import useTheme from "../hooks/useTheme";

function Navbar() {

  const { theme, toggleTheme } = useTheme();

  return (
    <nav>
      <h2>Nilus Kitchen</h2>

      <p>Current theme: {theme}</p>

      <button onClick={toggleTheme}>
        Toggle theme
      </button>
    </nav>
  );
}

export default Navbar;
```

Now:

- `theme` displays the current theme.
- `toggleTheme` changes the theme.
- `"Toggle theme"` is static text.
- No ternary operator is required.

<badge color="success">My recommendation</badge>

For your learning stage, start with this simplified version. Once the state-management concept is completely clear, use dynamic labels when you want to improve the user experience.

---

## 6. Final comparison: What belongs where?

Let's bring all four questions together.

| Code / API | Responsibility | Where it belongs |
|---|---|---|
| `createContext(null)` | Creates the Context object | Outside components |
| `useState()` | Owns the theme state | ThemeProvider |
| `toggleTheme()` | Changes the theme state | ThemeProvider |
| `useEffect()` | Synchronizes state with the external HTML root | Provider or another appropriate component |
| `useRef()` | Keeps a reference to a DOM element/value | Only when a reference is actually needed |
| `useContext()` | Reads the Context value | Custom Hook |
| `useTheme()` | Simplifies access to Context | Consumer components |
| `data-theme={theme}` | Applies theme as an HTML attribute declaratively | Common layout |
| Ternary operator in JSX | Determines the displayed button text | Navbar |

### The architecture I recommend you understand and use

<box border radius="lg" padding={3} gap={2}>
  <box background="surface-secondary" radius="md" padding={3} align="center">
    **ThemeContext.jsx**
    <text color="secondary" size="xs">createContext + ThemeProvider + useState</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="success" size="lg"/>
    <text color="secondary" size="xs">Wrap the application</text>
  </box>
  <box background="surface-secondary" radius="md" padding={3} align="center">
    **AppLayout.jsx**
    <text color="secondary" size="xs">Consumes useTheme() and applies data-theme</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="success" size="lg"/>
  </box>
  <grid columns={2} gap={2}>
    <grid-item>
      <box border radius="md" padding={2} align="center">
        **Navbar**
        <text color="secondary" size="xs">Uses useTheme()</text>
      </box>
    </grid-item>
    <grid-item>
      <box border radius="md" padding={2} align="center">
        **Sidebar**
        <text color="secondary" size="xs">Uses useTheme()</text>
      </box>
    </grid-item>
    <grid-item span={2}>
      <box border radius="md" padding={2} align="center">
        **Dashboard / Orders / Customers**
        <text color="secondary" size="xs">All can use the same Context</text>
      </box>
    </grid-item>
  </grid>
</box>

The official React references worth keeping for this lesson:

- <Link ref="turn502015search2" title="createContext — React documentation"/>
- <Link ref="turn502015search0" title="useContext — React documentation"/>
- <Link ref="turn502015search3" title="useEffect — React documentation"/>
- <Link ref="turn502015search1" title="useRef — React documentation"/>

**The central lesson:** Don't choose a Hook just because it can perform an operation. Choose it because its responsibility matches the problem you're solving. That is how you develop good React architecture rather than simply learning React syntax.

---

## User

# Selected text:

## Selection 1
The CSS custom properties defined on .app-shell are inherited by its descendants.
Two approaches compared
Approach A
Global HTML root
useEffect()

Updates <html data-theme="..."> directly.

Useful when the entire document, including global page styling, must follow the theme.


Approach B
React declarative
JSX attribute

Updates <div data-theme={theme}>.

Useful when the application shell is the theme boundary.



My recommendation: For a dashboard such as Nilus Kitchen, I would seriously consider the second approach: put data-theme={theme} on the main application wrapper in your common layout.

It avoids manually manipulating the DOM and keeps the theme attribute synchronized through React rendering.

One limitation: if you use the wrapper approach, CSS selectors such as :root[data-theme="dark"] must be changed to .app-shell[data-theme="dark"]. Also, the wrapper must cover the whole area you want themed, including its background.

The first approach remains perfectly valid when you specifically want to modify the document's <html> element.

## My request:
I didnt understand this approach. why preferable for my project? how to choose?
explain as mentor all the terminology from start techincal basics based on react for a beginner who is learning react.

## Assistant

Let's slow this down and understand what is actually happening. Your confusion is understandable because we are connecting three different technologies:

1. **React** — manages the theme state.
2. **HTML / DOM** — provides elements on which the theme attribute can be placed.
3. **CSS** — decides how those elements should look based on the theme.

The two approaches are simply two different ways of connecting these three things.

My recommendation for Nilus Kitchen is to use the React JSX approach, but let's understand why rather than just accepting that recommendation.

# 1. First, understand what we are trying to achieve

Imagine your Nilus Kitchen dashboard is currently in light mode.

You have:

- Navbar
- Sidebar
- Dashboard
- Orders page
- Customers page
- Forms, buttons, cards, modals, etc.

You want all of them to change appearance when the user selects dark mode.

For example:

<grid columns={2} gap={2}>
  <grid-item>
    <box border radius="lg" padding={2} background="#F0E9DA" theme="light" gap={2}>
      <title color="#252525" size="md">Light mode</title>
      <box background="#FFFFFF" radius="md" padding={2} gap={2}>
        <text color="#292929" weight="semibold" size="sm">Dashboard</text>
        <text color="#555555" size="xs">Total orders</text>
        <title color="#292929" size="2xl" tabularNums>128</title>
      </box>
      <box background="#FFFFFF" radius="md" padding={2}>
        <text color="#292929" size="sm">Manage orders</text>
      </box>
    </box>
  </grid-item>
  <grid-item>
    <box border radius="lg" padding={2} background="#1E1E1E" theme="dark" gap={2}>
      <title color="#FFFFFF" size="md">Dark mode</title>
      <box background="#2A2A2A" radius="md" padding={2} gap={2}>
        <text color="#FFFFFF" weight="semibold" size="sm">Dashboard</text>
        <text color="#C5C5C5" size="xs">Total orders</text>
        <title color="#FFFFFF" size="2xl" tabularNums>128</title>
      </box>
      <box background="#2A2A2A" radius="md" padding={2}>
        <text color="#FFFFFF" size="sm">Manage orders</text>
      </box>
    </box>
  </grid-item>
</grid>

The important question is:

**Where should we place the information that tells CSS which theme is currently active?**

We could place it on the HTML document's root element or on a React-rendered element that wraps our application.

That is the difference between Approach A and Approach B.

---

# 2. Understand the HTML structure of a React application first

Since you are using Vite, let's look at a simplified version of your project's HTML structure.

Your `index.html` contains something like:

```html id="qtgue1"
<!doctype html>
<html lang="en">

  <head>
    <title>Nilus Kitchen</title>
  </head>

  <body>

    <div id="root"></div>

    <script type="module" src="/src/main.jsx"></script>

  </body>

</html>
```

There are three important elements here:

| Element | Meaning |
|---|---|
| `<html>` | Root element of the entire HTML document |
| `<body>` | Contains the visible document content |
| `<div id="root">` | The HTML element where React mounts your application |

### What does React mounting mean?

Mounting means React connects a component tree to a DOM location so that the application can appear in the browser.

For example, in `main.jsx`:

```jsx id="yxkllf"
createRoot(document.getElementById("root")).render(
  <App />
);
```

Let's break it down:

- `document.getElementById("root")` finds the HTML element with `id="root"`.
- `createRoot()` creates a React root associated with that DOM element.
- `.render()` tells React to render the supplied React component tree there.

So, conceptually, your HTML becomes:

```html id="bbzphs"
<html lang="en">

  <body>

    <div id="root">
      <!-- React renders your application here -->
    </div>

  </body>

</html>
```

Inside that `root` element, React controls the application UI.

This gives us an important distinction:

**The `<html>` element is outside your normal React component tree. The elements rendered by your React components are inside that tree.**

This is why our two approaches are different.

---

# 3. Approach A — Apply the theme to the HTML root element

First, let's understand what we mean by the HTML root.

Consider:

```html id="9tta6r"
<html lang="en">
```

This is the top-level HTML element.

In CSS, we can select it using:

```css id="ilz2qa"
:root {
  /* CSS declarations */
}
```

### What is `:root`?

`:root` is a CSS pseudo-class selector that selects the root element of the document.

In an HTML document, it selects the `<html>` element.

It is commonly used to define global CSS custom properties.

For example:

```css id="cm6xs8"
:root {
  --background: #F0E9DA;
  --surface: #FFFFFF;
  --text: #222222;
}
```

### What are CSS custom properties?

You have previously used CSS variables such as:

```css id="cm6xs8"
--background: #F0E9DA;
```

These are technically called **CSS custom properties**.

They are custom values that you define yourself and reuse throughout your stylesheet.

You access them using the `var()` function:

```css id="3yrcl5"
body {
  background-color: var(--background);
  color: var(--text);
}
```

Why define them?

Imagine your application has 30 different components that use the same background color.

Without custom properties, you might write the same color repeatedly.

With custom properties, you define it once and reuse it.

For example:

```css id="an3h5g"
:root {
  --background: #F0E9DA;
  --surface: #FFFFFF;
  --text: #222222;
  --primary: #7B5438;
}

body {
  background-color: var(--background);
  color: var(--text);
}

.card {
  background-color: var(--surface);
}

button {
  background-color: var(--primary);
}
```

Now imagine changing the entire application to dark mode.

We only need to change the custom property values.

### How does Approach A work?

Our React state is:

```jsx id="c07fd8"
const [theme, setTheme] = useState("light");
```

We then use `useEffect()`:

```jsx id="fevyqb"
useEffect(() => {
  document.documentElement.setAttribute("data-theme", theme);
}, [theme]);
```

When `theme` changes, the browser's root HTML element receives the new attribute.

For example:

<box border radius="lg" padding={3} gap={2}>
  **Before changing the theme**
  ```html
  <html data-theme="light">
  ```
  <divider color="subtle"/>
  **After changing the theme**
  ```html
  <html data-theme="dark">
  ```
</box>

Now we can write CSS that responds to that attribute:

```css id="iwxohh"
:root[data-theme="light"] {
  --background: #F0E9DA;
  --surface: #FFFFFF;
  --text: #222222;
}

:root[data-theme="dark"] {
  --background: #1E1E1E;
  --surface: #2A2A2A;
  --text: #FFFFFF;
}
```

What does this selector mean?

```css id="a6vsjp"
:root[data-theme="dark"]
```

Break it down:

- `:root` selects the HTML root element.
- `[data-theme="dark"]` selects an element that has the `data-theme` attribute with the value `"dark"`.

Together, they mean:

"Apply these CSS declarations when the root HTML element has `data-theme="dark"`."

Now your other styles can use:

```css id="s15p73"
body {
  background-color: var(--background);
  color: var(--text);
}

.card {
  background-color: var(--surface);
}
```

Because the CSS custom properties are defined on the root element, they are available to its descendants through CSS inheritance. <Cite refs={["turn483208search0","turn483208search3"]}/>

### Visualize Approach A

<box border radius="lg" padding={3} gap={2}>
  <box background="surface-secondary" radius="md" padding={3} gap={1} align="center">
    **HTML ROOT**
    <badge color="success">data-theme="dark"</badge>
    <text color="secondary" size="xs">CSS variables defined here</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="success" size="lg"/>
    <text color="secondary" size="xs">CSS custom properties inherit down the HTML tree</text>
  </box>
  <box border radius="md" padding={2} gap={2}>
    **BODY**
    <box background="surface-secondary" radius="md" padding={2}>
      **React #root**
      <box background="surface" border radius="md" padding={2} gap={2}>
        **Navbar**
        **Sidebar**
        **Dashboard**
        **Orders**
      </box>
    </box>
  </box>
</box>

Notice that the theme is defined at the HTML root level.

Therefore, the scope of the theme is the entire document, not just the React dashboard.

### When is this approach useful?

Consider using Approach A when:

- You want the whole document to follow the selected theme.
- The page background outside the React application must also change.
- You have global HTML and body styling.
- You have application elements rendered outside your main React wrapper.
- You want global theme variables available throughout the document.

This is a perfectly valid professional approach. React's `useEffect()` is specifically intended for synchronization with external systems, including browser APIs and the DOM. <Cite refs={["turn483208search2","turn483208search7"]}/>

---

# 4. Approach B — Apply the theme to a React-rendered wrapper

Now let's understand the alternative.

Instead of modifying the HTML root element, we can use a normal HTML element rendered by React.

For example:

```jsx id="rd91jt"
function AppLayout() {
  return (
    <div className="app-shell" data-theme="dark">

      <Navbar />

      <Sidebar />

      <Dashboard />

    </div>
  );
}
```

Here:

```jsx id="hebzfj"
<div className="app-shell" data-theme="dark">
```

is an ordinary HTML `div` rendered through JSX.

### What is a wrapper?

A wrapper is a parent element that surrounds other elements.

For example:

```jsx id="6b23dj"
<div className="app-shell">

  <Navbar />

  <Sidebar />

  <Dashboard />

</div>
```

The `app-shell` div wraps all three components.

In a dashboard, this wrapper can represent the main application area.

But we don't want to hardcode `"dark"`.

We want React to supply the current theme dynamically.

So we connect it to our Context:

```jsx id="irg3o9"
import useTheme from "../hooks/useTheme";

function AppLayout() {

  const { theme } = useTheme();

  return (
    <div className="app-shell" data-theme={theme}>

      <Navbar />

      <Sidebar />

      <Dashboard />

    </div>
  );
}

export default AppLayout;
```

Look carefully at this line:

```jsx id="hb9si0"
data-theme={theme}
```

This is the important part.

### What is JSX doing here?

JSX allows us to write HTML-like markup inside JavaScript.

In JSX, curly braces `{}` allow us to use JavaScript expressions.

For example:

```jsx id="q6bnfl"
const theme = "dark";

return (
  <div data-theme={theme}>
    Dashboard
  </div>
);
```

React renders the element with the corresponding HTML attribute:

```html id="tzofu4"
<div class="app-shell" data-theme="dark">
  Dashboard
</div>
```

When the React state changes to `"light"`, React updates the rendered attribute accordingly.

We do not need to manually modify the DOM with `setAttribute()` or synchronize it with an Effect.

This is an example of **declarative programming**.

### What does declarative mean?

Declarative programming means describing the result you want rather than manually specifying every operation needed to produce that result.

Compare:

**Imperative approach:**

```jsx id="hz6c89"
useEffect(() => {
  document.documentElement.setAttribute("data-theme", theme);
}, [theme]);
```

Here we explicitly tell the browser what operation to perform.

"Find this element and change this attribute."

**Declarative approach:**

```jsx id="oum8u4"
<div data-theme={theme}>
```

Here we tell React:

"This element's `data-theme` attribute should always reflect the current `theme` value."

React takes care of updating its rendered DOM when the value changes.

This is a central idea in React development.

React's rendering model describes the desired UI, and React updates the DOM to match it. <Cite refs={["turn483208search7","turn483208search10"]}/>

---

# 5. Now the important part: Why do CSS variables work inside this wrapper?

You previously had something like:

```css id="rwrvkr"
:root[data-theme="light"] {
  --background: #F0E9DA;
  --surface: #FFFFFF;
  --text: #222222;
}
```

For Approach B, we change the selector:

```css id="9rjh5m"
.app-shell[data-theme="light"] {
  --background: #F0E9DA;
  --surface: #FFFFFF;
  --text: #222222;
}

.app-shell[data-theme="dark"] {
  --background: #1E1E1E;
  --surface: #2A2A2A;
  --text: #FFFFFF;
}
```

Why does this work?

Because of an important CSS concept called **inheritance**.

### 5.1 What is CSS inheritance?

Inheritance means certain CSS values can pass from a parent element to its descendants.

For example:

```html id="f9nqxg"
<div class="parent">
  <p>Hello</p>
</div>
```

CSS:

```css id="vxcomt"
.parent {
  color: red;
}
```

The paragraph normally displays red text because the `color` property is inherited.

CSS custom properties beginning with `--` also inherit by default.

For example:

```css id="ii2w9i"
.parent {
  --main-color: red;
}
```

You can access that custom property from a child:

```css id="9sy4t8"
.child {
  color: var(--main-color);
}
```

The child can use the value defined on its parent.

This is what happens with our theme wrapper. <Cite refs={["turn483208search0","turn483208search3"]}/>

### 5.2 Visual example

Imagine this component structure:

```text id="7ay288"
AppLayout
  |
  div.app-shell
     |
     ├── Navbar
     |
     ├── Sidebar
     |
     └── Dashboard
           |
           ├── OrderCard
           |
           └── CustomerCard
```

Our wrapper has:

```html id="8jptki"
<div class="app-shell" data-theme="dark">
```

The CSS has:

```css id="4vp2vr"
.app-shell[data-theme="dark"] {
  --background: #1E1E1E;
  --surface: #2A2A2A;
  --text: #FFFFFF;
}
```

Now inside the descendants:

```css id="3r5fqz"
.dashboard {
  background-color: var(--background);
  color: var(--text);
}

.order-card {
  background-color: var(--surface);
  color: var(--text);
}
```

The dashboard and order card don't need to declare their own theme values.

They can use the custom properties inherited from the parent wrapper.

<box border radius="lg" padding={3} gap={2}>
  <box background="#1E1E1E" padding={3} radius="md" gap={2}>
    <row justify="between" align="center">
      <text color="#FFFFFF" weight="semibold">app-shell</text>
      <badge color="success">Dark theme</badge>
    </row>
    <text color="#FFFFFF" size="xs">--background: #1E1E1E</text>
    <text color="#FFFFFF" size="xs">--surface: #2A2A2A</text>
    <text color="#FFFFFF" size="xs">--text: #FFFFFF</text>
    <grid columns={2} gap={2}>
      <grid-item>
        <box background="#2A2A2A" radius="md" padding={2}>
          <text color="#FFFFFF" size="sm" weight="medium">Navbar</text>
          <text color="#FFFFFF" size="xs">Inherits variables</text>
        </box>
      </grid-item>
      <grid-item>
        <box background="#2A2A2A" radius="md" padding={2}>
          <text color="#FFFFFF" size="sm" weight="medium">Sidebar</text>
          <text color="#FFFFFF" size="xs">Inherits variables</text>
        </box>
      </grid-item>
      <grid-item span={2}>
        <box background="#2A2A2A" radius="md" padding={2}>
          <text color="#FFFFFF" size="sm" weight="medium">Dashboard</text>
          <text color="#FFFFFF" size="xs">Inherits variables</text>
          <box background="#3A3A3A" radius="md" padding={2}>
            <text color="#FFFFFF" size="sm">Order Card</text>
          </box>
        </box>
      </grid-item>
    </grid>
  </box>
  <caption>One theme boundary supplies the CSS custom properties to its nested elements.</caption>
</box>

One technical detail: custom properties inherit, but not every CSS property does. For example, `background-color` is not inherited automatically. That's why we explicitly apply `background-color: var(--background)` to the shell itself, as well as to other elements where needed.

---

# 6. Now let's compare the actual differences

| Question | Approach A | Approach B |
|---|---|---|
| Where is `data-theme`? | HTML `<html>` | React-rendered wrapper |
| How is it updated? | `useEffect()` and DOM method | JSX attribute |
| Does it require an Effect? | Yes, for this implementation | No |
| CSS selector | `:root[data-theme="dark"]` | `.app-shell[data-theme="dark"]` |
| Theme scope | Entire HTML document | Wrapper and its DOM descendants |
| Can descendants use CSS variables? | Yes | Yes |
| Is it professionally valid? | Yes | Yes |

The biggest difference is the **scope of the theme**.

And this brings us to the most important question.

---

# 7. Which approach should you choose for Nilus Kitchen?

Let's consider your actual project.

You are developing a dashboard application with:

- Navbar
- Sidebar
- Overview
- Orders
- Customers
- Food categories
- Food items
- Forms and modals
- Authentication pages

Your theme should probably apply consistently throughout the dashboard.

I would recommend Approach B as the starting point.

But there's a reason for that recommendation.

### 7.1 Your dashboard has a natural application boundary

Consider the structure:

```text id="eqazxj"
Nilus Kitchen Application
    |
    └── App Shell
          |
          ├── Navbar
          |
          ├── Sidebar
          |
          └── Main Content
                 |
                 ├── Overview
                 ├── Orders
                 ├── Customers
                 └── Food Management
```

The `App Shell` is a natural boundary because it represents the entire dashboard UI.

We can put the theme attribute on this single wrapper.

When the theme changes, all the dashboard components inside it can use the new CSS variables.

We don't have to manually change individual component colors.

### 7.2 Your project uses reusable components

Suppose you create a reusable component:

```jsx id="glz7f1"
function Card({ children }) {
  return (
    <div className="card">
      {children}
    </div>
  );
}

export default Card;
```

CSS:

```css id="gsnlqg"
.card {
  background-color: var(--surface);
  color: var(--text);
  border-radius: 12px;
  padding: 16px;
}
```

Notice that the Card component has no knowledge of whether the current theme is light or dark.

It simply uses:

```css id="w9hy1t"
var(--surface)
var(--text)
```

The wrapper supplies those values.

This is good component architecture because your reusable Card component does not need to implement its own theme-switching logic.

### 7.3 Your project has multiple theme variations

You have also been planning light, dark, soothing, accessible, and system-based theme options.

The same wrapper approach supports those themes.

For example:

```css id="5wwmjl"
.app-shell[data-theme="light"] {
  --background: #F0E9DA;
  --surface: #FFFFFF;
  --text: #222222;
}

.app-shell[data-theme="dark"] {
  --background: #1E1E1E;
  --surface: #2A2A2A;
  --text: #FFFFFF;
}

.app-shell[data-theme="soothing"] {
  --background: #E8E9DF;
  --surface: #F7F7EF;
  --text: #30352E;
}

.app-shell[data-theme="accessible"] {
  --background: #FFFFFF;
  --surface: #FFFFFF;
  --text: #000000;
}
```

These colors are illustrative; the final accessible palette should be checked for contrast against the relevant accessibility requirements.

Your React state only needs to hold the currently selected theme:

```js id="jlq95t"
theme = "soothing";
```

React renders:

```html id="enkubc"
<div class="app-shell" data-theme="soothing">
```

And CSS selects the matching theme.

You don't have to change the implementation of every component.

<text color="secondary" size="xs">The theme names and your existing palette choices are part of the Nilus Kitchen design plan. <MemoryCite /></text>

---

# 8. When would I choose Approach A instead?

Approach B is not always better.

Let's consider some real situations.

| Situation | My recommendation |
|---|---|
| Dashboard occupies the entire React application area | Approach B |
| Only a particular dashboard section should have a theme | Approach B |
| Entire HTML page, including areas outside React, must change | Approach A |
| Global page background and document-level styling must follow the theme | Approach A |
| Elements rendered outside the app wrapper need the theme | Often Approach A |
| You want React to declaratively control a wrapper's theme attribute | Approach B |

There is one slightly more advanced situation worth knowing.

### What about modals, dropdowns, and portals?

In React, a portal allows a component to render its HTML somewhere else in the DOM, outside its normal DOM parent.

For example, a modal may be rendered directly inside:

```html id="dodi7j"
<body>
  <div id="root">
    <!-- React application -->
  </div>

  <div id="modal-root">
    <!-- Modal -->
  </div>
</body>
```

Even if the modal component is logically inside your React component tree, it is physically outside the `.app-shell` element.

This creates an interesting distinction:

- React Context follows the React component tree.
- CSS custom-property inheritance follows the actual DOM tree.

Therefore, the modal could still access `useTheme()` but might not inherit CSS variables defined only on `.app-shell`.

For a larger dashboard with portal-based modals, tooltips, or overlays, a theme attribute on `<html>` can sometimes be the simpler global solution.

This is one reason professionals choose based on application architecture rather than following one universal rule.

---

# 9. Let's implement the approach I recommend

For your current learning project, I recommend this arrangement.

## Step 1. Keep ThemeProvider at the top level

`main.jsx`

```jsx id="ks04pu"
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";

import App from "./App";
import { ThemeProvider } from "./context/ThemeContext";

import "./index.css";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <ThemeProvider>
      <App />
    </ThemeProvider>
  </StrictMode>
);
```

Why?

Because all components inside `App` need access to the shared Context.

## Step 2. Use the theme in your AppLayout

`AppLayout.jsx`

```jsx id="hf6j4f"
import useTheme from "../hooks/useTheme";

import Navbar from "./Navbar";
import Sidebar from "./Sidebar";

function AppLayout({ children }) {

  const { theme } = useTheme();

  return (
    <div className="app-shell" data-theme={theme}>

      <Navbar />

      <div className="app-content">

        <Sidebar />

        <main>
          {children}
        </main>

      </div>

    </div>
  );
}

export default AppLayout;
```

Notice that we don't use `useEffect()` here.

We simply tell React what the attribute should be:

```jsx id="brkizk"
data-theme={theme}
```

## Step 3. Define the themes in CSS

`index.css`

```css id="yajn4r"
/* Common application styles */

body {
  margin: 0;
}

.app-shell {
  min-height: 100vh;
  background-color: var(--background);
  color: var(--text);
}


/* Light theme */

.app-shell[data-theme="light"] {
  --background: #F0E9DA;
  --surface: #FFFFFF;
  --text: #222222;
}


/* Dark theme */

.app-shell[data-theme="dark"] {
  --background: #1E1E1E;
  --surface: #2A2A2A;
  --text: #FFFFFF;
}
```

Notice:

```css id="5j0s41"
.app-shell {
  min-height: 100vh;
}
```

### What is `vh`?

`vh` means viewport height.

The viewport is the visible browser window area.

`100vh` means 100% of the viewport height.

We use `min-height: 100vh` so the wrapper covers at least the full visible browser height, even if the page content is short.

And:

```css id="1axbcm"
background-color: var(--background);
```

ensures that the wrapper itself gets the selected background color.

We also reset the body's default margin so we don't accidentally leave unthemed gaps around the application.

## Step 4. Use your custom Hook in Navbar

```jsx id="dccpe7"
import useTheme from "../hooks/useTheme";

function Navbar() {

  const { theme, toggleTheme } = useTheme();

  return (
    <nav>
      <h2>Nilus Kitchen</h2>

      <p>Current theme: {theme}</p>

      <button onClick={toggleTheme}>
        Toggle theme
      </button>
    </nav>
  );
}

export default Navbar;
```

The Navbar changes the shared state.

The AppLayout receives the updated theme and renders a new `data-theme` attribute.

CSS detects the attribute and applies the matching colors.

That's the complete connection.

**Important architectural note:** This example assumes `AppLayout` wraps the dashboard pages. If your login page is outside this layout and must also follow the selected theme, place the wrapper higher up in `App`, around your route tree, instead. The `ThemeProvider` should remain above whichever component calls `useTheme()`.

---

# 10. How to decide independently in future projects

I want you to develop the habit of asking these questions before choosing an implementation.

<box border radius="lg" padding={3} gap={3}>
  <title size="lg">Theme implementation decision guide</title>
  **Question 1: What exactly needs to change appearance?**
  <text color="secondary" size="sm">The entire HTML document, or only your React application?</text>
  <divider color="subtle"/>
  **Question 2: Where is the natural boundary of that area?**
  <text color="secondary" size="sm">Can one common wrapper contain all elements that should receive the theme?</text>
  <divider color="subtle"/>
  **Question 3: Are there elements outside that wrapper?**
  <text color="secondary" size="sm">Consider modals, portals, global overlays, document background and other independently rendered elements.</text>
  <divider color="subtle"/>
  **Question 4: Which method matches that boundary?**
  <grid columns={2} gap={2}>
    <grid-item>
      <box background="surface-secondary" radius="md" padding={2}>
        **App boundary**

        <badge color="success">Approach B</badge>
        <text size="xs" color="secondary">JSX attribute on an application wrapper.</text>
      </box>
    </grid-item>
    <grid-item>
      <box background="surface-secondary" radius="md" padding={2}>
        **Document boundary**

        <badge color="success">Approach A</badge>
        <text size="xs" color="secondary">Attribute on the HTML root.</text>
      </box>
    </grid-item>
  </grid>
</box>

## 11. Check your understanding

Try these three questions. They will tell me whether the difference between the approaches is clear.

{@body const qs=[{q:"Your dashboard has Navbar, Sidebar and Orders inside one .app-shell div. You want all of them to use the same theme. Which approach is a natural fit?",o:["Approach A — HTML root","Approach B — React wrapper"],a:1,e:"The wrapper contains all the dashboard elements, so it can be the theme boundary."},{q:"You want the background of the entire HTML document, including areas outside the React root, to follow the theme. Which approach is more appropriate?",o:["Approach A — HTML root","Approach B — React wrapper"],a:0,e:"The HTML root is the ancestor of the entire document, so its inherited custom properties are available throughout the document."},{q:"In Approach B, where do Navbar and Dashboard get their CSS custom properties?",o:["They independently import the theme variables","They inherit them from .app-shell","React Context automatically converts them into CSS"],a:1,e:"CSS custom properties inherit through the DOM tree. React Context distributes JavaScript values; it does not itself create CSS variables."}]}
{@body const [answers,setAnswers]=DIL.useState({})}
{@body const [submitted,setSubmitted]=DIL.useState(false)}
<box border radius="lg" padding={3} gap={3}>
  {#each qs as q,i}
    <box gap={2}>
      **{i+1}. {q.q}**
      <radio-group direction="col" value={answers[i]===undefined?"":String(answers[i])} disabled={submitted} onChange={v=>setAnswers(a=>({...a,[i]:Number(v)}))}>
        {#each q.o as opt,j}
          <radio value={String(j)}>{opt}</radio>
        {/each}
      </radio-group>
      {#if submitted}
        <box background="surface-secondary" radius="md" padding={2} gap={1}>
          <row align="center" gap={2}>
            {#if answers[i]===q.a}
              <icon name="check-circle-filled" color="success"/>
              <text color="success" weight="medium" size="sm">Correct</text>
            {:else}
              <icon name="x-circle" color="danger"/>
              <text color="danger" weight="medium" size="sm">Correct answer: {q.o[q.a]}</text>
            {/if}
          </row>
          <text size="sm">{q.e}</text>
        </box>
      {/if}
    </box>
    {#if i!==qs.length-1}
      <divider color="subtle"/>
    {/if}
  {/each}
  {#if submitted}
    **Score: {qs.filter((q,i)=>answers[i]===q.a).length} / 3**
    <button block color="secondary" variant="outline" onClick={()=>{setAnswers({});setSubmitted(false);}}>Try again</button>
  {:else}
    <button block disabled={Object.keys(answers).length!==3} onClick={()=>setSubmitted(true)}>Check answers</button>
  {/if}
</box>

**The one concept I want you to take away from this lesson:**

Context API answers: "How does my application share the current theme value?"

The `data-theme` attribute answers: "Where does CSS know which theme to apply?"

CSS custom properties answer: "How do all the nested components get the appropriate colors?"

They are three separate responsibilities working together.

For Nilus Kitchen, start with a theme attribute on the highest common React wrapper that contains everything you want themed. Move it to the HTML root when your requirements genuinely extend beyond that wrapper.

**Useful references for further study:**

- <Link ref="turn483208search0" title="MDN — CSS custom properties and inheritance"/>
- <Link ref="turn483208search3" title="MDN — CSS inheritance"/>
- <Link ref="turn483208search2" title="React — useEffect"/>
- <Link ref="turn483208search7" title="React — Manipulating the DOM with Refs"/>

---

## User

Generate a markdown file of this whole conversation history keeping everything exactly the same.
