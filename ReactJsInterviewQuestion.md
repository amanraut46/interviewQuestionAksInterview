# 1 **. Promise**, **async**, and **await** in JavaScript are closely related but serve different purposes. Here’s a clear breakdown of their differences and how they relate to each other:

---

### ✅ 1. **Promise**

A **Promise** is a JavaScript object that represents the eventual completion (or failure) of an asynchronous operation and its resulting value.

#### 🔹 Syntax Example:

```javascript
let promise = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve("Success");
  }, 1000);
});

promise.then(result => {
  console.log(result);
}).catch(error => {
  console.log(error);
});
```

#### 🔸 Key Points:

* Introduced in ES6.
* Has `.then()` and `.catch()` methods.
* Manages asynchronous operations.
* Can be in one of three states: **pending**, **fulfilled**, or **rejected**.

---

### ✅ 2. **async**

The `async` keyword is used to define an **asynchronous function**, which always returns a **Promise**, even if you return a simple value.

#### 🔹 Syntax Example:

```javascript
async function greet() {
  return "Hello";
}

greet().then(console.log);  // Outputs: Hello
```

#### 🔸 Key Points:

* Marks a function as asynchronous.
* Automatically wraps the return value in a Promise.
* Enables the use of `await` inside the function.

---

### ✅ 3. **await**

The `await` keyword is used **inside an async function** to pause execution until a Promise is resolved.

#### 🔹 Syntax Example:

```javascript
async function getData() {
  let result = await fetch("https://api.example.com/data");
  let data = await result.json();
  console.log(data);
}
```

#### 🔸 Key Points:

* Can only be used inside an `async` function.
* Makes asynchronous code look and behave like synchronous code.
* Waits for a Promise to resolve or reject.

---

### ⚖️ Comparison Summary

| Feature      | Promise                 | async                                    | await                                   |
| ------------ | ----------------------- | ---------------------------------------- | --------------------------------------- |
| Type         | Object                  | Keyword (function modifier)              | Keyword (used inside async functions)   |
| Purpose      | Handle async operations | Define a function that returns a Promise | Wait for a Promise to resolve           |
| Syntax Use   | `.then()`, `.catch()`   | `async function name() {}`               | `await someAsyncOperation()`            |
| Return Value | A Promise               | A Promise                                | Unwrapped value of the resolved Promise |
| Use Context  | Anywhere                | Function declaration                     | Only inside `async` functions           |

---

### 🧠 Example Using All Together:

```javascript
function fetchData() {
  return new Promise(resolve => {
    setTimeout(() => resolve("Data fetched!"), 1000);
  });
}

async function main() {
  const data = await fetchData();
  console.log(data);  // Outputs: Data fetched!
}

main();
```

# 2 **.Hooks** and whether they behave **synchronously** or **asynchronously**, along with explanations and examples.

---

## 🔄 Summary Table: Sync vs Async Behavior in React Hooks

| Hook                   | Sync/Async                                     | Explanation                                                                         |
| ---------------------- | ---------------------------------------------- | ----------------------------------------------------------------------------------- |
| `useState`             | Synchronous call, **Async update**             | Calling `setState` is synchronous, but the state update happens on the next render. |
| `useEffect`            | Asynchronous-like                              | Runs **after render**, not during. Cannot block rendering.                          |
| `useLayoutEffect`      | Synchronous (after DOM mutation, before paint) | Runs **after DOM updates**, but **before the browser paints**, synchronously.       |
| `useRef`               | Synchronous                                    | Assigning to `.current` is immediate and doesn't trigger re-render.                 |
| `useReducer`           | Synchronous call, **Async update**             | Like `useState`. Dispatch is sync, but update takes effect on next render.          |
| `useCallback`          | Synchronous                                    | Returns a memoized version of a callback immediately.                               |
| `useMemo`              | Synchronous                                    | Returns a memoized value immediately.                                               |
| `useContext`           | Synchronous                                    | Reads context value synchronously at render time.                                   |
| `useTransition`        | Asynchronous scheduling                        | Allows marking updates as non-urgent. Transition happens asynchronously.            |
| `useDeferredValue`     | Asynchronous update                            | Defers updating value until less urgent rendering time.                             |
| `useSyncExternalStore` | Synchronous with external sync                 | For subscribing to external data sources with sync guarantees.                      |

