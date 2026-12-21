# React Production Architecture

A focused React + TypeScript project for learning and building five production-ready frontend foundations.

## Scope

1. **API Integration** — Axios configuration, API service classes, request/response interceptors, and TanStack Query.
2. **Font Libraries** — Font setup, typography, and icon libraries.
3. **Reusable Components** — Shared Button, Input, Select, Table, Modal, and Form components.
4. **Design CSS / Styles** — SCSS variables, mixins, global styles, themes, and component styles.
5. **Store Management** — Zustand for client-side global state and TanStack Query for server state.

## Project structure

```text
src/
├── app/                 # App entry and providers
├── assets/
│   └── fonts/           # Locally hosted font files
├── components/
│   └── common/          # Reusable UI components
├── services/
│   └── api/             # Axios instance and API configuration
├── store/               # Zustand stores
├── styles/              # SCSS design system
├── types/               # Shared TypeScript types
└── utils/               # Shared helper functions
```

## Getting started

```bash
npm install
npm run dev
```

Create a `.env` file based on `.env.example` and configure your backend:

```env
VITE_API_URL=http://localhost:5000/api
```

## Architecture rules

- Keep HTTP requests in API service modules, not in UI components.
- Use TanStack Query for remote/server data and caching.
- Use Zustand for shared client-side state.
- Keep reusable components independent of feature-specific business logic.
- Centralize design tokens and typography in the styles system.
