# Accessibility and performance checklist

A practical checklist for keeping this portfolio fast and usable for every visitor, including people using keyboards, screen readers, or reduced-motion settings.

## Motion

- Respect `prefers-reduced-motion`: Framer Motion, GSAP, and Lenis smooth scrolling should reduce or disable non-essential animation when the visitor's system requests it.
- Avoid auto-playing looping animation above the fold; let visitors start motion-heavy content themselves.
- Keep scroll-triggered reveals subtle and ensure content is visible even if an animation fails to run.

## Images and media

- Give every artwork image meaningful alt text that describes the character, scene, or project result.
- Set explicit width and height (or aspect ratio) on images and video embeds to prevent layout shift while media loads.
- Lazy-load gallery media below the fold and serve WebP or AVIF where supported.
- Provide captions or a short text summary for video pieces so the work is understandable without playback.

## Keyboard and focus

- Every interactive element — navigation, gallery filters, project cards, contact links — must be reachable and operable with the keyboard alone.
- Keep a visible focus indicator; do not remove outlines without replacing them with an equally clear style.
- Check that focus order follows the visual order, especially inside menus and dialogs.

## Text and contrast

- Maintain at least WCAG AA contrast for body text over artwork backgrounds; add an overlay or solid panel where artwork is busy.
- Do not rely on color alone to convey state, such as the active navigation item or form errors.
- Keep body text at a readable size and allow browser zoom to 200% without horizontal scrolling.

## Performance budget

- Keep the largest contentful paint image optimized and preloaded on the home page.
- Subset and self-host fonts where possible; the Montserrat and Planet Kosmos families should load with `font-display: swap`.
- Run a production build (`npm run build`) and check the page with Lighthouse before publishing major changes; aim to keep performance and accessibility scores at 90 or above.

## Quick pre-publish check

1. Tab through the page with the keyboard only.
2. Enable reduced motion in the operating system and reload.
3. Load the home page on a throttled connection and watch for layout shift.
4. Run Lighthouse and fix any new accessibility or performance regressions.
