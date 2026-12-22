# Motion 15.0.3 (MIT, formerly Framer Motion)

Docs: https://motion.dev/docs

Install: `npm i motion@15.0.3`, or for a static site

```html
<script src="https://cdn.jsdelivr.net/npm/motion@15.0.3/dist/motion.js"></script>
```

The script tag creates a global `Motion`.

## Plain JavaScript

```js
const { animate, stagger, inView, scroll } = Motion;
const still = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

if (!still) {
  animate('.card', { opacity: [0, 1], y: [12, 0] }, { delay: stagger(0.06), duration: 0.3, ease: 'easeOut' });

  // once, when it scrolls into view
  inView('.feature', (el) => { animate(el, { opacity: [0, 1], y: [16, 0] }, { duration: 0.3 }); }, { amount: 0.3 });

  // a reading progress bar tied to scrolling
  scroll(animate('.progress', { scaleX: [0, 1] }, { ease: 'linear' }));
}
```

Times are in seconds. `.progress` needs `transform-origin: left`.

## React

```jsx
import { AnimatePresence, MotionConfig, motion } from 'motion/react';

export function Toast({ open, children }) {
  return (
    <MotionConfig reducedMotion="user">
      <AnimatePresence>
        {open && (
          <motion.div
            initial={{ opacity: 0, y: 8 }}
            animate={{ opacity: 1, y: 0 }}
            exit={{ opacity: 0, y: 8 }}
          >
            {children}
          </motion.div>
        )}
      </AnimatePresence>
    </MotionConfig>
  );
}
```

`reducedMotion="user"` drops transform and layout animation for people who ask
for less motion, and keeps opacity. Vue: `npm i motion-v`.
