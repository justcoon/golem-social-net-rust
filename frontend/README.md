# Golem Social Net - Frontend

This is the frontend for the Golem Social Net application, built with Vue 3, TypeScript, and Vite.


## Prerequisites

- Node.js (version 18 or later)
- npm (version 9 or later) or yarn

## Getting Started

Install dependencies

```bash
npm install
```

## Available Scripts

- `npm run dev` - Start the development server
- `npm run build` - Build for production
- `npm run preview` - Preview the production build locally

## Backend Configuration

- **Golem-Hosted (Default)**: `golem build` runs `npx vite build` and `WebFrontend` serves the production bundle directly from `http://localhost:9006/`. API calls go directly to `/v1/social-net`.
- **Vite Dev Server**: For local frontend development with hot-reload, `vite.config.ts` proxies `/api` requests to `http://localhost:9006` (`npm run dev` on `http://localhost:3000`).

Ensure your Golem backend is running and listening on port `9006` for the frontend to function correctly.

## Development Workflow

```bash
npm run dev
```
The dev server will be available at `http://localhost:3000` (while the Golem-hosted production UI is served at `http://localhost:9006/`).


## Screenshots

<div>
  <h3>Timeline</h3>
  <img src="./screenshots/timeline1.png" width="400" alt="Timeline View 1">
  <img src="./screenshots/timeline2.png" width="400" alt="Timeline View 2">

<h3>Profile</h3>
<img src="./screenshots/profile1.png" width="400" alt="Profile View">

<h3>Chat</h3>
<img src="./screenshots/chat1.png" width="400" alt="Chat View 1">
<img src="./screenshots/chat2.png" width="400" alt="Chat View 2">
</div>