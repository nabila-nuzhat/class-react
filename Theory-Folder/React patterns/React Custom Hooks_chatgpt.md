# Conversation History

## User

explain custom Hook creation in React as mentor all the terminology from start techincal basics based on react for a beginner who is learning react.

## Assistant

# React Custom Hooks — Beginner's Complete Guide

Let's start with the foundation rather than jumping straight into writing code.

A **Custom Hook** is a JavaScript function that allows you to extract and reuse React logic between components.

For example, imagine you have three components in your application:

- `Counter.jsx` — increases and decreases a number.
- `Cart.jsx` — manages the number of products in a cart.
- `QuantitySelector.jsx` — manages a selected quantity.

Perhaps all three need similar state-management logic. Instead of repeatedly writing that logic inside each component, you can extract it into a reusable function called a **Custom Hook**.

That is the main purpose of Custom Hooks: **reusing logic without repeating the same code in multiple components.** <Cite refs={["turn180805search0"]}/>

Before writing one, however, let's understand the terminology involved.

---

## Part 1 — The technical foundations

### 1. What is a function in JavaScript?

A function is a reusable block of JavaScript code designed to perform a particular task.

For example:

```jsx
function calculateTotal(price, quantity) {
  return price * quantity;
}
```

Let's break it down:

| Code | Technical meaning |
|---|---|
| `function` | JavaScript keyword used to declare a function |
| `calculateTotal` | Function name |
| `price, quantity` | Parameters |
| `return` | Keyword that sends a result back |
| `price * quantity` | Expression being evaluated |

When we call the function:

```jsx
const total = calculateTotal(100, 3);
```

The values `100` and `3` are called **arguments**.

The function returns `300`, which gets assigned to `total`.

<box border radius="lg" padding={3} gap={2}>
  **How a function works**

  <box background="surface-secondary" padding={3} radius="md" align="center">
    **Function call**

    `calculateTotal(100, 3)`
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <box background="surface" border radius="md" padding={3} align="center">
    **Function processes the arguments**

    `100 * 3`
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <box background="surface" border radius="md" padding={3} align="center">
    **Return value**

    `300`
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <box background="surface-secondary" padding={3} radius="md" align="center">
    **Variable receives the result**

    `const total = 300`
  </box>
</box>

This is important because a Custom Hook is also a JavaScript function.

The difference is that a Custom Hook can use React's built-in Hooks inside it.

### 2. What is a React component?

A React component is a JavaScript function that describes a part of the user interface.

Example:

```jsx
function Button() {
  return (
    <button>
      Click Me
    </button>
  );
}

export default Button;
```

Here:

- `Button` is the component name.
- `return` returns the UI description.
- JSX describes what React should display.
- `export default` makes the component available for importing into another file.

A component can contain JavaScript logic and React Hooks.

For example:

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}

export default Counter;
```

This component has two responsibilities:

1. Managing the counter's state.
2. Displaying the counter's UI.

We will soon separate the first responsibility from the second using a Custom Hook.

### 3. What is a Hook in React?

A **Hook** is a special React function that lets a function component use React features.

For example:

| Built-in Hook | Purpose |
|---|---|
| `useState()` | Manages state |
| `useEffect()` | Synchronizes with external systems |
| `useContext()` | Reads a Context value |
| `useRef()` | Holds a value or DOM reference without triggering a re-render |
| `useMemo()` | Caches a calculated value |
| `useCallback()` | Caches a function definition |

These are called **built-in Hooks** because React provides them.

Example:

```jsx
const [count, setCount] = useState(0);
```

Here, `useState()` is a built-in Hook.

A Custom Hook is created by the developer using JavaScript functions and React's existing Hooks.

### 4. What does the word "custom" mean?

In programming, custom generally means something created or defined by the developer for a particular application or requirement.

Compare:

| Built-in | Custom |
|---|---|
| `useState()` | `useCounter()` |
| `useEffect()` | `useOnlineStatus()` |
| `useContext()` | `useAuth()` |

React provides `useState()`.

You can create `useCounter()` yourself, using `useState()` inside it.

**Important:** A Custom Hook does not replace React's built-in Hooks. It organizes and reuses them.

---

## Part 2 — Why do we need Custom Hooks?

Let's understand the actual problem they solve.

Imagine you are developing a food-order management application such as Nilus Kitchen.

You have two components:

- `OrderCounter.jsx`
- `CustomerCounter.jsx`

Both need to maintain a number and provide buttons to increase or decrease it.

### Step 1: Write the logic inside the first component

`OrderCounter.jsx`

```jsx
import { useState } from "react";

