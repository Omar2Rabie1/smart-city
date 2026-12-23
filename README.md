# SmartCity

Citizen issue reporting for municipalities. Residents pin a problem on a map, the report goes to the responsible department and field crew, and everyone tracks it until it is fixed.

**Live demo:** https://graduation-ptoject.vercel.app

Graduation project, built with Angular 21 and TypeScript.

<!-- Add 1-2 screenshots here: docs/home.png, docs/dashboard.png -->

## What it does

- Citizens drop a report on a map with a photo and a short description: pothole, broken streetlight, waste.
- Each report is routed to the responsible department and the nearest available crew.
- Crews update the status as they work, and the citizen follows every step from submitted to resolved.
- A notification closes the loop when the fix is done.

## Areas

The app is split by role under `src/app/features`:

| Area | Who uses it |
| --- | --- |
| `public` | citizens: submit a report, follow their own reports |
| `worker` | field crews and the jobs assigned to them |
| `authority` | the department side: reports, crews, assignment |
| `admin` | platform administration |

## Tech

- Angular 21, TypeScript, standalone components
- Tailwind CSS
- Leaflet for the map
- ngx-toastr, Font Awesome
- Vitest for unit tests

The front end talks to an ASP.NET Web API (`/api`), and a separate AI service is proxied at `/ai-api` during development. Both targets are set in `proxy.conf.json`.

## Run locally

```bash
npm install
ng serve
```

The app runs on `http://localhost:4200`. The dev server proxies `/api` and `/ai-api` as configured in `proxy.conf.json`, so a reachable backend is needed for live data.

## Structure

```
src/app/
  core/       singletons, guards, interceptors
  features/   auth, public, worker, authority, admin
  i18n/       translation files and helpers
  layouts/    shell layouts per area
  shared/     reusable components, pipes, directives
```
