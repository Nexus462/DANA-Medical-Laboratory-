# DANA-Medical-Laboratory-
 is a responsive laboratory information system built with React/Vite, Node.js/Express, PostgreSQL/Supabase, and Socket.IO.

> Demo data and AI responses are non-clinical. AI cannot diagnose, prescribe, or replace a clinician.

## What it solves

- Replaces paper/spreadsheet workflows with one lab system.
- Tracks requests and samples from booking to verified results.
- Reduces delayed critical-result notifications.
- Manages equipment, reagents, QC, payments, reports, and audits.
- Gives patients online booking, tracking, results, billing, and support.

## Main website features

### Public site

Home, Services, Test Templates, How It Works, Staff, Partners, About, Contact, search, booking CTAs, contact form, and responsive navigation.

### Patient portal

Dashboard, test search, booking, appointments, sample tracking, verified results, trends, downloads, payments, receipts, refunds, messages, notifications, profile, and settings.

### Admin laboratory portal

Dashboard, patients, reception, tests, bookings, lab requests, sample collection/tracking, result entry/verification, critical results, equipment, inventory, QC, reports, notifications, chat, support tickets, billing, payments, refunds, roles, audit logs, and settings.

### AI

- **Staff AI:** live summaries for critical results, delayed orders, reagent stock, analyzer status, and STAT requests.
- **Patient AI:** non-diagnostic explanations, report summaries, test preparation, translations, booking/payment help, trends, and FAQs.
- Safety guardrails redirect emergency, diagnosis, medication, and dosage questions to clinicians or emergency care.

## Main workflow

```text
Booking → Payment → Request → Received → Collected → Processing → Review → Verified → Report
```

STAT requests can bypass payment when configured. Critical results generate alerts and acknowledgement workflows.

## Functional requirements

- Registration, login, role-based access, patient profiles, and admin settings.
- Create, search, update, reject, collect, process, verify, and report lab requests.
- Calculate result flags: Normal, Low, High, and Critical.
- Manage equipment, calibration, maintenance, inventory, QC, invoices, payments, receipts, refunds, notifications, chat, support, and audit logs.
- Provide REST APIs and Socket.IO live updates.
- Provide safe AI assistance without diagnosis or prescription.

## Non-functional requirements

- **Security:** secrets in `.env`, URL-encoded database passwords, HTTPS in production, strict CORS, server-side authorization, audit logs, and rotated `AUTH_SECRET`.
- **Reliability:** migrations before startup, clear configuration errors, database timeouts, reconnectable sockets, and repeat-safe critical/payment actions.
- **Performance:** pooled database connections, bounded queries, responsive UI, and code splitting for large bundles.
- **Accessibility:** keyboard-friendly controls, readable labels, visible loading/error states, text plus color for status, and reduced-motion support.
- **Responsive design:** desktop sidebar, tablet drawer, mobile bottom navigation, stacked forms/cards, responsive tables/modals, and media queries for `320px–1440px` screens.

## Setup

Apply [`supabase/migrations/202612270001_lab_core.sql`](./supabase/migrations/202612270001_lab_core.sql) in Supabase SQL Editor or with Supabase CLI.
