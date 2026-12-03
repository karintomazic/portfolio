# Portfolio plan: karintomazic.com

**Goal:** get a job. Mostly project management roles (junior PM, later technical PM), but a frontend role is also welcome.
**Positioning:** "Frontend Developer, moving into project management". The site leads with how I plan and run projects, and the frontend work proves I understand how software gets built.
**Stack:** Astro + TypeScript (strict) + Tailwind, Docker + nginx on Coolify (Hetzner)
**Status (3 Dec 2026):** live at https://karintomazic.com, auto-deploys on every push to `main`.

How I work on it: Claude makes the changes, I review them, commit and push myself.

---

## Who reads this site and what they need to see

**PM recruiter / hiring manager (main reader)**, usually in under a minute:

1. That I'm moving into PM, and why it makes sense (hero, About)
2. Proof I have already planned and run projects: scope, timeline, budget, stakeholders, sprints
3. PM tools and methods I know (Jira, Scrum, Trello, Asana, Notion, Figma)
4. Training: Google Project Management Certificate, PSM I next
5. That I communicate clearly: the writing on the site itself is the proof

**Frontend hiring manager (second reader):**

1. Real projects that are live, with code on GitHub
2. React, Next.js, TypeScript, testing, accessibility
3. A site that is itself fast and accessible

Rule for new content: **lead with the PM story, keep the technical details below it**, so both readers find what they need.

---

## Next steps (in this order)

### 1. PM proof in the case studies

Every case study gets a "How I ran the project" section: the client and their goal, scope and what was left out, timeline, budget, how I kept the client updated, how changes were handled, and the result.

