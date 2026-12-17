# SkyBase — Aviation Ground Operations & Inventory Management

[![Next.js](https://img.shields.io/badge/Next.js-15.5.7-black?logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.1.0-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.x-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![CI](https://github.com/hisyamardnsyahx/SkyBase-Garuda-PAD/actions/workflows/ci.yml/badge.svg)](https://github.com/hisyamardnsyahx/SkyBase-Garuda-PAD/actions/workflows/ci.yml)

**SkyBase** is a role-based aviation operations dashboard built with Next.js App Router and TypeScript. It serves as a unified operational workspace for **Groundcrew**, **Warehouse**, and **Supervisor** teams to manage **DOC** (Document) and **ASE** (Aviation Support Equipment) inventories, aircraft validations, warehouse requests, flight schedules, and PDF operational reports.

## UI Preview

![SkyBase sign-in screen](docs/screenshots/homepage.png)

---

## Table of Contents

- [UI Preview](#ui-preview)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Available Scripts](#available-scripts)
- [Role-Based Routes](#role-based-routes)
- [API & Documentation](#api--documentation)
- [CI/CD](#cicd)

---

## Key Features

- **Role-Based Access & Navigation**: Dedicated dashboards and route groups for `Groundcrew`, `Warehouse`, and `Supervisor` with persistent auth context and token-based session handling.
- **DOC & ASE Inventory Control**: Manage warehouse stock, groundcrew stock, item transfers to aircraft, and item replacement workflows during inspections.
- **Aircraft Validation & Inspection**: Track flight schedules by aircraft registration, validate onboard DOC/ASE readiness, and inspect flight status.
- **Warehouse Request Workflow**: Submit, review, approve/reject, and audit warehouse stock requests with history tracking.
- **Flight & Account Management**: Supervisor tools for scheduling/rescheduling flights and creating/editing Groundcrew & Warehouse user accounts.
- **PDF Report Generation**: Client-side operational flight and inventory recapitulation reports generated via `jspdf` and `jspdf-autotable`.
- **Real-Time Role-Filtered Notifications**: Centralized notification feed and header popover filtered by user role.

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| **Framework** | Next.js 15.5.7 (App Router, Turbopack) |
| **UI Library** | React 19.1.0, Radix UI (`label`, `popover`, `slot`), Lucide Icons |
| **Language** | TypeScript 5 (`strict: true`) |
| **Styling** | Tailwind CSS 4 (`@tailwindcss/postcss`, `tw-animate-css`), custom Glassmorphism UI |
| **Utilities** | `date-fns`, `react-day-picker`, `clsx`, `tailwind-merge`, `class-variance-authority` |
| **Reporting** | `jspdf`, `jspdf-autotable` |
| **Quality & Testing** | ESLint 9 (`eslint-config-next`), Playwright (`@playwright/test`) |

---

## Project Structure

```text
.
├── .github/
│   └── workflows/
│       └── ci.yml                       # Automated lint, typecheck, and build CI
├── docs/
│   ├── API_DOCUMENTATION.md             # REST API reference (Laravel Sanctum)
│   ├── openapi.json                     # OpenAPI / Swagger specification
│   ├── Skybase_API.postman_collection.json
│   └── SRS-SkyBase-3-Des-2025.pdf       # Software Requirements Specification
├── public/                              # Static SVG icons and brand assets
├── src/
│   ├── app/
│   │   ├── (dashboard)/
│   │   │   ├── groundcrew/              # Groundcrew dashboard, stock, validation, reports
│   │   │   ├── warehouse/               # Warehouse dashboard, inventory, requests, history
│   │   │   ├── supervisor/              # Supervisor dashboard, flights, accounts, reports
│   │   │   ├── notifications/           # Notification list & detail views
│   │   │   └── profile/                 # Shared profile route
│   │   ├── globals.css                  # Tailwind 4 theme & global styles
│   │   ├── layout.tsx                   # Root layout & Geist fonts
│   │   └── page.tsx                     # Login landing page
│   ├── component/                       # Shared UI & layout components (GlassCard, Sidebar, Topbar, etc.)
│   ├── components/                      # Base UI primitives
│   ├── context/                         # AuthContext & NotificationContext
│   ├── hooks/                           # Custom React hooks
│   ├── lib/
│   │   ├── api/skybase.ts               # Typed API client for SkyBase backend
│   │   ├── auth/storage.ts              # Token & user session storage helpers
│   │   ├── pdfGenerator.ts              # PDF report builder
│   │   └── utils.ts                     # Shared utility functions
│   └── types/                           # TypeScript API & domain interfaces
├── tests/                               # Playwright test directory
├── .env.example                         # Environment variable template
├── eslint.config.mjs                    # ESLint flat configuration
├── next.config.ts                       # Next.js configuration
├── package.json
└── tsconfig.json                        # TypeScript compiler configuration
```

---

## Getting Started

### Prerequisites

- **Node.js** `>= 20.x` (LTS recommended)
- **npm** `>= 10.x` (or `pnpm`)

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/hisyamardnsyahx/SkyBase-Garuda-PAD.git
   cd SkyBase-Garuda-PAD
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Configure environment variables**

   ```bash
   cp .env.example .env.local
   ```

   Update `NEXT_PUBLIC_API_BASE_URL` in `.env.local` if you are pointing to a local backend instance (e.g., `http://localhost:8080/api`).

4. **Run the development server**

   ```bash
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Environment Variables

| Variable | Description | Default |
| --- | --- | --- |
| `NEXT_PUBLIC_API_BASE_URL` | Base URL for the SkyBase Laravel Sanctum REST API | `https://skybase.novarentech.web.id/api` |

---

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start Next.js development server with Turbopack |
| `npm run build` | Build production bundle with Turbopack |
| `npm run start` | Start production server |
| `npm run lint` | Run ESLint across the codebase |
| `npx tsc --noEmit` | Run TypeScript strict type-checking |

---

## Role-Based Routes

| Role | Primary Routes |
| --- | --- |
| **Groundcrew** | `/groundcrew/dashboard`, `/groundcrew/stok-barang`, `/groundcrew/validasi-barang`, `/groundcrew/laporan`, `/groundcrew/profile` |
| **Warehouse** | `/warehouse/dashboard`, `/warehouse/inventaris`, `/warehouse/request`, `/warehouse/riwayat`, `/warehouse/laporan`, `/warehouse/profile` |
| **Supervisor** | `/supervisor/dashboard`, `/supervisor/penerbangan`, `/supervisor/manajemen-akun`, `/supervisor/laporan`, `/supervisor/profile` |
| **Shared** | `/notifications`, `/notifications/[id]`, `/profile` |

---

## API & Documentation

This frontend integrates with a Laravel Sanctum REST API via [`src/lib/api/skybase.ts`](src/lib/api/skybase.ts). Detailed API contracts and requirement specifications are located in [`docs/`](docs/):

- [`docs/API_DOCUMENTATION.md`](docs/API_DOCUMENTATION.md) — Endpoint guide, authentication, and test credentials
- [`docs/openapi.json`](docs/openapi.json) — Machine-readable API schema
- [`docs/Skybase_API.postman_collection.json`](docs/Skybase_API.postman_collection.json) — Ready-to-import Postman collection
- [`docs/SRS-SkyBase-3-Des-2025.pdf`](docs/SRS-SkyBase-3-Des-2025.pdf) — Software Requirements Specification

---

## CI/CD

GitHub Actions workflow at [`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs on every push and pull request to `main`:

1. `npm ci`
2. `npm run lint`
3. `npx tsc --noEmit`
4. `npm run build`
