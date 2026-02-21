# Animations & Interactions

## Animation Principles

Animations in the Piccolo design system enhance user experience by providing feedback, guiding attention, and creating a polished, professional feel. All animations should be purposeful, smooth, and respect user preferences.

---

## Core Principles

1. **Purpose-Driven**: Every animation should serve a clear purpose
2. **Performance**: Use GPU-accelerated properties (transform, opacity)
3. **Subtlety**: Animations should be smooth, not distracting
4. **Respect**: Honor user's motion preferences
5. **Consistency**: Use similar easing and durations across the interface

---

## Animation Timing

### Durations

```css
--duration-fast: 150ms;      /* Hover states, micro-interactions */
--duration-base: 200ms;      /* Standard transitions */
--duration-slow: 300ms;      /* Complex interactions */
--duration-slower: 500ms;    /* Page elements, modals */
--duration-slowest: 1000ms;  /* Special animations */
```

### Easing Functions

```css
--ease-in: cubic-bezier(0.4, 0, 1, 1);           /* Deceleration */
--ease-out: cubic-bezier(0, 0, 0.2, 1);          /* Acceleration */
--ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);     /* Smooth both ends */
--ease-sharp: cubic-bezier(0.4, 0, 0.6, 1);      /* Snappy */
--ease-bounce: cubic-bezier(0.68, -0.55, 0.265, 1.55); /* Bouncy */
```

---

## Transition Utilities

### Standard Transition

```css
.transition {
  transition: all var(--duration-base) var(--ease-in-out);
}

.transition-colors {
  transition:
    color var(--duration-base) var(--ease-in-out),
    background-color var(--duration-base) var(--ease-in-out),
    border-color var(--duration-base) var(--ease-in-out);
}

.transition-transform {
  transition: transform var(--duration-base) var(--ease-in-out);
}

.transition-opacity {
  transition: opacity var(--duration-base) var(--ease-in-out);
}

.transition-shadow {
  transition: box-shadow var(--duration-base) var(--ease-in-out);
}
```

---

## Common Animations

### Fade In

```css
@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

.fade-in {
  animation: fadeIn var(--duration-slow) var(--ease-out);
}

.fade-in-up {
  animation:
    fadeIn var(--duration-slow) var(--ease-out),
    slideUp var(--duration-slow) var(--ease-out);
}
```

---

### Fade Out

```css
@keyframes fadeOut {
  from {
    opacity: 1;
  }
  to {
    opacity: 0;
  }
}

.fade-out {
  animation: fadeOut var(--duration-base) var(--ease-in);
}
```

---

### Slide Up

```css
@keyframes slideUp {
  from {
    transform: translateY(20px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

.slide-up {
  animation: slideUp var(--duration-slow) var(--ease-out);
}
```

---

### Slide Down

```css
@keyframes slideDown {
  from {
    transform: translateY(-20px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

.slide-down {
  animation: slideDown var(--duration-slow) var(--ease-out);
}
```

---

### Scale In

```css
@keyframes scaleIn {
  from {
    transform: scale(0.9);
    opacity: 0;
  }
  to {
    transform: scale(1);
    opacity: 1;
  }
}

.scale-in {
  animation: scaleIn var(--duration-slow) var(--ease-out);
}
```

---

### Scale Out

```css
@keyframes scaleOut {
  from {
    transform: scale(1);
    opacity: 1;
  }
  to {
    transform: scale(0.9);
    opacity: 0;
  }
}

.scale-out {
  animation: scaleOut var(--duration-base) var(--ease-in);
}
```

---

### Rotate

```css
@keyframes rotate {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

.rotate {
  animation: rotate 1s linear infinite;
}
```

---

### Pulse

```css
@keyframes pulse {
  0%, 100% {
    opacity: 1;
  }
  50% {
    opacity: 0.5;
  }
}

.pulse {
  animation: pulse 2s var(--ease-in-out) infinite;
}
```

---

### Shimmer (Skeleton Loading)

```css
@keyframes shimmer {
  0% {
    background-position: -200% 0;
  }
  100% {
    background-position: 200% 0;
  }
}

.shimmer {
  background: linear-gradient(
    90deg,
    var(--color-bg-secondary) 0%,
    var(--color-bg-tertiary) 50%,
    var(--color-bg-secondary) 100%
  );
  background-size: 200% 100%;
  animation: shimmer 1.5s ease-in-out infinite;
}
```

