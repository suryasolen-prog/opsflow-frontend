# OpsFlow Frontend

OpsFlow is a web application for managing projects, tasks, and project teams. This repository contains the React frontend; the REST API is maintained separately in the [OpsFlow backend repository](https://github.com/suryasolen-prog/opsflow-backend).

## Live application

- Production: https://opsflow-frontend-omega.vercel.app/
- Backend API: https://opsflow-backend-pkrq.onrender.com

## Features

- Sign in using the backend authentication service.
- View the project and task overview.
- Browse projects and their tasks.
- View project team members.
- Role-aware application navigation and user-management screens.
- Admin user-management interface for listing users, creating users, deleting users, and resetting passwords.

The backend enforces authorization for protected operations. Frontend visibility alone is not a security control.

## Technology stack

- React 19
- Vite
- JavaScript (ES modules)
- Oxlint
- CSS and browser APIs

## Requirements

- Node.js (current LTS recommended)
- npm

## Run locally

1. Clone this repository and enter its directory.
2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a `.env` file in the project root and set the backend URL:

   ```env
   VITE_API_URL=http://localhost:8080
   ```

   For a deployed backend, use its HTTPS base URL instead.

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open the local URL printed by Vite in your terminal.

## Available commands

| Command | Purpose |
|---|---|
| `npm run dev` | Start the local development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run Oxlint |

Before deploying, run:

```bash
npm run lint
npm run build
```

## Deployment

The production frontend is deployed on Vercel. Configure `VITE_API_URL` in the Vercel project environment variables for the environments being deployed. The value should be the backend base URL, without exposing database credentials or JWT signing secrets.

## Related repository

- Backend source and API documentation: https://github.com/suryasolen-prog/opsflow-backend