---

## 🔍 Key Hooks Explained

### 1. `useState` – Sync call, Async update

```js
const [count, setCount] = useState(0);

setCount(1);
console.log(count); // Still logs 0
```

* `setCount` is **sync**, but `count` updates **on next render**, not immediately.

---

### 2. `useEffect` – Runs **after render**

```js
useEffect(() => {
  console.log("Effect runs after render");
}, []);
```

* Async-like behavior. It doesn't block rendering.
* Good for side effects like API calls.

---

### 3. `useLayoutEffect` – Sync after DOM update

```js
useLayoutEffect(() => {
  console.log("Runs before paint");
}, []);
```

* Runs **after DOM mutations**, but **before paint**.
* Can block the paint — so use sparingly.

---

### 4. `useRef` – Fully synchronous

```js
const inputRef = useRef(null);

useEffect(() => {
  inputRef.current.focus(); // Works immediately
}, []);
```

* Accessing or updating `.current` is **sync** and immediate.

---

### 5. `useTransition` – Async updates

```js
const [isPending, startTransition] = useTransition();

startTransition(() => {
  // Less urgent update
  setSomeBigState(...);
});
```

* Marks updates as **low-priority**.
* React defers them to improve UI responsiveness.

---

## ✅ Summary

* **Synchronous Hooks**: `useRef`, `useMemo`, `useCallback`, `useContext`
* **Asynchronous Behavior**: `useEffect`, `useLayoutEffect`, `useState` (update), `useTransition`, `useDeferredValue`

---

Ah nice twist 😃 — now you mean **"Hosting in JavaScript"** (not server hosting, but the **JavaScript concept of hoisting**). Let’s frame it interview-style again:

---


# 3 **What is hoisting in JavaScript?**
In JavaScript, **hoisting** is the behavior where **variable and function declarations are moved (hoisted) to the top of their scope** (global or function scope) before code execution.

This means you can use variables or functions **before they are declared** in the code (but with important differences between `var`, `let`, and `const`).

---

### 🔹 Example with `var`

```javascript
console.log(a); // undefined (not error)
var a = 10;
```

👉 Behind the scenes, JavaScript interprets this as:

```javascript
var a;      // declaration is hoisted
console.log(a); // undefined
a = 10;     // initialization happens here
```

---

### 🔹 Example with `let` and `const`

```javascript
console.log(b); // ReferenceError
let b = 20;
```

👉 Declarations with `let` and `const` are also hoisted, but they remain in a **temporal dead zone** (TDZ) until initialized. That’s why they throw an error if accessed before assignment.

---

### 🔹 Function Hoisting

```javascript
greet(); // works fine
function greet() {
  console.log("Hello!");
}
```

👉 Entire function declarations are hoisted, so you can call them before they appear in code.

But **function expressions** are different:

```javascript
sayHi(); // TypeError: sayHi is not a function
var sayHi = function() {
  console.log("Hi!");
};
```

---

👉 **In short:**
Hoisting is JavaScript’s default behavior of moving **declarations** (not initializations) to the top of their scope.

* `var` → hoisted but initialized as `undefined`.
* `let` & `const` → hoisted but stay in **TDZ**, error if accessed early.
* Functions → fully hoisted (declaration), but function expressions are not.

---
# 4 **How do you log information when a React component is unmounted? Explain with example.**

---

# Answer

In React, when a component is removed from the UI, it is called:

```txt id="u4m8zr"
Component Unmounting
```

To log information during unmounting, we use:

```txt id="8j2qkx"
useEffect cleanup function
```

---

# Syntax

```javascript id="r7p1dv"
useEffect(() => {

    // Component Mounted

    return () => {
        // Component Unmounted
    };

}, []);
```

The function inside:

```javascript id="x3n9tb"
return ()
```

executes when component unmounts.

---

# Example

