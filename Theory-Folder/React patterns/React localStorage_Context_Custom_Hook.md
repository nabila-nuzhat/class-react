# Conversation History

## User

explain as mentor all the terminology from start technical basics based on  **Save a selected theme in** `localStorage` + custom hook + context api for a beginner who is learning React, which is required for any kind of use.

## Assistant

# React Mentor Lesson: Saving a Selected Theme in `localStorage` + Custom Hook + Context API

Let's learn this from the technical foundations, not by memorizing code.

We will approach this as a real React development lesson. I want you to understand:

1. What problem we are solving.
2. Why React needs `useState`, `useEffect`, Context API, and custom Hooks.
3. What `localStorage` is and how it communicates with React.
4. How these technologies work together.
5. How to decide which file should contain which code.
6. How to build the complete functionality independently.
7. How to reuse the same concepts in authentication, user preferences, shopping carts, language settings, and other applications.

We will use your Nilus Kitchen theme system as our practical example.

---

# Part 1. First understand the problem

Imagine you have a React application with four themes:

- Light
- Dark
- Soothing
- Accessible

A user opens your application and selects Dark mode.

Your React application changes its appearance.

However, when the user refreshes the browser, the application returns to Light mode.

**Why does this happen?**

Because React state and browser storage are two different things.

Let's understand that distinction.

## 1.1 What is React state?

First, understand the terminology.

| Term | Meaning |
|---|---|
| State | Data that a component remembers and can update |
| Component | A reusable piece of UI in React |
| `useState` | A React Hook for creating and managing state |
| State variable | The variable holding the current state value |
| State setter | The function used to request a state update |

Example:

```jsx
import { useState } from "react";

function ThemeSwitcher() {
  const [theme, setTheme] = useState("light");

  return (
    <button onClick={() => setTheme("dark")}>
      Change Theme
    </button>
  );
}
```

Let's break this down.

```jsx
const [theme, setTheme] = useState("light");
```

There are three important elements.

**1. `useState("light")`**

- `useState` is a built-in React Hook.
- `"light"` is the initial state value.
- React remembers this value between renders.

**2. `theme`**

This is the state variable.

It represents the current selected theme.

Initially:

```js
theme = "light";
```

**3. `setTheme`**

This is the state setter function.

When you execute:

```js
setTheme("dark");
```

You ask React to update the state.

React then renders the component again using the updated value.

The important thing:

**React state belongs to the React application while it is running. It is not automatically permanent browser storage.**

When the page reloads, the component is initialized again.

Therefore, the state returns to its initial value unless you initialize it from somewhere persistent.

This brings us to `localStorage`.

---

# Part 2. What is localStorage?

<badge color="info">Browser fundamentals</badge>

## 2.1 Understanding browser storage

Your browser provides storage mechanisms that allow websites to save information.

For example:

- Selected theme
- Language preference
- Display preferences
- Recently viewed items
- Temporary application preferences

One of these mechanisms is called:

**Web Storage API**

The Web Storage API provides two storage mechanisms:

1. `localStorage`
2. `sessionStorage`

<box border radius="lg" gap={3} padding={3}>
  **Web Storage API**

  <box background="rgba(59,130,246,0.08)" radius="md" padding={3} gap={1}>
    **1. localStorage**

    Data remains available after refreshing or closing and reopening the browser, until it is explicitly removed or browser storage is cleared.
  </box>
  <box background="rgba(16,185,129,0.08)" radius="md" padding={3} gap={1}>
    **2. sessionStorage**

    Data remains available during the current browser tab's page session. It is generally removed when that tab or window session ends.
  </box>
</box>

For saving a user's selected theme, `localStorage` is generally appropriate.

## 2.2 Where does localStorage exist?

This is an important technical concept.

`localStorage` is a browser-provided object.

You can access it through JavaScript:

```js
window.localStorage
```

Or simply:

```js
localStorage
```

It is not:

- A React Hook.
- A React component.
- A JavaScript package you install using npm.
- A database such as MongoDB.
- A backend API.

It is a browser feature.

For example, you can open your browser's Developer Tools.

<AsyncImage query="Chrome DevTools Application tab Local Storage website key value browser storage screenshot" aspectRatio="16:9" width="100%" />

Navigate to:

`Developer Tools → Application → Storage → Local Storage`

You can inspect the information stored by your application.

## 2.3 How does localStorage store information?

It stores information as key-value pairs.

What is a key-value pair?

A key-value pair is a data structure consisting of:

- Key: identifies the stored information.
- Value: the information associated with that key.

Example:

| Key | Value |
|---|---|
| `nilus-theme` | `dark` |
| `language` | `en` |
| `sidebar-state` | `collapsed` |

Think of it as a small labelled storage cabinet.

The key identifies the drawer, and the value is what you put inside it.

For our application:

```text
Key: nilus-theme
Value: dark
```

This means the user's selected theme is Dark.

## 2.4 Important localStorage methods

There are four methods you should understand.

**Method 1: `setItem()`**

Purpose: Save information.

Syntax:

```js
localStorage.setItem(key, value);
```

Example:

```js
localStorage.setItem("nilus-theme", "dark");
```

This saves the selected theme.

**Method 2: `getItem()`**

Purpose: Retrieve saved information.

Syntax:

```js
localStorage.getItem(key);
```

Example:

```js
const savedTheme = localStorage.getItem("nilus-theme");

console.log(savedTheme);
```

Output:

```js
"dark"
```

If the key does not exist, it returns:

```js
null
```

Remember: `null` means there is currently no stored value for that key.

**Method 3: `removeItem()`**

Purpose: Remove a particular stored item.

```js
localStorage.removeItem("nilus-theme");
```

**Method 4: `clear()`**

Purpose: Remove all localStorage entries belonging to the current website's origin.

```js
localStorage.clear();
```

Be careful with `clear()`. It does not only remove your theme. It removes other localStorage information for that origin too.

## 2.5 Important: localStorage stores strings

This is particularly important for understanding JavaScript data types.

For example:

```js
localStorage.setItem("theme", "dark");
```

Works because `"dark"` is already a string.

But consider:

```js
const userSettings = {
  theme: "dark",
  language: "en"
};

localStorage.setItem("settings", userSettings);
```

This does not store the object in its original object format.

Instead, JavaScript converts it into a string representation.

For structured data, use:

**`JSON.stringify()`**

```js
localStorage.setItem(
  "settings",
  JSON.stringify(userSettings)
);
```

To retrieve the object:

**`JSON.parse()`**

```js
const savedSettings = JSON.parse(
  localStorage.getItem("settings")
);
```

| JavaScript concept | Purpose |
|---|---|
| `JSON.stringify()` | Converts a JavaScript value into JSON text |
| `JSON.parse()` | Converts valid JSON text back into a JavaScript value |

For our theme project, we don't need JSON because we are saving only one string:

```js
"dark"
```

---

# Part 3. Why isn't localStorage enough?

Now comes the most important architectural question.

If localStorage can save the theme, why do we need React state?

Consider:

```js
localStorage.setItem("theme", "dark");
```

This saves `"dark"` in browser storage.

But does it automatically tell React to update the UI?

**No.**

localStorage and React state do not automatically synchronize.

They have separate responsibilities.

<box border radius="lg" padding={3} gap={2}>
  **React state**

  <badge color="success">UI management</badge>

  - Holds the current theme while React runs.
  - React components read the current value.
  - State updates trigger React rendering.

  <divider color="subtle"/>
  **localStorage**

  <badge color="info">Persistence</badge>

  - Saves the selected theme.
  - Keeps it available across page reloads.
  - Does not automatically trigger React rendering.
</box>

