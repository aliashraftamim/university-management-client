# College Management System

A role-based university management frontend built with React, TypeScript, Ant Design, and Redux Toolkit Query — with separate dashboards and route trees for admins, faculty, and students.

## Overview

This is the client side of a university management system. It talks to a companion REST API (expected at `http://localhost:5000/api/v1/`) for authentication, academic management, and user management. Auth state is persisted across reloads, and expired access tokens are refreshed automatically through a refresh-token flow.

## Features

- **Role-based routing** — separate `/admin`, `/faculty`, and `/student` route trees generated from path configuration, wrapped in a protected layout with a dynamic sidebar.

- **Authentication** — login/register pages, JWT decoding for the current user, persisted auth state via `redux-persist`, and automatic access-token refresh on `401` responses.

- **Academic management (admin)** — create and list academic faculties, departments, and semesters.

- **User management (admin)** — create admins, faculty, and students; view student data.

- **Faculty views** — faculty dashboard and offered-course page.

- **Reusable form components** — `PHForm`, `PHInput`, `PHSelect`, and `PHDatePicker` built on React Hook Form, with Zod schemas for validation.

- **Data fetching** — RTK Query API slices per domain (auth, academic management, user management) with toast notifications via Sonner.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Framework | React 18 + TypeScript |
| Build tool | Vite 5 |
| UI | Ant Design 5 |
| State / data | Redux Toolkit, RTK Query, redux-persist |
| Routing | React Router 6 |
| Forms | React Hook Form + Zod |
| Auth | JWT (jwt-decode) |

## Getting Started

### Prerequisites

- Node.js and npm

- The companion backend API running locally on port `5000` (the base URL is currently set in `src/redux/api/baseApi.ts`)

### Installation & Run

```bash
git clone https://github.com/aliashraftamim/College-Management-System.git
cd College-Management-System
npm install
npm run dev
```

Then open the Vite dev URL (default `http://localhost:5173`).

### Build

```bash
npm run build    # type-check + production build
npm run preview  # preview the production build
```

## Project Structure

```text
src/
├── components/
│   ├── form/        # PHForm, PHInput, PHSelect, PHDatePicker
│   └── layout/      # MainLayout, SideBar, ProtectedRoute
├── constents/       # Global + semester constants
├── pages/
│   ├── admin/       # Admin dashboard, academic + user management
│   ├── faculty/     # Faculty dashboard, offered courses
│   └── Login.tsx / Register.tsx / About.tsx / Contact.tsx
├── redux/
│   ├── api/         # baseApi with token refresh handling
│   └── features/    # auth slice + API, admin API slices
├── routes/          # admin / faculty path configs + router
├── schemas/         # Zod form schemas
├── types/           # Shared TypeScript types
└── utils/           # Route/sidebar generators, token verification
```

## Scripts

| Script | Description |
| --- | --- |
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Type-check and build for production |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |
