# Mentimeter: work summary

Peter Assi, Software Engineer (full stack), Dec 2022 to Dec 2026

Based on the pull requests I authored at Mentimeter, collected in
December 2026. December 2022 (my first few weeks) is counted as part of
2023.

## At a glance

Total: about 1,800 merged pull requests in 24 repositories, and about
3,000 pull requests by colleagues reviewed.

| Year | Merged PRs | PRs reviewed | Team |
| :--- | ---: | ---: | :--- |
| 2023 | 257 | 425 | Team Experience |
| 2024 | 376 | 692 | Team Experience |
| 2025 | 376 | 820 | Team Experience → Collaboration → Presentation Creation |
| 2026 | 789 | 1,062 | Presentation/Live Creation → Menti Pulse (on loan) → Live |

**Codebases**

- A TypeScript / React / Next.js monorepo (web app and editor)
- A Ruby API (Grape, Sinatra, Sequel ORM, PostgreSQL, Sidekiq, Redis)
- Infrastructure and monitoring configuration
- From 2026: Menti Pulse, an AI assistant service, and internal AI agent
  tooling

**Stack**

Ruby, TypeScript, React, Next.js, PostgreSQL, Redis, Sidekiq, OpenAPI,
Playwright, RSpec, Jest, Vitest, Datadog, Sentry, Stripe, Ably (real-time),
Braze, Knock, feature flags and A/B testing, TipTap and ProseMirror,
Tailwind, Heroku, Vercel, AWS, Cloudflare, Pulumi, ClickHouse, Swift.

## 2023 (including Dec 2022): 257 merged PRs

Team Experience. Full stack: Ruby API and React/Next.js frontend.

### Shared Presentations (team workspaces), Jan–Jul

Built a shared space for a team's presentations, which became the landing
page for users with the feature. Work covered:

- Workspace API endpoints with OpenAPI docs and pagination.
- Access rules for editing, publishing and viewing results.
- Navigation, search and empty states.
- Wrote an RFC to make the shared space the default landing page.

### Trash can (restore deleted presentations), Jan–Apr

Endpoints and UI to list and restore presentations deleted in the last 30
days. Added an API spec and monitoring.

### Basic Teams and Free Teams (plans and checkout), Apr–Aug

Customers could buy several Basic licenses at once. Built creating and
joining a free team and upgrading it through Stripe checkout, including
the plans page, translations and tracking events.

### Admin features moved into the main API, Mar

Moved workspace user management and SSO settings from the admin app into
the main API. Long-running membership changes moved to background jobs,
and the old endpoints were removed.

### Database performance, Sep–Oct

Replaced an expensive PostgreSQL materialized view with a cheaper query
and a stored flag, then removed its refresh job and dropped the view. Also
tuned indexes.

### Resource sharing and "Shared with me", Nov–Dec

Built a new sharing system: API endpoints, a reusable access-check
utility, sharing invites and email. Added a "Shared with me" page. Stopped
opening real-time connections for presentations nobody else edits.

### Test reliability and code quality

Fixed many flaky end-to-end tests. One fix was confirmed by running the
test 200 times. Added a lint rule that catches missing `await` on
promises. A compiler setting change cut TypeScript errors from 4,977 to
4,457.

### Observability and security

Set up team-owned monitors and alerts, including for background jobs, and
added more context to logs. Fixed findings from security scans.

**Ways of working:** RFCs and post-mortems, features released behind
flags, backend and frontend changes shipped as paired PRs.

## 2024: 376 merged PRs

Team Experience. Most features shipped as paired backend and frontend
changes.

### Folder sharing and collaboration, Jan–Jun (main project of the year)

Built folder-level sharing from start to finish:

- Invites, access through parent folders, and a recursive query for
  nested folders.
- Handling content when folders are moved, deleted or unshared.
- Cleanup when an account is closed.
- Workspace settings enforced on the backend.
- Real-time presence for collaborators.

### Moving off legacy APIs, Mar–May and Dec

Replaced old Sinatra endpoints with new Grape endpoints, migrated the
callers, then removed the old routes once monitoring showed no traffic.

### Comments, mentions and notifications, Jul–Sep

Added editing comments, replies, resolve/unresolve and reply
notifications. Moved comments to rich text with @mentions, stored as
PostgreSQL JSONB. The old column was retired in a planned 5-step
migration with no downtime.

### Granular collaboration access, Nov–Dec

Replaced the yes/no collaborator check with view and edit access levels,
through a multi-step refactor of the authorization code. Collaborator
access follows the sharing user's plan: it drops on a downgrade and comes
back on an upgrade.

