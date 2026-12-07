# Project structure

This document maps the repository layout of Faarrel's portfolio site so new pages, components, and content can be added in the right place.

## Overview

The site is a Next.js 16 application using the App Router, React 19, TypeScript 5, and Tailwind CSS v4. Motion is handled with Framer Motion and GSAP, and smooth scrolling with Lenis.

## Directory map

```text
.
├── docs/                  # Maintainer documentation (content guide, checklists)
├── public/                # Static assets served as-is (images, fonts, icons)
├── src/
│   ├── app/               # App Router routes, layouts, and page components
│   ├── components/        # Reusable UI components (navigation, gallery, cards)
│   ├── data/              # Structured content data (projects, services, links)
│   ├── lib/               # Shared helpers and utilities
│   └── types/             # Shared TypeScript type definitions
├── eslint.config.mjs      # ESLint configuration (Next.js rules)
├── next.config.ts         # Next.js configuration
└── package.json           # Scripts and dependencies
```

## Where things belong

- **New page or route** — add a folder under `src/app/` with a `page.tsx`; shared chrome belongs in the root layout.
- **Reusable UI** — add to `src/components/`, keeping components presentational and passing data in through props.
- **Portfolio content** — project entries and similar structured content live in `src/data/`; components render from that data instead of hard-coding copy.
- **Helpers** — formatting, animation presets, and other shared logic go in `src/lib/`.
- **Types** — types shared across components and data files go in `src/types/`.
- **Static media** — artwork and other public assets go in `public/`, referenced by URL path.

## Scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Create a production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint with the Next.js rule set |

## Conventions

- Prefer server components by default; add client components only where interactivity or animation requires them.
- Keep animation code inside components or `src/lib/` presets, and respect `prefers-reduced-motion` as described in the accessibility checklist.
- Run `npm run lint` and `npm run build` before merging changes.