- [x] Tattoo Studio by JS: "How I ran the project" written
- [x] Fitapp: write it as a **product** story: who it's for, what went into the first version and what waited, how I decided what to build next. Plus the 3 empty sections: "How I used AI", "Testing and accessibility", "What I learned"
- [ ] Fitapp: "Testing and accessibility" section, after I add tests to the Fitapp repo (written 3 Dec: How I ran the project, How I used AI, What I learned, Next steps)
- [ ] IOBI (when it's live): best PM story so far: real client (family business), 3 languages, requirements, timeline, handover. Then set `draft: false` and add the live link
- [ ] Add a **result** to each case study where possible (launched on time, client feedback, what the client can now do alone)

### 2. Case study: planning for a startup team

This is my strongest PM experience, but right now it is only one paragraph on the About page.

**Decided 3 Dec: not on the portfolio.** I don't want to share much about my agency client work on a public site. It stays on the CV and I talk about it in interviews.

- [ ] ~~New case study (no client name, no money): about a year planning for a team of 5~~ → dropped, CV and interviews only
- [ ] ~~Only real facts from me, nothing invented~~ → dropped with the case study
- [ ] ~~Show it first or second on the Projects page~~ → dropped with the case study

### 3. Show PM work, not just tell

Developers show code. PMs show plans. Pick 2–3 real examples (blurred or anonymised if needed):

- [ ] A project plan or timeline (e.g. IOBI)
- [ ] A Jira or Trello board screenshot, or how I split one feature into stories and tasks
- [ ] Something from the Google PM course (project charter, RACI chart, risk list)

### 4. Certificates

- [ ] Certificates section (About page, maybe also Home): Google Project Management Certificate (add the badge/link when finished), PSM I when passed
- [ ] Add the same to LinkedIn

### 5. Check the order of things for a PM reader

- [ ] Home: project card summaries say what I _did_, not only what the site is (e.g. "Planned and built a studio website with a real client")
- [ ] Projects page order: PM-strongest case studies first
- [ ] PM CV is the first CV link everywhere, dev CV second
- [ ] Update the dev CV (`public/karin-tomazic-cv.pdf`, still the 19 Nov version)

### 6. Manual checks (accessibility is part of my story, so it must hold up)

- [ ] Whole site usable with keyboard only
- [ ] Works at 200% zoom and on a 320px wide screen
- [ ] Screen reader check with Orca on Home and one project page
- [ ] Lighthouse 95+ on Home and one project page (Performance, Accessibility, Best Practices, SEO)

### 7. After launch

- [ ] Test the link preview with LinkedIn Post Inspector
- [ ] LinkedIn: site in Featured, banner with the URL, first post about the site
- [ ] Merge tattoobyjs `upgrade` into its main branch
- [ ] Decide what to do with `CONTENT.md` (old first-draft notes): delete it or add it to `.gitignore`

### Optional, later

- [ ] Playwright + `@axe-core/playwright` tests on every page
- [ ] GitHub Actions running lint, check and build on every push
- [ ] Slovenian version of the site, if local Maribor employers prefer it

---

## Original plan (November 2026), with status

Kept so I can see how the plan changed. Ticked items were checked in the code on 3 Dec.

**What changed since then:** I moved from frontend to project management (decided 30 Nov), so the site was repositioned. react-onboarding-nextjs was replaced by Fitapp. The site has no React islands, so the island and Storybook items no longer apply here; that testing proof lives in the linked project repos (tattoobyjs has Storybook + axe tests).

### Phase 1: Setup

- [x] Create the Astro project
- [x] Add integrations: Tailwind, React, sitemap
- [x] `git init` + first commit
- [x] Create a public GitHub repo and push
- [x] Prettier + ESLint (incl. `eslint-plugin-jsx-a11y` and `eslint-plugin-astro`)
- [x] Clean out the starter files

### Phase 2: Content and design

**Content**

- [x] Hero: one sentence on who I am and what I do (now with the PM direction)
- [x] About: environmental engineering → WordPress → Drupal → React/TypeScript → AI workflow → project management
- [x] Case study: tattoobyjs
- [ ] ~~Case study: react-onboarding-nextjs~~ → replaced by Fitapp (only "Testing and accessibility" left, see Next steps 1)
- [ ] Case study: iobi (draft now, publish when live) → see Next steps 1
- [x] "How I work" page (now starts with planning, Jira and sprints)
- [x] CV as PDF (PM CV and dev CV)

**Design**

- [ ] Moodboard: 5–10 sites I like, with notes on why _(only I know if I did this)_
- [ ] Wireframe Home + Project page _(only I know; I built 3 live design options instead)_
- [x] 3 design options built and compared, "glass" (design-2) chosen
- [x] Fonts: max 2 (Fraunces for headings, DM Sans for text)
- [x] Color palette with all text pairs passing WCAG AA (checked 3 Dec: lowest is teal on light blue at 4.9:1, needs 4.5:1). Light mode only, see dark mode below
- [ ] Components: card is done (`ProjectCard.astro`), button, link and tag are still plain Tailwind classes
- [x] Tokens as CSS variables in `src/styles/global.css` (`@theme`)

### Phase 3: Build the pages

- [x] Base layout: header, footer, skip-to-content link, landmarks
- [x] Home: hero, intro, featured projects, tech stack
- [x] Projects: list + one page per project via Astro content collections
- [x] About: story + experience timeline
- [x] How I work
- [x] Contact: email, LinkedIn and GitHub links (contact section on Home)
- [x] 404 page
- [ ] ~~React island: dark mode toggle~~ → dropped: not needed for the goal, can come back later
- [ ] ~~React island: project filter by tech~~ → dropped: only 3–4 projects, and PM readers don't filter by tech

**Accessibility while building** (checked 3 Dec in all 7 built pages)

- [x] Semantic HTML first, ARIA only where needed (menu, current page, section and icon labels, pause button)
- [x] Visible focus styles on everything interactive (`:focus-visible`, navy, 9.4:1)
- [x] Logical heading order, one `h1` per page
- [x] Meaningful alt text on all images (empty `alt=""` for tech logos, because the name is written next to them)
- [x] Respect `prefers-reduced-motion` for any animation, plus a pause button for the moving logo strip
- [ ] Works at 200% zoom and on 320px wide screens → see Next steps 6

### Phase 4: Quality

- [ ] ~~Storybook for the React components~~ → no React components on this site
- [ ] ~~Vitest + React Testing Library tests for the islands~~ → no islands
- [ ] Playwright smoke tests → optional, later
- [ ] Automated accessibility checks with `@axe-core/playwright` → optional, later
- [ ] Manual check with Orca → see Next steps 6
- [ ] GitHub Actions: lint + tests on every push → optional, later
- [ ] Lighthouse 95+ → see Next steps 6
- [x] SEO: titles, descriptions, Open Graph image, sitemap, robots.txt
- [x] README

### Phase 5: Go live

- [x] Find out the Hetzner setup → Cloud server with Coolify
- [x] `npm run build` → static files in `dist/`
- [x] Serve the site → Docker + nginx on Coolify
- [x] Point karintomazic.com DNS to it, HTTPS working
- [x] Automatic deploy → Coolify deploys on every push to `main`

### After launch

- [ ] Publish the iobi case study when it's live → see Next steps 1
- [ ] LinkedIn to-do list → see Next steps 7
- [ ] ~~Optional: small NestJS API project + case study~~ → dropped: not needed for PM roles