function OrderCounter() {
  const [count, setCount] = useState(0);

  function increase() {
    setCount(count + 1);
  }

  function decrease() {
    setCount(count - 1);
  }

  return (
    <div>
      <h2>Orders: {count}</h2>

      <button onClick={increase}>
        +
      </button>

      <button onClick={decrease}>
        -
      </button>
    </div>
  );
}

export default OrderCounter;
```

### Step 2: Write similar logic inside the second component

`CustomerCounter.jsx`

```jsx
import { useState } from "react";

function CustomerCounter() {
  const [count, setCount] = useState(0);

  function increase() {
    setCount(count + 1);
  }

  function decrease() {
    setCount(count - 1);
  }

  return (
    <div>
      <h2>Customers: {count}</h2>

      <button onClick={increase}>
        +
      </button>

      <button onClick={decrease}>
        -
      </button>
    </div>
  );
}

export default CustomerCounter;
```

Do you notice something?

Both components contain almost identical JavaScript logic.

The only difference is their displayed labels.

### Step 3: Identify the problem — code duplication

**Code duplication** means writing the same or very similar code in multiple places.

It isn't necessarily wrong, but it creates maintenance problems.

For example, imagine you later want to change the counter logic to prevent negative numbers.

You must remember to update both components.

With 10 components, you may have to update the same logic 10 times.

This is where Custom Hooks become useful.

---

## Part 3 — Creating your first Custom Hook

Now let's extract the repeated counter logic from both components.

### Step 1: Identify what should be extracted

Look at the following code from `OrderCounter.jsx`:

```jsx
const [count, setCount] = useState(0);

function increase() {
  setCount(count + 1);
}

function decrease() {
  setCount(count - 1);
}
```

This code is responsible for managing the counter.

It does not describe how the counter should look on the screen.

That distinction is important:

| Responsibility | What it means |
|---|---|
| Logic | How the counter behaves |
| UI | How the counter appears |
| Component | Can manage logic and display UI |
| Custom Hook | Extracts reusable React logic |

We want to move the counter logic into its own function.

### Step 2: Create a Custom Hook file

Inside your React project's `src` folder, create this file:

```text
src/
│
├── hooks/
│   └── useCounter.js
│
├── components/
│   ├── OrderCounter.jsx
│   └── CustomerCounter.jsx
│
└── App.jsx
```

Let's understand the folder and file terminology.

**`hooks/` folder**

This is a folder developers commonly create to organize Custom Hooks.

It is a naming convention, not a mandatory React folder. React doesn't require a folder called `hooks`.

**`useCounter.js`**

This is the JavaScript file containing our Custom Hook.

Why `useCounter`?

Because React's Hook naming convention requires Hook names to start with `use`, followed by a capital letter.

Examples:

- `useCounter`
- `useAuth`
- `useCart`
- `useTheme`
- `useFetch`

`useCounter` is a valid Hook name. `counterHook` is not a valid Hook naming convention. <Cite refs={["turn180805search0","turn180805search1"]}/>

### Step 3: Write the Custom Hook

Inside `useCounter.js`:

```jsx
import { useState } from "react";

function useCounter() {
  const [count, setCount] = useState(0);

  function increase() {
    setCount(count + 1);
  }

  function decrease() {
    setCount(count - 1);
  }

  return {
    count,
    increase,
    decrease
  };
}

