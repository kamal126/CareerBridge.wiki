# CareerBridge Wiki

> Honest, transparent guidance and real-time doubt resolution by connecting students with verified university seniors.

---

## Table of Contents
- [Overview](#overview)
- [Core Value Props](#core-value-props)
- [User Personas & Journeys](#user-personas--journeys)
- [Feature Scope (v1 → v2)](#feature-scope-v1--v2)
- [Architecture Snapshot](#architecture-snapshot)
- [Environments](#environments)
- [Frontend Setup (Quickstart)](#frontend-setup-quickstart)
- [Project Structure](#project-structure)
- [Design System](#design-system)
- [Quality Gates](#quality-gates)
- [Data & Privacy](#data--privacy)
- [Roadmap & Milestones](#roadmap--milestones)
- [How to Contribute](#how-to-contribute)
- [Decision Log](#decision-log)
- [Useful Links](#useful-links)

---

## Overview
**CareerBridge** is a web app that pairs students with **verified university seniors** for 1:1 mentorship, quick Q&A, and transparent, experience-based guidance.

**Mission:** Reduce misinformation and anxiety in academic/career choices by giving students credible, immediate access to seniors who have “been there, done that.”

**North-star metric (v1):** % of students who complete first successful senior interaction within 24 hours of signup.

---

## Core Value Props
1. **Verified seniors** → Trust & authenticity.
2. **Real-time doubt resolution** → Chat + quick calls.
3. **Transparent profiles & reviews** → No sugar-coating.
4. **Topic-based discovery** → Courses, colleges, career paths.

---

## User Personas & Journeys
### 🎓 Student
- **Goals:** Quick, honest answers; compare paths; low friction.
- **Happy path (v1):** Signup → pick topic → auto-match → chat → rate.
- **Moments that matter:** Time-to-first-response, clarity of senior profile.

### 🧑‍🏫 Senior (Mentor)
- **Goals:** Give back; earn recognition; optional incentives.
- **Happy path (v1):** KYC/verify → set topics & slots → receive questions → respond → get rated.

### 🛠 Admin
- **Goals:** Verification, moderation, metrics, escalations.

---

## Feature Scope (v1 → v2)
**v1 (MVP)**
- Auth (email/OTP or OAuth)
- Student → question post & instant chat
- Senior profiles (verification badge, topics, availability)
- Basic matching (topic + availability)
- Reviews & simple rating
- Admin verification dashboard

**v2 (Next)**
- Scheduling & micro-sessions (15–30 min)
- Rich media in chat
- Guided flows (course/college compare)
- Payments/tips (if applicable)
- Advanced matching (skills, language, locality)

---

## Architecture Snapshot
```mermaid
flowchart LR
  A[Client - Frontend (Next.js)] -->|HTTPS| B(Backend API - /api)
  B --> C[(DB)]
  B --> D[Auth Provider]
  B --> E[File/Media Storage]
  B --> F[Notification Service]
  A <-->|WebSocket| B

# CareerBridge

> Honest, transparent guidance and real-time doubt resolution by connecting students with verified university seniors.

---

## 🚀 Stack (Proposed)

- **Frontend:** Next.js + TypeScript, TailwindCSS, React Query  
- **Backend:** Node/Express or Next API Routes (TBD)  
- **Auth:** Clerk / Auth0 / Supabase (decide in [Decision Log](#decision-log))  
- **Database:** Postgres (Prisma ORM)  
- **Realtime:** WebSockets (Socket.IO or Pusher)  
- **CI/CD:** GitHub Actions  

---

## 🌐 Environments

- **Dev:** `dev.careerbridge.example` → auto deploy from `develop`  
- **Staging:** `staging.careerbridge.example` → release candidate  
- **Prod:** `careerbridge.example` → tagged releases  

> Add actual domains and secrets in repo **Environments**.

---

## ⚡ Frontend Setup (Quickstart)

> Assumes Next.js + Tailwind + ESLint/Prettier. Adjust if you use a different stack.

```bash
# 1) Create app
npx create-next-app@latest careerbridge-frontend --typescript

cd careerbridge-frontend

# 2) Tailwind
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p

# 3) Linting/Formatting
npm pkg set scripts.lint="eslint ."
npm pkg set scripts.format="prettier --write ."
npm i -D eslint prettier eslint-config-next eslint-config-prettier

# 4) State & Data
npm i @tanstack/react-query zustand

# 5) Run
npm run dev

## Env variables (example):

NEXT_PUBLIC_API_BASE_URL=
NEXT_PUBLIC_WS_URL=
NEXT_PUBLIC_APP_NAME=CareerBridge

# 📂 Project Structure
/src
  /app or /pages
  /components
  /features
  /hooks
  /lib
  /styles
  /store
  /types
public/

Core Conventions

Co-locate feature code under /features/<feature-name>/

Reusable UI in /components/ui

API clients in /lib/api.ts

Global state in /store/

🎨 Design System

Brand primitives: Primary, Surface, Accent, Success, Warning, Error

Typography: Display / Heading / Body / Caption

Components (v1): Button, Input, Textarea, Select, Avatar, Badge, Card, Modal, Toast

Accessibility: WCAG AA compliance, keyboard navigation, focus rings

✅ Quality Gates

Lint & type-check must pass on PR

Unit tests with Vitest/Jest for utils & components

Preview deploy for every PR (Vercel/Netlify)

Definition of Done (frontend):

UX matches Figma

Empty / Loading / Error states covered

Analytics events added (if any)

No console errors; Lighthouse performance ≥ 85

🔒 Data & Privacy

Senior verification (KYC or campus-email)

Store only necessary PII

Content moderation for profiles & chats

GDPR-like rights: export/delete on request

🛤 Roadmap & Milestones

M0: Repo + CI + Frontend skeleton

M1: Auth + Profiles + Basic matching

M2: Chat (Realtime) + Ratings

M3: Admin verification tools

M4: Scheduling + Guided flows (v2)

See: [[Roadmap]] and [[Changelog]] pages.

🤝 How to Contribute

Create an issue using templates (Feature, Bug, Tech Debt)

Branch: feat/<scope> or fix/<scope>

Open PR → auto checks → request review

Squash-merge when green

Issue template for “Frontend Setup”

### Description
Set up initial Next.js + TS + Tailwind base for CareerBridge.

### Tasks
- [ ] Initialize Next.js project
- [ ] Configure Tailwind
- [ ] Base layout + Navbar + Footer
- [ ] Routing + placeholder pages
- [ ] ESLint + Prettier
- [ ] React Query + API client
- [ ] Env scaffolding
- [ ] Basic 404/Loading/Error states

### Acceptance Criteria
- [ ] `npm run dev` boots without warnings
- [ ] Lint/format passes in CI
- [ ] Placeholder landing visible

📌 Decision Log

Auth provider: TBD (Clerk/Auth0/Supabase) — evaluate cost, ease, roles

Realtime transport: TBD (Socket.IO vs Pusher) — traffic/latency trade-off

Hosting: TBD (Vercel vs Netlify) — SSR needs

Track details in:

[[ADR-001 Auth Provider]]

[[ADR-002 Realtime]]

🔗 Useful Links

[[Getting Started]]

[[API Reference]]

[[UI Components]]

[[Runbook & On-call]]

[[Product Spec (MVP)]]

Figma: add link

Backlog board: add link


---

👉 This README gives you a **solid project foundation** and can directly live in your repo.  

Do you also want me to make a **shorter “public-facing” README** (for outsiders) and keep this one as a **developer README** in `/docs`?
