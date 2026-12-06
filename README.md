# KarnexTracker (`momentum-workspace`)

A client-side React 19 + Vite 8 + Tailwind CSS 4 productivity workspace combining a dashboard, task tracker, habit tracker, assignment tracker sheet, weekly planner, and PDF/print reporting.

> **Status:** Active frontend web app (`npm run lint` and `npm run build` verified passing). State persists locally in the browser via Zustand (`src/store/useAppStore.js`).

---

## Table of Contents

- [Overview](#overview)
- [Implemented Components](#implemented-components)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Setup & Run](#setup--run)
- [Verification](#verification)
- [Known Limitations](#known-limitations)
- [Attribution](#attribution)

---

## Overview

`KarnexTracker` (`momentum-workspace` in `package.json`) is a browser-based personal productivity and study tracker built with React 19, Zustand, Recharts, Framer Motion, and `jspdf` / `html2canvas` / `react-to-print` for exporting reports.

---

## Implemented Components

- **Dashboard (`src/components/Dashboard.jsx`):** Overview metrics and quick navigation.
- **Task Tracker (`src/components/TaskTracker.jsx`):** Task management backed by Zustand store.
- **Habit Tracker & Sheet (`src/components/HabitTracker.jsx`, `src/components/HabitTrackerSheet.jsx`):** Habit logging and spreadsheet-style tracking.
- **Assignment Tracker Sheet (`src/components/AssignmentTrackerSheet.jsx`):** Academic assignment tracking.
- **Weekly Planner (`src/components/WeeklyPlanner.jsx`):** Weekly schedule planning.
- **Report Dashboard (`src/components/ReportDashboard.jsx`):** Charts (`recharts`) and printable/PDF export (`jspdf`, `html2canvas`, `react-to-print`).

---

## Technology Stack

| Layer | Technology (Verified in `package.json`) |
|---|---|
| UI | React `^19.2.6`, Tailwind CSS `^4.3.0`, `lucide-react` `^1.14.0`, `framer-motion` `^12.38.0` |
| State & Dates | Zustand `^5.0.13`, `date-fns` `^4.1.0` |
| Charts & Export | Recharts `^3.8.1`, `jspdf` `^4.2.1`, `html2canvas` `^1.4.1`, `react-to-print` `^3.3.0` |
| Tooling | Vite `^8.0.12`, ESLint `^10.3.0` |

---

## Project Structure

```text
KarnexTracker/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── AssignmentTrackerSheet.jsx
│   │   ├── Dashboard.jsx
│   │   ├── HabitTracker.jsx
│   │   ├── HabitTrackerSheet.jsx
│   │   ├── ReportDashboard.jsx
│   │   ├── TaskTracker.jsx
│   │   └── WeeklyPlanner.jsx
│   ├── store/
│   │   └── useAppStore.js
│   ├── App.jsx
│   └── main.jsx
├── eslint.config.js
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

---

## Setup & Run

```bash
npm ci
npm run dev
```

Other scripts:
```bash
npm run lint
npm run build
npm run preview
```

---

## Verification

Verified on Node `v22.14.0` / npm `11.14.1`:
- `npm ci` — **Passed**
- `npm run lint` (`eslint .`) — **Passed** (`0` errors)
- `npm run build` (`vite build`) — **Passed** (`dist/` built in `688ms`)

---

## Known Limitations

- No backend server or cloud sync; data is stored client-side in browser storage.
- No automated unit or E2E test suite is configured in `package.json`.

---

## Attribution

- **Author:** Chethan Kumar B S (`StratagemVX`)
- **GitHub:** [https://github.com/StratagemVX](https://github.com/StratagemVX)
