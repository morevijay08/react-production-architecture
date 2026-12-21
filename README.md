# React Production Architecture

A scalable React + TypeScript starter focused on reusable components, API integration, state management, and a maintainable design system.

## Tech stack

- React + TypeScript
- Vite
- Axios for HTTP requests
- Zustand for client-side global state
- TanStack Query for server state and API caching
- SCSS for styling
- React Router for routing
- Lucide React for icons

## Project structure

```text
src/
├── app/
│   ├── App.tsx
│   └── main.tsx
├── components/
│   └── common/
│       └── Button/
├── features/
│   └── users/
│       └── pages/
├── services/
│   └── api/
├── store/
├── styles/
├── types/
└── utils/
```

## Getting started

```bash
npm install
npm run dev
```

Create a `.env` file based on `.env.example` and set your backend URL:

```env
VITE_API_URL=http://localhost:5000/api
```

## Architecture principles

- Keep API calls in service modules, not inside UI components.
- Use TanStack Query for backend/server data.
- Use Zustand for client-side shared state.
- Keep common UI components reusable and feature-agnostic.
- Keep feature-specific components close to their feature.
