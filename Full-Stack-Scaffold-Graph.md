# Full-Stack Scaffold (JS/Express/React/Vite) - Graphical

This file shows a visual scaffold for a full-stack JavaScript app with:
- React + Vite frontend
- Express backend
- Axios API service
- Auth encryption (`bcryptjs`)
- JWT (`jsonwebtoken`)
- CORS (`cors`)

## 1) High-Level Architecture

```mermaid
flowchart LR
    U[User Browser] --> FE[React + Vite Frontend :5173]
    FE --> AX[Axios Service]
    AX --> BE[Express API :5000]

    BE --> CORS[CORS Middleware]
    BE --> AUTH[Auth Routes]
    AUTH --> ENC[bcryptjs Password Hash/Compare]
    AUTH --> JWT[jsonwebtoken Sign/Verify]
    BE --> DATA[(Database or In-Memory Store)]
```

## 2) Full Project Scaffold

```mermaid
graph TD
    ROOT[fullstack-app/] --> CLIENT[client/]
    ROOT --> SERVER[server/]

    CLIENT --> CSRC[src/]
    CSRC --> CAPP[App.jsx]
    CSRC --> CMAIN[main.jsx]
    CSRC --> CPAGES[pages/]
    CSRC --> CSVC[services/api.js]

    SERVER --> SINDEX[index.js]
    SERVER --> SROUTES[routes/auth.js]
    SERVER --> SSVC[services/authService.js]
    SERVER --> SMW[middleware/auth.js]
    SERVER --> SENV[.env]
```

## 3) Auth Flow (Register/Login/Protected)

```mermaid
sequenceDiagram
    participant C as Client (React)
    participant A as API (Express)
    participant S as Auth Service

    C->>A: POST /api/auth/register (email,password)
    A->>S: hashPassword(password)
    S-->>A: passwordHash
    A-->>C: 201 Registered

    C->>A: POST /api/auth/login (email,password)
    A->>S: comparePassword + signToken
    S-->>A: JWT token
    A-->>C: token
    C->>C: Save token (localStorage or cookie)

    C->>A: GET /api/profile (Authorization: Bearer token)
    A->>S: verifyToken(token)
    S-->>A: decoded user payload
    A-->>C: protected data
```

## 4) Middleware Order Graph

```mermaid
flowchart TD
    REQ[Incoming Request] --> M1[express.json()]
    M1 --> M2[cors({ origin, credentials })]
    M2 --> R1[/api/health]
    M2 --> R2[/api/auth/*]
    R2 --> R3[requireAuth (for protected routes)]
    R3 --> CTRL[Controller/Handler]
    CTRL --> RES[JSON Response]
```

## 5) Quick Setup Commands

```bash
mkdir fullstack-app && cd fullstack-app
npm create vite@latest client -- --template react
cd client && npm install axios && cd ..
mkdir server && cd server
npm init -y
npm install express cors dotenv bcryptjs jsonwebtoken
npm install -D nodemon
```

## 6) Security Checklist
- Keep `JWT_SECRET` in `.env` only.
- Hash passwords with `bcryptjs`.
- Verify token on protected routes.
- Restrict CORS origin to frontend URL.
- Use HTTPS and secure cookies in production.