We need both.

Our goal is:

1. Read the saved theme from localStorage.
2. Give that value to React state.
3. Let React manage theme changes.
4. Save every new selection back into localStorage.

This process is called **synchronization**.

## 3.1 What is synchronization?

Synchronization means keeping two separate systems updated so that they reflect the intended same information.

In our case:

<box border radius="lg" padding={3} gap={2} align="center">
  <box background="rgba(59,130,246,0.09)" radius="md" padding={3} width="100%" align="center">
    **React state**

    `theme = "dark"`
  </box>
  <icon name="arrow-down-up" size="xl" color="secondary"/>
  <box background="rgba(16,185,129,0.09)" radius="md" padding={3} width="100%" align="center">
    **Browser localStorage**

    `nilus-theme = "dark"`
  </box>
  <text color="secondary" size="xs">Both systems maintain the selected theme.</text>
</box>

But we need to determine when this synchronization should happen.

That brings us to another React Hook.

---

# Part 4. Understanding useEffect()

<badge color="info">React fundamentals</badge>

## 4.1 What is useEffect?

`useEffect` is a built-in React Hook.

It allows a component to synchronize with external systems.

Examples of external systems:

- Browser localStorage.
- Browser DOM APIs.
- Network connections.
- Timers.
- Event listeners.
- Third-party libraries.

For our theme project, we need to synchronize React state with browser storage and the HTML document.

Basic syntax:

```jsx
import { useEffect } from "react";

useEffect(() => {
  // Effect logic
}, [dependencies]);
```

Let's understand each term.

| Term | Meaning |
|---|---|
| `useEffect` | React Hook |
| Effect | Logic used to synchronize with an external system |
| Callback function | Function passed to another function to be executed later |
| Dependency array | Array containing values that determine when the Effect should re-synchronize |
| Dependency | A value the Effect uses and reacts to when it changes |

## 4.2 What is a dependency array?

Consider:

```jsx
useEffect(() => {
  console.log("Theme changed:", theme);
}, [theme]);
```

Here:

```js
[theme]
```

is the dependency array.

It tells React that the Effect depends on the `theme` value.

When React commits a render with a changed `theme`, React runs the Effect.

For example:

| Render | Theme | Effect |
|---|---|---|
| Initial | light | Runs |
| Next | dark | Runs |
| Next | soothing | Runs |
| Next | soothing | Does not rerun because dependency did not change |

The dependency array is not simply a timer or a command to execute after a certain number of seconds.

It describes which reactive values the Effect depends on.

## 4.3 Applying useEffect to localStorage

Now consider:

```jsx
useEffect(() => {
  localStorage.setItem("nilus-theme", theme);
}, [theme]);
```

What happens?

Initially:

```js
theme = "light";
```

The Effect saves:

```text
nilus-theme = light
```

The user selects Dark:

```js
setTheme("dark");
```

React updates the state and renders again.

The Effect then runs with the updated theme:

```js
localStorage.setItem("nilus-theme", "dark");
```

Now the browser storage contains the latest selection.

This is how React state and localStorage synchronize.

But we still have a problem.

**How do we get the previously saved theme when the application first opens?**

We need to initialize our state using localStorage.

---

# Part 5. Understanding lazy initialization in useState

This is one of the most useful React concepts for this functionality.

Normally, we write:

```jsx
const [theme, setTheme] = useState("light");
```

But that always starts with `"light"`.

What we want is:

- If localStorage contains `"dark"`, start with Dark.
- If localStorage contains `"soothing"`, start with Soothing.
- If nothing is saved, start with Light.

We can use a function as the initial argument to `useState`.

Example:

```jsx
const [theme, setTheme] = useState(() => {
  return localStorage.getItem("nilus-theme") || "light";
});
```

What is happening?

First:

```js
() => {
  return localStorage.getItem("nilus-theme") || "light";
}
```

This is an arrow function.

React calls the initializer function to calculate the initial state.

This is called **lazy initialization**.

Why lazy?

Because instead of evaluating an expression every time the component function executes, React uses the initializer function to determine the initial state.

The function is used to initialize the state, not to update it on every render.

Let's compare.

| Normal initialization | Lazy initialization |
|---|---|
| `useState("light")` | `useState(() => getInitialTheme())` |
| Initial value is directly supplied | Initial value is calculated by a function |
| Useful for simple initial values | Useful when initialization requires reading or calculating something |

One important point: React StrictMode may call initializer functions twice in development to help detect unintended side effects. Therefore, keep your initializer pure. Reading localStorage is suitable; writing to it should be done in an Effect.

## 5.1 Make the initializer safer

What if localStorage contains an invalid value?

For example:

```text
nilus-theme = purple
```

But your application supports only:

```js
["light", "dark", "soothing", "accessible"]
```

We should validate the stored value.

```jsx
const themes = [
  "light",
  "dark",
  "soothing",
  "accessible"
];

function getInitialTheme() {
  const savedTheme = localStorage.getItem("nilus-theme");

  if (themes.includes(savedTheme)) {
    return savedTheme;
  }

  return "light";
}
```

Then:

```jsx
const [theme, setTheme] = useState(getInitialTheme);
```

Notice the difference:

```jsx
useState(getInitialTheme);
```

Not:

```jsx
useState(getInitialTheme());
```

Why?

- `getInitialTheme` passes the function to React.
- `getInitialTheme()` calls the function immediately and passes its returned value.

The first approach uses lazy initialization.

---

# Part 6. Understanding Context API

<badge color="info">React component architecture</badge>

Now we have:

- React state.
- localStorage.
- useEffect.
- Lazy initialization.

But we have another architectural problem.

Imagine your application has the following component structure:

<box border radius="lg" padding={3} gap={2}>
  <box background="rgba(59,130,246,0.08)" radius="md" padding={3} align="center">
    **App**
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <box background="rgba(59,130,246,0.08)" radius="md" padding={3} align="center">
    **DashboardLayout**
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <grid columns={2} gap={2}>
    <grid-item>
      <box background="rgba(16,185,129,0.08)" padding={2} radius="md" align="center">
        **Sidebar**
      </box>
    </grid-item>
    <grid-item>
      <box background="rgba(16,185,129,0.08)" padding={2} radius="md" align="center">
        **DashboardContent**
      </box>
    </grid-item>
  </grid>
  <grid columns={2} gap={2}>
    <grid-item>
      <box background="rgba(16,185,129,0.08)" padding={2} radius="md" align="center">
        **ThemeSwitcher**
      </box>
    </grid-item>
    <grid-item>
      <box background="rgba(16,185,129,0.08)" padding={2} radius="md" align="center">
        **OrderList**
      </box>
    </grid-item>
  </grid>
</box>

Suppose both Sidebar and ThemeSwitcher need access to the current theme.

Without Context API, you may need to pass the theme through multiple component levels.

This is called **prop drilling**.

## 6.1 What is prop drilling?

Props are information passed from a parent component to a child component.

Example:

```jsx
function App() {
  const [theme, setTheme] = useState("light");

  return (
    <DashboardLayout
      theme={theme}
      setTheme={setTheme}
    />
  );
}
```

Then:

```jsx
function DashboardLayout({ theme, setTheme }) {
  return (
    <Sidebar
      theme={theme}
      setTheme={setTheme}
    />
  );
}
```

Then:

```jsx
function Sidebar({ theme, setTheme }) {
  return (
    <ThemeSwitcher
      theme={theme}
      setTheme={setTheme}
    />
  );
}
```

The intermediate components must pass information even if they don't need it themselves.

That is prop drilling.

For a small application, this is not necessarily a problem. But as an application grows, it can make component architecture difficult to maintain.

