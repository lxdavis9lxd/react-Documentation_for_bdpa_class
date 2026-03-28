# React/Vite Scaffold (Graphical)

This file shows a visual scaffold for a React + Vite frontend project.

## 1) Architecture Graph

```mermaid
flowchart TD
    Dev[Developer] --> Cmd[npm create vite@latest client -- --template react]
    Cmd --> Client[React + Vite App]
    Client --> Src[src/]
    Src --> Main[main.jsx]
    Src --> App[App.jsx]
    Src --> Components[components/]
    Src --> Pages[pages/]
    Src --> Services[services/api.js]

    Browser[Browser :5173] --> Vite[Vite Dev Server]
    Vite --> App
    App --> Axios[Axios Service]
    Axios --> API[(Backend API :5000)]
```

## 2) Folder Scaffold Graph

```mermaid
graph LR
    A[client/] --> B[src/]
    A --> C[public/]
    A --> D[index.html]
    A --> E[vite.config.js]
    A --> F[package.json]

    B --> B1[main.jsx]
    B --> B2[App.jsx]
    B --> B3[index.css]
    B --> B4[components/]
    B --> B5[pages/]
    B --> B6[services/]
    B6 --> B7[api.js]
```

## 3) Request Flow Graph

```mermaid
sequenceDiagram
    participant U as User
    participant UI as React UI
    participant AX as Axios Service
    participant API as Express API

    U->>UI: Click action
    UI->>AX: api.get('/health')
    AX->>API: HTTP Request
    API-->>AX: JSON Response
    AX-->>UI: data
    UI-->>U: Render updated UI
```

## 4) Quick Commands

```bash
npm create vite@latest client -- --template react
cd client
npm install
npm install axios
npm run dev
```

## 5) Purpose of Each Core File
- `src/main.jsx`: mounts React app.
- `src/App.jsx`: root app layout/routes.
- `src/services/api.js`: centralized Axios client.
- `vite.config.js`: Vite build/dev configuration.
