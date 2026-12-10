---
title: Fitapp
summary: Calorie and macro tracker
description: A personal calorie and macro tracker for my phone, with burned calories synced from my Apple Watch. Anyone can run their own free copy.
badge: Web app
role: Solo, product, design and development
tags:
  [
    Next.js,
    React,
    TypeScript,
    Drizzle,
    Postgres,
    Tailwind CSS,
    PWA,
    Vitest,
    Storybook,
    Playwright,
  ]
cover: ../../assets/projects/fitapp.png
coverAlt: Fitapp home screen showing calories eaten against the daily goal, a week strip, and carbs, protein and fat rings
panel: bg-surface
links:
  live: https://fitapp-sepia-pi.vercel.app/welcome
  github: https://github.com/karintomazic/Fitapp
order: 2
---

## Overview

A calorie and macro tracker I built for myself. At a glance on my phone, it shows how many calories I've burned today, how many I've eaten, and the difference. I log food by meal, track carbs, protein and fat against daily goals, log my weight, and look back at past days and months in a calendar and history view.

It started as an app just for me. Now it has a public landing page and a setup guide, so anyone with an Apple Watch can run their own copy in about 15 minutes, without writing code. My own copy stays password protected, since it holds my personal data.

## How I ran the project

I was the only person on this project and its first user, so I also made all the product decisions. I planned it, designed it and built it in small steps.

- **Starting from a real need.** I tried other calorie apps, but none of them did what I personally needed. So for about a month I wrote everything down on paper and thought about which features I would really use.
- **A small first version.** Two things came first: seeing my macros and my calorie deficit, and a clear, simple way to log meals. A lot of my meals repeat, so I added a food library where I save a food once and then just pick it. The first version took about 10 days.
- **Use it, then improve it.** I used it every day on my phone. After about two months I planned a second round: a new design, plus the features that make it a complete app (calendar, settings, login screen and dark mode). It was also a chance to practise building a full product from start to finish.
- **Sharing it the simple way.** Version one has no user accounts. Instead of building them right away, I made a landing page and a setup guide, so friends and family can run their own copy and use it too.
- **What I left for later.** User accounts and logins. They are the next step.

## Stack

Next.js 16 (App Router, Server Actions), React 19, TypeScript, Drizzle ORM with Postgres on Neon, Tailwind CSS v4, deployed on Vercel. It's a PWA, installed on my iPhone from Safari with Add to Home Screen.

## Key decisions

- **A PWA plus an Apple Shortcut instead of a native app.** Apple Health data only lives on the phone, so something on the phone has to send it out. A daily Shortcut posts the Apple Watch data to an API route. A React Native app could read it live, but it would need the Apple Developer Program (about €100 a year) for an app with one user. The trade-off: the numbers are as fresh as the last sync, not live.
- **Everyone gets their own copy, not an account on mine.** The app is single-user by design, with one password, one database and one sync token. Instead of rebuilding it for many users, the setup guide walks people through a free Neon database, a sync key made in the browser, a Deploy to Vercel button and a shared Apple Shortcut. Nobody's health data sits on someone else's server, and I didn't need to build accounts.
- **A fresh copy sets itself up.** Database migrations run on every production deploy and skip the ones that already ran, so a new copy creates its own tables.
- **A personal food library.** Each food is saved once with its macros per 100 g, then logged by grams. The macros are copied into each log entry, so editing a food later doesn't change past days.
- **Local dates, not UTC timestamps.** Days are stored as the local date, so a late-night snack doesn't land on the wrong day. The time zone is a `TIMEZONE` setting (mine is Europe/Ljubljana), so copies work anywhere.
- **Simple, secure access.** It's a single-user app, so instead of a full auth system it uses one password and a long-lived cookie. The Apple Watch sync has its own token. Both are checked with constant-time comparison. The sync rejects every request if no token is set, and only accepts dates that really exist.
- **It feels like an app on the phone.** When the home screen app is reopened, it refreshes its data, and if a new version was deployed it reloads itself.

## Security and code review

In December I asked Claude to review the whole project for bugs, security issues and bad practice. I decided which fixes to make, in which order, and reviewed every change before it went live:

- **Security updates.** Next.js was updated to a version without its known security problems.
- **No password guessing.** After 5 wrong passwords in 15 minutes, the login locks for 15 minutes. Devices that are already logged in keep working.
- **A safer login cookie.** The cookie is made with scrypt, a slow hash, so the password can't be guessed from a copied cookie.
- **Security headers.** A Content Security Policy only lets the app load scripts, styles, images and fonts from itself, and no other site can show it in a frame.
- **Checks on the server.** The server checks every number itself, instead of trusting the browser, so a negative weight or an empty 0 g entry can't be saved.

It also found bugs that I fixed:

- **A missing or repeated day.** Around the clock changes in spring and autumn, the History and Weight lists skipped a day or showed one twice, because they counted back in 24-hour steps. They now take the dates from the calendar.
- **A food that silently wasn't saved.** Saving a food with a name already in the library did nothing. Now the form says why, and keeps what was typed.
- **One tap deleted an entry.** Deleting now asks first, with the focus on Cancel, so a mis-tap on the phone can't remove anything.

## How I used AI

I built Fitapp with Claude Code. I decided what the app needed and how it should work, and the design is all mine. I read the code it wrote, changed what I didn't like, and then decided what to build next.

## Testing and accessibility

I use the app every day on my phone, so I test it by hand all the time. In December I also added automated tests, now 112 with Vitest plus the Playwright page tests:

- **Unit tests** (Vitest) for the logic that is easy to get wrong: local dates and time zones (including the days the clocks change), macros per gram, numbers typed with a comma, the login cookie and the Apple Watch sync.
- **Server action tests** with a fake database, for adding foods and logging weight, so they never touch real data.
- **Component tests** (React Testing Library) for the parts that do something: the dark mode switch, the sync key generator and the refresh when the app reopens.
- **Storybook** with a story for every component, in light and dark mode. Every story is also a test: axe fails it if it finds an accessibility problem, colour contrast included.
- **Playwright** opens the public pages on desktop and phone sizes, runs axe on them in both themes, and checks that private pages stay private and that the security headers are sent.

In the same round I fixed the accessibility problems:

- **Contrast.** Some text and button colours were too light. I made them darker in light mode and lighter in dark mode, so all text passes WCAG AA (4.5:1).
- **Screen readers.** A macro tag that shows "C 27.5" is now read as "carbs 27.5 g", and a day in the week strip is read as "Monday 30 November, food logged" instead of just "30".
- **Structure and messages.** Every page has a main landmark, and "Settings saved" or an error message is announced when it appears.

## What I learned

- **Planning in steps.** A small first version, real use, then the next round. I got better at splitting the work into steps and doing them one by one.
- **Running a project from start to finish**, from notes on paper to an app I use every day.
- **Apple Shortcuts.** How to build one and use it to send my Apple Watch data to the app.
- **Deploying on Vercel**, and a lot of coding practice along the way.

## Next steps

- User accounts and logins, so people can use Fitapp without setting up their own copy.
