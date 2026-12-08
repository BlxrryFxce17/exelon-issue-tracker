<div align="center">
  <h1>NexusTrack</h1>
  <p>A browser-based engineering issue tracker with a Kanban board, team views, and a workload dashboard. Built for the Exelon Circuits full-stack technical assessment.</p>
  <p>
    <a href="https://exelon-issue-tracker.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-000000?style=for-the-badge&amp;logo=vercel&amp;logoColor=white" alt="Live Demo"></a>
    <a href="#getting-started"><img src="https://img.shields.io/badge/Getting_Started-334155?style=for-the-badge" alt="Getting Started"></a>
    <a href="#architecture"><img src="https://img.shields.io/badge/Architecture-181717?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Architecture"></a>
  </p>
  <p>
    <img src="https://img.shields.io/badge/React_19-20232A?style=for-the-badge&amp;logo=react&amp;logoColor=white" alt="React 19">
    <img src="https://img.shields.io/badge/TypeScript_6-3178C6?style=for-the-badge&amp;logo=typescript&amp;logoColor=white" alt="TypeScript 6">
    <img src="https://img.shields.io/badge/Vite_8-646CFF?style=for-the-badge&amp;logo=vite&amp;logoColor=white" alt="Vite 8">
  </p>
</div>

---

## Features

| Area | What you can do |
| --- | --- |
| Issues | Create, edit, assign, and delete tickets. Filter by status, priority, category, assignee, or tags. |
| Board | Move issues through Open, In Progress, and Closed. Update status or delete selected issues in bulk. |
| Discussion | Add comments and review an activity history for edits, reassignments, and status changes. |
| Dashboard | See open, closed, urgent, and overdue counts, along with distribution charts and a team workload breakdown. |
| Team | Switch among six seeded engineering personas, open profiles, and inspect individual workload. |
| Portability | Export issues as CSV or JSON, copy issue references, or reset demo data. |
| Interface | Use dark or light mode, keyboard shortcuts, and a horizontally scrollable board on smaller screens. |

## Try the Demo

Open the [live app](https://exelon-issue-tracker.vercel.app/). It starts as Alex Vance, the seeded tech lead. To try another perspective, use the profile menu to switch to a frontend, backend, QA, product, or firmware persona. Start from the sample issues rather than entering real company data.

| Shortcut | Action |
| --- | --- |
| `Ctrl/Cmd + K` or `/` | Focus search |
| `C` | Create an issue |
| `1` / `2` / `3` / `4` | Open Overview, Board, Issues, or Team |
| `?` | Open the shortcuts guide |

## Getting Started

Use Node.js 20.19+ in the 20.x line or Node.js 22.12+, as required by Vite. The app does not require API credentials or an external database.

```bash
git clone https://github.com/BlxrryFxce17/exelon-issue-tracker.git
cd exelon-issue-tracker
npm ci
npm run dev
```

Open `http://localhost:5173/` (or the port Vite prints).

```bash
npm run lint
npm run build
npm run preview
```

## Architecture

- [`src/context/IssueContext.tsx`](src/context/IssueContext.tsx) handles issue and comment changes, filtering, metrics, persistence, and exports.
- [`src/context/AuthContext.tsx`](src/context/AuthContext.tsx) handles demo profiles, registration, and persona switching.
- [`src/data/initialData.ts`](src/data/initialData.ts) holds the sample dataset; [`src/types/index.ts`](src/types/index.ts) defines the data model.
- `src/components/` contains the dashboard, list, Kanban board, team directory, and dialogs. `src/utils/` handles formatting, platform shortcuts, and downloads.
- React Context and browser `localStorage` provide client-side state. The issue, comment, and profile operations are local functions; this repo does not expose a REST API.

**Scope:** Persona switching and sign-in are demonstrations, not production authentication. Data is saved on the current browser and is not shared across users, devices, or browser profiles. Do not enter real passwords, credentials, or private tickets.

## Deployment

Import the GitHub repository into Vercel using the **Vite** preset. The [deployment config](vercel.json) runs `npm run build`, publishes `dist/`, and rewrites client-side paths to `index.html`. Use a production Node.js version that satisfies the Vite requirement above.

---

Built for the Exelon Circuits Round 2 full-stack technical assessment.