### Public view-only editor and link previews, Sep–Dec

Rolled the view-only editor out to all users, including visitors who are
not logged in. Added Open Graph and Twitter card tags so shared links
preview properly in Slack and Teams.

### New presentation API and dashboard performance, Oct–Nov

Added new API endpoints and moved the dashboard to them. Rewrote a slow
SQL query after comparing three versions on speed and memory. Cut
over-fetching after studying APM traces.

### Security and data integrity

Fixed security vulnerabilities, added phishing protection, and matched
validation rules between frontend and backend.

### Tooling

TypeScript API clients generated from OpenAPI, dead-code detection with
knip, and a move from Prettier to Biome.

## 2025: 376 merged PRs

Team changes: Team Experience, then a collaboration team, then
Presentation Creation (the editor) from October.

### Collaboration, sharing and access control

Built collaborator listing with pagination, pending workspace members, and
invitation emails. Redesigned the share dialog. Moved access checks from
the frontend to the backend.

### Security fixes

Fixed IDOR vulnerabilities, blocked phishing vectors in user content, and
tightened access rules for shared and deleted content.

### Backend and database performance

- Removed N+1 queries on the dashboard.
- Added caching and memoization and removed duplicated queries.
- Fixed database deadlocks with PostgreSQL advisory locks, and handled
  unique-constraint races properly.
- Removed fields that caused timeouts.

### Comments and notifications

Rewrote comment notifications so owners and collaborators are notified,
with mentions taking priority. Made notifications translatable.

### Link previews and integration thumbnails

Rich link previews for presentation links in Slack and LinkedIn. Replaced
rendered slide previews in the Zoom, Microsoft Teams and PowerPoint
integrations with screenshot thumbnails.

### Internationalization, May–Jul

Large translation push across the app, including server-side
translations.

### Participant feedback experiment, May–Oct

Built an A/B experiment for participant ratings and feedback, with
tracking and monitoring. Added a Redis-backed counter that triggers an
email when enough participants request results.

### Editor reliability (Presentation Creation), Oct–Dec

- Fixed edits being overwritten by slower updates, by adding dedicated
  save endpoints.
- Fixed PDF import and image sizing.
- Shipped asynchronous presentation duplication.
- Added client build versions to logs.

### Codebase health and developer experience

- Rolled out Knip across the editor packages. I reported that this cut
  about 10 s from the editor build on my machine.
- Removed an accidental dependency (6 packages, 77.6 MiB).
- Moved legacy dialogs to the design system and started moving from Fela
  to Tailwind.
- Prepared for Next.js 15 and Ruby 4.
- Started using AI coding agents for refactoring.

## 2026: 789 merged PRs

Team changes: Presentation Creation, renamed Live Creation in June. On
loan to the Menti Pulse team Aug–Oct. From late November on the merged
"Live" team. My busiest year by far (17 repositories), with a large share
of the work done by directing AI coding agents.

### AI chat in the presentation editor, May–Dec

Took it from spec to shipped feature:

- Wrote the spec and set up the packages.
- Built a server-side proxy (backend-for-frontend) between the browser
  and the AI service, with authentication, CSRF protection, rate limiting
  and timeouts.
- Built the chat panel, saved chat history, and the step that applies
  AI-generated slides to the presentation.
- Later: started the chat from the start screen, and added bulk slide
  updates, editing locks while collaborators are present, and an A/B test
  of the start screen.

### Menti Pulse (recurring team check-ins), Aug–Oct, on loan

Much of the feature work for a newer product:

- Monthly and biweekly schedules, including daylight-saving handling.
- Scales from 2 to 10 points, with one vote link per score in emails.
- Slack delivery and voting: OAuth, Block Kit messages, App Home.
- Integration with the main Mentimeter app.
- Pulse draws its own dashboard and social preview images with Next.js
  ImageResponse.
- Built the Pulse AI assistant end to end, through to general release:
  chat, tools, document upload, search, and a regression eval suite.
- Added monitoring for the product's endpoints and background jobs.

### Zero-downtime schema migration and data lifecycle (Pulse), Aug–Oct

Moved Pulse from one question to many in a 7-step migration of about 10
PRs: add tables, write to both, backfill, switch reads, cut over
constraints, drop old columns. Then moved database constraints and enum
types into application code.

Also built:

- Data retention and purging. A new index fixed a query that had fetched
  100,000 rows to return 300.
- Region transfer and ownership transfer for Pulse data.
- Fixes for locking conflicts between scheduled jobs.