export default useCounter;
```

Congratulations! You've created your first Custom Hook.

Now let's break down every part.

### Detailed code breakdown

**A. Importing a built-in Hook**

```jsx
import { useState } from "react";
```

We import `useState` from React because our Custom Hook needs to manage state.

Remember:

- `useState` is a built-in React Hook.
- `useCounter` is our own Custom Hook.
- Our Custom Hook uses a built-in Hook internally.

**B. Declaring the Custom Hook function**

```jsx
function useCounter() {
```

This is a normal JavaScript function declaration.

However, we named it `useCounter` because it uses a React Hook inside it.

Notice something:

```jsx
function OrderCounter() {
```

This is a component.

```jsx
function useCounter() {
```

This is a Custom Hook.

Both are JavaScript functions, but they have different responsibilities and naming conventions.

**C. Creating state inside the Custom Hook**

```jsx
const [count, setCount] = useState(0);
```

This is the same `useState()` syntax you already know.

| Term | Explanation |
|---|---|
| `const` | JavaScript variable declaration |
| `[count, setCount]` | Array destructuring |
| `count` | State variable |
| `setCount` | State setter function |
| `useState(0)` | Initializes state with `0` |

The important point is that the state now lives inside `useCounter()`, rather than directly inside `OrderCounter()`.

But React still manages that state.

Moving `useState()` into a Custom Hook does not turn it into an ordinary JavaScript variable.

**D. Creating functions to manipulate the state**

```jsx
function increase() {
  setCount(count + 1);
}
```

This function increases the count by one.

```jsx
function decrease() {
  setCount(count - 1);
}
```

This function decreases the count by one.

These functions are called **helper functions** or **event-handler functions**, depending on how they are used.

They are responsible for changing the counter's state.

**E. Returning values from the Custom Hook**

Now look at this:

```jsx
return {
  count,
  increase,
  decrease
};
```

This is particularly important.

What are we returning?

We are returning a JavaScript object containing three properties:

```jsx
{
  count,
  increase,
  decrease
}
```

In this object:

- `count` is the current state value.
- `increase` is a function.
- `decrease` is a function.

This is an example of returning multiple values from a function using an object.

Why do we return them?

Because the component that uses our Custom Hook needs access to these values and functions.

A Custom Hook can return a number, string, array, object, function, or another value. It does not have to return JSX. <Cite refs={["turn180805search0"]}/>

**F. Exporting the Custom Hook**

```jsx
export default useCounter;
```

This is a JavaScript module feature.

It allows another file to import and use our Custom Hook.

We will do that next.

---

## Part 4 — Using a Custom Hook inside a component

Creating a Custom Hook is only one part of the process.

We also need to use it inside our components.

### Step 1: Import the Custom Hook

Open `OrderCounter.jsx`.

```jsx
import useCounter from "../hooks/useCounter";
```

Let's understand the import path:

- `..` means go up one folder from `components`.
- `hooks` means enter the `hooks` folder.
- `useCounter` refers to our `useCounter.js` file.

### Step 2: Call the Custom Hook

```jsx
import useCounter from "../hooks/useCounter";

function OrderCounter() {

  const { count, increase, decrease } = useCounter();

  return (
    <div>
      <h2>Orders: {count}</h2>

      <button onClick={increase}>
        +
      </button>

      <button onClick={decrease}>
        -
      </button>
    </div>
  );
}

export default OrderCounter;
```

Now let's understand this line deeply:

```jsx
const { count, increase, decrease } = useCounter();
```

There are several important JavaScript concepts here.

**1. Function invocation**

```jsx
useCounter()
```

We are calling the Custom Hook function.

Remember that a function call executes the code inside that function.

So React executes the code inside `useCounter()` when this component renders.

**2. Return value**

Our Custom Hook returns this object:

```jsx
{
  count: 0,
  increase: function,
  decrease: function
}
```

This is the object returned by `useCounter()`.

**3. Object destructuring**

```jsx
const { count, increase, decrease } = useCounter();
```

This syntax is called **object destructuring**.

Object destructuring allows us to extract properties from a JavaScript object and assign them to variables.

For example, without destructuring, we could write:

```jsx
const counter = useCounter();

const count = counter.count;
const increase = counter.increase;
const decrease = counter.decrease;
```

With destructuring, we can write:

```jsx
const { count, increase, decrease } = useCounter();
```

Both approaches access the same properties.

**4. Using the returned values in JSX**

```jsx
<h2>Orders: {count}</h2>
```

We display the value returned by the Custom Hook.

```jsx
<button onClick={increase}>
  +
</button>
```

We pass the `increase` function as the button's event handler.

```jsx
<button onClick={decrease}>
  -
</button>
```

We pass the `decrease` function as the button's event handler.

Notice that we don't write `increase()` or `decrease()` here.

We pass the function reference to the event handler so that React can invoke it when the user clicks the button.

### Step 3: Use the same Custom Hook in another component

`CustomerCounter.jsx`

```jsx
import useCounter from "../hooks/useCounter";

function CustomerCounter() {

  const { count, increase, decrease } = useCounter();

  return (
    <div>
      <h2>Customers: {count}</h2>

      <button onClick={increase}>
        +
      </button>

      <button onClick={decrease}>
        -
      </button>
    </div>
  );
}

export default CustomerCounter;
```

The same Custom Hook is used in two different components.

We have removed the duplicated counter logic.

<box border radius="lg" padding={3} gap={3}>
  **The relationship between the files**

  <box background="surface-secondary" radius="md" padding={3} align="center" gap={1}>
    <icon name="file-code" size="xl"/>
    **useCounter.js**

    <text color="secondary" size="sm">Contains reusable counter logic and state</text>
  </box>
  <grid columns={2} gap={2}>
    <grid-item>
      <box align="center" gap={1}>
        <icon name="arrow-down" color="secondary" size="lg"/>
        <box border radius="md" padding={2} width="100%" align="center">
          **OrderCounter.jsx**
          <text size="xs" color="secondary">Displays Orders</text>
        </box>
      </box>
    </grid-item>
    <grid-item>
      <box align="center" gap={1}>
        <icon name="arrow-down" color="secondary" size="lg"/>
        <box border radius="md" padding={2} width="100%" align="center">
          **CustomerCounter.jsx**
          <text size="xs" color="secondary">Displays Customers</text>
        </box>
      </box>
    </grid-item>
  </grid>
  <caption textAlign="center">Both components reuse the same Hook implementation.</caption>
</box>

### Step 4: Render both components

In `App.jsx`:

```jsx
import OrderCounter from "./components/OrderCounter";
import CustomerCounter from "./components/CustomerCounter";

function App() {
  return (
    <>
      <OrderCounter />
      <CustomerCounter />
    </>
  );
}

export default App;
```

Now React renders both components.

Each one uses `useCounter()`.

But there's a very important concept you need to understand before going further.

---

## Part 5 — A very important concept: Does a Custom Hook share state?

This is probably the most important concept to understand about Custom Hooks.

Suppose you render both components:

```jsx
<OrderCounter />
<CustomerCounter />
```

Both components call:

```jsx
useCounter();
```

Does that mean they share the same `count` state?

**No. They share the same logic, but each component gets its own independent state.**

Let's understand this carefully.

### 1. What happens when OrderCounter calls useCounter()?

```jsx
function OrderCounter() {
  const { count, increase, decrease } = useCounter();

  // ...
}
```

The `useCounter()` call creates and uses state belonging to this component's Hook call.

Initially:

```text
OrderCounter

count = 0
```

### 2. What happens when CustomerCounter calls useCounter()?

```jsx
function CustomerCounter() {
  const { count, increase, decrease } = useCounter();

  // ...
}
```

This is another call to the same Custom Hook, but from a different component.

It has its own state:

```text
CustomerCounter

count = 0
```

The result looks like this:

<box border radius="lg" padding={3} gap={3}>
  **Two independent state instances**

  <grid columns={2} gap={2}>
    <grid-item>
      <box background="surface-secondary" padding={3} radius="md" gap={1}>
        **OrderCounter**
        <title size="2xl" color="default" tabularNums>0</title>
        <caption>Its own count state</caption>
      </box>
    </grid-item>
    <grid-item>
      <box background="surface-secondary" padding={3} radius="md" gap={1}>
        **CustomerCounter**
        <title size="2xl" color="default" tabularNums>0</title>
        <caption>Its own count state</caption>
      </box>
    </grid-item>
  </grid>
  <divider color="subtle"/>
  <text color="success" weight="medium" size="sm">Example: Increase the order count</text>
  <grid columns={2} gap={2}>
    <grid-item>
      <title size="2xl" color="success" tabularNums>1</title>
      <caption>OrderCounter</caption>
    </grid-item>
    <grid-item>
      <title size="2xl" tabularNums>0</title>
      <caption>CustomerCounter</caption>
    </grid-item>
  </grid>
  <caption>Updating one component's counter does not update the other component's counter.</caption>
</box>

Why?

Because React maintains state separately for each component instance and its Hook calls.

Every time a component calls `useCounter()`, it gets its own state.

The Custom Hook's function code is reused, but its state is not shared between those separate calls. <Cite refs={["turn180805search0"]}/>

### 3. Then how do we share the same state between components?

This introduces another React concept: **Lifting State Up**.

Lifting state up means moving the state to a common parent component so multiple child components can access and update it through props.

For example:

```text
                App.jsx
                   |
             Shared count state
                   |
           -------------------
           |                 |
      OrderCounter     CustomerCounter
```

Here, the state belongs to `App`.

Both child components receive the same state and setter through props.

Alternatively, when you need to make shared state accessible across a larger component tree, you can use Context API.

Keep these concepts separate:

| React concept | Purpose |
|---|---|
| Custom Hook | Reuse logic |
| Props | Pass data between components |
| Lifting State Up | Share state through a common parent |
| Context API | Make shared values available to descendants |

You will use all of these concepts in a real MERN application.

For example, a `useAuth()` Custom Hook can organize authentication-related logic, while Context API can provide the shared logged-in user's information to multiple components.

A Custom Hook and Context API can work together. They are not alternatives to each other.

---

## Part 6 — What happens internally when we use a Custom Hook?

Let's trace the execution of our example.

Consider:

```jsx
function OrderCounter() {
  const { count, increase, decrease } = useCounter();

  return (
    <div>
      <h2>Orders: {count}</h2>

      <button onClick={increase}>+</button>
      <button onClick={decrease}>-</button>
    </div>
  );
}
```

Imagine the user clicks the `+` button.

### Step 1: React renders the component

React executes the `OrderCounter()` component function.

It encounters:

```jsx
const { count, increase, decrease } = useCounter();
```

It calls the Custom Hook.

### Step 2: The Custom Hook executes

React executes:

```jsx
function useCounter() {
  const [count, setCount] = useState(0);

  // Other logic...

  return { count, increase, decrease };
}
```

The Hook provides access to the component's state and returns the values and functions.

### Step 3: The component receives the returned object

The component gets:

```jsx
{
  count: 0,
  increase: function,
  decrease: function
}
```

It extracts the properties using object destructuring.

### Step 4: React displays the UI

```jsx
<h2>Orders: {count}</h2>
```

The screen displays:

```text
Orders: 0
```

### Step 5: The user clicks the button

```jsx
<button onClick={increase}>+</button>
```

React invokes the `increase` function.

Inside that function:

```jsx
setCount(count + 1);
```

The state gets updated.

### Step 6: React triggers a re-render

React schedules another render of `OrderCounter`.

During that render, `useCounter()` is called again.

It receives the updated state value, which is now `1`.

The Hook returns the updated values, and the component displays:

```text
Orders: 1
```

<box border radius="lg" padding={3} gap={2}>
  **The complete data flow**

  <list connector="solid" marker="number" gap={2}>
    <list-item>
      **Component renders**

      `OrderCounter()`
    </list-item>
    <list-item>
      **Custom Hook is called**

      `useCounter()`
    </list-item>
    <list-item>
      **Hook returns values and functions**

      `{ count, increase, decrease }`
    </list-item>
    <list-item>
      **Component displays its UI**

      `Orders: 0`
    </list-item>
    <list-item>
      **User clicks the button**

      `increase()`
    </list-item>
    <list-item>
      **State setter updates the state**

      `setCount(count + 1)`
    </list-item>
    <list-item>
      **React re-renders the component**

      Updated state: `1`
    </list-item>
    <list-item>
      **Updated UI is displayed**

      `Orders: 1`
    </list-item>
  </list>
</box>

One important detail: `useCounter()` is not something React automatically discovers and runs by its name. The component explicitly calls it. React recognizes the Hook usage and tracks its internal built-in Hook calls as part of that component's render.

---

## Part 7 — Rules of Custom Hooks

React has specific rules for calling Hooks. These rules apply to both built-in Hooks and Custom Hooks.

They are called the **Rules of Hooks**.

### Rule 1: Always call Hooks at the top level

Correct:

```jsx id="kfhdao"
function Counter() {
  const { count, increase } = useCounter();

  return (
    <button onClick={increase}>
      {count}
    </button>
  );
}
```

Incorrect:

```jsx id="u8hadp"
function Counter() {
  if (true) {
    const { count, increase } = useCounter();
  }

  return <div>Counter</div>;
}
```

Why is the second example incorrect?

Because the Custom Hook is called inside a condition.

React needs Hooks to be called in a consistent order during every render.

Do not call Hooks inside:

- `if` or `else` conditions.
- `for` or `while` loops.
- Nested functions.
- Event handlers.
- `try`, `catch`, or `finally` blocks.

### Rule 2: Call Hooks only inside React function components or other Custom Hooks

Correct:

```jsx id="v2f6hu"
function Counter() {
  const counter = useCounter();

  return <div>{counter.count}</div>;
}
```

Also correct:

```jsx id="2snb7k"
function useDoubleCounter() {
  const counter = useCounter();

  return counter.count * 2;
}
```

Incorrect:

```jsx id="lirr67"
function calculateSomething() {
  const [count, setCount] = useState(0);
}
```

Here, `calculateSomething()` is an ordinary JavaScript function, not a React component or Custom Hook.

You cannot call React Hooks inside an ordinary function like this.

<Cite refs={["turn180805search1"]}/>

---

## Part 8 — Custom Hook vs Component vs Regular JavaScript Function

This comparison is important because all three are written using JavaScript functions.

| Feature | Regular function | React component | Custom Hook |
|---|---|---|---|
| Naming | Any valid name | Starts with capital letter | Starts with `use` |
| Can use Hooks? | No | Yes | Yes |
| Main responsibility | Perform a task | Describe UI | Reuse React logic |
| Returns JSX? | Not necessarily | Usually returns JSX | Not required |
| How to use | Function call | JSX component | Function call |

Let's look at examples.

**Regular JavaScript function**

```jsx id="o45sso"
function calculateTotal(price, quantity) {
  return price * quantity;
}
```

**React component**

```jsx id="c2m5zi"
function Button() {
  return <button>Click Me</button>;
}
```

Used like this:

```jsx id="fvj5gd"
<Button />
```

**Custom Hook**

```jsx id="8ng7dj"
function useCounter() {
  const [count, setCount] = useState(0);

  return { count, setCount };
}
```

Used like this:

```jsx id="rm2msp"
function Counter() {
  const { count, setCount } = useCounter();

  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

Notice the difference?

A component is rendered using JSX:

```jsx id="tbbk24"
<Button />
```

A Custom Hook is called like an ordinary JavaScript function:

```jsx id="l2ym21"
useCounter()
```

You do not render a Custom Hook like this:

```jsx id="adwjjb"
<useCounter />
```

That is not how Hooks work.

---

## Part 9 — More terminology you should know

Let's consolidate some of the technical terms you encountered.

| Terminology | Meaning |
|---|---|
| Function declaration | Defining a function using `function` |
| Function invocation | Executing a function by calling it |
| Parameter | A variable in a function's definition |
| Argument | A value passed when calling a function |
| Return value | The result returned by a function |
| State | Data React remembers between renders |
| State setter | Function used to request a state update |
| Built-in Hook | A Hook provided by React |
| Custom Hook | A developer-created function that encapsulates reusable React logic |
| Code duplication | Repeating similar code in multiple places |
| Reusable logic | Logic that can be used in different places |
| Object | A JavaScript data structure containing key-value pairs |
| Object destructuring | Extracting properties from an object into variables |
| Export | Making a function or value available to another module |
| Import | Bringing an exported value into another module |
| Re-render | React executing a component again to update its UI |
| Hook call | A function call to a built-in or Custom Hook |
| Naming convention | An agreed pattern for naming code elements |

---

## Part 10 — Custom Hooks can accept parameters

So far, our `useCounter()` starts from `0`.

But what happens if another component wants to start the counter from `10`?

We can make the Hook customizable by accepting a parameter.

### Updated useCounter.js

```jsx id="kb4mgr"
import { useState } from "react";

function useCounter(initialValue = 0) {
  const [count, setCount] = useState(initialValue);

  function increase() {
    setCount(previousCount => previousCount + 1);
  }

  function decrease() {
    setCount(previousCount => previousCount - 1);
  }

  function reset() {
    setCount(initialValue);
  }

  return {
    count,
    increase,
    decrease,
    reset
  };
}

export default useCounter;
```

Let's understand two new concepts.

**1. Default parameter**

```jsx id="jv5gvu"
function useCounter(initialValue = 0)
```

`initialValue` is a parameter.

The `= 0` means that when no argument is provided, the default value will be `0`.

**2. Functional state updater**

```jsx id="5q686q"
setCount(previousCount => previousCount + 1);
```

Previously, we used:

```jsx id="czuzsz"
setCount(count + 1);
```

Both can update the counter.

However, the functional updater receives the latest queued state value as `previousCount`, making it safer when multiple state updates are queued.

### How to use the updated Hook

Start from zero:

```jsx id="mlg7fb"
const counter = useCounter();
```

Start from ten:

```jsx id="rhc9z5"
const counter = useCounter(10);
```

Or use object destructuring:

```jsx id="x1rsne"
const { count, increase, decrease, reset } = useCounter(10);
```

This is what makes a Custom Hook flexible and reusable.

The Hook defines the logic, while its arguments allow the calling component to customize its behavior.

---

## Part 11 — Real-world Custom Hook examples in MERN development

Now let's connect this concept to your actual full-stack development journey.

In a React application, you may eventually create Custom Hooks for different purposes.

| Custom Hook | Responsibility | Related React concepts |
|---|---|---|
| `useAuth()` | Organize authentication-related logic | `useContext`, `useState` |
| `useCart()` | Manage shopping cart operations | `useState`, `useContext` |
| `useFetch()` | Organize data-fetching logic | `useEffect`, `useState` |
| `useForm()` | Manage form values and changes | `useState` |
| `useLocalStorage()` | Synchronize a value with browser storage | `useState`, `useEffect` |
| `useDebounce()` | Delay updates until input activity pauses | `useState`, `useEffect` |

For example, imagine your Nilus Kitchen dashboard needs to display orders retrieved from your Express backend.

You might eventually write:

```jsx id="qvmkwx"
const { orders, loading, error } = useOrders();
```

Here:

- `useOrders()` is your Custom Hook.
- `orders` contains the retrieved order data.
- `loading` indicates whether the request is in progress.
- `error` represents an error state.

The component can then focus on displaying orders, while the Custom Hook organizes the data-fetching logic.

This is a much more useful separation of responsibilities than putting every piece of logic inside a large `Orders.jsx` component.

One important note: Custom Hooks do not automatically fetch data or connect to the backend. You must implement the actual API request inside the Hook, using tools such as Axios or `fetch()`.

### When should you create a Custom Hook?

Consider creating one when:

1. Multiple components need the same React-related logic.
2. A component has a substantial piece of logic that would be clearer outside its UI.
3. You want to give a reusable operation a meaningful name, such as `useAuth()` or `useCart()`.

You do not need to create a Custom Hook for every small JavaScript function.

For example:

```jsx id="945sso"
function calculateSubtotal(items) {
  return items.reduce(
    (total, item) => total + item.price * item.quantity,
    0
  );
}
```

This is an ordinary JavaScript helper function. It doesn't use React Hooks, so there is no reason to name it `useCalculateSubtotal()`.

React's documentation also recommends focusing Custom Hooks on meaningful use cases rather than creating generic wrappers around `useEffect()`. <Cite refs={["turn180805search0"]}/>

---

## Part 12 — Test your understanding

Let's check whether you understand the concepts before moving to more complex Hooks.

{@body const questions = [{q:"What is the primary purpose of a Custom Hook?",a:["To create reusable React logic","To create reusable HTML elements","To replace React components"],correct:0,why:"Custom Hooks extract and reuse React-related logic between components."},{q:"Which is a valid Custom Hook name?",a:["counterHook()","useCounter()","CounterUse()"],correct:1,why:"A Hook name starts with use followed by a capital letter."},{q:"Can a Custom Hook use useState() inside it?",a:["Yes","No","Only when it returns JSX"],correct:0,why:"Custom Hooks can call built-in Hooks such as useState and useEffect."},{q:"If two different components call useCounter(), do they automatically share the same count state?",a:["Yes, because the Hook is the same","No, each call has independent state","Only if both components are in App.jsx"],correct:1,why:"Custom Hooks share stateful logic, not the state itself."},{q:"How do you call a Custom Hook inside a component?",a:["<useCounter />","useCounter()","new useCounter()"],correct:1,why:"A Custom Hook is called as a function at the top level of a component or another Custom Hook."},{q:"Can you call useState() inside an ordinary JavaScript helper function?",a:["Yes, anywhere","No, only in a component or Custom Hook","Yes, but only inside an event handler"],correct:1,why:"React Hooks can only be called from function components or Custom Hooks."}]}
{@body const [answers,setAnswers] = DIL.useState({})}
{@body const [submitted,setSubmitted] = DIL.useState(false)}
<box border radius="lg" padding={3} gap={3}>
  <row justify="between" align="center">
    **Custom Hooks knowledge check**
    <badge color="info">{Object.keys(answers).length} / {questions.length} answered</badge>
  </row>
  {#each questions as q,i}
    <box gap={2}>
      **{i+1}. {q.q}**
      <radio-group direction="col" value={answers[i] === undefined ? "" : String(answers[i])} disabled={submitted} onChange={v=>setAnswers(old=>({...old,[i]:Number(v)}))}>
        {#each q.a as answer,j}
          <radio value={String(j)}>{answer}</radio>
        {/each}
      </radio-group>
      {#if submitted}
        <box background="surface-secondary" radius="md" padding={2} gap={1}>
          <row align="center" gap={2}>
            {#if answers[i] === q.correct}
              <icon name="check-circle-filled" color="success"/>
              <text color="success" weight="medium" size="sm">Correct</text>
            {:else}
              <icon name="x-circle" color="danger"/>
              <text color="danger" weight="medium" size="sm">Not quite</text>
            {/if}
          </row>
          <text size="sm">{q.why}</text>
        </box>
      {/if}
    </box>
    {#if i !== questions.length-1}
      <divider color="subtle"/>
    {/if}
  {/each}
  {#if submitted}
    <title size="xl" color="default" tabularNums>Score: {questions.filter((q,i)=>answers[i]===q.correct).length} / {questions.length}</title>
    <button block color="secondary" variant="outline" onClick={()=>{setAnswers({});setSubmitted(false);}}>Try again</button>
  {:else}
    <button block disabled={Object.keys(answers).length !== questions.length} onClick={()=>setSubmitted(true)}>Check my answers</button>
  {/if}
</box>

## Your learning sequence from here

I recommend learning Custom Hooks in this order:

<list connector="solid" marker="number" gap={3}>
  <list-item>
    **useCounter()**

    Learn how to extract `useState()` logic and return values from a Custom Hook.
  </list-item>
  <list-item>
    **useToggle()**

    Learn to reuse boolean state logic, such as opening and closing a modal.
  </list-item>
  <list-item>
    **useForm()**

    Learn to manage form fields and input handlers through a Custom Hook.
  </list-item>
  <list-item>
    **useLocalStorage()**

    Combine `useState()` and `useEffect()` to synchronize state with browser storage.
  </list-item>
  <list-item>
    **useAuth()**

    Combine Custom Hooks with Context API to organize authentication logic.
  </list-item>
  <list-item>
    **useOrders()**

    Connect a Custom Hook to an Express API using Axios, and manage loading, data and errors.
  </list-item>
</list>

**Official learning resource:** <Link ref="turn180805search0" title="React documentation — Reusing Logic with Custom Hooks"/>.

My recommendation: don't jump directly into `useAuth()` or `useOrders()` yet. First, become comfortable creating `useCounter()` and `useToggle()` independently. They will give you the foundation to understand more complex Custom Hooks without confusing state management, Context API and backend integration.

## User

Generate a markdown file of this whole conversation history keeping everything exactly the same. name of the file "React Custom Hooks"
