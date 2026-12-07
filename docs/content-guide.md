# Content guide

This guide explains how to update the content of this portfolio site so new work is presented consistently across the animation, Discord engineering, and web development sections.

## Adding a project

For each new project, prepare the following before adding it to the site:

- **Title** — short and specific, naming the work rather than the client alone.
- **Category** — one of: 2D animation & video, Discord engineering, or web development.
- **Summary** — one or two sentences describing what was made and the result. Mention scale where it matters, for example community size for Discord infrastructure or frame count for animation loops.
- **Tools** — the main tools used, such as After Effects, Photoshop, discord.js, discord.py, Redis, Next.js, or TypeScript.
- **Media** — at least one representative image or short clip. Use the project's final artwork, not work-in-progress frames, unless the process itself is the point of the piece.
- **Links** — live demo, repository, or video link when publicly available.

## Media guidelines

- Export stills as WebP where possible; keep individual images under roughly 300 KB so gallery pages stay fast.
- Provide descriptive alt text for every artwork image, naming the character or scene rather than repeating the file name.
- For animation loops, prefer short muted MP4 or WebM clips over large GIFs.
- Only publish client work that the client has agreed to show publicly. Character artwork and animations belong to Faarrel and the respective commission clients, as noted in the README copyright section.

## Writing style

- Write summaries in plain English, in the third person or neutral tone used by the existing entries.
- Lead with what was built, then the notable technical detail: rigging approach, cache layer, verification flow, or framework choice.
- Keep each summary under about 60 words; long case studies belong on their own page, linked from the entry.

## Before publishing

1. Run `npm run dev` and check the new entry on desktop and mobile widths.
2. Confirm images load without layout shift and links open the intended destination.
3. Run `npm run build` to make sure the production build passes.
