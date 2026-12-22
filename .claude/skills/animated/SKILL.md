---
name: animated
description: Adds purposeful, accessible animation to web interfaces. Use when the user asks to animate, add motion, transitions, micro-interactions, scroll effects, a loading or success animation, to play a Lottie file, to use Anime.js, Motion (Framer Motion) or affectUI, to review existing animation, or runs /animated.
---

# Animated

Choose **one** tool for the job, read its file, then follow `references/rules.md`.

## Pick the tool

First match wins.

| The job | Tool | Read |
| --- | --- | --- |
| Hover, press, focus, a fade or slide, one-off keyframes | Plain CSS, no library | `references/rules.md` |
| A designer's After Effects animation (a `.json` file) | lottie-web | `references/lottie.md` |
| React 19 AI or SaaS screen: agent runs, tool calls, chat, KPI cards | affectUI | `engines/affectui/SKILL.md` |
| React or Vue: enter/exit, layout changes, gestures, springs | Motion | `references/motion.md` |
| Plain HTML/JS: springs, scroll reveal, scroll-linked effects | Motion | `references/motion.md` |
| Plain HTML/JS: long sequences, staggers, SVG line drawing | Anime.js | `references/anime.md` |

- Use what the project already depends on before adding anything.
- Never put two animation libraries on one page unless the user asks.
- A static site with no build step: CSS first, then one pinned script tag.

## Before writing code

1. Say what the animation is for: feedback, showing what changed, guiding the
   eye, or a moment worth marking. If it is none of these, recommend leaving it out.
2. Read the project's `DESIGN.md` and tokens, and match them.
3. Ask before installing a package or adding a script from another server.

## Precedence

1. What the user says.
2. The project's own design rules.
3. `references/rules.md`.
4. The tool's file.

## Before calling it done

Run it in a real browser, then check: with reduced motion on, on a phone-sized
screen, with the keyboard, and with the console open. Say which checks did not run.

Sources, versions and licenses: `THIRD_PARTY.md`.
