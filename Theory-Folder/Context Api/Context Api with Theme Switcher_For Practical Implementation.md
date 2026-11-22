# **Part 2 — Understanding React Context before implementation**

Now let's answer your six questions using the official React documentation.

The main documentation you should keep open is:

[React — createContext](https://react.dev/reference/react/createContext?utm_source=chatgpt.com)[React — useContext](https://react.dev/reference/react/useContext?utm_source=chatgpt.com)[React — Passing Data Deeply with Context](https://react.dev/learn/passing-data-deeply-with-context?utm_source=chatgpt.com)

These are official React documentation pages, not third-party tutorials.

## **Question 1. Where should&#x20;**`createContext()`**&#x20;be declared?**

**Answer: Outside all React components, usually at the top level of a separate context file.**

For example, your future project structure could look like this:

```
src/
│
├── context/
│   └── ThemeContext.jsx
│
├── components/
│   └── ThemeSwitcher.jsx
│
├── App.jsx
└── main.jsx
```

You would declare `createContext()` inside `ThemeContext.jsx`, but outside the component function.

### **Exact React documentation location**

Open: [createContext](https://react.dev/reference/react/createContext?utm_source=chatgpt.com)

Read:

- **Reference →&#x20;**`createContext(defaultValue)`
- **Usage → Creating context**

Important paragraph

The documentation explicitly says to call `createContext` outside any components.

It even provides this example:

```
const ThemeContext = createContext('light');
```

You can find it around the beginning of the Reference section and again under Creating context.

**What you should learn:** A Context object is created once and then imported wherever needed. It is not something you create every time a component renders.

## **Question 2. Why should it be outside the component?**

First understand the difference between these two things:

- Context object.
- Context value.

They are not the same.

**Context object:** Identifies the shared information channel.

**Context value:** Contains the actual information being shared.

For example:

```
ThemeContext = The shared channel

theme = "dark" = The current value
```

The Context object should be created outside the component because it should remain the same object when React components re-render.

The theme value, however, needs to change.

That is why we create the Context once and manage its changing value through React state.

### **Exact React documentation location**

Open: [createContext](https://react.dev/reference/react/createContext?utm_source=chatgpt.com)

Read:

**Reference →&#x20;**`createContext(defaultValue)`**&#x20;→ Returns**

Pay particular attention to the paragraph explaining:

- `createContext` returns a context object.
- The context object itself does not hold information.
- Components use it to provide or read information.

Also read:

**Troubleshooting → I can't find a way to change the context value**

This section explains why a default context value is not enough to implement a dynamic theme switcher.

## **Question 3. Which component should hold the state?**

**Answer: The ThemeProvider component should hold the theme state.**

Why?

Your theme is a global application preference.

It is not limited to one component.

Consider these components:

```
Nilus Kitchen
│
├── Header
│   └── ThemeSwitcher
│
├── Sidebar
│
├── Dashboard
│
├── Orders
│
└── Settings
```

If you put the theme state inside `ThemeSwitcher`, other components won't automatically have access to it.

Instead, the ThemeProvider should own the state and share it with the rest of the application.

Conceptually:

```
ThemeProvider
│
├── themePreference
│
├── setThemePreference
│
└── Application components
```

### **Exact React documentation location**

Open: [createContext](https://react.dev/reference/react/createContext?utm_source=chatgpt.com)

Read:

**Reference → SomeContext Provider**

Look at the example beginning with:

```
function App() {
  const [theme, setTheme] = useState('light');
```

This example demonstrates that React state can be held in a component and provided to its descendants.

For your application, you'll move that state responsibility into a dedicated `ThemeProvider` component.

## **Question 4. What values should be shared with other components?**

For Nilus Kitchen, I recommend sharing these values:

| Context value        | Data type | Purpose                         |
| -------------------- | --------- | ------------------------------- |
| `themePreference`    | String    | User's selected preference      |
| `resolvedTheme`      | String    | Theme currently applied         |
| `setThemePreference` | Function  | Changes the selected preference |

Your possible theme preference values are:

```
"light"
"dark"
"soothing"
"system"
"accessible"
```

The `resolvedTheme` values are:

```
"light"
"dark"
"soothing"
"accessible"
```

Notice that `system` isn't a resolved visual theme.

It is a preference that determines whether Light or Dark should be applied.

Why share the setter function?

Imagine the owner selects Soothing in the Settings page.

The Settings component needs to tell the ThemeProvider to update the preference.

The setter function allows it to do that.

### **Exact React documentation location**

Open: [createContext](https://react.dev/reference/react/createContext?utm_source=chatgpt.com)

Read:

**Reference → SomeContext Provider → Props → value**

This section explains that the Provider's `value` can be any type.

It can be:

- A string.
- A number.
- An object.
- A function.
- An array.

For your theme system, an object containing the preference, resolved theme and setter function is a sensible choice.

Also read: [useContext](https://react.dev/reference/react/useContext?utm_source=chatgpt.com) → Reference → Returns.

This explains how components receive the context value.

## **Question 5. Why should the Provider wrap the entire application?**

Because every component that needs the theme must be inside the Provider's component tree.

Imagine your ThemeProvider only wraps the Dashboard:

```
App
│
├── Login
│
└── ThemeProvider
    │
    └── Dashboard
```

Here, Dashboard can access the theme, but Login cannot.

If you want the theme to apply to the Login page, Registration page, Forgot Password page and Dashboard, the Provider should be placed higher in the component tree.

For Nilus Kitchen, I recommend:

```
React.StrictMode
│
└── ThemeProvider
    │
    └── BrowserRouter
        │
        └── App
            │
            ├── Login
            ├── Register
            ├── Dashboard
            ├── Orders
            ├── Customers
            └── Settings
```

This ensures all those routes are descendants of the Provider.

### **Exact React documentation location**

Open: [useContext](https://react.dev/reference/react/useContext?utm_source=chatgpt.com)

Read:

**Usage → Passing data deeply into the tree**

Especially the paragraphs explaining:

- React searches the component tree for the closest Provider above the component.
- Components can receive context values regardless of how many intermediate component layers exist.

Also read the section called:

**Caveats**

It explains why the Provider must be above the component consuming the context.

### **Important version detail**

React 19 allows:

```
<ThemeContext value={theme}>
  <App />
</ThemeContext>
```

In older React versions, you use:

```
<ThemeContext.Provider value={theme}>
  <App />
</ThemeContext.Provider>
```

Both are valid for their respective React versions.

Since you are learning current React, pay attention to the version of React installed in your Vite project.

## **Question 6. Why should we create a custom&#x20;**`useTheme()`**&#x20;Hook?**

This is a React coding practice that makes your application easier to maintain.

Imagine five different components need access to the theme.

Without a custom Hook, each component would need to import `useContext` and `ThemeContext` and call `useContext(ThemeContext)`.

You can simplify that by creating a custom Hook named `useTheme()`.

Conceptually:

```
ThemeContext
     │
     ▼
  useTheme()
     │
     ▼
Any component needing theme information
```

Instead of every component needing to know how Context is implemented, it can simply use your custom Hook.

For example, your future ThemeSwitcher component will need to access the selected theme and its setter.

The custom Hook gives it a convenient way to do that.

**Another benefit:** You can add an error check inside the custom Hook to detect when someone tries to use the theme outside the ThemeProvider.

This makes debugging easier.

### **Exact React documentation location**

Open: [React — Reusing Logic with Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks?utm_source=chatgpt.com).

Read:

- **Custom Hooks let you share stateful logic, not state itself**
- **Custom Hooks let you share stateful logic, not state itself** (the examples and explanation immediately following this heading).

Also read: [useContext](https://react.dev/reference/react/useContext?utm_source=chatgpt.com) → Reference.

This explains the actual Hook that your custom `useTheme()` will use internally.

One distinction to remember:

A custom Hook does not automatically create globally shared state. In your implementation, it reads the shared state from ThemeContext.

# **Part 3 — Put everything together: your future architecture**

Before you start coding, you should understand what each file will be responsible for.

| File                | Responsibility                          |
| ------------------- | --------------------------------------- |
| `ThemeContext.jsx`  | Create and export the Context           |
| `ThemeProvider.jsx` | Hold state and provide theme values     |
| `useTheme.js`       | Custom Hook to access Context           |
| `ThemeSwitcher.jsx` | Display theme selection controls        |
| `index.css`         | Define the theme color variables        |
| `main.jsx`          | Wrap the application with ThemeProvider |

These are suggested file boundaries, not mandatory React rules. You could also combine some of these files in a smaller project.

**Complete theme system architecture**

**ThemeContext.jsx**

Creates the Context object

**ThemeProvider.jsx**

useState · useEffect · system preference · localStorage

**useTheme.js**

Custom Hook for accessing Context

**ThemeSwitcher**

Updates preference

**Dashboard**

Uses theme

**index.css**

Applies semantic CSS variables

# **Part 4 — Your exact reading assignment**

You don't need to read the entire React documentation. Here are the specific sections I would study, in order.

| Priority | Official documentation                                                                                              | Exact section to read                                                             |
| -------- | ------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| 1        | [Passing Data Deeply with Context](https://react.dev/learn/passing-data-deeply-with-context?utm_source=chatgpt.com) | The problem with passing props; Context: an alternative to passing props          |
| 2        | [createContext](https://react.dev/reference/react/createContext?utm_source=chatgpt.com)                             | Reference; Creating context; SomeContext Provider                                 |
| 3        | [useContext](https://react.dev/reference/react/useContext?utm_source=chatgpt.com)                                   | Reference; Passing data deeply into the tree; Specifying a fallback default value |
| 4        | [Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks?utm_source=chatgpt.com)                      | Custom Hooks let you share stateful logic                                         |
| 5        | [useState](https://react.dev/reference/react/useState?utm_source=chatgpt.com)                                       | Reference; Updating state                                                         |
| 6        | [useEffect](https://react.dev/reference/react/useEffect?utm_source=chatgpt.com)                                     | Reference; Connecting to an external system; Subscribing to events                |

# **Part 5 — Check your understanding before coding**

Try answering these questions yourself:

1. Is `ThemeContext` the same thing as the current theme value?
2. Why do we use `useState()` inside ThemeProvider instead of inside ThemeSwitcher?
3. Does `createContext()` automatically create global state?
4. Why does the Provider need a `value` prop?
5. What happens if a component calls `useContext()` outside its Provider?
6. Why do we need both `themePreference` and `resolvedTheme`?
7. Does a custom Hook create shared state by itself?

My recommendation is to first understand Questions 1–6 in Part 2, then draw the proposed file structure on paper before writing any code. That will make implementing your first Context API feature considerably easier.

You can use the six questions as a mini oral examination: explain each answer as if your mentor asked you why you made that architectural decision.