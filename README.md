# KarnexTracker (`momentum-workspace`)

**All-in-One Client-Side Productivity, Habit, Assignment & Weekly Planning Workspace.**

A React 19, Vite 8, Tailwind CSS 4, and Zustand workspace with interactive dashboards, Recharts analytics, and PDF/print report export.

> **Status:** Active public repository (`npm ci`, `npm run lint`, `npm run build`, and desktop/mobile Playwright captures verified with `0` errors).

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement & Motivation](#2-problem-statement--motivation)
3. [Proposed Solution & Objectives](#3-proposed-solution--objectives)
4. [Innovation & Product Differentiators](#4-innovation--product-differentiators)
5. [Scope & Functional / Nonfunctional Requirements](#5-scope--functional--nonfunctional-requirements)
6. [Requirements Traceability Matrix](#6-requirements-traceability-matrix)
7. [Complete Feature List & Components](#7-complete-feature-list--components)
8. [Technology Stack & Selection Rationale](#8-technology-stack--selection-rationale)
9. [System Architecture & Trust Boundaries](#9-system-architecture--trust-boundaries)
10. [Diagrams](#10-diagrams)
11. [Folder Structure & Module Descriptions](#11-folder-structure--module-descriptions)
12. [Core Algorithms & Calculations](#12-core-algorithms--calculations)
13. [Worked Examples & User Flow](#13-worked-examples--user-flow)
14. [User Guide & Screenshots](#14-user-guide--screenshots)
15. [Network, Runtime & Offline Behavior](#15-network-runtime--offline-behavior)
16. [API Reference & Storage Design](#16-api-reference--storage-design)
17. [Authentication, Authorization & Secret Management](#17-authentication-authorization--secret-management)
18. [Threat Model & Security Evidence](#18-threat-model--security-evidence)
19. [Privacy, Retention & Error Handling](#19-privacy-retention--error-handling)
20. [Installation, Development & Deployment](#20-installation-development--deployment)
21. [Testing & Measured Performance Results](#21-testing--measured-performance-results)
22. [Baseline vs. KarnexTracker Comparison](#22-baseline-vs-karnextracker-comparison)
23. [Evaluator Walkthrough & 5-Minute Demo Script](#23-evaluator-walkthrough--5-minute-demo-script)
24. [Evaluation Summary & Viva Notes](#24-evaluation-summary--viva-notes)
25. [Scalability & Future Use Cases](#25-scalability--future-use-cases)
26. [Limitations, Residual Risks & Troubleshooting](#26-limitations-residual-risks--troubleshooting)
27. [Contributing, License & Attribution](#27-contributing-license--attribution)

---

## 1. Executive Summary

`KarnexTracker` (`momentum-workspace`) unifies daily task management, habit tracking, academic assignment sheets, weekly planning, and printable PDF reports in a zero-backend React 19 + Zustand web application.

---

## 2. Problem Statement & Motivation

Students often split tasks, habits, assignments, and weekly schedules across disconnected spreadsheets and note apps.

---

## 3. Proposed Solution & Objectives

1. Centralize all planning views in a single Zustand store (`src/store/useAppStore.js`).
2. Visualize progress with Recharts (`ReportDashboard.jsx`).
3. Support PDF (`jspdf`, `html2canvas`) and print (`react-to-print`) exports.

---

## 4. Innovation & Product Differentiators

- Combines spreadsheet-style habit/assignment sheets (`HabitTrackerSheet.jsx`, `AssignmentTrackerSheet.jsx`) with instant PDF/print reporting.

---

## 5. Scope & Functional / Nonfunctional Requirements

- **Functional:** 7 UI modules (`Dashboard`, `TaskTracker`, `HabitTracker`, `HabitTrackerSheet`, `AssignmentTrackerSheet`, `WeeklyPlanner`, `ReportDashboard`).
- **Nonfunctional:** `0` ESLint errors, `0` console/page errors, `0` horizontal overflow at `1440px` and `390px`.

---

## 6. Requirements Traceability Matrix

| Req ID | Requirement | Module | Verification |
|---|---|---|---|
| `REQ-01` | State management | `src/store/useAppStore.js` | Verified in `vite build` & Playwright |
| `REQ-02` | Lint & production bundle | `package.json`, `eslint.config.js` | `npm run lint` (`0` errors), `npm run build` (`688ms`) |
| `REQ-03` | Responsive desktop/mobile UI | `src/App.jsx`, `index.css` | Playwright `1440px` & `390px` (`0` overflow) |

---

## 7. Complete Feature List & Components

- `Dashboard.jsx`, `TaskTracker.jsx`, `HabitTracker.jsx`, `HabitTrackerSheet.jsx`, `AssignmentTrackerSheet.jsx`, `WeeklyPlanner.jsx`, `ReportDashboard.jsx`.

---

## 8. Technology Stack & Selection Rationale

React `^19.2.6`, Vite `^8.0.12`, Tailwind CSS `^4.3.0`, Zustand `^5.0.13`, Recharts `^3.8.1`, `date-fns` `^4.1.0`, `jspdf` `^4.2.1`, `html2canvas` `^1.4.1`, `react-to-print` `^3.3.0`, ESLint `^10.3.0`.

---

## 9. System Architecture & Trust Boundaries

100% client-side SPA; all state stays in browser memory/storage with no external API calls.

---

## 10. Diagrams

```mermaid
flowchart LR
  UI[React 19 Views] --> Store[Zustand useAppStore]
  Store --> Charts[Recharts ReportDashboard]
  Charts --> Export[jsPDF / react-to-print]
```

---

## 11. Folder Structure & Module Descriptions

```text
KarnexTracker/
├── docs/screenshots/
│   ├── overview-desktop.png
│   └── overview-mobile-390.png
├── public/
├── src/
│   ├── components/
│   │   ├── AssignmentTrackerSheet.jsx
│   │   ├── Dashboard.jsx
│   │   ├── HabitTracker.jsx
│   │   ├── HabitTrackerSheet.jsx
│   │   ├── ReportDashboard.jsx
│   │   ├── TaskTracker.jsx
│   │   └── WeeklyPlanner.jsx
│   ├── store/useAppStore.js
│   ├── App.jsx
│   └── main.jsx
├── package.json
└── README.md
```

---

## 12. Core Algorithms & Calculations

Completion rates and weekly summaries are computed deterministically from Zustand store arrays in `ReportDashboard.jsx`.

---

## 13. Worked Examples & User Flow

Adding tasks/habits updates `useAppStore`, immediately recalculating dashboard completion bars and `ReportDashboard` charts.

---

## 14. User Guide & Screenshots

### Desktop Overview (`1440×900`)
![KarnexTracker Desktop](docs/screenshots/overview-desktop.png)
*Desktop view of `KarnexTracker` served via `vite preview`.*

### Mobile Overview (`390×844`)
![KarnexTracker Mobile](docs/screenshots/overview-mobile-390.png)
*Mobile (`390px`) responsive layout with `0` horizontal overflow.*

---

## 15. Network, Runtime & Offline Behavior

Runs entirely in the browser after initial asset load; no backend API required.

---

## 16. API Reference & Storage Design

Not applicable — no HTTP API or external database; state persists client-side via Zustand.

---

## 17. Authentication, Authorization & Secret Management

Not applicable — single-user local workspace with no authentication or secrets.

---

## 18. Threat Model & Security Evidence

No server attack surface; `npm run lint` passes with `0` errors.

---

## 19. Privacy, Retention & Error Handling

User entries remain in local browser storage and are never transmitted over the network.

---

## 20. Installation, Development & Deployment

```bash
npm ci
npm run dev
```

Build & lint:
```bash
npm run lint
npm run build
npm run preview
```

---

## 21. Testing & Measured Performance Results

- `npm ci` — **Passed**
- `npm run lint` — **Passed** (`0` errors)
- `npm run build` — **Passed** (`688ms`)
- Playwright (`1440px` & `390px`) — **Passed** (`0` console errors, `0` page errors, `0` horizontal overflow)

---

## 22. Baseline vs. KarnexTracker Comparison

Replaces fragmented spreadsheets with unified Zustand state and one-click PDF/print export.

---

## 23. Evaluator Walkthrough & 5-Minute Demo Script

1. Run `npm ci && npm run dev`.
2. Switch between Dashboard, Task Tracker, Habit Sheet, Assignment Sheet, and Weekly Planner.
3. Open Report Dashboard to inspect Recharts visualizations and trigger PDF/print export.

---

## 24. Evaluation Summary & Viva Notes

Not applicable — no separate viva artifact is included in this repository.

---

## 25. Scalability & Future Use Cases

Can be extended with optional cloud sync or backend persistence if multi-device sync is needed.

---

## 26. Limitations, Residual Risks & Troubleshooting

- No automated unit or E2E test suite in `package.json`.
- Data is local to the browser profile.

---

## 27. Contributing, License & Attribution

- **Author:** Chethan Kumar B S (`StratagemVX`)
- **GitHub:** [https://github.com/StratagemVX](https://github.com/StratagemVX)