```jsx id="6jlwm"
import React, { useEffect } from "react";

function Dashboard() {

    useEffect(() => {

        console.log("Dashboard Mounted");

        return () => {
            console.log("Dashboard Unmounted");
        };

    }, []);

    return (
        <div>
            Dashboard Component
        </div>
    );
}

export default Dashboard;
```

---

# Output

When component loads:

```txt id="5jlwm"
Dashboard Mounted
```

When component removed:

```txt id="2jlwm"
Dashboard Unmounted
```

---

# Real-Time Usage

Used for:

* Logging
* Cleanup
* Remove event listeners
* Clear timers
* Cancel API calls
* Close WebSocket connections

---

# Example with Timer Cleanup

```jsx id="9jlwm"
import React, { useEffect } from "react";

function TimerComponent() {

    useEffect(() => {

        const timer = setInterval(() => {
            console.log("Running...");
        }, 1000);

        return () => {

            clearInterval(timer);

            console.log("Timer Cleared");
        };

    }, []);

    return <h1>Timer Component</h1>;
}

export default TimerComponent;
```

---

# Why Cleanup is Important?

Without cleanup:

* Memory leaks can happen
* Multiple event subscriptions occur
* Performance issues happen

---

# Component Lifecycle in Functional Component

```txt id="3jlwm"
Mount → Update → Unmount
```

`useEffect` handles all lifecycle stages.

---

# Equivalent Class Component

```jsx id="1jlwm"
componentWillUnmount()
{
    console.log("Component Unmounted");
}
```

Functional components use:

```txt id="7jlwm"
useEffect cleanup
```

instead of:

```txt id="0jlwm"
componentWillUnmount
```

---

# Common Real-Time Example

```txt id="4jlwm"
User navigates from Dashboard to Profile page
Dashboard component unmounts
Cleanup executes
```

---

# Important Interview Points

## When cleanup function executes?

* Before component unmount
* Before next effect execution

---

## Why use empty dependency array `[]`?

```javascript id="8jlwm"
useEffect(() => {

}, []);
```

Means:

```txt id="9jlwm"
Run only once after component mount
```

# 6 **What is the difference between `useMemo` and `useCallback` in React? Explain with real-time examples.**

---

# Answer

Both:

* `useMemo`
* `useCallback`

are React performance optimization hooks.

But the main difference is:

| Hook          | Returns           |
| ------------- | ----------------- |
| `useMemo`     | Memoized value    |
| `useCallback` | Memoized function |

---

# useMemo

`useMemo` caches:

```txt id="y2k8qm"
Calculated value
```

to avoid expensive recalculation on every render.

---

# Syntax

```javascript id="m4p1zr"
const memoizedValue = useMemo(() => {
    return expensiveCalculation(data);
}, [data]);
```

---

# Example of useMemo

```jsx id="7jlwm"
import React, { useMemo, useState } from "react";

function App() {

    const [count, setCount] = useState(0);

    const [number, setNumber] = useState(5);

    const squaredValue = useMemo(() => {

        console.log("Calculating...");

        return number * number;

    }, [number]);

    return (
        <div>
            <h2>{squaredValue}</h2>

            <button onClick={() => setCount(count + 1)}>
                Count {count}
            </button>
        </div>
    );
}

export default App;
```

---

# Benefit

When `count` changes:

```txt id="jlwm9x"
Calculation does NOT run again
```

because:

```txt id="5jlwm"
number
```

did not change.

---

# useCallback

`useCallback` caches:

```txt id="2jlwm"
Function reference
```

to prevent unnecessary function recreation.

---

# Syntax

```javascript id="0jlwm"
const memoizedFunction = useCallback(() => {
    doSomething();
}, [dependency]);
```

---

# Example of useCallback

```jsx id="3jlwm"
import React, { useState, useCallback } from "react";

function App() {

    const [count, setCount] = useState(0);

    const handleClick = useCallback(() => {
        console.log("Button Clicked");
    }, []);

    return (
        <div>
            <button onClick={handleClick}>
                Click Me
            </button>

            <button onClick={() => setCount(count + 1)}>
                Count {count}
            </button>
        </div>
    );
}

export default App;
```

---

# Why useCallback?

Without `useCallback`:

```txt id="4jlwm"
New function created on every render
```

