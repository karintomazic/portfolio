# Portfolio content (draft)

This is a first draft. Rewrite everything in your own voice.

- `[TODO: ...]` = something only you know. Fill it in or delete it.
- `(note: ...)` = a tip for you. Delete it when done.
- Rough word counts are in the headings. Shorter is usually better.

---

## Hero (~25 words)

**Small label above the name:** Hello, I'm

**Name:** Karin Tomazic

**Role:** Frontend Developer

**Intro sentence:**
I build accessible, well-tested web interfaces with React, Next.js and TypeScript, and I use AI coding agents to ship them faster without cutting corners.

(note: alternative, shorter: "Frontend developer building accessible, tested interfaces with React, Next.js and TypeScript.")

**Buttons:**

- View my work → /projects
- Download CV → /karin-tomazic-cv.pdf

**Social links:** LinkedIn · GitHub · Email

- LinkedIn: https://www.linkedin.com/in/karin-tomazic
- GitHub: https://github.com/karintomazic
- Email: tomazickarin@gmail.com

**Availability badge (optional, on the photo):**
Open to remote roles, full-time or contract.

---

## Info strip (3–4 short facts)

- **7+ years** building for the web
- **5+** long-running client projects
- **2 own products** built with Next.js + PocketBase
- **Remote** from Maribor, Slovenia

