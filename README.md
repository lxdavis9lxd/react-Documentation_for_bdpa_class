# 20 Top Things To Know To Build a Successful React App

This guide is for beginners who want a practical checklist of the most important React concepts and tools.

## Quick Access Versions
- One-page cheat sheet: [React-One-Page-Cheat-Sheet.md](React-One-Page-Cheat-Sheet.md)
- Project-based first app flow: [React-First-App-Step-by-Step.md](React-First-App-Step-by-Step.md)
- React/Vite + full-stack scaffold (Axios, JWT, CORS, auth encryption): [React-Vite-Full-Stack-Scaffold.md](React-Vite-Full-Stack-Scaffold.md)
- Graphical React/Vite scaffold: [React-Vite-Scaffold-Graph.md](React-Vite-Scaffold-Graph.md)
- Graphical full-stack scaffold: [Full-Stack-Scaffold-Graph.md](Full-Stack-Scaffold-Graph.md)

## 1) Components Are Building Blocks
- React apps are made of reusable pieces called components.
- Start with small components, then combine them into pages.

Example:

```jsx
function Welcome() {
	return <h1>Hello React</h1>;
}
```

## 2) JSX: HTML-Like Syntax in JavaScript
- JSX lets you write UI in a way that looks like HTML inside JavaScript.
- Use `className` instead of `class`.

Example:

```jsx
function Header() {
	return <h1 className="text-2xl font-bold">My React App</h1>;
}
```

## 3) `useState`: Local Component State
- Use state for values that change on screen (inputs, toggles, counters).
- Updating state triggers a re-render.

Example:

```jsx
import { useState } from "react";

function Counter() {
	const [count, setCount] = useState(0);
	return <button onClick={() => setCount(count + 1)}>Count: {count}</button>;
}
```

## 4) Functions and Event Handlers
- Most React logic lives in functions.
- Event handlers are functions passed to elements like `onClick`, `onChange`, `onSubmit`.

Example:

```jsx
function SaveButton() {
	const handleSave = () => {
		alert("Saved");
	};

	return <button onClick={handleSave}>Save</button>;
}
```

## 5) Props: Pass Data to Child Components
- Props are inputs to components.
- Parent passes data down, child receives it.

Example:

```jsx
function UserCard({ name }) {
	return <p>{name}</p>;
}
```

## 6) Conditional Rendering
- Show different UI based on conditions.
- Common patterns: `if`, ternary `? :`, and `&&`.

Examples:

```jsx
// 1) if statement
function StatusMessage({ isLoggedIn }) {
	if (isLoggedIn) {
		return <p>Welcome back!</p>;
	}

	return <p>Please log in.</p>;
}
```

```jsx
// 2) Ternary operator
function CartSummary({ itemCount }) {
	return (
		<p>{itemCount > 0 ? `You have ${itemCount} item(s) in your cart.` : "Your cart is empty."}</p>
	);
}
```

```jsx
// 3) Logical AND (show only when true)
function AdminBadge({ isAdmin }) {
	return <div>{isAdmin && <span>Admin</span>}</div>;
}
```

## 7) Lists and `key`
- Use `.map()` to render lists.
- Each item needs a stable `key` (usually an id).

Example:

```jsx
function TodoList({ todos }) {
	return (
		<ul>
			{todos.map((todo) => (
				<li key={todo.id}>{todo.text}</li>
			))}
		</ul>
	);
}
```

## 8) `useEffect`: Side Effects
- Use `useEffect` for API calls, subscriptions, timers, and syncing with outside systems.
- Understand dependency arrays to avoid infinite loops.

Example:

```jsx
import { useEffect, useState } from "react";

function Clock() {
	const [time, setTime] = useState(new Date().toLocaleTimeString());

	useEffect(() => {
		const id = setInterval(() => {
			setTime(new Date().toLocaleTimeString());
		}, 1000);

		return () => clearInterval(id);
	}, []);

	return <p>{time}</p>;
}
```

## 9) Form Handling (Controlled Inputs)
- Inputs should usually be controlled by state.
- Keep form values in state and update with `onChange`.

Example:

```jsx
import { useState } from "react";

function NameForm() {
	const [name, setName] = useState("");

	return (
		<form>
			<input value={name} onChange={(e) => setName(e.target.value)} placeholder="Your name" />
			<p>Hello, {name || "friend"}</p>
		</form>
	);
}
```

## 10) Import Basics: Named vs Default Imports
- Named import (from `{}`):

