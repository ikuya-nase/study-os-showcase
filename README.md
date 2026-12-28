# Study OS

**A private study desk that keeps my tasks, notes, PDFs, focus timer, music and an AI tutor in one place.**

My first project, live online and used through a private login. The code is private, so this page shows what it does and how it was built.

![The Study OS desk, with a calendar, focus timer, tasks and deadlines around an illustrated study scene](desk.jpg)

*All screenshots use sample data.*

## What it does

| | |
|---|---|
| **Desk** | Tasks, deadlines, a calendar, a focus timer and notes on one screen |
| **Calendar** | Month, week and day views for tasks, assignments, exams and events, with reminders |
| **Focus timer** | Records finished sessions by day |
| **Library** | Private PDF and PowerPoint storage, with search inside files and notes beside each one |
| **AI tutor** | Explains topics, solves problems step by step and writes quizzes. It answers from chosen files and links to the page it used |
| **Music and sounds** | Spotify playback, plus built-in rain and lofi |
| **Your own look** | A colour wheel that recolours the app while keeping text readable, and six illustrated backgrounds |

### Reading a PDF with notes beside it
![A PDF about binary search trees open in the library, with a notes box on the right](library.jpg)

### Everything on one calendar
![A month view showing tasks, classes and events](calendar.jpg)

### Choosing your own colours
![A colour wheel with ready-made colour combinations, sounds and background pictures](colours.jpg)

## How it works

```mermaid
flowchart LR
  B[Browser] --> N[Next.js app on Vercel]
  N --> S[(Supabase: database and login)]
  N --> G[Gemini API]
  N --> M[Spotify API]
  B -->|one-time upload links| F[(Supabase private file storage)]
```

**Built with:** Next.js, React, TypeScript, Supabase (PostgreSQL), Gemini API, Spotify API, Vercel

## Decisions worth explaining

- **Each user's data is kept separate by the database itself.** Row Level Security checks every request, so a mistake in the app's code alone should not show one person another person's data.
- **Secret keys stay on the server.** The browser never receives the Gemini or Spotify keys, and they are not stored in Git.
- **The tutor cannot make up a page number that looks real.** A page link is only shown if that page was actually sent to the AI.
- **It is honest about privacy.** Before the first question, the app explains what is sent to Google, and nothing is sent until the user agrees.
- **It works through short connection drops.** Changes to tasks and the calendar are kept in the browser and sent when the connection returns.

**Tested with** 84 unit tests, 116 database security checks, and automated browser tests of every main feature. Not yet tested on Safari or Firefox.

## Who did what

I built this with **Claude as my AI developer**. Claude wrote most of the code and the automated tests.

I decided what to build, directed the design, tried out every version, reported what broke, and set up the database, logins, API access and hosting.

## What I learned

- **Shipping is its own skill.** My first deployment put the wrong version live. The next ones failed until I read the build logs and found old copies of the project inside my folder.
- **Cutting features is part of the job.** I dropped Google Classroom because it depended on a college account I did not control.
- **Security is easier at the start than at the end.**

## What's next

A rewards system that turns real study sessions into XP, and understanding the code well enough to write more of it myself.

---

© 2026 Purvin. All rights reserved. The pictures and text here may not be reused without permission.