(note: only use numbers you're comfortable defending in an interview.)

---

## About, short version for the home page (~60 words)

I've spent over seven years building websites at agencies, first with WordPress, then with Drupal for enterprise clients and international organisations. Today I work with React, Next.js and TypeScript, using an AI-first workflow: I design the system, direct AI agents to build it, and rely on tests to keep the output honest.

**Link:** More about me → /about

---

## What I do (3 cards, ~30 words each)

### Frontend development

Responsive, maintainable interfaces with React, Next.js and TypeScript. I'm used to joining existing codebases and teams and being productive within days.

### Testing & accessibility

Components built in isolation in Storybook and tested with Vitest, React Testing Library and Playwright. Semantic HTML, keyboard support and good contrast from the start, not as an afterthought.

### AI-assisted development

I use Claude and Codex to move faster, and spend my time where it matters most: architecture, data models, API boundaries and reviewing every line that ships.

---

## Selected work (3 cards, ~15 words each)

### tattoobyjs

[TODO: one line on what it is, e.g. "Website for a tattoo artist with portfolio gallery and aftercare products."]
**Tags:** Next.js · React · PocketBase · Tailwind CSS · Docker
**Status:** Live: https://tattoostudiobyjs.si/

### React Onboarding: Next.js

A movie database app with search, authentication and a documented component library.
**Tags:** Next.js · TypeScript · Auth.js · Drizzle · TanStack Query · Storybook · Vitest
**Links:** GitHub: https://github.com/karintomazic/react-onboarding-nextjs

### iobi

[TODO: one line on what it is, e.g. "Online catalogue with products, gallery and contact form."]
**Tags:** Next.js · React · PocketBase · Tailwind CSS · Docker
**Status:** Coming soon

**Link:** View all projects → /projects

---

## Let's build something together (~20 words)

**Heading:** Let's build something together

**Text:**
I'm open to remote frontend or full-stack roles, full-time or contract. If you're building something with React, Next.js and TypeScript, I'd love to hear about it.

**Button:** Let's talk → mailto:tomazickarin@gmail.com

---

## About page (~250 words)

**Heading:** About me

I didn't start out in tech. I studied environmental engineering at university, [TODO: one sentence on why you switched to web development, e.g. "but kept finding myself building things for the web on the side."]

My first job in the industry was a year-long internship at AM Creative Agency, where I built WooCommerce online shops on WordPress: customising themes, building checkout pages and handling client change requests.

In 2020 I joined Agiledrop, a staff-augmentation agency, and spent almost seven years there. I was placed on 5+ long-running projects for enterprise companies, international organisations and AI startups, mostly building and theming Drupal websites with Twig, SCSS and JavaScript. Each placement meant joining an existing team and codebase and being productive within a couple of days. That taught me to read unfamiliar code fast, write code that survives handovers, and communicate clearly with designers, developers and clients.

Over the last year and a half my work changed a lot. I moved to React, Next.js and TypeScript, and to an AI-assisted workflow with Claude and Codex. I now spend less time typing code and more time on the parts that matter: architecture, data models, how the pieces fit together, and reviewing what gets generated. Tests are what make that workflow trustworthy, so I build components in Storybook and test them with Vitest, React Testing Library and Playwright.

I care about accessibility and good design, [TODO: why? a personal sentence here makes the page memorable.]

Right now I'm deepening my TypeScript and extending into the backend with Node.js and NestJS.

Outside of work, [TODO: 1–2 sentences about you as a person: hobbies, what you like. Optional, but it helps people remember you.]

**Experience timeline:**

- 2020 – 2026 · Frontend Developer · Agiledrop (remote)
- 2019 – 2020 · Frontend Developer (Intern) · AM Creative Agency
- 2016 – 2018 · Environmental Engineering · Higher Vocational College L.I.V.E.

---

## Case study template (one page per project, ~300–500 words)

Use these headings for every project:

1. **Overview:** what it is and who it's for (2–3 sentences)
2. **My role:** solo? designed it too?
3. **Stack:** the tech used
4. **Key decisions:** 2–3 choices and why you made them
5. **How I used AI:** what you delegated, what you checked, what you fixed
6. **Testing & accessibility:** what you did (be honest; "next steps" is fine too)
7. **What I'd do differently / next steps**
8. **Links + screenshots**

---

## Case study: tattoobyjs

**Overview:** [TODO: what is it, who is it for? Is it for a real tattoo artist / client?]

**My role:** [TODO: solo design + development? Did someone else design it?]

**Stack:** Next.js (App Router), React, PocketBase as the backend (database, auth, file storage, admin UI), Tailwind CSS, Docker for running PocketBase.

**Key decisions:**

- **PocketBase as the backend:** one small self-hosted binary that gives a database, file uploads and an admin panel, so the content can be managed without a custom CMS. [TODO: confirm. Does the owner edit content through the PocketBase admin?]
- **Docker:** PocketBase runs in a container, so local development and the server behave the same.
- [TODO: one more decision, e.g. how the portfolio gallery or product pages are structured]

**How I used AI:** [TODO: which parts did AI build, what did you have to fix or redesign?]

**Testing & accessibility:** [TODO: honest note. If there are no tests yet, write what you'd add.]

**What I'd do differently:** [TODO: e.g. use TypeScript from the start]

**Links:** Live: [TODO] · GitHub: https://github.com/karintomazic/tattoobyjs

---

## Case study: React Onboarding, Next.js

**Overview:** A movie database app powered by the TMDB API, with search across movies, TV shows and people, movie detail pages, and user registration and login. It started as a Vite + React Router app, and I then migrated it to Next.js App Router feature by feature.

**My role:** Solo, as part of the internal React/Next.js onboarding at Agiledrop.

**Stack:** Next.js (App Router), TypeScript, Auth.js (Credentials provider) with argon2-hashed passwords, Drizzle ORM + SQLite, TanStack Query, CSS Modules + SCSS, Storybook, MSW, Vitest, Playwright.

**Key decisions:**

- **Migrating feature by feature** from Vite + React Router instead of rewriting everything at once, so the app kept working at every step.
- **Own auth with Auth.js + Drizzle + SQLite** instead of a hosted service, to learn how sessions, password hashing and a user store actually work.
- **Storybook + MSW:** 59 stories with mocked network requests, so every component can be developed and tested in isolation, without the real API.

**How I used AI:** [TODO]

**Testing & accessibility:** Storybook stories run as component tests through Vitest in a real browser (Playwright). [TODO: anything on accessibility?]

**What I learned:** [TODO: e.g. server vs client components, data fetching on the server, caching]

**Links:** GitHub: https://github.com/karintomazic/react-onboarding-nextjs

---

## Case study: iobi (publish when live)

**Overview:** [TODO: what is it, who is it for?]

**My role:** [TODO]

**Stack:** Next.js 15 (App Router), React, PocketBase (self-hosted with Docker), Tailwind CSS.

**Key decisions:** [TODO: 2–3]

**How I used AI:** [TODO]

**Testing & accessibility:** [TODO]

**Links:** Live: [TODO, December] · GitHub: https://github.com/karintomazic/iobi
