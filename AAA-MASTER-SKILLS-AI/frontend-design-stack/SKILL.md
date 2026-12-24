---
name: frontend-design-stack
description: Use for building, redesigning, animating or auditing websites, landing pages, dashboards and UI. Routes to impeccable, awesome-design-md, react-bits, Emil Kowalski's animation skills and site-clone. Triggers - "udělej web", "landing page", "redesign", "animace", "DESIGN.md", "react bits", "naklonuj web".
---

# Frontend design stack

Summary and routing of five GitHub repos (read 2026-12-24). Read the upstream file before relying on details.

## Which tool when
| Task | Use | Read at commit |
| --- | --- | --- |
| Design, critique, audit, polish | github.com/pbakaus/impeccable (Apache 2.0) | a6ee310 |
| Ready visual language | github.com/VoltAgent/awesome-design-md (MIT) | 990a5dc |
| Animated React components | github.com/DavidHDev/react-bits (MIT + Commons Clause) | ba04f87 |
| Motion and UI craft | github.com/emilkowalski/skills (MIT, 23 skills) | 82d613b |
| Rebuild a page from a URL | github.com/cth9191/site-clone (MIT) | f01d396 |

## Workflow
1. Direction: copy `design-md/<brand>/DESIGN.md` (e.g. `linear.app`) into the project. Borrow the system, not the brand's name, logo, fonts or copy.
2. Build: apply the floor below. Full tool: `/plugin marketplace add pbakaus/impeccable`, or `npx impeccable install`.
3. Components (in an existing shadcn project), preview before writing:
```sh
npx shadcn@latest view https://reactbits.dev/r/<Name>-TS-TW.json
npx shadcn@latest add https://reactbits.dev/r/<Name>-TS-TW.json --dry-run
```
4. Motion: `/plugin marketplace add emilkowalski/skills` then `/plugin install emil@emilkowalski`.
5. Check: phone and desktop render, console errors, layout shift, keyboard, reduced motion.

## Design floor
- Contrast: body 4.5:1, large text 3:1. No gray text on colored surfaces.
- Line length 65-75ch, display max 6rem, tracking no tighter than -0.04em.
- Cover hover, disabled, loading, error, empty and focus states.
- Avoid by default: identical icon-card grids, big-number hero blocks, gradient text, decorative glass, emoji as icons, eyebrow labels.

## Motion rules
- Gate: 100+ uses a day or keyboard-triggered = no animation.
- Name the purpose (feedback, spatial, state, continuity, explanation, rare delight) or skip it.
- Animate transform and opacity. Never scale(0); start at 0.9-0.97 with opacity 0.
- Enter/exit ease-out, on-screen movement ease-in-out, never ease-in on UI.
```css
--ease-out: cubic-bezier(0.23, 1, 0.32, 1);
--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);
--ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);
```

## Pitfalls
- impeccable downloads a binary engine and installs hooks (session start, every edit, stop) that run without model approval. Review them first. Opt out of telemetry: `npx impeccable telemetry off`.
- react-bits: fine inside client products; do not sell or redistribute the components themselves. Keep the license notice.
- site-clone: only for own sites, migration or learning. Never reuse another brand's logo, photos, copy or licensed fonts; no login or payment pages.
- site-clone's shader-extract reference for Unicorn Studio tells the agent to pull that company's API key from its site and query its database. Do not do this.

## Not read
Most reference files of impeccable and site-clone, the bodies of most Emil skills, react-bits component source. Nothing from these repos was run.
