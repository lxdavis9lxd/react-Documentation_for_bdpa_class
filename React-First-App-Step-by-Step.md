# React First App: Step-by-Step Build Flow (Beginner)

Goal: Build a simple app with routing, API data, Tailwind styling, and optional shadcn/ui components.

## Project You Will Build
A small "Task + Users" app with:
- Home page
- Tasks page (add/remove tasks)
- Users page (fetched with Axios)
- Navigation with React Router DOM
- Tailwind styling
- Optional shadcn/ui button/input

## Step 1: Create the App
```bash
npm create vite@latest react-first-app -- --template react
cd react-first-app
npm install
```

## Step 2: Install Core Packages
```bash
npm install react-router-dom axios
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

## Step 3: Configure Tailwind
Update `tailwind.config.js`:
```js
export default {
  content: ["./index.html", "./src/**/*.{js,ts,jsx,tsx}"],
  theme: { extend: {} },
  plugins: [],
};
```

Replace `src/index.css` with:
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

## Step 4: Create Folder Structure
Inside `src`, create:
- `components`
- `pages`
- `services`

## Step 5: Set Up Router in App
Replace `src/App.jsx`:
```jsx
import { BrowserRouter, Routes, Route, Link } from "react-router-dom";
import Home from "./pages/Home";
import Tasks from "./pages/Tasks";
import Users from "./pages/Users";

export default function App() {
  return (
    <BrowserRouter>
      <div className="mx-auto max-w-3xl p-6">
        <h1 className="mb-4 text-3xl font-bold">React First App</h1>
        <nav className="mb-6 flex gap-4">
          <Link to="/" className="text-blue-600">Home</Link>
          <Link to="/tasks" className="text-blue-600">Tasks</Link>
          <Link to="/users" className="text-blue-600">Users</Link>
        </nav>

        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/tasks" element={<Tasks />} />
          <Route path="/users" element={<Users />} />
        </Routes>
      </div>
    </BrowserRouter>
  );
}
```

## Step 6: Add Home Page
Create `src/pages/Home.jsx`:
```jsx
export default function Home() {
  return (
    <section>
      <h2 className="mb-2 text-xl font-semibold">Welcome</h2>
      <p>Practice core React skills: state, routing, and API calls.</p>
    </section>
  );
}
```

## Step 7: Build Tasks Page with useState
Create `src/pages/Tasks.jsx`:
```jsx
import { useState } from "react";

export default function Tasks() {
  const [input, setInput] = useState("");
  const [tasks, setTasks] = useState([]);

  const addTask = () => {
    if (!input.trim()) return;
    setTasks((prev) => [...prev, { id: Date.now(), text: input }]);
    setInput("");
  };

  const removeTask = (id) => {
    setTasks((prev) => prev.filter((t) => t.id !== id));
  };

  return (
    <section>
      <h2 className="mb-2 text-xl font-semibold">Tasks</h2>
      <div className="mb-4 flex gap-2">
        <input
          className="w-full rounded border p-2"
          value={input}
          onChange={(e) => setInput(e.target.value)}
          placeholder="Enter task"
        />
        <button className="rounded bg-black px-4 py-2 text-white" onClick={addTask}>
          Add
        </button>
      </div>

      <ul className="space-y-2">
        {tasks.map((task) => (
          <li key={task.id} className="flex items-center justify-between rounded border p-2">
            <span>{task.text}</span>
            <button className="text-red-600" onClick={() => removeTask(task.id)}>
              Delete
            </button>
          </li>
        ))}
      </ul>
    </section>
  );
}
```

## Step 8: Build Users Page with Axios + useEffect
Create `src/services/api.js`:
```js
import axios from "axios";

export const api = axios.create({
  baseURL: "https://jsonplaceholder.typicode.com",
});
```

Create `src/pages/Users.jsx`:
```jsx
import { useEffect, useState } from "react";
import { api } from "../services/api";

export default function Users() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    const fetchUsers = async () => {
      try {
        const res = await api.get("/users");
        setUsers(res.data);
      } catch (err) {
        setError("Could not load users");
      } finally {
        setLoading(false);
      }
    };

    fetchUsers();
  }, []);

  if (loading) return <p>Loading users...</p>;
  if (error) return <p className="text-red-600">{error}</p>;

  return (
    <section>
      <h2 className="mb-2 text-xl font-semibold">Users</h2>
      <ul className="space-y-2">
        {users.map((user) => (
          <li key={user.id} className="rounded border p-2">
            {user.name} ({user.email})
          </li>
        ))}
      </ul>
    </section>
  );
}
```

## Step 9: Run the App
```bash
npm run dev
```

## Step 10: Optional shadcn/ui Setup
Run:
```bash
npx shadcn@latest init
```
Then replace plain buttons/inputs with shadcn components for cleaner UI.

## Step 11: Understand Imports You Used
- Named: `import { useState, useEffect } from "react"`
- Default: `import Home from "./pages/Home"`
- Object-style module import: `import * as icons from "lucide-react"` (optional pattern)

## Step 12: What to Build Next
- Add edit task feature.
- Add route guards/auth.
- Add loading skeleton components.
- Deploy to Vercel or Netlify.

## Common Beginner Mistakes
- Forgetting `key` in mapped lists.
- Updating state directly instead of using setter.
- Missing dependency array handling in `useEffect`.
- Not handling loading/error states on API calls.

## Success Criteria
You are done when:
- Routes work: Home, Tasks, Users.
- You can add and delete tasks.
- Users load from API using Axios.
- App is styled with Tailwind.
- You understand why each import type is used.