---

## Component Animations

### Button Hover

```css
.button {
  transition:
    background-color var(--duration-fast) var(--ease-out),
    border-color var(--duration-fast) var(--ease-out),
    box-shadow var(--duration-fast) var(--ease-out),
    transform var(--duration-fast) var(--ease-out);
}

.button:hover {
  transform: translateY(-1px);
}

.button:active {
  transform: translateY(0);
}
```

---

### Link Hover

```css
.link {
  position: relative;
  color: var(--color-primary);
  text-decoration: none;
}

.link::after {
  content: '';
  position: absolute;
  bottom: -2px;
  left: 0;
  width: 0;
  height: 2px;
  background: var(--color-primary);
  transition: width var(--duration-base) var(--ease-out);
}

.link:hover::after {
  width: 100%;
}
```

---

### Card Hover

```css
.card {
  transition:
    transform var(--duration-slow) var(--ease-out),
    box-shadow var(--duration-slow) var(--ease-out);
}

.card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-xl);
}

.card:hover .card-image {
  transform: scale(1.05);
}

.card-image {
  transition: transform var(--duration-slower) var(--ease-out);
}
```

---

### Modal Animation

```css
.modal-backdrop {
  animation: fadeIn var(--duration-slow) var(--ease-out);
}

.modal-container {
  animation:
    fadeIn var(--duration-slow) var(--ease-out),
    scaleIn var(--duration-slow) var(--ease-out);
}

.modal.closing .modal-backdrop {
  animation: fadeOut var(--duration-base) var(--ease-in);
}

.modal.closing .modal-container {
  animation:
    fadeOut var(--duration-base) var(--ease-in),
    scaleOut var(--duration-base) var(--ease-in);
}
```

---

### Toast/Notification

```css
.toast {
  animation:
    slideDown var(--duration-slow) var(--ease-out),
    fadeIn var(--duration-slow) var(--ease-out);
}

.toast.closing {
  animation:
    fadeOut var(--duration-base) var(--ease-in),
    slideUp var(--duration-base) var(--ease-in);
}
```

---

### Accordion

```css
.accordion-body {
  max-height: 0;
  overflow: hidden;
  transition:
    max-height var(--duration-slow) var(--ease-out),
    opacity var(--duration-slow) var(--ease-out),
    padding var(--duration-slow) var(--ease-out);
}

.accordion-item.active .accordion-body {
  max-height: 500px;
  opacity: 1;
}
```

---

### Dropdown Menu

```css
.dropdown-menu {
  opacity: 0;
  transform: translateY(-8px);
  pointer-events: none;
  transition:
    opacity var(--duration-fast) var(--ease-out),
    transform var(--duration-fast) var(--ease-out),
    visibility var(--duration-fast) step-end;
}

.dropdown.active .dropdown-menu {
  opacity: 1;
  transform: translateY(0);
  pointer-events: auto;
  visibility: visible;
  transition-delay: 0s;
}
```

---

### Tab Panel

```css
.tab-panel {
  animation: fadeIn var(--duration-base) var(--ease-out);
}

.tab-panel.fade-enter {
  animation: fadeIn var(--duration-slow) var(--ease-out);
}
```

---

### Ripple Effect (Buttons)

```css
.button {
  position: relative;
  overflow: hidden;
}

.ripple {
  position: absolute;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.4);
  transform: scale(0);
  animation: ripple 0.6s ease-out;
  pointer-events: none;
}

@keyframes ripple {
  to {
    transform: scale(4);
    opacity: 0;
  }
}
```

---

## Scroll Animations

### Scroll Reveal

```javascript
// Use Intersection Observer for scroll-triggered animations
const observerOptions = {
  root: null,
  rootMargin: '0px',
  threshold: 0.1
};

const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('is-visible');
      observer.unobserve(entry.target);
    }
  });
}, observerOptions);

document.querySelectorAll('.reveal-on-scroll').forEach(el => {
  observer.observe(el);
});
```