## 6.2 What is Context API?

Context API is a built-in React mechanism for sharing information between components without manually passing props through every intermediate component.

It allows components within a particular Provider's subtree to access shared information.

For example:

- Theme
- Authenticated user
- Language preference
- Shopping cart state
- Application settings

The important terminology:

| Term | Meaning |
|---|---|
| Context | A React object representing shared information |
| Provider | The component that makes a context value available to descendants |
| Consumer | A component that reads the context value |
| `createContext()` | React API for creating a Context object |
| `useContext()` | React Hook for reading a Context value |

Let's understand how each works.

## 6.3 Step 1: createContext()

```jsx
import { createContext } from "react";

export const ThemeContext = createContext(null);
```

What is `createContext()`?

It is a React API.

It creates a Context object.

Here:

```jsx
ThemeContext
```

is the variable holding that object.

What does `null` mean?

It is the default value of this Context.

If a component reads this Context without finding a matching Provider above it, the component receives `null`.

We use `null` because we want to detect when someone tries to use our theme functionality outside its Provider.

Important distinction:

`ThemeContext` is not the theme state itself.

It is the Context object through which React can provide and retrieve a value.

## 6.4 Step 2: Create the Provider

Now we create a component responsible for managing the theme and sharing it.

```jsx
import { createContext, useState } from "react";

export const ThemeContext = createContext(null);

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("light");

  return (
    <ThemeContext.Provider
      value={{ theme, setTheme }}
    >
      {children}
    </ThemeContext.Provider>
  );
}
```

Let's break down the terminology.

**What is ThemeProvider?**

It is a custom React component that we create.

Its responsibility is to manage the theme state and provide it to descendant components.

**What is `children`?**

`children` is a special React prop.

It represents whatever content is placed between a component's opening and closing tags.

Example:

```jsx
<ThemeProvider>
  <App />
</ThemeProvider>
```

Here:

```jsx
<App />
```

is passed to `ThemeProvider` as its `children` prop.

Therefore:

```jsx
function ThemeProvider({ children })
```

means we are extracting the `children` property from the component's props.

**What is `ThemeContext.Provider`?**

This is the Provider associated with our Context object.

It makes a value available to components below it in the React component tree.

**What is `value`?**

This is a prop accepted by the Provider.

It determines what information the Provider shares.

Here:

```jsx
value={{ theme, setTheme }}
```

We are sharing an object containing:

```js
{
  theme: theme,
  setTheme: setTheme
}
```

JavaScript object shorthand lets us write:

```js
{ theme, setTheme }
```

instead.

This is an ordinary JavaScript object. Context itself does not automatically create state or make variables reactive. The Provider shares the state managed by `useState`.

## 6.5 Step 3: Wrap the application

Now we need to place the Provider above the components that require theme access.

For a Vite React application, open:

`src/main.jsx`

```jsx
import React from "react";
import ReactDOM from "react-dom/client";

import App from "./App.jsx";
import { ThemeProvider } from "./context/ThemeContext.jsx";

ReactDOM.createRoot(
  document.getElementById("root")
).render(
  <React.StrictMode>
    <ThemeProvider>
      <App />
    </ThemeProvider>
  </React.StrictMode>
);
```

Why here?

Because `main.jsx` is the entry point where your React application is mounted.

Wrapping `App` with `ThemeProvider` means all descendant components inside `App` can access the theme Context.

Important: a component cannot access a Provider that is rendered inside itself. The Provider must be above the component consuming its Context.

## 6.6 Step 4: useContext()

Now imagine your ThemeSwitcher component needs to access the shared theme.

You can write:

```jsx
import { useContext } from "react";

import { ThemeContext } from "../context/ThemeContext.jsx";

function ThemeSwitcher() {
  const { theme, setTheme } = useContext(ThemeContext);

  return (
    <button onClick={() => setTheme("dark")}>
      Current theme: {theme}
    </button>
  );
}
```

Let's understand.

```jsx
useContext(ThemeContext)
```

`useContext` is a built-in React Hook.

It reads the value from the nearest matching Provider above the component.

The value returned here is:

```js
{
  theme: "light",
  setTheme: function
}
```

We then extract the properties:

```jsx
const { theme, setTheme } = useContext(ThemeContext);
```

This is JavaScript object destructuring.

Now the component can:

- Read the current theme through `theme`.
- Request a theme update through `setTheme`.

No intermediate props required.

---

# Part 7. What is a custom Hook?

<badge color="success">Important React concept</badge>

You now understand Context API.

But let's imagine you have ten different components that need theme information.

Would you repeatedly write this?

```jsx
const { theme, setTheme } = useContext(ThemeContext);
```

You could.

But there is a more reusable approach.

We create a custom Hook.

## 7.1 Understanding the terminology

A Hook is a special function provided by React or created by a developer that lets a function component use React features.

Examples of built-in Hooks:

| Hook | Purpose |
|---|---|
| `useState` | Manages state |
| `useEffect` | Synchronizes with external systems |
| `useContext` | Reads Context values |
| `useRef` | Holds a value or DOM reference without triggering rendering |
| `useMemo` | Caches a calculated value |
| `useCallback` | Caches a function definition |

A **custom Hook** is a JavaScript function created by you that combines or reuses React Hook logic.

The naming convention is important.

A custom Hook's name must begin with:

```text
use
```

Examples:

```js
useTheme()
useAuth()
useCart()
useLocalStorage()
useFetch()
```

Why?

React relies on the Hook naming convention and Rules of Hooks to identify Hook usage and enforce correct Hook execution.

## 7.2 Create useTheme()

Create a file:

`src/hooks/useTheme.js`

```jsx
import { useContext } from "react";

import { ThemeContext } from "../context/ThemeContext.jsx";

export function useTheme() {
  const context = useContext(ThemeContext);

  if (context === null) {
    throw new Error(
      "useTheme must be used within ThemeProvider"
    );
  }

  return context;
}
```

Let's break this down.

**1. `useTheme()`**

Our own custom Hook.

**2. `useContext(ThemeContext)`**

Reads the shared theme value.

**3. `context === null`**

Checks whether the component is outside the Provider.

**4. `throw new Error()`**

Throws a JavaScript error with a meaningful message.

This makes debugging easier.

**5. `return context`**

Returns the shared information to the component using the Hook.

## 7.3 How do we use the custom Hook?

Instead of:

```jsx
const { theme, setTheme } = useContext(ThemeContext);
```

We write:

```jsx
const { theme, setTheme } = useTheme();
```

Much cleaner.

But remember:

`useTheme()` is not replacing Context API.

It is using Context API internally and providing a reusable interface to other components.

<box border radius="lg" padding={3} gap={2}>
  **Relationship between Context API and custom Hook**

  <box background="rgba(59,130,246,0.08)" radius="md" padding={3} align="center">
    **ThemeContext**

    Creates the Context object
  </box>
  <icon name="arrow-down" color="secondary" size="lg"/>
  <box background="rgba(59,130,246,0.08)" radius="md" padding={3} align="center">
    **ThemeProvider**

    Owns state and provides its value
  </box>
  <icon name="arrow-down" color="secondary" size="lg"/>
  <box background="rgba(16,185,129,0.08)" radius="md" padding={3} align="center">
    **useTheme()**

    Reads Context and returns its value
  </box>
  <icon name="arrow-down" color="secondary" size="lg"/>
  <box background="rgba(16,185,129,0.08)" radius="md" padding={3} align="center">
    **ThemeSwitcher / Sidebar / Other components**

    Use theme information
  </box>
</box>

---

# Part 8. Now combine everything: localStorage + useState + useEffect + Context API + custom Hook