```js
import { useState, useEffect } from "react";
```

- Default import (no `{}`):

```js
import React from "react";
```

- Importing an object/module and using it:

```js
import * as mathUtils from "./utils/math";
```

## 11) File and Folder Structure Matters
- Keep project organized: `components`, `pages`, `hooks`, `services`, `utils`.
- Clean structure saves time as the app grows.

Example:

```txt
src/
	components/
		Navbar.jsx
	pages/
		Home.jsx
	services/
		api.js
	hooks/
		useAuth.js
```

## 12) React Router DOM (Navigation)
- Use `react-router-dom` for multi-page behavior in a single-page app.
- Core pieces: `BrowserRouter`, `Routes`, `Route`, `Link`, `useNavigate`.

Example:

```jsx
import { BrowserRouter, Routes, Route, Link } from "react-router-dom";

function Home() {
	return <h2>Home</h2>;
}

function About() {
	return <h2>About</h2>;
}

function App() {
	return (
		<BrowserRouter>
			<Link to="/">Home</Link> | <Link to="/about">About</Link>
			<Routes>
				<Route path="/" element={<Home />} />
				<Route path="/about" element={<About />} />
			</Routes>
		</BrowserRouter>
	);
}
```

## 13) API Requests with Axios
- Axios is a popular library for HTTP requests.
- Keep API logic in a `services` folder for cleaner components.

Example:

```js
import axios from "axios";

export const api = axios.create({
	baseURL: "https://example.com/api",
});
```

## 14) Async/Await and Error Handling
- Wrap API calls in `try/catch`.
- Always handle loading and error states in the UI.

Example:

```jsx
async function loadPosts() {
	try {
		const res = await api.get("/posts");
		setPosts(res.data);
	} catch (error) {
		setError("Failed to fetch posts");
	}
}
```

## 15) Tailwind CSS for Fast Styling
- Tailwind uses utility classes to style quickly.
- Learn spacing, layout, typography, and responsive breakpoints (`sm`, `md`, `lg`).

Example:

```jsx
function Card() {
	return (
		<div className="rounded-xl border p-4 shadow-sm md:p-6">
			<h3 className="text-lg font-semibold">Profile</h3>
			<p className="text-gray-600">Responsive Tailwind card.</p>
		</div>
	);
}
```

## 16) shadcn/ui for Ready-Made Components
- shadcn/ui provides clean, customizable components built with Tailwind.
- Great for building professional UI faster.

Example:

```jsx
import { Button } from "@/components/ui/button";

function SaveAction() {
	return <Button>Save Changes</Button>;
}
```

## 17) Reusable Custom Hooks
- If logic repeats, move it into a custom hook.
- Example: `useFetch`, `useLocalStorage`, `useDebounce`.

Example:

```jsx
import { useEffect, useState } from "react";

function useWindowWidth() {
	const [width, setWidth] = useState(window.innerWidth);

	useEffect(() => {
		const onResize = () => setWidth(window.innerWidth);
		window.addEventListener("resize", onResize);
		return () => window.removeEventListener("resize", onResize);
	}, []);

	return width;
}
```

## 18) State Scope: Local vs Global
- Start with local state.
- Move to global state only when needed (Context API, Zustand, Redux Toolkit).

Example:

```jsx
// Local state (inside one component)
const [theme, setTheme] = useState("light");

// Global state idea (Context)
<ThemeProvider>
	<App />
</ThemeProvider>
```

## 19) Debugging and DevTools
- Use browser DevTools and React DevTools extension.
- Read console errors carefully. They usually tell you exactly where the issue is.

Example:

```jsx
useEffect(() => {
	console.log("Current users state:", users);
}, [users]);
```

## 20) Build Habits That Make You Successful
- Break features into small tasks.
- Commit often with clear messages.
- Test each component as you build it.
- Keep code readable and consistent.

Example flow:

```txt
1. Build Navbar component
2. Commit: "Add responsive navbar"
3. Build users API page
4. Commit: "Fetch and render users list"
```

---

## Suggested Starter Stack
- React + Vite
- React Router DOM
- Axios
- Tailwind CSS
- shadcn/ui

## Beginner Success Checklist
- You can create and use components.
- You understand `useState` and `useEffect`.
- You can fetch API data with Axios.
- You can navigate with React Router DOM.
- You can style with Tailwind.
- You can build UI faster with shadcn/ui.
- You understand imports (`{}` named, default, and `* as`).

If you master these 20 topics, you will be in a strong position to build real React applications with confidence.