This can cause:

* Unnecessary child re-renders
* Performance issues

especially with:

```txt id="8jlwm"
React.memo
```

---

# Real-Time Example

## useMemo

Used for:

* Filtering large lists
* Complex calculations
* Sorting data
* Expensive computations

Example:

```txt id="9jlwm"
E-commerce product filtering
```

---

## useCallback

Used for:

* Event handlers
* Passing functions to child components
* Preventing child re-render

Example:

```txt id="1jlwm"
Button click handler passed to child component
```

---

# Difference Table

| Feature  | useMemo               | useCallback                     |
| -------- | --------------------- | ------------------------------- |
| Returns  | Value                 | Function                        |
| Purpose  | Cache calculation     | Cache function                  |
| Use Case | Expensive computation | Function reference optimization |
| Executes | Function immediately  | Function only on call           |

---

# Important Concept

## useCallback Internally

```javascript id="6jlwm"
useCallback(fn, deps)
```

is similar to:

```javascript id="7jlwm"
useMemo(() => fn, deps)
```

---

# Child Re-Render Problem Example

Without `useCallback`:

```jsx id="0xjlwm"
<Child onClick={() => console.log("Click")} />
```

Every render:

```txt id="2xjlwm"
New function reference created
```

Child re-renders again.

---

# With useCallback

```jsx id="9xjlwm"
const handleClick = useCallback(() => {
    console.log("Click");
}, []);

<Child onClick={handleClick} />
```

Now:

```txt id="8xjlwm"
Same function reference reused
```

---

# Important Interview Points

## Should we use everywhere?

❌ No

Overusing can:

* Increase memory usage
* Reduce readability

Use only for optimization.

---

# 7 **How do you optimize a React.js application? Explain different optimization techniques with real-time examples.**

---

# Answer

React application optimization means:

```txt id="x4m9qc"
Improving performance, reducing unnecessary rendering,
and making application faster and scalable.
```

---

# Main React Optimization Techniques

1. `React.memo`
2. `useMemo`
3. `useCallback`
4. Code Splitting
5. Lazy Loading
6. Debouncing / Throttling
7. Virtualization
8. Avoid Unnecessary Re-renders
9. Proper State Management
10. API Optimization

---

# 1. React.memo

Used to prevent:

```txt id="m7q2pk"
Unnecessary child component re-render
```

---

# Example

```jsx id="5jlwm"
const Child = React.memo(({ name }) => {

    console.log("Child Rendered");

    return <h1>{name}</h1>;
});
```

If props don't change:

```txt id="9jlwm"
Component will not re-render
```

---

# 2. useMemo

Used to cache:

```txt id="3jlwm"
Expensive calculations
```

---

# Example

```jsx id="2jlwm"
const filteredUsers = useMemo(() => {
    return users.filter(x => x.active);
}, [users]);
```

Avoids recalculating on every render.

---

# 3. useCallback

Used to cache:

```txt id="7jlwm"
Function references
```

---

# Example

```jsx id="0jlwm"
const handleClick = useCallback(() => {
    console.log("Clicked");
}, []);
```

Helps prevent child re-render.

---

# 4. Code Splitting

Load only required JavaScript bundles.

---

# Example

```jsx id="1jlwm"
const Dashboard = React.lazy(() => import("./Dashboard"));
```

---

# Use with Suspense

```jsx id="4jlwm"
<Suspense fallback={<h1>Loading...</h1>}>
    <Dashboard />
</Suspense>
```

---

# Benefit

```txt id="6jlwm"
Faster initial page load
```

---

# 5. Lazy Loading Images

Load images only when visible.

Example:

```html id="8jlwm"
<img loading="lazy" src="image.jpg" />
```

---

# 6. Debouncing

Used to reduce:

```txt id="9xjlwm"
Frequent API calls
```

---

# Example

Search API call after user stops typing.

Libraries:

* lodash debounce
* custom debounce

---

# Example

```javascript id="3xjlwm"
const debouncedSearch = debounce(searchApi, 500);
```

---

# 7. Virtualization

For large lists:

* Render only visible items

Library:

