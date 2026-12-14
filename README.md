# Edvance — School Management Platform

Edvance is a school-management application built to bring common school operations into a single web interface. The frontend is organised around different school roles, including administrators, teachers and parents.

## Application areas

The current app structure includes sections and components for:

- Administration and school management
- Teacher-facing tools
- Parent-facing views
- Student and class-related workflows
- Attendance, results and subjects
- Fees, salary and payroll-related screens
- Messaging, notifications and PTA communication
- Role-based authentication and shared interface components

The exact features available to each account depend on the connected backend and the current application configuration.

## Tech stack

- Next.js 16 (App Router)
- React 19
- TypeScript and JavaScript
- Tailwind CSS 4
- Recharts
- Socket.IO Client
- Capacitor packages for Android integration
- Lucide React icons

## Run locally

Requirements: Node.js and npm.

```bash
git clone https://github.com/Ammar-git-face/SchoolManagment.git
cd SchoolManagment
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) after the development server starts.

## Available scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Build the application |
| `npm start` | Start the production server |
| `npm run lint` | Run ESLint |

## Backend

This repository contains the frontend. The companion API is maintained separately in [schoolmanagmentApi](https://github.com/Ammar-git-face/schoolmanagmentApi). Configure the frontend's API connection using the environment settings expected by the application; do not place private credentials in client-side variables.

## Deployment

The frontend has been deployed at [edvance-plum.vercel.app](https://edvance-plum.vercel.app). For local development, use the steps above.

## Repository

[Edvance frontend source code](https://github.com/Ammar-git-face/SchoolManagment)
