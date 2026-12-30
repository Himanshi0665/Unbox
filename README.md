# Unbox

**An AI email assistant that connects to Gmail, summarises your emails and shows which ones need action.**

**Built with:** Next.js 15, TypeScript, Tailwind CSS, PostgreSQL (Neon), Prisma, Clerk, Gmail API and Gemini.

<!-- Add a screenshot here -->

> **Status:** Work in progress. Gmail sync, the inbox, AI summaries and the dashboard are built. See the [roadmap](#roadmap) for what comes next.

## Features

- **Gmail sync.** Connects with Google OAuth and imports emails from the Primary category in batches.
- **AI email analysis.** Gemini writes a short summary, picks a category and priority, and finds the action needed, if any.
- **Dashboard.** Shows focus items, inbox insights and a daily AI brief based on the last 48 hours of email.
- **Smart search.** Searches subjects, senders, email previews and AI summaries, with unread and starred filters.
- **Fallbacks.** If the AI analysis fails, the app shows a simple summary made from the email text.

## How it works

```mermaid
flowchart TD
  A[Connect Gmail with read-only access] --> B[Sync emails in batches]
  B --> C[(PostgreSQL)]
  C --> D[Clean the email text]
  D --> E[Gemini returns JSON]
  E --> F[Summary, category, priority, action]
  F --> C
  C --> G[Inbox, search and dashboard]
```

## Engineering highlights

- **Read-only by design.** The app asks only for the `gmail.readonly` scope, so it can't send, change or delete your emails.
- **Encrypted tokens.** Gmail tokens are stored with AES-256-GCM encryption and refreshed automatically.
- **Protected sign-in flow.** The OAuth `state` value is checked to prevent CSRF attacks.
- **Reliable syncing.** Failed Gmail requests are retried with exponential backoff, and duplicate emails are not stored twice.
- **Cleaner AI input.** HTML, links and footer text are removed before an email goes to Gemini, and broken JSON replies are repaired.

## Getting started

You need Node.js, a PostgreSQL database such as [Neon](https://neon.tech), a [Clerk](https://clerk.com) app, a Gemini API key and a Google Cloud project with the Gmail API enabled.

1. Clone the repo and install both sets of packages:

   ```bash
   git clone https://github.com/Himanshi0665/Unbox.git
   cd Unbox
   npm install
   cd frontend
   npm install
   ```

2. Inside `frontend`, create your environment file:

   ```bash
   cp .env.example .env
   ```

3. Fill in the values in `.env`. Also set these four:

   | Variable | Purpose |
   |---|---|
   | `DATABASE_URL` | Pooled database connection |
   | `DIRECT_URL` | Direct database connection, used by Prisma |
   | `GEMINI_API_KEY` | Gemini API key |
   | `ENCRYPTION_KEY` | Encrypts Gmail tokens. Create one with `openssl rand -hex 32` |

4. In Google Cloud, add this redirect URI: `http://localhost:3000/api/gmail/callback`

5. Create the tables and start the app:

   ```bash
   npm run db:push
   npm run dev
   ```

6. Open http://localhost:3000

## Project structure

```
frontend/     Next.js pages, components and API routes
backend/      Gmail integration, AI service, database code, Prisma schema
shared/       Shared TypeScript types
scripts/      Helper scripts for local development
```

## Privacy and limitations

- Email content is stored in your database and sent to the Gemini API for analysis.
- Disconnecting Gmail deletes the stored emails and tokens. AI summaries are not deleted yet.
- Each AI scan handles up to 50 emails.
- There are no automated tests yet.

## Roadmap

- [ ] Extract deadlines and event dates
- [ ] Tasks page and Action Center
- [ ] Calendar and timeline
- [ ] Notifications
- [ ] Chat with your inbox
- [ ] Delete AI summaries on disconnect
- [ ] Automated tests

## Author

**Himanshi Sharma** · [GitHub](https://github.com/Himanshi0665) · [LinkedIn](https://www.linkedin.com/in/himanshiiisharma/)