```txt id="1xjlwm"
react-window
```

---

# Example

```txt id="7xjlwm"
10,000 records → render only visible rows
```

Used in:

* Data grids
* Infinite scrolling

---

# 8. Avoid Inline Functions

❌ Bad

```jsx id="5xjlwm"
<button onClick={() => handleClick()} />
```

Creates new function every render.

---

# Better

```jsx id="2xjlwm"
<button onClick={handleClick} />
```

---

# 9. Proper State Management

Avoid:

```txt id="4xjlwm"
Unnecessary global state
```

Use:

* Context API
* Redux Toolkit
* Zustand

properly.

---

# 10. API Optimization

Techniques:

* Pagination
* Caching
* Infinite scrolling
* Request cancellation

---

# Example

```txt id="0xjlwm"
Load 10 records instead of 10,000
```

---

# Real-Time Optimization Example

## E-Commerce Website

Optimization:

* Lazy load product images
* Pagination for products
* Memoize filters
* Debounce search
* Code split routes

Result:

```txt id="8yjlwm"
Fast page loading and smooth UI
```

---

# Bundle Optimization

Use:

```txt id="6yjlwm"
npm run build
```

React creates optimized production build.

---

# Analyze Bundle Size

Tool:

```txt id="3yjlwm"
webpack-bundle-analyzer
```

---

# Common Performance Problems

| Problem               | Solution       |
| --------------------- | -------------- |
| Frequent re-render    | React.memo     |
| Expensive calculation | useMemo        |
| Function recreation   | useCallback    |
| Large bundle size     | Code splitting |
| Slow search API       | Debounce       |
| Huge list rendering   | Virtualization |

---

# Important Interview Points

## Why React re-renders?

* State changes
* Parent re-render
* Props changes
* Context changes

---

## Production Build Benefits

```txt id="1yjlwm"
Minified JS
Compressed files
Better performance
```
# 9 **How do Authentication and Authorization work in React JS?**

---

# What is Authentication?

Authentication means:

## Verifying who the user is

Example:

* Login with email/password
* JWT token validation
* OAuth login

After successful login:

* User gets authenticated

---

# What is Authorization?

Authorization means:

## Checking what the authenticated user is allowed to access

Example:

* Admin can access dashboard
* User cannot access admin panel

---

# Difference Between Authentication and Authorization

| Authentication    | Authorization                |
| ----------------- | ---------------------------- |
| Who are you?      | What can you access?         |
| Login process     | Permission checking          |
| Verifies identity | Verifies roles/access        |
| Happens first     | Happens after authentication |

---

# React JS Role

React mainly handles:

* UI protection
* Route protection
* Token storage
* User session management

Actual authentication usually happens in:

* Backend API
* Identity provider

Examples:

* JWT
* Firebase
* OAuth
* Azure AD
* Auth0

---

# Common Authentication Flow in React

```txt id="jlwm80"
User Login →
API Validates User →
JWT Token Returned →
React Stores Token →
Token Sent in API Requests →
Backend Validates Token
```

---

# JWT Authentication Flow

## Step 1: User Login

```csharp id="9jlwm9"
POST /api/login
```

User sends:

* Email
* Password

---

## Step 2: Backend Returns JWT Token

Example:

```txt id="jlwm2v"
eyJhbGciOiJIUzI1Ni...
```

---

## Step 3: React Stores Token

Usually in:

* localStorage
* sessionStorage
* HttpOnly cookies

---

# Store Token Example

```javascript id="2jlwm4"
localStorage.setItem("token", token);
```

---

# Step 4: Send Token in API Calls

```javascript id="3jlwm8"
axios.get("/api/users", {
  headers: {
    Authorization: `Bearer ${token}`
  }
});
```

---

# Step 5: Backend Validates Token

Backend checks:

* Signature
* Expiry
* Claims
* Roles

---

# Authentication in React Example

## Login Component

```javascript id="9jlwm3"
const login = async () => {
  const response = await axios.post("/api/login", {
    email,
    password
  });

  localStorage.setItem("token", response.data.token);
};
```

---

# Protected Routes in React

Use route guards.

---

# React Router Example

