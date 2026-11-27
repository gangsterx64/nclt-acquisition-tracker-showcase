# NCLT Acquisition Tracker — Project Showcase

**A full-stack platform for distressed-asset acquisitions under India's Insolvency and Bankruptcy Code (IBC).**
It finds companies entering insolvency on the regulator's website, tracks every bid from expression of interest to acquisition, reads the deal team's e-mail and documents, keeps each case up to date by itself, and includes an AI assistant that operates the system on request.

> Designed, built and deployed end to end by me for a real deal team, where it runs in production.
> This page shows the product only. **The source code is private and proprietary — available for review on request.**
> All screenshots use fictional demo data ("DEMO – …" companies, invented people and amounts).

---

## The problem

A team bidding for companies in insolvency follows dozens of cases at once. Each case has strict deadlines (expression of interest, earnest-money deposit, applicant lists, resolution plan), and the information arrives scattered across a government website, PDFs and e-mails from resolution professionals. Missing one date or one mail can cost a deal — or leave a deposit stuck for months.

## What I built

| Area | What it does |
|---|---|
| **Automatic deal sourcing** | A worker crawls the IBBI website every 12 h, parses public announcements, Form G invitations and auction notices (HTML + PDF, OCR for scans), de-duplicates companies and alerts the team. One-click approval and expression-of-interest e-mail to the official process address. |
| **Deal pipeline** | 21 configurable stages from *discovered* to *acquired*, approvals by named approvers, a process tracker per company, next-step guidance, and lists for every stage. |
| **Deposits (EMD)** | Planned, paid, refund pending and received deposits, with last dates, proofs, partial refunds and caps enforced in the database. |
| **E-mail that updates the case** | Several Gmail / Google Workspace mailboxes are read over IMAP (inbox and sent). Only mail about tracked companies is kept; attachments are filed and classified. An LLM reads mail from resolution professionals and, when a sentence in the mail states it, records qualification, rejection or a deposit refund. No reply in 3 days → reminder. |
| **Document intelligence** | ZIP import of a whole data room: documents are classified, company facts are extracted with the source sentence for each value, documents belonging to another company are detected, and nothing is invented. Applicant lists are checked for the team's name automatically. |
| **AI assistant ("Jarvis")** | Claude with tool use, running as the signed-in user. It searches and reads the tracker and *proposes* changes that run only after the user confirms. Hindi, English or Hinglish, typed or spoken, with a "Hey Jarvis" wake word. |
| **Team & control** | Roles, row-level data access, tasks, deadline reminders, notifications (in-app and e-mail), audit log, restricted document downloads. |

## Screenshots

**Dashboard** — every figure comes from the database, scoped to what the viewer may see.
![Dashboard](screenshots/01-dashboard.png)

**Companies** — the pipeline with stage progress, deposits and one-click actions.
![Companies](screenshots/02-companies.png)

**Company page** — process tracker, next step, and every module of the case in tabs.
![Company](screenshots/03-company.png)

**AI assistant** — a request in Hinglish turned into two changes that wait for confirmation.
![Jarvis](screenshots/07-jarvis.png)

**Deal sourcing** — Form G invitations discovered on the IBBI website, soonest deadline first.
![IBBI Form G](screenshots/05-ibbi-form-g.png)

**Deposits** — deposits grouped by status with amounts still to come back.
![EMD](screenshots/04-emd.png)

**Applications** — prospective resolution applicant submissions and decisions.
![PRA](screenshots/06-pra.png)

## Architecture

```mermaid
flowchart LR
  U[Browser<br/>Next.js App Router + React 19] -->|server actions / route handlers| A[Next.js server]
  A -->|Prisma, row-level security per user| P[(PostgreSQL 16)]
  A -->|BullMQ| R[(Redis)]
  W[Background worker<br/>BullMQ jobs] --> P
  W --> R
  W -->|crawl + PDF/OCR| IBBI[IBBI website]
  W -->|IMAP| M[Gmail / Workspace mailboxes]
  W -->|LLM| C[Anthropic Claude]
  A -->|LLM, tool use| C
```

| | |
|---|---|
| **Frontend** | Next.js 16 (App Router, server components, server actions), React 19, TypeScript (strict), Tailwind CSS 4, Radix UI |
| **Backend** | Next.js route handlers and a separate BullMQ worker for scheduling, crawling, mail sync and reminders |
| **Data** | PostgreSQL 16 with row-level security and least-privilege database roles, Prisma 7, Redis 7 |
| **AI** | Anthropic Claude: tool use for the assistant, structured outputs for reading mail |
| **Mail & documents** | IMAP/SMTP, MIME parsing, PDF text extraction, Tesseract OCR |
| **Security** | Argon2id, revocable sessions, CSRF and rate limits, AES-256-GCM encrypted secrets, audit log, upload validation |
| **Quality** | 276 unit and integration tests against a real database (Vitest) and 26 end-to-end browser tests (Playwright) |
| **Operations** | Ubuntu VPS, systemd, Nginx + Let's Encrypt, Docker Compose for the databases, one-command update with automatic backup |

## Engineering decisions I'm proud of

- **The database enforces who sees what.** Every table has row-level security, and the web app, the worker and migrations each use their own database role with only the rights they need. A bug in a query cannot leak another user's data.
- **AI that cannot invent facts.** The assistant proposes; people confirm. Values extracted by AI are accepted only when the same text appears in the source document, and a mail changes a case only when the model quotes the sentence that says so.
- **Automation that never overwrites people's work.** Imports and mail add documents and records; they never replace data the team typed by hand. Every automatic change is written to the activity log with its source.
- **Tested like a product, not a prototype.** Integration tests run against real PostgreSQL and Redis with the production migrations and roles; browser tests cover the main journeys.

## Contact

The code is private. To review it, or for a live walkthrough with demo data, contact me through my GitHub profile.

© 2026. All rights reserved.
