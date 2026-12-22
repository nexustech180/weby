# Motion rules

These apply whichever tool is used.

## Accessibility

- Respect `prefers-reduced-motion`. Remove travel, scaling, parallax and looping;
  a short opacity change may stay. WCAG 2.3.3 (Animation from Interactions).
- Anything that moves by itself for more than 5 seconds needs a way to pause,
  stop or hide it. WCAG 2.2.2 (Pause, Stop, Hide).
- Never flash more than three times in a second. WCAG 2.3.1.
- Content must be there without the animation. Never hide text in CSS and rely
  on a script to show it: set the start state from the script.

## Craft

- Animate `transform` and `opacity`. Avoid animating width, height, top, left or margin.
- Small feedback 100-200 ms; panels and menus 200-300 ms; rarely above 500 ms.
- Ease out on entry, ease in on exit. No bounce on everyday controls.
- One moving thing per area at a time.
- No page-load fade-ins on every section, no counting up from zero, no looping
  background blobs: these read as generated.

## CSS patterns

```css
.press { transition: transform 120ms ease-out; }
.press:active { transform: scale(0.97); }

@keyframes rise { from { opacity: 0; transform: translateY(8px); } }
.rise { animation: rise 220ms ease-out; }

@media (prefers-reduced-motion: reduce) {
  .press { transition: none; }
  .press:active { transform: none; }
  .rise { animation: none; }
}
```

In JavaScript:

```js
const still = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
```
