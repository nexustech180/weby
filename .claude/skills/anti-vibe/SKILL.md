---
name: anti-vibe
description: "Makes product UI look deliberately designed instead of AI-generated or vibecoded. Use when the user asks to design, build, polish, unslop, redesign or audit a page, screen, landing page, dashboard or component, wants an interactive isometric line figure, or runs /anti-vibe. Covers visual and interface design only, not code quality or security."
argument-hint: "build <brief> | fix <path> | redesign <path> | audit <path> | figure <idea or .svg>"
---

# Anti-vibe

One entry point over six third-party design tools, each kept unmodified under `engines/`. Your job is to pick **one lead engine**, read its file, and follow it. Do not load them all, and do not blend their styles.

Paths inside an engine file are relative to that engine's own folder: where it says `<skill-dir>` or "this skill's folder", use that folder.

## Pick the lead engine

First match wins.

| The job | Lead engine: read this |
| --- | --- |
| The project depends on `@astryxdesign/*`, or the user asks for Astryx | `engines/astryx/SKILL.md` |
| `figure`: an interactive line figure from an idea | `engines/hairline/hairline-create/SKILL.md` |
| `figure`: the same, from an `.svg` file | `engines/hairline/hairline-adopt/SKILL.md` |
| `fix`, and the screen is in Korean, Japanese or Chinese, or the user wants the story video | `engines/unslop/SKILL.md` |
| `fix`: an existing screen looks AI-made; keep its content and section order | `engines/charles-unslop/SKILL.md` |
| `redesign`: new layout and visual system, same content and wiring | `engines/hallmark/SKILL.md` (its `redesign` verb) |
| `audit`: report only, change nothing | `engines/hallmark/SKILL.md` (its `audit` verb) |
| `build`: a new page or component | `engines/hallmark/SKILL.md` |

- Typing `/anti-vibe redesign` or `/anti-vibe audit` counts as naming Hallmark.
- Where an engine says to run `/hairline-create` or another engine by name, read that engine's file here instead.
- If a request could be `fix` or `redesign`, choose `fix`: it is the smaller change. Say so.

## Helpers

Use these to support the lead engine, never to overrule it.

- **References and existing components** (React, Tailwind, shadcn projects): `engines/21st/ui-reference/SKILL.md`, `ui-explore`, `ui-build`, `cli-use` and `ui-review` beside it.
- **A line figure inside a page**: Hairline, only if the page's direction calls for that drawing style.
- **A second check on a finished screen**: the list in `engines/charles-unslop/references/signs.md`.
- `charles-unslop` mentions other skills (`charles-polish`, `charles-ux-animation`) that are not included. Skip those hand-offs.

## Precedence

1. What the user says.
2. The project's own `design.md` / `DESIGN.md`, brand, tokens and components.
3. The rules in this file.
4. The lead engine.
5. Helpers.

## Always, whichever engine leads

- Never invent a metric, testimonial, customer logo, rating or claim. Leave a visible gap and ask.
- Keyboard focus is visible, text contrast meets WCAG 2.1 AA, motion respects `prefers-reduced-motion`, and the layout works on a phone.
- Keep the product's behaviour: links, fields, handlers and content survive a visual change.
- Check the result in a real browser before calling it done. If you cannot, say which checks did not run.

## Ask before these

Engine files may say to run them straight away. Get the user's yes first.

- Installing any package, globally or in the project, including `npx -y ...`.
- Anything that sends project content to an outside service: 21st.dev search or generation, image generation, Together AI. The 21st.dev tools also need the user's own account, and code retrieval is metered.
- Publishing anything publicly.
- Letting a tool write to `CLAUDE.md`, `AGENTS.md` or `.claude/settings.json` (`astryx init`, Hallmark's hook installer).
- Capturing a website the user does not own or have permission to copy.

If an outside service is unavailable or declined, carry on with the lead engine alone.

## Credits

Keep them. Sources, versions and licenses are in `THIRD_PARTY.md`. Unslop is by Damir Sokolovsky, and charles-unslop is Charles Liu's adaptation of it (both CC BY 4.0).