```javascript id="9jlwm5"
const PrivateRoute = ({ children }) => {
  const token = localStorage.getItem("token");

  return token ? children : <Navigate to="/login" />;
};
```

Usage:

```javascript id="6jlwmq"
<Route
  path="/dashboard"
  element={
    <PrivateRoute>
      <Dashboard />
    </PrivateRoute>
  }
/>
```

---

# Authorization in React

Authorization checks:

* Roles
* Permissions
* Claims

---

# Role-Based Authorization Example

```javascript id="4jlwm6"
const user = {
  role: "Admin"
};
```

---

# Admin Route Protection

```javascript id="8jlwmz"
const AdminRoute = ({ children }) => {
  const role = localStorage.getItem("role");

  return role === "Admin"
    ? children
    : <Navigate to="/unauthorized" />;
};
```

---

# Common Authorization Types

| Type         | Example           |
| ------------ | ----------------- |
| Role-Based   | Admin/User        |
| Claim-Based  | Department access |
| Policy-Based | Business rules    |

---

# React Context for Authentication

Commonly used for:

* Global auth state

---

# AuthContext Example

```javascript id="2jlwmx"
const AuthContext = createContext();
```

---

# Provider Example

```javascript id="7jlwm7"
<AuthContext.Provider value={{ user }}>
  <App />
</AuthContext.Provider>
```

---

# Why Use Context?

Avoid prop drilling.

Allows:

* Access auth state anywhere

---

# Using useContext

```javascript id="5jlwmm"
const { user } = useContext(AuthContext);
```

---

# Token Storage Options

| Storage         | Pros                | Cons                 |
| --------------- | ------------------- | -------------------- |
| localStorage    | Easy                | Vulnerable to XSS    |
| sessionStorage  | Clears on tab close | Still XSS risk       |
| HttpOnly Cookie | More secure         | Backend setup needed |

---

# Best Practice

For production:

## Prefer HttpOnly cookies

Because:

* JS cannot access cookies
* Better security

---

# Refresh Token Flow

Used when:

* Access token expires

Flow:

```txt id="0jlwmq"
Access Token Expired →
Send Refresh Token →
Get New Access Token
```

---

# Common Libraries in React Authentication

| Library          | Purpose                 |
| ---------------- | ----------------------- |
| react-router-dom | Route protection        |
| axios            | API requests            |
| jwt-decode       | Decode JWT              |
| Firebase Auth    | Authentication          |
| Auth0            | OAuth/Auth provider     |
| MSAL             | Azure AD authentication |

---

# Azure AD Authentication Example

Since you work with Azure, common approach is:

## MSAL React

Using:

* Azure Active Directory
* OAuth 2.0
* OpenID Connect

---

# MSAL Example

```javascript id="9jlwm1"
const msalInstance = new PublicClientApplication(msalConfig);
```

---

# Authentication vs Session-Based Authentication

| JWT Authentication | Session Authentication |
| ------------------ | ---------------------- |
| Stateless          | Stateful               |
| Token-based        | Session-based          |
| Better for APIs    | Traditional MVC apps   |
| Scalable           | Server memory needed   |

---

# Real-Time Scenario

## E-Commerce Website

### Authentication

* User logs in

### Authorization

* Admin can manage products
* Customer can place orders only

---

# Common Security Best Practices

| Best Practice                | Reason               |
| ---------------------------- | -------------------- |
| Use HTTPS                    | Protect token        |
| Use token expiry             | Prevent misuse       |
| Use refresh tokens           | Better UX            |
| Avoid storing sensitive data | Security             |
| Validate token on backend    | Never trust frontend |

---

# Important Interview Point

## React handles:

* UI-level protection
* Token management

## Backend handles:

* Real authentication
* Token validation
* Authorization rules

---

# Common Interview Follow-Up Questions

1. Difference between authentication and authorization?
2. What is JWT token?
3. How do protected routes work in React?
4. Where should JWT token be stored?
5. Why are HttpOnly cookies more secure?
6. What is refresh token?
7. How does OAuth work?
8. What is MSAL in React?
9. How do you implement role-based authorization?
10. Is frontend authorization enough for security?