### Internal coding-agent platform, May–Jun (main contributor)

A platform where AI coding agents work on tickets in isolated cloud
sandboxes:

- Short-lived, scoped credentials for the agents.
- Agent runs started from issue-tracker events, with handoff to a person
  when needed.
- Automated code review by several specialized review agents.

### Making the codebase work well with AI agents, all year

- Shared agent skills and instructions (AGENTS.md) used by Claude, Codex
  and Gemini.
- Setup scripts for cloud agents and git worktrees.
- Spec-driven development with OpenSpec.
- Rules that stop agents claiming checks passed when they did not run.
- A supply-chain rule: new packages must have been published at least 7
  days earlier.
- Shared skills for visual checks against Figma designs, code review, and
  narrated tutorial videos.

### Document import moved to the backend, plus accessibility, Jan–Jun

Slides from imported PowerPoint and PDF files are now created in a
background job. Made PDF parsing robust, turned text in images into alt
text, and mapped speaker notes to the right slides.

Accessibility work: a language setting for parts of a presentation, and
keyboard access to the editing toolbars.

### Retiring a feature with a production data migration, Feb–May

Blocked new uses of a chart type, migrated existing data with a batched
script that has timeouts, a dry-run mode and a small trial run first,
then removed the code.

### Editor features and performance, all year

- A combined Design sidebar, and copying slides between presentations.
- A thumbnail grid that renders the real slide, instead of screenshots
  that took 6.7–11.6 s per slide when not cached.
- Slide colors follow the theme when it changes.
- Undo for deleting slides and results, a phone editor, and a Q&A
  redesign.
- A Comparison slide type (hackathon).
- Local color-palette calculation in 1–2 ms, replacing a call to an
  external image service.
- Cut first-load JavaScript by about 740 KB minified (about 190 KB
  gzipped).
- Switched to the Rust React Compiler. The editor build had used up to
  7.8 GB of an 8.2 GB build machine.

### Platform upgrades, all year

- Moved editor styling from Fela to Tailwind (about 15 PRs) and wrote a
  custom ESLint rule that checks Tailwind class names.
- Upgraded to React 19, Next.js 15/16 and TypeScript 7.
- Moved the monorepo from Yarn to pnpm, and the API to Ruby 4.
- Replaced legacy Cloudflare upload Workers with S3.
- Monitors managed as code with Pulumi.

### Reliability and security, all year

- Fixed 10 flaky tests that had caused 500+ flaky failures and 17+ broken
  runs in one week.
- Fixed bugs that could lose recent edits.
- Fixed findings from a penetration test and a security audit.
- Content Security Policy fixes and stricter input validation.
- Moved duplication of large presentations to a background job.
- Used AI checks to stop the profanity filter blocking real names.

### Side project: PR-Monitor

A macOS menu-bar app for watching pull requests, written in Swift,
SwiftUI and AppKit, with an in-app updater and CI.

## Resume bullets (drafts; pick and adapt)

- Full-stack engineer (Ruby/PostgreSQL + TypeScript/React/Next.js) for 4
  years at Mentimeter, a SaaS app for interactive presentations. Merged
  about 1,800 pull requests in 24 repositories and reviewed about 3,000 of
  colleagues'.
- Built collaboration from start to finish: shared workspaces, folder
  sharing with inherited access, view/edit permissions tied to plans,
  comments with @mentions and notifications, and a trash can with restore.
- Shipped an AI chat assistant in the presentation editor, including a
  secure server-side proxy. Built a second AI assistant, with an eval
  suite, for Menti Pulse.
- Delivered much of Menti Pulse's feature work in a 7-week loan:
  scheduling, Slack delivery and voting, data retention, and a
  zero-downtime schema migration.
- Improved database performance and safety: replaced a materialized view,
  fixed N+1 queries and deadlocks, ran staged migrations with no
  downtime, and migrated production data with dry runs.
- Fixed security issues, including IDOR vulnerabilities, phishing vectors
  and penetration-test findings, and added supply-chain rules.
- Led the move to AI-assisted engineering: shared agent skills,
  spec-driven work with OpenSpec, and an internal platform where coding
  agents work on tickets in sandboxes.
- Kept the frontend platform up to date: React 19, Next.js 15/16,
  TypeScript 7, pnpm, Fela to Tailwind, and the Rust React Compiler (cut
  about 740 KB of first-load JavaScript).
- Improved reliability: monitors as code, error-tracking cleanup, and
  flaky-test fixes (10 tests behind 500+ flaky failures in one week).
