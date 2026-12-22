# Anime.js 5.1.0 (MIT)

Docs: https://animejs.com/documentation

Install: `npm i animejs@5.1.0`, or for a static site

```html
<script src="https://cdn.jsdelivr.net/npm/animejs@5.1.0/dist/bundles/anime.umd.min.js"></script>
```

The script tag creates a global `anime`. With a bundler:
`import { animate, stagger, createTimeline } from 'animejs';`

This is the version 4+ API. Old `anime({ targets })` snippets from version 3 do not work.

```js
const { animate, stagger, createTimeline, svg } = anime;
const still = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

if (!still) {
  // a list arriving in order
  animate('.card', { opacity: [0, 1], translateY: [12, 0], delay: stagger(60), duration: 300, ease: 'outQuad' });

  // steps one after another
  createTimeline({ defaults: { duration: 250, ease: 'outQuad' } })
    .add('.badge', { scale: [0.8, 1], opacity: [0, 1] })
    .add('.label', { opacity: [0, 1] });

  // drawing an SVG line, such as a circuit trace
  animate(svg.createDrawable('.trace'), { draw: ['0 0', '0 1'], duration: 800, ease: 'inOutQuad' });
}
```
