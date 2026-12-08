# Digital Shield Myanmar — Website PRD

**Status:** Draft for the build  
**Date:** 8 December 2026  
**Product:** Digital Shield Myanmar learning website  
**Owner:** Technical & Learning Content Lead  
**Repo:** this repository, app in `web/`

This PRD is the build spec for the website. It names the stack, the pages, and how the site is built and deployed. Workshop delivery, the grant budget as a whole, and team roles outside the site are out of scope here.

## 1. What we are building

A free, public, Burmese-language site with three self-paced modules:

- Internet Safety
- AI Safety
- Scam Safety

Each module has a short lesson, a quiz, and one interactive challenge. A learner can read and practise with no account. The site stays online for one year after launch.

The lesson habit on every page is the same:

1. Notice the warning signs.
2. Check an official source, not the link in front of you.
3. Choose a safe response: do not submit, do not share yet, ask, or report.

Practice samples are labeled as practice. They never use a live scam link.

## 2. Tech stack

| Layer | Choice | Why |
| --- | --- | --- |
| Runtime | Node.js 22 | Current LTS. Used only to build the site. |
| Language | TypeScript | One type model for pages, lessons, and quiz items. |
| App | Next.js (App Router) and React | Static pages plus client quizzes. |
| Render | `output: 'export'` | A folder of static files. No Node server in production. |
| Styling | Tailwind CSS | Mobile-first layout for phones and a classroom projector. |
| Content | MDX, UTF-8 Burmese | One file per module. Quiz blocks live next to the lesson text. |
| Font | Noto Sans Myanmar, self-hosted | Burmese renders without a third-party font request at read time. |
| Quizzes | Client React components | Scoring stays in the browser. No names and no answers leave the device. |
| Data | None | No database, no auth, no analytics that store personal data. |
| Hosting | Cloudflare Pages | Serves `web/out`. No monthly server fee. |
| Domain | One `.com`, one year | Budget line is 100,000 kyat. A lower real price is reported, not spent on a new feature. |
| Source | `web/` in this GitHub repo | Push to `main` republishes the site. |

Hosting and the domain together stay inside 300,000 kyat (200,000 hosting + 100,000 domain). Cloudflare Pages is the host because the static export does not need a paid server. Leftover hosting money stays in the project report. It is not a reason to add accounts or a database.

## 3. App layout

```text
web/
  package.json
  package-lock.json
  next.config.ts              # output: 'export'
  tsconfig.json
  app/
    layout.tsx                # <html lang="my">, Noto Sans Myanmar
    page.tsx                  # home
    modules/[slug]/page.tsx   # lesson + quiz + challenge
    globals.css
  content/modules/
    internet-safety.mdx
    ai-safety.mdx
    scam-safety.mdx
  components/
    Quiz.tsx
    Challenge.tsx
    PracticeBanner.tsx        # visible "practice sample" label
  public/fonts/               # Noto Sans Myanmar
```

## 4. Routes

| Route | What the learner sees |
| --- | --- |
| `/` | Burmese home. Three module cards. States that the lessons are free and need no account. |
| `/modules/internet-safety` | Lesson, quiz, interactive challenge. |
| `/modules/ai-safety` | Lesson, quiz, interactive challenge. |
| `/modules/scam-safety` | Lesson, quiz, interactive challenge. |

Unknown slugs render the static 404 page. There is no login route and no admin route.

## 5. Page requirements

| ID | Requirement |
| --- | --- |
| WEB-1 | All learner-facing copy is Burmese. `html` lang is `my`. |
| WEB-2 | Home links to the three modules and only those three. |
| WEB-3 | Each module page contains a short lesson, a quiz, and one interactive challenge. |
| WEB-4 | Reading a lesson or taking a quiz does not require an account, a cookie consent wall, or a network call. |
| WEB-5 | Lesson content uses the three-step habit: notice, check, respond. |
| WEB-6 | Every practice message, image, or AI answer is wrapped in `PracticeBanner` and contains no real scam URL. |
| WEB-7 | Quiz scoring and the challenge result render on the client. The site does not POST learner input. |
| WEB-8 | After a quiz item, the learner answers three prompts: what they noticed, where they would check, and why they chose that response. |
| WEB-9 | The layout is readable on a 360px-wide phone and on a 1280px classroom screen. |
| WEB-10 | Text uses self-hosted Noto Sans Myanmar. Body size is at least 18px. |

### Quiz behavior

- One scenario at a time.
- The learner picks a response before any explanation is shown.
- The explanation names the warning signs and the official place to check.
- Pre-written scenarios only. The quiz does not call an AI API.
- Refreshing the page resets the quiz. Nothing is stored.

### Challenge behavior

A short task on the same habit as the lesson. Examples the content lead fills in MDX:

- Internet Safety: choose which permission to grant a photo app.
- Scam Safety: decide what to do with a prize message.
- AI Safety: decide whether an AI bus time is safe to share.

The component shows the learner's choice and the safer next step. It does not save the attempt.

## 6. Content shape

Each MDX module exports:

```ts
type Module = {
  slug: "internet-safety" | "ai-safety" | "scam-safety"
  title: string          // Burmese
  summary: string        // Burmese, one or two sentences
  quiz: QuizItem[]
  challenge: Challenge
}

type QuizItem = {
  prompt: string         // Burmese scenario
  choices: string[]      // Burmese
  answerIndex: number
  notice: string
  check: string
  respond: string
}
```

Content files are the only place lesson text lives. Pages do not hard-code the three lessons.

## 7. Build and deploy

From a clean checkout:

```bash
cd web
npm ci
npm run dev      # http://localhost:3000
npm run build    # writes web/out
```

`npm run build` must succeed with `output: 'export'`. The Cloudflare Pages project publishes `web/out` on every push to `main`.

Production has no environment secrets. Do not add an API key, a database URL, or an analytics write key.

### Launch

Build starts in February 2027. By the end of workshop week 1 (late April 2027) these are true:

- `https://<project-domain>/` loads in Burmese.
- All three module routes load.
- A quiz can be completed with the network tab showing no quiz POST.
- The domain serves the Cloudflare Pages project over HTTPS.

Workshop 3 (week 4 of the workshop phase) is the first trial with learners. Notes from that trial become a content revision, not a stack change.

## 8. Out of scope

- User accounts, profiles, or saved progress.
- A database, CMS admin, or comment system.
- Server-side quiz scoring or an AI API in the quiz.
- English UI. Burmese is the learner language. This PRD is English so the build is unambiguous.
- Workshop registration, attendance, and pre/post storage. Those stay on paper and in a spreadsheet, by code number, not on this site.
- A mobile app.

## 9. Done when

1. `web/` builds a static export with the stack in section 2.
2. `/` and the three module routes render in Burmese with Noto Sans Myanmar.
3. Each module has a lesson, a working quiz, and a working challenge.
4. Practice samples show the practice label and contain no live scam link.
5. Completing a quiz sends no learner data off the device.
6. Cloudflare Pages serves `web/out` on the project `.com` over HTTPS.
