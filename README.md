# EduSphere Web Portal

React and TypeScript web client for EduSphere, a university management system for students, faculty, Student Affairs and admins.

EduSphere was built as a graduation project for the Faculty of Management, Economics and Business Technology at the Egyptian Russian University (ERU). This repository holds the web front end. The REST API, real-time notifications and the AI academic advisor live in the [backend repository](#related-repository).

> **Project status:** integration in progress. The app has a typed API service layer for the EduSphere Laravel API, token-based login through an `AuthContext`, and screens for students, faculty, Student Affairs, admins and the AI advisor. Most screens now load their data from the API. The dashboard and timetable still show sample data, and QR scanning and live notifications are not wired up yet. The API contract also still needs alignment with the backend; see [Known limitations](#known-limitations). Without `VITE_API_BASE_URL`, the app runs in demo mode.

---

## Table of contents

- [Overview](#overview)
- [User roles](#user-roles)
- [Screens and features](#screens-and-features)
- [AI Academic Advisor](#ai-academic-advisor)
- [Authentication](#authentication)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [API overview](#api-overview)
- [Integration status](#integration-status)
- [Known limitations](#known-limitations)
- [Related repository](#related-repository)
- [Author](#author)

---

## Overview

University staff and students often juggle separate systems, paper forms and spreadsheets for registration, grades, attendance and service requests. The EduSphere portal brings these into one responsive dashboard on top of the EduSphere API. Students register for courses and track their progress, faculty manage grades, students submit requests to Student Affairs, admins review users and requests, and students can ask the AI advisor which courses to take next.

## User roles

| Role | Screens in this repository |
| --- | --- |
| **Student** | Dashboard, timetable, add/drop courses, attendance, Student Affairs requests, AI recommendations, curriculum progress, records and enrollment |
| **Faculty member** | Faculty Portal: their sections, grade entry per component, course materials and grade analytics |
| **Student Affairs** | Request handling, through the admin panel's approve/reject actions |
| **Admin** | Admin Panel: users, students, requests and roles overview, with request approval |

All screens appear in one sidebar. The app does not change the menu or guard routes by role yet. The backend enforces role access on its side.

## Screens and features

| Route | Screen | Data source | What it does |
| --- | --- | --- | --- |
| `/login` | Login | API | Email and password login through `AuthContext`, with a language selector (English, Arabic, French) |
| `/dashboard` | Dashboard | Sample data | Stat cards, today's classes, pending assignments, recent grades and quick actions |
| `/timetable` | Timetable | Sample data | Weekly and daily class grid |
| `/courses` | Add/Drop Courses | API | Lists the sections the student can register for and their current enrollments. Registers through the backend's registration endpoint, where prerequisites, capacity, conflicts and credit limits are checked, and drops a course by deleting the enrollment. |
| `/attendance` | Attendance | API plus simulated values | Shows sections as today's lectures and enrollments as per-course attendance. The "Scan QR" button is simulated, and the attendance percentages are random placeholder values. |
| `/faculty` | Faculty Portal | API | Picks a section, loads its grade components, enrolled students and course materials, and saves a score per student and component |
| `/student-affairs` | Student Affairs | API | Submits a request (withdrawal, postponement, data update, medical excuse, complaint or graduation application), lists previous requests, and shows a graduation check |
| `/student-services` | Student Affairs | API | Alias of `/student-affairs` |
| `/recommendations` | AI Recommendations | API | AI course advisor; see [AI Academic Advisor](#ai-academic-advisor) |
| `/curriculum` | Curriculum Management | API | Transcript by semester, CGPA and graduation progress |
| `/records` | Records and Enrollment | API | Student profile, current enrollments and honor status |
| `/admin` | Admin Panel | API | Counts of users, students, pending requests and roles; a requests list with approve and reject buttons; an API status indicator |
| `*` | Not found | n/a | 404 page |

The header shows the signed-in user's name and role and has a logout button. The settings routes (`/settings/password`, `/settings/account`) currently render the dashboard. `src/pages/StudentServices.tsx` is still in the repository but is no longer routed.

## AI Academic Advisor

Yes: the **Recommendations** page (`/recommendations`) is the UI for the backend's AI Academic Advisor.

- The student picks a scenario, "Improve GPA" or "Finish remaining courses", or types their own question.
- The page sends `POST /api/v1/advisor/recommend/{studentId}` with `{ message }`.
- On the backend, a Google Gemini agent uses tool calling to read the student's profile, transcript and eligible sections, then returns a written recommendation.
- If the response is a string, the page shows it as text; otherwise it shows the raw JSON.

The agent, its prompt and its tools are documented in the [backend README](https://github.com/shalkamy1/edusphere_backend#ai-academic-advisor).

## Authentication

- `src/contexts/AuthContext.tsx` provides `user`, `loading`, `login`, `logout` and `isAuthenticated` to the whole app.
- `login(email, password)` calls `POST /api/login`. The service layer saves a Bearer token in `localStorage` under `auth_token` and adds it to every request.
- On page load, if a token is stored, the app calls `GET /api/v1/user` to restore the session.
- `logout()` calls `POST /api/logout` and clears the stored token.
- If any request returns `401`, the token is cleared and the browser is sent to `/login`.
- **Demo mode:** if `VITE_API_BASE_URL` is not set, every API call throws `NO_API`. The login page then goes straight to the dashboard, and screens render with empty data.

## Architecture

```mermaid
flowchart TD
    App["App.tsx<br/>React Query + Router + AuthProvider"] --> Login["/login"]
    App --> Layout["DashboardLayout<br/>Sidebar + Header"]
    Layout --> Pages["Student, Faculty, Student Affairs,<br/>Admin and Recommendations pages"]
    Login --> Auth["AuthContext"]
    Pages --> Auth
    Auth --> Api["services/api.ts<br/>fetch + Bearer token"]
    Pages --> Api
    Api -- "REST /api, /api/v1" --> Backend["EduSphere Laravel API"]
    Backend -. "not wired yet" .-> WS["Reverb WebSockets"]
```

`src/services/api.ts` wraps `fetch` in one request helper. The helper adds JSON headers and the Bearer token, handles `401` and `204`, and turns other errors into `Error("API <status>: <body>")`. Endpoints are grouped by domain: auth, users, students, faculty, Student Affairs staff, courses, materials, enrollments, phones, requests, sections, grade components, grades, registration, advisor, and admin roles and permissions.

## Tech stack

| Area | Technology |
| --- | --- |
| Framework | React 18, TypeScript 5 |
| Build tool | Vite 5 with the SWC React plugin |
| Routing | React Router 6 |
| API access | Native `fetch` service layer, React Context for auth |
| Styling | Tailwind CSS 3, tailwindcss-animate |
| Components | shadcn/ui on Radix UI, lucide-react icons, Sonner toasts |
| Also installed | TanStack Query 5 (provider mounted, no hooks yet), React Hook Form, Zod, Recharts |
| Linting | ESLint 9 with typescript-eslint |

The project was scaffolded with [Lovable](https://lovable.dev). The `lovable-tagger` dev plugin only runs in development mode.

## Project structure

```
src/
  App.tsx                  Route table wrapped in AuthProvider
  contexts/AuthContext.tsx Session state, login and logout
  services/api.ts          API client and endpoint groups
  pages/                   One file per screen (Courses, FacultyPortal, Recommendations, ...)
  components/
    dashboard/             Dashboard widgets
    layout/                DashboardLayout, Sidebar, Header
    ui/                    shadcn/ui components
  hooks/                   use-mobile, use-toast
  lib/utils.ts             Class-name helper
vite.config.ts             Dev server (port 8080) and the "@" alias for src/
```

## Getting started

### Prerequisites

- Node.js 18 or newer and npm. A `bun.lockb` is also included if you prefer Bun.
- A running [EduSphere backend](https://github.com/shalkamy1/edusphere_backend) for real data. Without it, the app runs in demo mode.

### Install

```bash
git clone https://github.com/shalkamy1/universe-animated.git
cd universe-animated
npm install
```

### Environment variables

Create a `.env.local` file in the project root:

| Variable | Purpose |
| --- | --- |
| `VITE_API_BASE_URL` | Backend origin without a trailing slash, for example `http://127.0.0.1:8000`. The service layer adds `/api/...` to it. Leave it unset for demo mode. |

### Run

```bash
npm run dev
```

The dev server listens on port 8080 (`http://localhost:8080`). Opening `/` redirects to `/login`.

**CORS:** the backend allows `FRONTEND_URL` plus `localhost:5173` to `5175` (`config/cors.php`). Port 8080 is not on that list, so set `FRONTEND_URL=http://localhost:8080` in the backend `.env`, or change the port in `vite.config.ts`.

### Other scripts

| Command | Purpose |
| --- | --- |
| `npm run build` | Production build into `dist/` |
| `npm run build:dev` | Build in development mode |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Run ESLint |

### Docker and WebSocket server

This repository has no Docker setup. It does not run its own WebSocket server: real-time notifications come from the backend's Laravel Reverb server, and this client does not connect to it yet.

## API overview

These are the backend endpoints the pages actually call today. Paths are relative to `VITE_API_BASE_URL`.

| Screen | Endpoints called |
| --- | --- |
| Login / session | `POST /api/login`, `POST /api/logout`, `GET /api/v1/user` |
| Add/Drop Courses | `GET /api/v1/student/registration/courses`, `POST /api/v1/student/registration/register` (`teacher_course_id`), `GET /api/v1/student-courses`, `DELETE /api/v1/student-courses/{id}` |
| Attendance | `GET /api/v1/teacher-courses`, `GET /api/v1/student-courses` |
| Faculty Portal | `GET /api/v1/teacher-courses`, `GET /api/v1/teacher-courses/{id}/grade-components`, `GET /api/v1/course-materials`, `GET /api/v1/student-courses`, `POST /api/v1/grades` |
| Student Affairs | `GET`/`POST /api/v1/student-requests`, `GET /api/v1/students/{id}/graduation-percentage` |
| Recommendations | `POST /api/v1/advisor/recommend/{student}` |
| Curriculum | `GET /api/v1/students/{id}/transcript`, `GET /api/v1/students/{id}/cgpa`, `GET /api/v1/students/{id}/graduation-percentage` |
| Records | `GET /api/v1/student-courses`, `GET /api/v1/students/{id}/honor-status` |
| Admin Panel | `GET /api/v1/users`, `GET /api/v1/students`, `GET /api/v1/student-requests`, `PUT /api/v1/student-requests/{id}`, `GET /api/v1/admin/roles` |

`services/api.ts` also defines client functions that no page uses yet: CRUD for users, students, faculty, Student Affairs staff, courses, materials, phones and sections; creating, validating, updating and deleting grade components; bulk grade entry; finalizing an enrollment; semester GPA; and admin permissions, role-permission sync and user-role assignment. Every path matches a route in the backend's `routes/api.php`.

## Integration status

| Concern | Status |
| --- | --- |
| API client | Done: `services/api.ts` covers most backend resources |
| Authentication | Done: login, logout, session restore and 401 handling. Response field names still need alignment (see below). |
| Student registration and drop | Wired to the API |
| Faculty grade entry | Wired to the API, one score at a time |
| Student requests | Wired to the API (create, list, approve, reject) |
| AI advisor | Wired to the API on the Recommendations page |
| Dashboard and timetable | Still sample data. The backend has `GET /api/v1/student/schedule` and `/schedule/today`, but they are not used yet. |
| QR attendance | Not implemented: there is no QR rendering, no camera scanning, and `POST /api/v1/attendance/scan` is not called |
| Real-time notifications | Not implemented: `laravel-echo` and `pusher-js` are not installed, and the bell icon is static |
| Role-based routing | Not implemented: there are no route guards and one sidebar for every role |

## Known limitations

These come from comparing the client with the current backend code:

- **Login token field:** the backend's `POST /api/login` returns `access_token`, but the client saves `res.token`. Until this is aligned, no token is stored, the next API call gets a `401`, and the user is sent back to `/login`.
- **User shape:** the backend's user object carries `role`, `student_id` and `faculty_id`. The pages read `user.student.id`, so student-specific calls (advisor, transcript, honor status, graduation check, request creation) never get a student ID. `GET /api/v1/user` also returns the plain user model, without the role or student fields.
- **Response envelope:** backend list endpoints return `{ success, data }`, and some are paginated (for example `student-courses` returns 15 per page unless `per_page=all` is sent). The pages use the response directly as an array, and the registration page expects the list where the backend returns `data.sections`.
- **Advisor output:** the backend returns `{ success, data: { recommendation } }`, so the page shows the raw JSON instead of the recommendation text.
- **Dropping a course** deletes the enrollment record through the generic resource route. There is no dedicated drop endpoint with registration-period checks.
- **Attendance figures are random:** the percentages on the Attendance page come from `Math.random()` and are not real data.
- **No route guard:** dashboard routes render without a signed-in user, and demo mode skips login entirely.
- **Port mismatch:** the dev server uses port 8080, which the backend's CORS list does not include by default.

## Related repository

- Backend (Laravel 12 REST API, Reverb WebSockets, Gemini AI advisor): [shalkamy1/edusphere_backend](https://github.com/shalkamy1/edusphere_backend)

## Author

**Ahmed Shalkamy**

- GitHub: [shalkamy1](https://github.com/shalkamy1)
- LinkedIn: [ahmed-shalkamy-a58885274](https://linkedin.com/in/ahmed-shalkamy-a58885274)
