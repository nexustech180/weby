# lottie-web 5.13.0 (MIT)

Plays After Effects animations exported as JSON. Docs: https://airbnb.io/lottie/

Use the light build: it draws SVG only and leaves out After Effects expressions,
so it needs no `eval` and suits a strict Content Security Policy.

```html
<script src="https://cdn.jsdelivr.net/npm/lottie-web@5.13.0/build/player/lottie_light.min.js"></script>
<div id="done" role="img" aria-label="Lesson complete" style="width:120px;height:120px"></div>
```

```js
const still = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
const player = lottie.loadAnimation({
  container: document.getElementById('done'),
  renderer: 'svg',
  loop: false,
  autoplay: !still,
  path: '/animations/done.json'
});
if (still) player.addEventListener('DOMLoaded', () => player.goToAndStop(player.totalFrames - 1, true));
```

- Host the JSON with the site. Call `player.destroy()` when the element goes away.
- A looping animation longer than 5 seconds needs a pause control.
- Check the license of every animation file before using it. This library's MIT
  license covers the player, not files downloaded from animation galleries.