```css
.reveal-on-scroll {
  opacity: 0;
  transform: translateY(30px);
  transition:
    opacity var(--duration-slower) var(--ease-out),
    transform var(--duration-slower) var(--ease-out);
}

.reveal-on-scroll.is-visible {
  opacity: 1;
  transform: translateY(0);
}
```

---

### Parallax

```css
.parallax-container {
  perspective: 1px;
  overflow: hidden;
}

.parallax-element {
  transform: translateZ(-1px) scale(2);
}
```

---

## Loading States

### Spinner

See [Components > Loaders](./05-components.md#loaders)

---

### Progress Bar

```html
<div class="progress" role="progressbar" aria-valuenow="60" aria-valuemin="0" aria-valuemax="100">
  <div class="progress-bar" style="width: 60%"></div>
</div>
```

```css
.progress {
  height: 4px;
  background: var(--color-bg-tertiary);
  border-radius: 2px;
  overflow: hidden;
}

.progress-bar {
  height: 100%;
  background: var(--color-primary);
  border-radius: 2px;
  transition: width var(--duration-slower) var(--ease-out);
}
```

---

### Skeleton Loading

See [Components > Loaders](./05-components.md#skeleton-loading)

---

## Hover Effects

### Image Zoom

```css
.image-zoom {
  overflow: hidden;
}

.image-zoom img {
  transition: transform var(--duration-slower) var(--ease-out);
}

.image-zoom:hover img {
  transform: scale(1.1);
}
```

---

### Icon Rotation

```css
.icon-rotate svg {
  transition: transform var(--duration-base) var(--ease-out);
}

.icon-rotate:hover svg {
  transform: rotate(90deg);
}
```

---

### Overlay Fade

```css
.card-overlay {
  opacity: 0;
  transition: opacity var(--duration-base) var(--ease-out);
}

.card:hover .card-overlay {
  opacity: 1;
}
```

---

## Reducing Motion

### Respect User Preferences

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

### JavaScript Detection

```javascript
const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

if (!prefersReducedMotion) {
  // Enable animations
} else {
  // Disable or simplify animations
}
```

---

## Performance Tips

1. **Use transform and opacity** - These are GPU-accelerated
2. **Avoid animating layout properties** - width, height, padding, margin trigger reflows
3. **Use will-change sparingly** - Only on elements that will actually animate
4. **Batch DOM reads and writes** - Use requestAnimationFrame
5. **Use CSS animations for simple effects** - More performant than JavaScript
6. **Debounce scroll/resize handlers** - Prevent performance issues

---

## Animation Best Practices

### DO
- Keep animations short and purposeful
- Use appropriate easing functions
- Test on lower-end devices
- Honor reduced motion preferences
- Use hardware-accelerated properties
- Provide visual feedback for interactions

### DON'T
- Animate layout properties (width, height, etc.)
- Use long-duration animations (> 1s for UI)
- Animate multiple properties simultaneously
- Forget to test accessibility
- Overuse animations (motion sickness risk)
- Animate without user intent (auto-play videos, etc.)

---

## Examples

### Hero Animation

```html
<section class="hero">
  <h1 class="hero-title fade-in-up">Welcome to Piccolo</h1>
  <p class="hero-description fade-in-up" style="animation-delay: 0.1s">Authentic Italian cuisine</p>
  <div class="hero-actions fade-in-up" style="animation-delay: 0.2s">
    <button class="button">Reserve Now</button>
  </div>
</section>
```

### Card Stagger

```javascript
// Stagger animations for card grids
const cards = document.querySelectorAll('.card');
cards.forEach((card, index) => {
  card.style.animationDelay = `${index * 0.1}s`;
  card.classList.add('fade-in-up');
});
```

### Hover Interactions

```html
<div class="interactive-card">
  <img src="dish.jpg" alt="" class="card-image" />
  <div class="card-overlay">
    <button class="button">View Details</button>
  </div>
</div>
```

```css
.interactive-card {
  position: relative;
  overflow: hidden;
}

.interactive-card .card-overlay {
  opacity: 0;
  transition: opacity var(--duration-base) var(--ease-out);
}

.interactive-card:hover .card-overlay {
  opacity: 1;
}
```
