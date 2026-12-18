# Taskzidio

A personal task management app with a Persian, right-to-left interface, a Kanban board, and email authentication. Built with Nuxt 4, Vue 3, Tailwind CSS, and Supabase.

[Live Demo](https://task-zidio.vercel.app/) · [Getting Started](#getting-started) · [Architecture](#architecture) · [Documentation](#additional-documentation)

## Overview

Taskzidio helps individuals organize daily work, prioritize tasks, and keep track of deadlines. Each account has its own tasks, with a dashboard showing progress across four statuses and highlighting overdue work.

The project combines a responsive Persian UI with Supabase Auth and PostgreSQL. Task ownership is enforced through database Row Level Security (RLS), while shared Vue components and composables keep presentation and data access separate.

## Features

- **Account management:** email/password registration, email confirmation callback, sign-in, password recovery, and sign-out.
- **Task management:** create, view, edit, and delete tasks, with confirmation before deletion.
- **Kanban board:** move tasks between **To Do**, **In Progress**, **Review**, and **Done** using drag and drop or the status selector on each card.
- **Priorities and timing:** assign Low, Medium, or High priority, a due date, and an estimated duration in minutes. A due date or estimated duration is required.
- **Search and filters:** search task titles and combine status and priority filters.
- **Sorting:** sort by newest, oldest, nearest due date, or furthest due date.
- **Dashboard statistics:** view totals, counts by status, and overdue tasks calculated from the user's task data.
- **Persian and RTL interface:** responsive layouts with localized numbers and date display.
- **Form feedback:** field validation, loading states, empty states, error messages, and retry actions.

The current scope is personal task management. Team collaboration, social login, notifications, attachments, and realtime synchronization are not implemented.

## Screenshots

### Dashboard

Task statistics and the four-column Kanban board.

![Taskzidio dashboard with Persian task cards, status columns, and summary statistics](public/dashboard.webp)

### Sign-in

Persian sign-in form with links to registration and password recovery.

![Taskzidio Persian sign-in page with email and password fields](public/login.webp)

## Tech Stack

| Technology | Role |
| --- | --- |
| Nuxt 4 | Application framework, file-based routing, layouts, and data fetching |
| Vue 3 | Components and reactive UI with the Composition API |
| TypeScript | Task models, form inputs, and application logic |
| Tailwind CSS 4 | Styling, design tokens, and responsive layouts |
| `@nuxtjs/supabase` | Supabase integration, session composables, and route protection |
| Supabase Auth | Email/password authentication and recovery flows |
| Supabase PostgreSQL | Task persistence, constraints, and RLS policies |
| Vercel | Hosting for the live demo |

Dependency ranges are defined in [package.json](package.json), with resolved versions recorded in [package-lock.json](package-lock.json). UI state uses Vue reactivity and Nuxt `useState`; icons and statistic rings use inline SVG.

## Getting Started

### Prerequisites

- **Node.js 24.x, version 24.15.0 or later within that major**, following the setup guide. The locked Nuxt version declares `^22.22.3 || ^24.15.0 || >=26.0.0` as its Node.js range.
- **npm**, as bundled with the selected Node.js installation. An exact npm version is not pinned.
- **Git**.
- Your own **Supabase project**, its API URL, and its publishable key.
- **Supabase CLI 3.x**, installed separately, for the migration commands below.

### 1. Clone the repository

```sh
git clone https://github.com/narges-karimian/task-zidio.git
cd task-zidio
```

### 2. Configure the environment

Copy [.env.example](.env.example) to `.env` in a fresh checkout.

**macOS / Linux:**

```sh
cp .env.example .env
```

**PowerShell:**

```powershell
Copy-Item .env.example .env
```

Replace the placeholders with your Supabase project's URL and publishable key. Preserve any existing `.env` rather than overwriting it. See [Environment Variables](#environment-variables) for the required names.

### 3. Install dependencies

```sh
npm ci
```

Installation runs the `postinstall` script, `nuxt prepare`, which generates Nuxt's supporting files. Include development dependencies: they contain the build tools and the Supabase Nuxt module.

### 4. Prepare the database

The [task migration](supabase/migrations/20261106000000_create_tasks.sql) creates the `tasks` table, validation constraints, indexes, update trigger, and ownership policies.

For a fresh Supabase project, run the following from the repository root. Skip `supabase init` if you have already initialized the CLI configuration.

```sh
supabase init
supabase login
supabase link --project-ref YOUR_PROJECT_REF
supabase migration list --remote
supabase db push --dry-run --remote
```

Confirm that the linked project matches your `.env` and review the pending migration before applying it:

```sh
supabase db push --remote
supabase migration list --remote
```

These commands target a hosted database and change its schema. If the project already contains the task table or migration, reconcile its schema and migration history before proceeding. Make sure the project's Data API is enabled.

### 5. Configure authentication URLs

In your development Supabase project, open **Authentication → URL Configuration**:

| Setting | Local development value |
| --- | --- |
| Site URL | `http://localhost:3000` |
| Redirect URL | `http://localhost:3000/confirm` |
| Redirect URL | `http://localhost:3000/reset-password?recovery=1` |

Enable email confirmation for the intended confirmation flow, and configure confirmation and recovery email templates to honor the requested redirect URL. If you use another port or deploy your own instance, update these URLs to match its origin. See the [deployment guide](docs/DEPLOYMENT.md) for production and preview configuration.

### 6. Start development

```sh
npm run dev
```

Open `http://localhost:3000`, or the address reported in your terminal if that port is unavailable. Register an account to start creating tasks.

### 7. Build and preview

```sh
npm run build
npm run preview
```

`preview` serves the production build locally. For Vercel deployment, follow the [deployment guide](docs/DEPLOYMENT.md).

| Script | Command |
| --- | --- |
| `dev` | `nuxt dev` |
| `build` | `nuxt build` |
| `preview` | `nuxt preview` |
| `postinstall` | `nuxt prepare` |

## Environment Variables

| Variable | Description |
| --- | --- |
| `NUXT_PUBLIC_SUPABASE_URL` | API URL of the Supabase project used by this instance |
| `NUXT_PUBLIC_SUPABASE_KEY` | Publishable client key for that same Supabase project |

Both variables are exposed to the client. Use a publishable key; never put a service-role key, secret key, or database password in these variables. Local `.env` files are ignored by Git. Set the variables in your hosting provider for deployment.

## Project Structure

```text
app/
├── app.vue                  # Root layout and page outlet
├── assets/                  # Shared CSS, fonts, and logo
├── components/              # Task forms, board cards, statistics, and UI controls
├── composables/
│   ├── useTasks.ts          # Supabase task queries and mutations
│   └── useDashboardControls.ts # Shared search, filter, and dialog state
├── layouts/                 # Public auth and private application layouts
├── pages/                   # Auth pages, dashboard, and task details
├── types/                   # Task and input types
└── utils/                   # Validation, labels, and date formatting
supabase/
└── migrations/              # Database schema, constraints, and RLS policies
docs/                       # Product, implementation, and deployment documents
public/                     # Favicon and screenshots
.env.example                # Environment variable template
nuxt.config.ts              # Nuxt, Supabase, and Tailwind configuration
package.json                # Dependencies and scripts
package-lock.json           # Resolved dependency versions
tsconfig.json               # TypeScript configuration
```

## Architecture

```mermaid
flowchart LR
    UI[Nuxt pages and Vue components] --> Auth[Supabase Auth]
    UI --> Tasks[useTasks composable]
    Auth --> Session[Authenticated session]
    Session --> API[Supabase Data API]
    Tasks --> API
    API --> RLS[PostgreSQL RLS policies]
    RLS --> DB[(tasks table)]
```

### Frontend and state

Pages compose reusable UI components and use `useTasks` for database operations. `useDashboardControls` shares search, filter, sorting, and dialog state through Nuxt `useState`. Task pages use `useAsyncData` with user-specific cache keys.

Tasks are fetched in batches of 500 until the list is complete. Search, filters, sorting, and statistics are then calculated in the application. This is data-fetching pagination, not a paginated board UI. Successful mutations update or refresh the relevant page data; there is no realtime subscription.

### Authentication

The Supabase Nuxt module protects `/dashboard` and `/tasks/**` and preserves the requested destination for sign-in. Registration stores the user's name in Auth metadata. Confirmation and recovery pages exchange PKCE codes explicitly; password reset also checks the recovery event and session identity before submitting a new password.

The application uses Nuxt's default SSR behavior, with `/reset-password` explicitly rendered on the client.

### Persistence and access control

`useTasks` communicates with Supabase directly through its client; there is no separate custom task API. It maps PostgreSQL column names to the application's TypeScript task model.

The migration assigns ownership using `auth.uid()` and defines separate RLS policies for reading, creating, updating, and deleting tasks. Column-level grants restrict writes to task content. Database constraints complement form validation, and a trigger maintains `updated_at`.

Each task has a title, optional description, status, priority, due date, estimated duration, and timestamps. At least one of the due date or estimated duration must be provided. An overdue task has a due date before the user's local today and is not marked Done.

## Live Demo

**[Open Taskzidio on Vercel](https://task-zidio.vercel.app/)**

The demo presents the Persian RTL interface. Use your own Supabase project when running a separate instance. Deployment verification status is recorded in the [deployment guide](docs/DEPLOYMENT.md).

## Additional Documentation

The following project documents are written in Persian:

- [Product Requirements](docs/PRD.md) — product goals, scope, task rules, and acceptance criteria.
- [Implementation Plan](docs/IMPLEMENTATION_PLAN.md) — development stages and planned verification steps; this is a planning document, not a completion record.
- [Installation and Deployment Guide](docs/DEPLOYMENT.md) — environment setup, migrations, authentication redirects, Vercel configuration, and verification status.

Technical references:

- [Database Migration](supabase/migrations/20261106000000_create_tasks.sql) — task schema, constraints, grants, and ownership policies.
- [Environment Template](.env.example) — required application variables with placeholders.

The repository currently has no automated test suite or test, lint, or type-check scripts. Feature descriptions reflect the implementation; end-to-end deployment verification remains documented separately.
