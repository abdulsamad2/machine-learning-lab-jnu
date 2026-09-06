# Machine Learning Lab — Jeju National University

Public website for the Machine Learning Laboratory, Department of Computer
Engineering, Jeju National University (Jeju, Korea). Presents the lab's
research areas, publications, people, news and gallery to prospective
students and collaborators.

> **Screenshot:** _not yet captured — this repo has no live deployment._
> Run `npm run dev` and capture `http://localhost:3000`, save it to
> `docs/screenshot.png`, then replace this block with:
> `![Home page](docs/screenshot.png)`

## What's in it

- **Research, Publications, Team, News, Gallery and Contact** pages, each
  driven by typed content modules in [`app/data/`](app/data) rather than
  hard-coded JSX — so updating the lab's publication list or roster is a
  data edit, not a layout edit.
- An animated hero slider on the landing page with per-slide stats and CTAs.
- Responsive layout with shared navigation and footer.

## Stack

Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS · Radix UI

## Running locally

```bash
npm install
npm run dev          # http://localhost:3000
```

```bash
npm run build && npm start   # production build
npm run lint
```

## Layout

```
app/
├── components/
│   ├── layout/       Navigation, Footer
│   ├── sections/     HeroSlider, PageHero
│   └── providers/
├── data/             labData.ts, publications.ts, team.ts
├── research/  publications/  team/  news/  gallery/  contact/
└── page.tsx
```
