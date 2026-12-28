# CampusPulse

CampusPulse is a university platform for public room availability, class timetables, room booking by authorized agents, and public school-transport information.

## Main features

- Public room availability calculated from the current day, time, weekly timetable, and schedule exceptions
- Four buildings with six floors and six rooms per floor
- Public batch-and-section timetables using six fixed university periods
- Excel-style timetable management for administrators
- Temporary cancellations, room moves, time changes, holidays, and closures
- Room booking for the `agent` role
- Public transport operator, phone, township connections, pickup nodes, maps, and monthly fees
- Administrator-managed transport ways
- Rotatable 3D building view with live room status

## Screenshots

These screenshots were captured from a local run of CampusPulse.

### Home

![Home page with room search and counts of available and occupied rooms](docs/screenshots/01-home.png)

### Find a Room

![Find a Room for Monday 28 December 2026 at 09:00, showing 143 available rooms and 1 occupied room](docs/screenshots/02-find-room.png)

### Buildings and rooms

![3D view of Building 1 with rooms shown in green as available](docs/screenshots/03-buildings-3d-view.png)

### Room 326

![Room 326 detail page with current status and the weekly timetable](docs/screenshots/04-room-326-detail.png)

### Agent booking

![Agent booking form for room 326](docs/screenshots/05-agent-booking-form.png)

### Admin overview

![University Office admin overview with room counts and links to office tools](docs/screenshots/06-admin-overview.png)

### Timetable manager

![Admin timetable manager for batch Y1-E](docs/screenshots/07-admin-timetable-manager.png)

## Roles

- `admin`: manages campus rooms, timetables, exceptions, accounts, bookings, and transport ways
- `agent`: may reserve an available room for an allowed time window
- `user`: standard account; public room and transport pages do not require login

## Technology

- Frontend: React, TypeScript, Vite, Tailwind CSS
- Backend: Express, TypeScript, Drizzle ORM
- Database: PostgreSQL
- Current hosting status: offline; the previous Vercel, Render, and Supabase projects are paused or deleted

## Current availability

CampusPulse is not currently published on the internet. The former public URLs
are inactive and should not be used. Run the frontend, backend, and PostgreSQL
database locally by following the instructions below.

## Local development

Install PostgreSQL and create a database named `campuspulse_db`. Create
`backend/.env` from `backend/.env.example`, then configure `DATABASE_URL`,
`JWT_SECRET`, and `SEED_PASSWORD`.

```bash
cd backend
npm install
npm run db:init
npm run dev
```

Open `http://localhost:5173`. The Vite development server forwards API calls
to the backend at `http://localhost:8000`.

The public pages do not require an account. The initial administrator and
agent accounts use the password configured in `SEED_PASSWORD`; change it from
the example value before sharing the system with other people.

In another terminal:

```bash
cd frontend
npm install
npm run dev
```

## Validation

```bash
cd backend
npm run check
npm test

cd ../frontend
npm run check
npm run build
```

## Hosting later

No cloud provider configuration is active in this repository. If the platform
is published again, configure a PostgreSQL database, deploy the backend and
frontend, set their environment variables, and add the new verified URLs to
this README. Never commit database passwords or service credentials.
