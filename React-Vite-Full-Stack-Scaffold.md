# React/Vite Scaffold + JS/Express/React/Vite Full-Stack Guide

This document gives you:
- A React + Vite frontend scaffold
- A full-stack JavaScript setup (Express backend + React/Vite frontend)
- API service layer using Axios
- Auth with password encryption (`bcryptjs`)
- JWT auth (`jsonwebtoken`)
- CORS setup (`cors`)

## 1) React + Vite Scaffold (Frontend Only)

## Prerequisites
- Node.js 18+
- npm 9+

## Create App
```bash
npm create vite@latest client -- --template react
cd client
npm install
npm run dev
```

## Suggested Frontend Structure
```txt
client/
  src/
    components/
    pages/
    services/
      api.js
    App.jsx
    main.jsx
```

## Install Axios
```bash
npm install axios
```

## Axios API Service (`client/src/services/api.js`)
```js
import axios from "axios";

const API_BASE_URL = "http://localhost:5000/api";

export const api = axios.create({
  baseURL: API_BASE_URL,
  headers: {
    "Content-Type": "application/json",
  },
});

// Optional: attach JWT token if present
api.interceptors.request.use((config) => {
  const token = localStorage.getItem("token");
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});
```

## Example React Request
```jsx
import { useEffect, useState } from "react";
import { api } from "./services/api";

export default function App() {
  const [message, setMessage] = useState("Loading...");

  useEffect(() => {
    const getHealth = async () => {
      try {
        const res = await api.get("/health");
        setMessage(res.data.message);
      } catch {
        setMessage("API not reachable");
      }
    };

    getHealth();
  }, []);

  return <h1>{message}</h1>;
}
```

## 2) Full-Stack JS Scaffold (Express + React/Vite)

## Monorepo Structure
```txt
fullstack-app/
  client/        # React + Vite
  server/        # Express API
```

## Create Project
```bash
mkdir fullstack-app
cd fullstack-app

# Frontend
npm create vite@latest client -- --template react
cd client && npm install && cd ..

# Backend
mkdir server
cd server
npm init -y
npm install express cors dotenv bcryptjs jsonwebtoken
npm install -D nodemon
```

## Server `package.json` scripts
Add in `server/package.json`:
```json
{
  "scripts": {
    "dev": "nodemon index.js",
    "start": "node index.js"
  }
}
```

## Backend Environment Variables (`server/.env`)
```env
PORT=5000
JWT_SECRET=replace_this_with_a_strong_secret
CLIENT_ORIGIN=http://localhost:5173
```

## Express Server (`server/index.js`)
```js
const express = require("express");
const cors = require("cors");
const dotenv = require("dotenv");

dotenv.config();

const authRoutes = require("./routes/auth");

const app = express();

app.use(
  cors({
    origin: process.env.CLIENT_ORIGIN,
    credentials: true,
  })
);
app.use(express.json());

app.get("/api/health", (req, res) => {
  res.json({ message: "API is running" });
});

app.use("/api/auth", authRoutes);

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

## Auth Encryption Service (`server/services/authService.js`)
```js
const bcrypt = require("bcryptjs");
const jwt = require("jsonwebtoken");

const SALT_ROUNDS = 10;

async function hashPassword(plainPassword) {
  return bcrypt.hash(plainPassword, SALT_ROUNDS);
}

async function comparePassword(plainPassword, hashedPassword) {
  return bcrypt.compare(plainPassword, hashedPassword);
}

function signToken(payload) {
  return jwt.sign(payload, process.env.JWT_SECRET, { expiresIn: "1h" });
}

function verifyToken(token) {
  return jwt.verify(token, process.env.JWT_SECRET);
}

module.exports = {
  hashPassword,
  comparePassword,
  signToken,
  verifyToken,
};
```

## Auth Routes (`server/routes/auth.js`)
```js
const express = require("express");
const {
  hashPassword,
  comparePassword,
  signToken,
} = require("../services/authService");

const router = express.Router();

// Demo in-memory user store (replace with DB in real apps)
const users = [];

router.post("/register", async (req, res) => {
  try {
    const { email, password } = req.body;
    if (!email || !password) {
      return res.status(400).json({ message: "Email and password are required" });
    }

    const existing = users.find((u) => u.email === email);
    if (existing) {
      return res.status(409).json({ message: "User already exists" });
    }

    const passwordHash = await hashPassword(password);
    users.push({ id: users.length + 1, email, passwordHash });

    return res.status(201).json({ message: "User registered" });
  } catch {
    return res.status(500).json({ message: "Server error" });
  }
});

router.post("/login", async (req, res) => {
  try {
    const { email, password } = req.body;
    const user = users.find((u) => u.email === email);

    if (!user) {
      return res.status(401).json({ message: "Invalid credentials" });
    }

    const isMatch = await comparePassword(password, user.passwordHash);
    if (!isMatch) {
      return res.status(401).json({ message: "Invalid credentials" });
    }

    const token = signToken({ userId: user.id, email: user.email });
    return res.json({ token });
  } catch {
    return res.status(500).json({ message: "Server error" });
  }
});

module.exports = router;
```

## JWT Middleware (`server/middleware/auth.js`)
```js
const { verifyToken } = require("../services/authService");

function requireAuth(req, res, next) {
  const authHeader = req.headers.authorization;
  const token = authHeader && authHeader.startsWith("Bearer ")
    ? authHeader.split(" ")[1]
    : null;

  if (!token) {
    return res.status(401).json({ message: "Missing token" });
  }

  try {
    const decoded = verifyToken(token);
    req.user = decoded;
    return next();
  } catch {
    return res.status(401).json({ message: "Invalid or expired token" });
  }
}

module.exports = { requireAuth };
```

## Protected Route Example
```js
const express = require("express");
const { requireAuth } = require("../middleware/auth");

const router = express.Router();

router.get("/profile", requireAuth, (req, res) => {
  res.json({ message: "Protected profile data", user: req.user });
});

module.exports = router;
```

## Frontend Auth API Calls (Axios)
```js
import { api } from "./api";

export async function registerUser(payload) {
  const res = await api.post("/auth/register", payload);
  return res.data;
}

export async function loginUser(payload) {
  const res = await api.post("/auth/login", payload);
  const token = res.data.token;
  localStorage.setItem("token", token);
  return res.data;
}

export async function getProfile() {
  const res = await api.get("/profile");
  return res.data;
}
```

## Run Full Stack
In terminal 1:
```bash
cd server
npm run dev
```

In terminal 2:
```bash
cd client
npm run dev
```

## Security Notes (Important)
- Never commit `.env` files.
- Use strong `JWT_SECRET` values.
- Use HTTPS in production.
- Add rate limiting for auth endpoints.
- Move users from memory to a real database (PostgreSQL, MongoDB, etc.).
- Prefer secure cookies for tokens in production apps.

## Quick Recap
This setup includes:
- React + Vite frontend scaffold
- Express API backend
- Axios API service layer
- Password encryption with `bcryptjs`
- JWT auth with `jsonwebtoken`
- CORS configuration with `cors`