This is the actual implementation you want to learn.

We will build it in a way that is reusable and appropriate for a React application.

## 8.1 Recommended folder structure

For your Nilus Kitchen frontend:

<box border radius="lg" padding={3} gap={2}>
  <row align="center" gap={2}>
    <icon name="folder" color="#D6A34A"/>
    **src/**
  </row>
  <box padding={{left:4}} gap={2}>
    <row align="center" gap={2}>
      <icon name="folder" color="#D6A34A"/>
      **context/**
    </row>
    <box padding={{left:4}}>
      <row align="center" gap={2}>
        <icon name="file-code" color="secondary"/>
        ThemeContext.jsx
        <badge>State + Provider</badge>
      </row>
    </box>
    <row align="center" gap={2}>
      <icon name="folder" color="#D6A34A"/>
      **hooks/**
    </row>
    <box padding={{left:4}}>
      <row align="center" gap={2}>
        <icon name="file-code" color="secondary"/>
        useTheme.js
        <badge>Custom Hook</badge>
      </row>
    </box>
    <row align="center" gap={2}>
      <icon name="folder" color="#D6A34A"/>
      **components/**
    </row>
    <box padding={{left:4}}>
      <row align="center" gap={2}>
        <icon name="file-code" color="secondary"/>
        ThemeSwitcher.jsx
      </row>
    </box>
    <row align="center" gap={2}>
      <icon name="file-code" color="secondary"/>
      main.jsx
      <text color="secondary" size="xs">Application entry point</text>
    </row>
    <row align="center" gap={2}>
      <icon name="file-code" color="secondary"/>
      App.jsx
    </row>
  </box>
</box>

Why separate files?

Because each file has a different responsibility.

| File | Responsibility |
|---|---|
| `ThemeContext.jsx` | Manages theme state, persistence and Provider |
| `useTheme.js` | Provides a reusable way to access theme Context |
| `ThemeSwitcher.jsx` | Displays controls for changing the theme |
| `main.jsx` | Wraps the application in the Provider |
| `App.jsx` | Contains application-level UI |

## 8.2 File 1: ThemeContext.jsx

<badge color="success">Main implementation</badge>

<CodeBlock language="jsx" editable>
import {
  createContext,
  useState,
  useEffect
} from "react";

// 1. Create Context
export const ThemeContext = createContext(null);

// 2. Available themes
const availableThemes = [
  "light",
  "dark",
  "soothing",
  "accessible"
];

// 3. Read the saved theme
function getInitialTheme() {
  try {
    const savedTheme = localStorage.getItem("nilus-theme");

    if (availableThemes.includes(savedTheme)) {
      return savedTheme;
    }

    return "light";
  } catch {
    return "light";
  }
}

// 4. Create Provider
export function ThemeProvider({ children }) {

  // 5. Initialize state from localStorage
  const [theme, setTheme] = useState(getInitialTheme);

  // 6. Synchronize state with browser
  useEffect(() => {

    // Update HTML root attribute
    document.documentElement.setAttribute(
      "data-theme",
      theme
    );

    // Save theme in localStorage
    try {
      localStorage.setItem("nilus-theme", theme);
    } catch {
      console.warn("Unable to save theme preference.");
    }

  }, [theme]);

  // 7. Share theme information
  const value = {
    theme,
    setTheme
  };

  // 8. Return Provider
  return (
    <ThemeContext.Provider value={value}>
      {children}
    </ThemeContext.Provider>
  );
}
</CodeBlock>

Let's understand the complete execution flow.

**First: Context creation**

```jsx
export const ThemeContext = createContext(null);
```

Creates the shared Context object.

**Second: Available themes**

```js
const availableThemes = [
  "light",
  "dark",
  "soothing",
  "accessible"
];
```

This is an array of valid theme names.

We use it to validate browser storage.

**Third: Read saved theme**

```js
function getInitialTheme() {
  try {
    const savedTheme = localStorage.getItem("nilus-theme");

    if (availableThemes.includes(savedTheme)) {
      return savedTheme;
    }

    return "light";
  } catch {
    return "light";
  }
}
```

What is `try...catch`?

It is JavaScript error handling.

- `try`: Executes code that might throw an error.
- `catch`: Handles an error if one occurs.

Why use it?

Browser storage may be unavailable in restricted environments or because of browser security settings.

We don't want the application to fail simply because saving a theme is unavailable.

**Fourth: Create Provider**

```jsx
export function ThemeProvider({ children }) {
```

This creates a reusable component.

**Fifth: Initialize state**

```jsx
const [theme, setTheme] = useState(getInitialTheme);
```

This reads the previously saved theme during initial state calculation.

**Sixth: Synchronization**

```jsx
useEffect(() => {
  document.documentElement.setAttribute("data-theme", theme);

  localStorage.setItem("nilus-theme", theme);
}, [theme]);
```

Two things happen:

1. The HTML document receives the selected theme.
2. Browser storage receives the selected theme.

What is:

```js
document.documentElement
```

It represents the root HTML element:

```html
<html>
```

What is:

```js
setAttribute("data-theme", theme)
```

It sets an HTML attribute.

For example:

```html
<html data-theme="dark">
```

Your CSS can then use that attribute to apply the Dark theme.

**Seventh: Share the value**

```jsx
const value = {
  theme,
  setTheme
};
```

We prepare an object to share.

**Eighth: Provider**

```jsx
<ThemeContext.Provider value={value}>
  {children}
</ThemeContext.Provider>
```

Now the descendants can access the shared theme state.

## 8.3 File 2: useTheme.js

<CodeBlock language="jsx" editable>
import { useContext } from "react";
import { ThemeContext } from "../context/ThemeContext.jsx";

export function useTheme() {
  const context = useContext(ThemeContext);

  if (context === null) {
    throw new Error(
      "useTheme must be used within ThemeProvider"
    );
  }

  return context;
}
</CodeBlock>

This file does one thing: provides reusable access to ThemeContext.

## 8.4 File 3: ThemeSwitcher.jsx

<CodeBlock language="jsx" editable>
import { useTheme } from "../hooks/useTheme.js";

function ThemeSwitcher() {
  const { theme, setTheme } = useTheme();

  const availableThemes = [
    "light",
    "dark",
    "soothing",
    "accessible"
  ];

  return (
    <div>
      <h2>Choose Your Theme</h2>

      <p>Current theme: {theme}</p>

      {availableThemes.map((themeOption) => (
        <button
          key={themeOption}
          onClick={() => setTheme(themeOption)}
          disabled={theme === themeOption}
        >
          {themeOption}
        </button>
      ))}
    </div>
  );
}

export default ThemeSwitcher;
</CodeBlock>

Some new terminology:

| Term | Meaning |
|---|---|
| `.map()` | JavaScript array method that creates a new array by transforming each item |
| `key` | React identifier used to track elements in a rendered list |
| `onClick` | React event handler for click interactions |
| `disabled` | HTML button attribute that disables interaction |
| `themeOption` | Current item being processed by `.map()` |

Notice:

```jsx
onClick={() => setTheme(themeOption)}
```

When a user clicks a button, we call the state setter with the selected theme.

React updates the shared state.

All components that consume the changed Context value are notified and can render with the new value.

## 8.5 File 4: main.jsx

<CodeBlock language="jsx" editable>
import React from "react";
import ReactDOM from "react-dom/client";

import App from "./App.jsx";
import { ThemeProvider } from "./context/ThemeContext.jsx";

ReactDOM.createRoot(
  document.getElementById("root")
).render(
  <React.StrictMode>
    <ThemeProvider>
      <App />
    </ThemeProvider>
  </React.StrictMode>
);
</CodeBlock>

This establishes the Provider around your application.

## 8.6 File 5: App.jsx

<CodeBlock language="jsx" editable>
import ThemeSwitcher from "./components/ThemeSwitcher.jsx";

function App() {
  return (
    <main>
      <h1>Nilus Kitchen</h1>

      <ThemeSwitcher />
    </main>
  );
}

export default App;
</CodeBlock>

Now your theme functionality is connected.

---

# Part 9. Understand the complete execution lifecycle

This is arguably the most important part of this lesson.

Don't just memorize the files. Understand what happens when a user opens your application.

<badge color="success">Application lifecycle</badge>

<box border radius="lg" padding={3} gap={3}>
  <list connector="solid" marker="number" gap={3}>
    <list-item>
      **User opens the application**

      Browser loads the HTML and React application.
    </list-item>
    <list-item>
      **main.jsx executes**

      `ThemeProvider` wraps the App component.
    </list-item>
    <list-item>
      **ThemeProvider initializes state**

      `useState(getInitialTheme)` reads localStorage.

      Example: `"dark"`.
    </list-item>
    <list-item>
      **React renders the application**

      ThemeProvider shares `{ theme, setTheme }` through Context.
    </list-item>
    <list-item>
      **useEffect executes after the initial commit**

      It sets `data-theme="dark"` on the HTML root and synchronizes localStorage.
    </list-item>
    <list-item>
      **User selects Soothing**

      `setTheme("soothing")` requests a state update.
    </list-item>
    <list-item>
      **React renders with the updated theme**

      Context consumers receive the updated value.
    </list-item>
    <list-item>
      **useEffect executes again**

      The HTML root and localStorage are updated to `"soothing"`.
    </list-item>
    <list-item>
      **User refreshes the browser**

      React initializes again, reads `"soothing"` from localStorage, and restores the selected theme.
    </list-item>
  </list>
</box>

The complete architecture:

<AsyncImage query="React Context API useState useEffect localStorage custom hook architecture data flow diagram" aspectRatio="16:9" width="100%" fit="contain"/>

---

# Part 10. Essential technical concepts you should know

Let's consolidate some important terminology that will help you in other React projects.

| Terminology | Explanation |
|---|---|
| Persistence | Keeping information available beyond the current component/application runtime |
| State management | Managing application data that changes over time |
| Synchronization | Keeping separate systems consistent |
| Rendering | React producing the UI based on current component data |
| Re-rendering | React rendering a component again after relevant changes |
| Component tree | The hierarchical structure of React components |
| Descendant | A component located below another component in the tree |
| Ancestor | A component located above another component in the tree |
| Reactivity | UI responding to relevant state or context changes |
| External system | A system outside React's rendering/state model, such as localStorage or the DOM |
| Side effect | An operation that interacts with or changes something outside the component's render calculation |
| Initialization | Establishing the initial value of something |
| Validation | Checking whether data meets specified rules |
| Error handling | Managing unexpected failures |
| Encapsulation | Keeping related implementation details behind a defined interface |
| Reusability | Using the same logic or component in multiple places |
| Separation of concerns | Dividing responsibilities into appropriate modules or components |
| API | A defined interface through which software functionality is accessed |

These concepts are not limited to theme switching. They are foundational software-development concepts.

---

# Part 11. How to reuse this architecture for other features

This is where your learning becomes useful beyond the Nilus Kitchen theme system.

The same architectural ideas can be applied to many application features.

| Feature | State | Persistence / storage | Possible custom Hook |
|---|---|---|---|
| Theme preference | Selected theme | localStorage | `useTheme()` |
| Language preference | Selected language | localStorage | `useLanguage()` |
| Authentication | User/session information | Often secure cookies and server-managed sessions | `useAuth()` |
| Shopping cart | Cart items | localStorage or backend | `useCart()` |
| Sidebar preference | Open/closed | localStorage | `useSidebar()` |
| User settings | Application preferences | localStorage or backend | `useSettings()` |

One important distinction:

**Do not automatically use localStorage for everything.**

For example, authentication tokens and sensitive information require appropriate security decisions. Browser localStorage is accessible to JavaScript running on your origin, so it is vulnerable to theft through successful cross-site scripting (XSS). HttpOnly secure cookies are often a better choice for session credentials.

Also, Context API is not automatically the best solution for every state. Local component state, URL state, server-state libraries, or dedicated state-management tools may be more appropriate depending on the problem.

The goal is to understand when to use each technology.

---

# Part 12. Common beginner mistakes

These are mistakes I want you to recognize before implementing this independently.

| Mistake | Why it is problematic |
|---|---|
| Only using `localStorage.setItem()` | React does not automatically update its state |
| Only using `useState()` | Selected theme is lost after a page reload |
| Reading localStorage on every render | Unnecessary storage access; use lazy initialization |
| Using `useEffect` without understanding dependencies | Can cause incorrect synchronization or unnecessary execution |
| Forgetting to wrap App with ThemeProvider | Context consumers cannot access the intended Provider value |
| Using `useTheme()` outside the Provider | Our custom Hook throws an error |
| Forgetting to return Context value | Consumers cannot access the shared information |
| Using `localStorage.clear()` | Can delete unrelated application storage |
| Trusting saved values without validation | Invalid stored values can break application assumptions |
| Putting all application logic in one component | Makes the implementation harder to maintain |

A further detail: if multiple browser tabs can change the same preference, the `storage` event can help synchronize those tabs. A change made in one tab does not automatically update React state in that same tab through the `storage` event; it is intended for other documents sharing the storage area.

---

# Part 13. Your independent practice roadmap

I don't want you to simply copy the implementation above.

You should be able to build it yourself after understanding the concepts.

Follow this order.

<box border radius="lg" padding={3} gap={3}>
  **Stage 1 — Browser storage fundamentals**

  <badge color="success">Foundation</badge>

  - [ ] Understand localStorage.
  - [ ] Understand key-value pairs.
  - [ ] Practise `setItem()`.
  - [ ] Practise `getItem()`.
  - [ ] Practise `removeItem()`.
  - [ ] Understand `JSON.stringify()` and `JSON.parse()`.

  <divider color="subtle"/>
  **Stage 2 — React state**

  - [ ] Create a theme state using `useState()`.
  - [ ] Create buttons for Light and Dark.
  - [ ] Update state using `setTheme()`.
  - [ ] Understand component re-rendering.

  <divider color="subtle"/>
  **Stage 3 — Synchronization**

  - [ ] Read the saved theme during initialization.
  - [ ] Understand lazy initialization.
  - [ ] Use `useEffect()` to save updated state.
  - [ ] Understand dependency arrays.
  - [ ] Refresh the browser and test persistence.

  <divider color="subtle"/>
  **Stage 4 — Context API**

  - [ ] Create `ThemeContext`.
  - [ ] Understand `createContext(null)`.
  - [ ] Create `ThemeProvider`.
  - [ ] Understand `children`.
  - [ ] Understand the Provider's `value` prop.
  - [ ] Wrap App with ThemeProvider.
  - [ ] Read the Context using `useContext()`.

  <divider color="subtle"/>
  **Stage 5 — Custom Hook**

  - [ ] Create `useTheme()`.
  - [ ] Import `useContext()`.
  - [ ] Read ThemeContext.
  - [ ] Return the Context value.
  - [ ] Add a Provider error check.
  - [ ] Use `useTheme()` in multiple components.

  <divider color="subtle"/>
  **Stage 6 — Independent implementation**

  - [ ] Implement four themes.
  - [ ] Save the selected theme.
  - [ ] Refresh and verify persistence.
  - [ ] Test invalid saved values.
  - [ ] Test browser storage errors.
  - [ ] Test whether multiple components receive the updated theme.
</box>

# Part 14. Authentic documentation and learning resources

Use official documentation as your primary learning source.

<box border radius="lg" padding={3} gap={3}>
  <row align="center" gap={2}>
    <AsyncImage query="React official logo" aspectRatio="1:1" maxWidth="42px"/>
    **React official documentation**
  </row>
  1. <Link url="https://react.dev/reference/react/useState" title="useState – React"/>
  2. <Link url="https://react.dev/reference/react/useEffect" title="useEffect – React"/>
  3. <Link url="https://react.dev/reference/react/createContext" title="createContext – React"/>
  4. <Link url="https://react.dev/reference/react/useContext" title="useContext – React"/>
  5. <Link url="https://react.dev/learn/reusing-logic-with-custom-hooks" title="Reusing Logic with Custom Hooks"/>
  6. <Link url="https://react.dev/learn/passing-data-deeply-with-context" title="Passing Data Deeply with Context"/>
  <divider color="subtle"/>
  <row align="center" gap={2}>
    <AsyncImage query="MDN Web Docs logo" aspectRatio="1:1" maxWidth="42px"/>
    **MDN – Web platform documentation**
  </row>
  7. <Link url="https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage" title="Window: localStorage property"/>
  8. <Link url="https://developer.mozilla.org/en-US/docs/Web/API/Storage" title="Storage interface"/>
  9. <Link url="https://developer.mozilla.org/en-US/docs/Web/API/Window/storage_event" title="storage event"/>
  10. <Link url="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON" title="JavaScript JSON object"/>
</box>

---

# Part 15. Test your understanding

Before you start coding, try answering these questions. They will help identify whether you understand the architecture or are just recognizing syntax.

[Interactive quiz in the original chat: six multiple-choice questions covering localStorage + useState, createContext, useEffect, ThemeProvider, custom Hooks, and lazy initialization. The original interactive controls and submitted answers are not reproduced as functioning controls in this Markdown file.]

## My final mentor advice

There are five concepts I particularly want you to remember:

1. **`useState`** — manages changing data inside React.
2. **`localStorage`** — preserves information in the browser.
3. **`useEffect`** — synchronizes React with external systems.
4. **Context API** — shares information across components without prop drilling.
5. **Custom Hook** — packages reusable React logic behind a clean function interface.

They solve five different problems. They are not interchangeable.

For your next learning step, I recommend implementing the same theme functionality twice: first without Context API (only `useState`, `useEffect`, and localStorage), then with Context API and `useTheme()`. Comparing the two implementations will help you understand exactly why Context and custom Hooks are useful in a growing React application.

---

## User

# Selected text:

## Selection 1
8.2 File 1: ThemeContext.jsx
Main implementation

import {
  createContext,
  useState,
  useEffect
} from "react";

// 1. Create Context
export const ThemeContext = createContext(null);

// 2. Available themes
const availableThemes = [
  "light",
  "dark",
  "soothing",
  "accessible"
];

// 3. Read the saved theme
function getInitialTheme() {
  try {
    const savedTheme = localStorage.getItem("nilus-theme");

    if (availableThemes.includes(savedTheme)) {
      return savedTheme;
    }

    return "light";
  } catch {
    return "light";
  }
}

// 4. Create Provider
export function ThemeProvider({ children }) {

  // 5. Initialize state from localStorage
  const [theme, setTheme] = useState(getInitialTheme);

  // 6. Synchronize state with browser
  useEffect(() => {

    // Update HTML root attribute
    document.documentElement.setAttribute(
      "data-theme",
      theme
    );

    // Save theme in localStorage
    try {
      localStorage.setItem("nilus-theme", theme);
    } catch {
      console.warn("Unable to save theme preference.");
    }

  }, [theme]);

  // 7. Share theme information
  const value = {
    theme,
    setTheme
  };

  // 8. Return Provider
  return (
    <ThemeContext.Provider value={value}>
      {children}
    </ThemeContext.Provider>
  );
}

## My request:
where did nilus-theme come from in getItem without defining it? why is it different from the attribute "data-theme"? why nilus-theme setItem comes after getItem? inside which code block do the const value belong and why there is no return key word before const value?

import {
  createContext,
  useState,
  useEffect
} from "react";

// 1. Create Context
export const ThemeContext = createContext(null);

// 2. Available themes
const availableThemes = [
  "light",
  "dark",
  "soothing",
  "accessible"
];

// 3. Read the saved theme
function getInitialTheme() {
  try {
    const savedTheme = localStorage.getItem("nilus-theme");

    if (availableThemes.includes(savedTheme)) {
      return savedTheme;
    }

    return "light";
  } catch {
    return "light";
  }
}

// 4. Create Provider
export function ThemeProvider({ children }) {

  // 5. Initialize state from localStorage
  const [theme, setTheme] = useState(getInitialTheme);

  // 6. Synchronize state with browser
  useEffect(() => {

    // Update HTML root attribute
    document.documentElement.setAttribute(
      "data-theme",
      theme
    );

    // Save theme in localStorage
    try {
      localStorage.setItem("nilus-theme", theme);
    } catch {
      console.warn("Unable to save theme preference.");
    }

  }, [theme]);

  // 7. Share theme information
  const value = {
    theme,
    setTheme
  };

  // 8. Return Provider
  return (
    <ThemeContext.Provider value={value}>
      {children}
    </ThemeContext.Provider>
  );
}

## Assistant

These are excellent questions. You are now moving from understanding what the code does to understanding **how a developer decides what to write, where to write it, and why it works.**

Let's examine your five confusions separately. I will start with JavaScript and browser fundamentals before connecting them to React.

# 1. Where did `"nilus-theme"` come from? Why isn't it defined?

Look at this line:

```js
const savedTheme = localStorage.getItem("nilus-theme");
```

Your question is: We haven't declared `nilus-theme` anywhere. How can JavaScript use it?

The answer is that **`"nilus-theme"` is not a JavaScript variable. It is a string used as a storage key.**

Let's understand the distinction.

## 1.1 Variable versus string

Consider these two examples:

**Example A: A JavaScript variable**

```js
const theme = "dark";
```

Here:

- `const` declares a variable.
- `theme` is the variable name.
- `"dark"` is the value assigned to it.

We can access the variable:

```js
console.log(theme);
```

**Example B: A string**

```js
localStorage.getItem("nilus-theme");
```

Here:

- `localStorage` is a browser-provided object.
- `getItem()` is a method provided by that object.
- `"nilus-theme"` is a string argument passed to that method.

It is not a variable.

Therefore, it does not need a previous `const`, `let`, or `var` declaration.

## 1.2 Who defines `"nilus-theme"`?

You, the developer, choose this name.

There is no predefined requirement to use `"nilus-theme"`.

You could write:

```js
localStorage.getItem("theme");
```

Or:

```js
localStorage.getItem("selectedTheme");
```

Or:

```js
localStorage.getItem("user-preference-theme");
```

All are valid.

The important thing is consistency.

For Nilus Kitchen, we chose:

```js
"nilus-theme"
```

This becomes the storage key that identifies the user's saved theme.

## 1.3 How does it actually work?

Imagine your browser's localStorage contains this information:

<box border radius="lg" padding={3} gap={2}>
  **Browser localStorage**

  <row justify="between">
    <text color="secondary" weight="medium" size="sm">KEY</text>
    <text color="secondary" weight="medium" size="sm">VALUE</text>
  </row>
  <divider color="subtle"/>
  <row justify="between">
    **nilus-theme**
    <badge color="success">dark</badge>
  </row>
</box>

Now execute:

```js
const savedTheme = localStorage.getItem("nilus-theme");
```

The browser looks for the key named `"nilus-theme"`.

It finds:

```js
"dark"
```

Then JavaScript assigns that returned value to:

```js
savedTheme
```

So:

```js
savedTheme = "dark";
```

The important distinction:

- `"nilus-theme"` identifies the storage location.
- `savedTheme` is a JavaScript variable holding the retrieved value.

## 1.4 Can we define the storage key ourselves?

Absolutely. In fact, this is a good practice when the same key is used in multiple places.

You can write:

```js
const THEME_STORAGE_KEY = "nilus-theme";
```

Then:

```js
const savedTheme = localStorage.getItem(THEME_STORAGE_KEY);
```

And later:

```js
localStorage.setItem(THEME_STORAGE_KEY, theme);
```

Why uppercase?

Developers commonly use uppercase names for constants that represent configuration values that should remain unchanged.

This is a naming convention, not a JavaScript requirement.

For your current implementation, I recommend this approach because it avoids accidentally spelling the key differently in different places.

---

# 2. Why is `"nilus-theme"` different from `"data-theme"`?

This is probably the most important distinction in your question.

They serve two completely different purposes.

Let's examine the two lines:

```js
localStorage.setItem("nilus-theme", theme);
```

And:

```js
document.documentElement.setAttribute("data-theme", theme);
```

They both use the same `theme` value, but they communicate with two different systems.

<box border radius="lg" padding={3} gap={3}>
  **System 1: Browser storage**

  <badge color="info">Persistence</badge>

  ```js
  localStorage.setItem("nilus-theme", theme);
  ```

  - `"nilus-theme"` is the localStorage key.
  - `theme` is the value being saved.
  - Purpose: Remember the user's selection after refreshing the page.

  <divider color="subtle"/>
  **System 2: HTML document**

  <badge color="success">Visual styling</badge>

  ```js
  document.documentElement.setAttribute(
    "data-theme",
    theme
  );
  ```

  - `"data-theme"` is an HTML attribute name.
  - `theme` is the attribute value.
  - Purpose: Tell CSS which theme should be applied.
</box>

## 2.1 What is `data-theme`?

This requires a little HTML knowledge.

HTML elements can have attributes.

For example:

```html
<button disabled>
  Submit
</button>
```

Here:

- `button` is the HTML element.
- `disabled` is an HTML attribute.

Another example:

```html
<div class="container">
  Hello
</div>
```

Here:

```html
class="container"
```

is an attribute-value pair.

HTML also allows custom data attributes.

These attributes begin with:

```text
data-
```

Examples:

```html
<div data-theme="dark"></div>
<div data-status="active"></div>
<div data-role="admin"></div>
```

These are called **HTML data attributes**.

They allow you to associate custom data with HTML elements.

Therefore:

```html
<html data-theme="dark">
```

means the HTML root element has a custom data attribute named `data-theme` whose value is `dark`.

## 2.2 Why does CSS need `data-theme`?

Because CSS needs a way to determine which theme should be displayed.

For example:

```css
:root[data-theme="light"] {
  --background: #F0E9DA;
  --text: #222222;
}

:root[data-theme="dark"] {
  --background: #181818;
  --text: #FFFFFF;
}
```

What is happening?

CSS checks the HTML root element.

If it finds:

```html
<html data-theme="light">
```

It applies the Light theme variables.

If it finds:

```html
<html data-theme="dark">
```

It applies the Dark theme variables.

The selector:

```css
:root[data-theme="dark"]
```

means:

- `:root` selects the document's root element (`html`).
- `[data-theme="dark"]` checks whether that element has the specified attribute and value.

## 2.3 Compare the two storage systems

| Question | `nilus-theme` | `data-theme` |
|---|---|---|
| What is it? | localStorage key | HTML attribute |
| Where does it exist? | Browser storage | HTML document |
| Who uses it? | JavaScript | CSS and JavaScript |
| Purpose | Remember the preference | Apply visual styling |
| Example | `nilus-theme = dark` | `data-theme="dark"` |

**Why not use the same name for both?**

You technically could.

For example:

```js
localStorage.setItem("data-theme", theme);
```

There is nothing inherently wrong with that.

But they are separate namespaces serving separate purposes.

Using descriptive names makes your architecture easier to understand.

My recommendation:

```js
const THEME_STORAGE_KEY = "nilus-theme";
const THEME_ATTRIBUTE = "data-theme";
```

Now their purposes are explicit.

---

# 3. Why does `setItem()` come after `getItem()`?

You noticed this sequence:

```js
// First
const savedTheme = localStorage.getItem("nilus-theme");
```

Later:

```js
// Second
localStorage.setItem("nilus-theme", theme);
```

Your question is: Why do we retrieve the value first and save it afterward?

The answer is that **we have two different operations happening at two different stages of the application's lifecycle.**

One operation restores the previous selection.

The other operation saves the current selection.

## 3.1 Understand the timeline

Imagine the user previously selected Dark mode.

The browser has:

```text
nilus-theme = dark
```

Now the user opens your application.

What should happen?

We need to retrieve the previously selected theme.

That is why we use:

```js
localStorage.getItem("nilus-theme");
```

The returned value initializes React state.

```js
const [theme, setTheme] = useState(getInitialTheme);
```

Now:

```js
theme = "dark";
```

React knows the initial theme should be Dark.

After React commits the initial render, our Effect runs:

```js
useEffect(() => {
  localStorage.setItem("nilus-theme", theme);
}, [theme]);
```

This saves the current theme.

Now imagine the user changes the theme to Soothing.

```js
setTheme("soothing");
```

React updates its state.

The Effect runs again and saves:

```text
nilus-theme = soothing
```

## 3.2 Visualize the sequence

<box border radius="lg" padding={3} gap={3}>
  **First: Application starts**

  <box background="rgba(59,130,246,0.08)" radius="md" padding={3}>
    <text weight="medium" color="info">getItem()</text>
    Retrieve previously saved theme.

    `nilus-theme → dark`
  </box>
  <icon name="arrow-down" color="secondary" size="lg"/>
  **Second: React initializes**
  <box background="rgba(59,130,246,0.08)" radius="md" padding={3}>
    `useState(getInitialTheme)`

    `theme = dark`
  </box>
  <icon name="arrow-down" color="secondary" size="lg"/>
  **Third: Effect runs**
  <box background="rgba(16,185,129,0.08)" radius="md" padding={3}>
    <text color="success" weight="medium">setItem()</text>
    Synchronize the current theme with localStorage.

    `nilus-theme = dark`
  </box>
  <icon name="arrow-down" color="secondary" size="lg"/>
  **Fourth: User selects Soothing**
  <box background="rgba(16,185,129,0.08)" radius="md" padding={3}>
    `setTheme("soothing")`

    React updates its state.
  </box>
  <icon name="arrow-down" color="secondary" size="lg"/>
  **Fifth: Effect runs again**
  <box background="rgba(16,185,129,0.08)" radius="md" padding={3}>
    `setItem("nilus-theme", "soothing")`

    The browser remembers the new selection.
  </box>
</box>

## 3.3 Is the order mandatory?

For this particular architecture, yes, the logical sequence is important:

1. Read the saved preference when initializing state.
2. Save the current state when synchronizing.

But this does not mean `getItem()` and `setItem()` must always appear in this order in every JavaScript program.

It is the requirements of our theme functionality that determine this order.

If we saved the default `"light"` before reading the existing `"dark"` value, we could overwrite the user's previous selection.

That would defeat the purpose of persistence.

**Mentor takeaway:** Read first to restore. Then save to preserve the current selection.

---

# 4. Inside which code block does `const value` belong?

Look carefully at the braces.

```jsx
export function ThemeProvider({ children }) {

  const [theme, setTheme] = useState(getInitialTheme);

  useEffect(() => {
    // Effect logic
  }, [theme]);

  const value = {
    theme,
    setTheme
  };

  return (
    <ThemeContext.Provider value={value}>
      {children}
    </ThemeContext.Provider>
  );
}
```

`const value` belongs directly inside the `ThemeProvider` function body.

It is not inside `useEffect()`.

It is not inside `return()`.

It is not inside the Context Provider JSX.

Let's understand why.

## 4.1 What are these curly braces?

In JavaScript, curly braces can represent different things depending on where you use them.

For example:

**A. Function body**

```js
function example() {
  // Function body
}
```

**B. Object literal**

```js
const user = {
  name: "Nabila",
  role: "owner"
};
```

**C. Conditional block**

```js
if (true) {
  // Conditional block
}
```

**D. Callback function body**

```js
useEffect(() => {
  // Callback body
}, []);
```

They look similar, but their purposes are different.

## 4.2 Identify the function body

In your code:

```jsx
export function ThemeProvider({ children }) {
```

This opens the ThemeProvider function body.

Everything between its opening and closing braces belongs to that function, unless nested inside another block.

So:

```jsx
const [theme, setTheme] = useState(getInitialTheme);
```

belongs to the function body.

```jsx
useEffect(() => {
  // ...
}, [theme]);
```

The `useEffect` call belongs to the function body, while its callback function has its own nested function body.

And:

```jsx
const value = {
  theme,
  setTheme
};
```

also belongs directly to the ThemeProvider function body.

The object itself is created using a separate pair of curly braces.

## 4.3 Why must `value` be inside ThemeProvider?

Because `value` contains:

```js
{
  theme,
  setTheme
}
```

Where do `theme` and `setTheme` come from?

From:

```jsx
const [theme, setTheme] = useState(getInitialTheme);
```

They are variables declared inside ThemeProvider.

Their scope is the ThemeProvider function body.

Therefore, the `value` object is created inside the same function so that it can access those variables.

This is an important JavaScript concept called **scope**.

### What is scope?

Scope determines where a variable can be accessed in a program.

For example:

```js
function ThemeProvider() {
  const theme = "dark";

  const value = {
    theme
  };

  console.log(value);
}
```

Here, `theme` and `value` are available inside the function.

But this will not work:

```js
function ThemeProvider() {
  const theme = "dark";
}

console.log(theme);
```

Why?

Because `theme` is scoped to the function. It is not available outside.

---

# 5. Why is there no `return` keyword before `const value`?

This is an excellent JavaScript question.

You are confusing two different responsibilities:

- Creating a variable.
- Returning something from a function.

They are not the same operation.

Let's understand them.

## 5.1 What does `const` do?

`const` declares a variable.

Example:

```js
const value = {
  theme: "dark"
};
```

This means:

Create a variable named `value` and assign an object to it.

There is no need for `return` because we are not trying to return anything from a function at this point.

We are simply declaring a variable.

## 5.2 What does `return` do?

`return` sends a value out of a function to the place where that function was called.

Example:

```js
function getTheme() {
  const theme = "dark";

  return theme;
}
```

Now:

```js
const selectedTheme = getTheme();
```

The function returns `"dark"`.

The variable receives that returned value.

## 5.3 Compare these two examples

<box border radius="lg" padding={3} gap={2}>
  **Example A — Variable declaration**

  ```js
  function example() {
    const value = "Hello";
  }
  ```

  <badge color="success">Valid JavaScript</badge>

  A variable is declared. Nothing is returned.

  <divider color="subtle"/>
  **Example B — Returning a value**

  ```js
  function example() {
    const value = "Hello";

    return value;
  }
  ```

  <badge color="success">Valid JavaScript</badge>

  A variable is declared and its value is returned from the function.
</box>

## 5.4 Now understand the ThemeProvider's return

Your actual code has:

```jsx
const value = {
  theme,
  setTheme
};

return (
  <ThemeContext.Provider value={value}>
    {children}
  </ThemeContext.Provider>
);
```

The first part:

```jsx
const value = {
  theme,
  setTheme
};
```

Creates an object.

The second part:

```jsx
return (
  <ThemeContext.Provider value={value}>
    {children}
  </ThemeContext.Provider>
);
```

Returns JSX from the ThemeProvider component.

Why does ThemeProvider need to return JSX?

Because it is a React component.

A React component needs to return React-renderable content (or `null`, for example).

Here, that content is the Context Provider containing its children.

**Very important distinction:**

```jsx
value={value}
```

The first `value` is the prop name expected by `ThemeContext.Provider`.

The second `value` is your JavaScript variable.

They happen to have the same name, but they are not the same thing.

---

# 6. Let's annotate your complete code with scope

This is how I want you to read the code as a React developer.

```jsx
import {
  createContext,
  useState,
  useEffect
} from "react";

// GLOBAL MODULE SCOPE
// Available within this module.
const THEME_STORAGE_KEY = "nilus-theme";

const availableThemes = [
  "light",
  "dark",
  "soothing",
  "accessible"
];

// FUNCTION DECLARATION
// Reads the saved theme.
function getInitialTheme() {
  try {
    const savedTheme = localStorage.getItem(
      THEME_STORAGE_KEY
    );

    if (availableThemes.includes(savedTheme)) {
      return savedTheme;
    }

    return "light";
  } catch {
    return "light";
  }
}

// REACT COMPONENT FUNCTION
export function ThemeProvider({ children }) {

  // THEMEPROVIDER FUNCTION SCOPE
  const [theme, setTheme] = useState(getInitialTheme);

  // EFFECT CALLBACK SCOPE
  useEffect(() => {

    // HTML DOM attribute
    document.documentElement.setAttribute(
      "data-theme",
      theme
    );

    // Browser storage
    try {
      localStorage.setItem(
        THEME_STORAGE_KEY,
        theme
      );
    } catch {
      console.warn("Unable to save theme preference.");
    }

  }, [theme]);

  // THEMEPROVIDER FUNCTION SCOPE
  // Create the object to share.
  const value = {
    theme,
    setTheme
  };

  // RETURN JSX FROM THE COMPONENT
  return (
    <ThemeContext.Provider value={value}>
      {children}
    </ThemeContext.Provider>
  );
}

// CREATE CONTEXT
export const ThemeContext = createContext(null);
```

One small improvement to the annotated example: in your actual file, declare `ThemeContext` before the Provider function for readability, as in your original implementation. JavaScript function declarations are hoisted, but there is no reason to make the example harder to follow.

---

# 7. Check your understanding: identify what each name represents

[Interactive quiz in the original chat: five multiple-choice questions covering the storage key, HTML data attribute, getItem(), ThemeProvider scope, and why a variable declaration does not need return. The original interactive controls and submitted answers are not reproduced as functioning controls in this Markdown file.]

## Your next learning milestone

Before moving forward, I want you to be able to explain these four lines without looking at the explanation:

```js
const savedTheme = localStorage.getItem("nilus-theme");

const [theme, setTheme] = useState(getInitialTheme);

localStorage.setItem("nilus-theme", theme);

const value = { theme, setTheme };
```

If you can explain:

- Where the key comes from.
- What the returned value represents.
- Why state initializes from the saved value.
- Why the Effect saves the updated value.
- Why the Context Provider needs the `value` object.

Then you are understanding the actual JavaScript and React architecture rather than simply copying a theme-switcher tutorial.

---

## User

Generate a markdown file of this whole conversation history keeping everything exactly the same.
