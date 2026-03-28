# React One-Page Cheat Sheet (Beginner)

Use this as a quick reference while building your app.

## Quick Setup
```bash
npm create vite@latest my-app -- --template react
cd my-app
npm install
npm install react-router-dom axios
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

## 20 Essentials (Fast Version)

1. Components
- Reusable UI pieces.
- Keep components small and focused.

2. JSX
- HTML-like syntax inside JavaScript.
- Use `className`, not `class`.

3. useState
- Stores local state.
- Call setter to re-render UI.

4. Event Handlers
- Functions for `onClick`, `onChange`, `onSubmit`.

5. Props
- Parent passes data to child.
- Read-only in child.

6. Conditional Rendering
- Use `if`, ternary `? :`, and `&&`.

7. Lists + key
- Render with `.map()`.
- Use stable unique `key`.

8. useEffect
- Side effects: API calls, timers, subscriptions.
- Watch dependencies.

9. Controlled Forms
- Input value comes from state.
- Update with `onChange`.

10. Imports
- Named: `import { useState } from "react"`
- Default: `import React from "react"`
- Object/module: `import * as api from "./api"`

11. Folder Structure
- Common folders: `components`, `pages`, `hooks`, `services`, `utils`.

12. React Router DOM
- `BrowserRouter`, `Routes`, `Route`, `Link`, `useNavigate`.

13. Axios API Calls
- Keep API logic in `services`.

14. Loading + Error States
- Always handle loading and failure in UI.

15. Tailwind CSS
- Utility classes for fast styling.
- Learn spacing, flex/grid, breakpoints.

16. shadcn/ui
- Prebuilt, customizable components on Tailwind.

17. Custom Hooks
- Reuse logic like fetching, local storage, debounce.

18. Local vs Global State
- Start local, move global only when needed.

19. Debugging
- Use browser console + React DevTools.

20. Build Habits
- Build in small steps.
- Commit often.
- Keep code readable.

## Mini Snippets

Counter:
```jsx
import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>Count: {count}</button>;
}
```

Axios call:
```jsx
import { useEffect, useState } from "react";
import axios from "axios";

export default function Users() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    const run = async () => {
      try {
        const res = await axios.get("https://jsonplaceholder.typicode.com/users");
        setUsers(res.data);
      } catch (err) {
        setError("Failed to load users");
      } finally {
        setLoading(false);
      }
    };
    run();
  }, []);

  if (loading) return <p>Loading...</p>;
  if (error) return <p>{error}</p>;
  return <ul>{users.map((u) => <li key={u.id}>{u.name}</li>)}</ul>;
}
```

Router starter:
```jsx
import { BrowserRouter, Routes, Route, Link } from "react-router-dom";

function Home() { return <h2>Home</h2>; }
function About() { return <h2>About</h2>; }

export default function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Home</Link> | <Link to="/about">About</Link>
      </nav>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
      </Routes>
    </BrowserRouter>
  );
}
```

## Beginner Daily Checklist
- Build one small feature per day.
- Practice state, forms, and API fetches repeatedly.
- Read and fix every error message.
- Refactor repeated code into components or hooks.
