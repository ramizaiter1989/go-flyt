# GoFlyt: moving-company landing page with a price calculator (Denmark)

![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

## Overview

A landing page concept for a moving service in Denmark. Visitors get a rough price estimate from a calculator, read about services and the process, and request a quote. The site is in Danish with an English toggle, and it is exported as static HTML so it can run on ordinary shared hosting (cPanel) without a Node server.

## Features

- **Moving price calculator** (`components/moving-calculator.tsx`): estimates a price from property type, number of rooms, floor and elevator.
- **Quote form, welcome pop-up and floating call-to-action** for conversion.
- **Danish / English** translations through a language context (`lib/language-context.tsx`).
- **Static export for cPanel:** `output: 'export'` in `next.config.mjs`, plus `npm run package:cpanel`, which builds the site, copies it to `deploy-cpanel/`, renames `_next/` to `next/` and rewrites every asset path to match (some shared hosts block folders that start with an underscore), checks that CSS and JS assets exist, and zips the result for upload (`scripts/package-cpanel.mjs`, `scripts/prepare-cpanel.mjs`).

## Tech stack

Next.js 16 (static export) · React 19 · TypeScript · Tailwind CSS 4 · shadcn/ui (Radix) · cPanel hosting

## Getting started

```bash
npm install
npm run dev               # http://localhost:3000
npm run build             # static site in out/
npm run package:cpanel    # build, then deploy-cpanel/ folder and zip for cPanel upload
```

## Status

Prototype. The first version of the page was generated with v0 (Vercel's AI UI generator); I added the static-export setup, the cPanel packaging scripts, the pop-ups and the photos. The quote form is front-end only, and the contact details and reviews are placeholder content.

## Author

**Rami Zeaiter**, Lead Full-Stack Developer & Tech Lead · [rami-z-company.com](https://rami-z-company.com) · [LinkedIn](https://linkedin.com/in/rami-zeaiter)
