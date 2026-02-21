# Responsive Design

## Responsive Strategy

The Piccolo design system uses a mobile-first approach, ensuring optimal experiences across all devices. We design for mobile first, then progressively enhance for larger screens.

---

## Breakpoints

### Breakpoint Scale

```css
/* Mobile First Breakpoints */
--breakpoint-xs: 0px;       /* Extra small devices (portrait phones) */
--breakpoint-sm: 640px;     /* Small devices (landscape phones) */
--breakpoint-md: 768px;     /* Medium devices (tablets) */
--breakpoint-lg: 1024px;    /* Large devices (desktops) */
--breakpoint-xl: 1280px;    /* Extra large devices */
--breakpoint-2xl: 1536px;   /* Extra extra large devices */
```

### Device Targets

| Breakpoint | Devices | Target Width |
|------------|---------|--------------|
| xs | 0-639px | Small phones, portrait |
| sm | 640px-767px | Large phones, landscape |
| md | 768px-1023px | Tablets, small laptops |
| lg | 1024px-1279px | Desktops, large laptops |
| xl | 1280px-1535px | Large desktops |
| 2xl | 1536px+ | Extra large screens |

---

## Container Sizes

```css
.container {
  width: 100%;
  margin-left: auto;
  margin-right: auto;
  padding-left: var(--spacing-16);
  padding-right: var(--spacing-16);
}

@media (min-width: 640px) {
  .container {
    max-width: 640px;
  }
}

@media (min-width: 768px) {
  .container {
    max-width: 768px;
    padding-left: var(--spacing-20);
    padding-right: var(--spacing-20);
  }
}

@media (min-width: 1024px) {
  .container {
    max-width: 1024px;
    padding-left: var(--spacing-24);
    padding-right: var(--spacing-24);
  }
}

@media (min-width: 1280px) {
  .container {
    max-width: 1280px;
  }
}

@media (min-width: 1536px) {
  .container {
    max-width: 1440px;
  }
}
```

---

## Responsive Typography

### Font Sizes by Breakpoint

```css
/* Base font size */
html {
  font-size: 16px;
}

/* Small devices */
@media (max-width: 767px) {
  html {
    font-size: 16px;
  }

  :root {
    --font-size-h1: 32px;
    --font-size-h2: 28px;
    --font-size-h3: 24px;
    --font-size-h4: 20px;
    --font-size-h5: 18px;
    --font-size-h6: 16px;
  }
}

/* Medium devices */
@media (min-width: 768px) {
  :root {
    --font-size-h1: 40px;
    --font-size-h2: 32px;
    --font-size-h3: 26px;
    --font-size-h4: 22px;
    --font-size-h5: 20px;
    --font-size-h6: 18px;
  }
}

/* Large devices */
@media (min-width: 1024px) {
  :root {
    --font-size-h1: 48px;
    --font-size-h2: 36px;
    --font-size-h3: 28px;
    --font-size-h4: 24px;
    --font-size-h5: 20px;
    --font-size-h6: 18px;
  }
}
```

---

## Responsive Grid

### Auto-Responsive Grid

```css
.grid-auto {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: var(--spacing-24);
}
```

---

### Responsive Grid Columns

```css
/* Mobile: 1 column */
.grid-responsive {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--spacing-16);
}

/* Tablet: 2 columns */
@media (min-width: 768px) {
  .grid-responsive {
    grid-template-columns: repeat(2, 1fr);
    gap: var(--spacing-20);
  }
}

/* Desktop: 3 columns */
@media (min-width: 1024px) {
  .grid-responsive {
    grid-template-columns: repeat(3, 1fr);
    gap: var(--spacing-24);
  }
}

/* Large desktop: 4 columns */
@media (min-width: 1280px) {
  .grid-responsive {
    grid-template-columns: repeat(4, 1fr);
  }
}
```

---

## Responsive Components

### Header

```css
/* Mobile header */
.header {
  padding: var(--spacing-16);
}

.header-nav {
  display: none;
}

.header-actions {
  gap: var(--spacing-8);
}

/* Tablet and up */
@media (min-width: 1024px) {
  .header {
    padding: var(--spacing-20) var(--spacing-24);
  }

  .header-nav {
    display: flex;
  }

  .mobile-menu-toggle {
    display: none;
  }

  .header-actions {
    gap: var(--spacing-12);
  }
}
```

---

### Hero Section

```css
.hero {
  min-height: 400px;
  padding: var(--spacing-64) var(--spacing-16);
}

.hero-title {
  font-size: var(--font-size-h1);
  text-align: center;
}

@media (min-width: 768px) {
  .hero {
    min-height: 500px;
    padding: var(--spacing-80) var(--spacing-24);
  }

  .hero-title {
    max-width: 600px;
    margin: 0 auto;
  }
}

@media (min-width: 1024px) {
  .hero {
    min-height: 600px;
    padding: var(--spacing-120) var(--spacing-24);
  }

  .hero-title {
    max-width: 800px;
  }
}
```

---

### Cards

```css
/* Mobile: stacked */
.card-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--spacing-16);
}

/* Tablet: 2 columns */
@media (min-width: 640px) {
  .card-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: var(--spacing-20);
  }
}

/* Desktop: 3 columns */
@media (min-width: 1024px) {
  .card-grid {
    grid-template-columns: repeat(3, 1fr);
    gap: var(--spacing-24);
  }
}

/* Large desktop: 4 columns */
@media (min-width: 1280px) {
  .card-grid {
    grid-template-columns: repeat(4, 1fr);
  }
}
```

---

### Forms

```css
/* Mobile: full width */
.form-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--spacing-16);
}

/* Tablet and up: 2 columns */
@media (min-width: 640px) {
  .form-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: var(--spacing-20);
  }
}

/* Full width submit on mobile */
.form-actions {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-12);
}

.form-actions .button {
  width: 100%;
}

/* Horizontal on desktop */
@media (min-width: 640px) {
  .form-actions {
    flex-direction: row;
    justify-content: flex-end;
  }

  .form-actions .button {
    width: auto;
  }
}
```

---

### Buttons

```css
/* Smaller buttons on mobile */
.button {
  padding: var(--spacing-10) var(--spacing-20);
  font-size: var(--font-size-xsmall);
}

/* Normal size on tablet and up */
@media (min-width: 640px) {
  .button {
    padding: var(--spacing-12) var(--spacing-24);
    font-size: var(--font-size-small);
  }
}

/* Stack buttons on mobile */
.button-group {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-12);
}

.button-group .button {
  width: 100%;
}

/* Horizontal on desktop */
@media (min-width: 640px) {
  .button-group {
    flex-direction: row;
  }

  .button-group .button {
    width: auto;
  }
}
```

---

### Navigation

```css
/* Mobile: bottom navigation bar */
.mobile-nav {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  display: flex;
  justify-content: space-around;
  padding: var(--spacing-12) var(--spacing-16);
  background: var(--color-bg-primary);
  border-top: 1px solid var(--color-border);
  z-index: 100;
}

.mobile-nav-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: var(--spacing-4);
  font-size: var(--font-size-xsmall);
  color: var(--color-text-secondary);
}

/* Hide mobile nav on desktop */
@media (min-width: 1024px) {
  .mobile-nav {
    display: none;
  }
}

/* Hide desktop nav on mobile */
@media (max-width: 1023px) {
  .header-nav {
    display: none;
  }
}
```

---

## Responsive Spacing

### Section Padding

```css
.section {
  padding: var(--spacing-48) var(--spacing-16);
}

@media (min-width: 768px) {
  .section {
    padding: var(--spacing-64) var(--spacing-24);
  }
}

@media (min-width: 1024px) {
  .section {
    padding: var(--spacing-80) var(--spacing-24);
  }
}

@media (min-width: 1280px) {
  .section {
    padding: var(--spacing-96) var(--spacing-24);
  }
}
```

---

### Content Width

```css
.content {
  max-width: 100%;
}

@media (min-width: 768px) {
  .content {
    max-width: 600px;
  }
}

@media (min-width: 1024px) {
  .content {
    max-width: 700px;
  }
}
```

---

## Responsive Utilities

### Hide/Show Utilities

```css
/* Hide on mobile */
.hidden-mobile {
  display: none;
}

@media (min-width: 1024px) {
  .hidden-mobile {
    display: block;
  }
}

/* Hide on desktop */
.hidden-desktop {
  display: block;
}

@media (min-width: 1024px) {
  .hidden-desktop {
    display: none;
  }
}

/* Hide on specific breakpoints */
.hidden-xs { display: none; }
@media (min-width: 640px) { .hidden-xs { display: block; } }

.hidden-sm { display: block; }
@media (min-width: 640px) { .hidden-sm { display: none; } }

.hidden-md { display: block; }
@media (min-width: 768px) { .hidden-md { display: none; } }
```

---

### Text Alignment

```css
.text-center-mobile {
  text-align: center;
}

@media (min-width: 768px) {
  .text-center-mobile {
    text-align: left;
  }
}
```

---

## Mobile-Specific Considerations

### Touch Targets

```css
/* Minimum touch target size: 44x44px */
.button,
.input,
.checkbox,
.radio,
.link {
  min-height: 44px;
}

.icon-button {
  width: 44px;
  height: 44px;
}
```

---

### Safe Areas (iOS)

```css
/* Account for safe areas on iOS */
.header {
  padding-top: max(var(--spacing-16), env(safe-area-inset-top));
}

.footer {
  padding-bottom: max(var(--spacing-16), env(safe-area-inset-bottom));
}
```

---

### Viewport Meta Tag

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

---

## Images

### Responsive Images

```html
<img
  src="image-800.jpg"
  srcset="
    image-400.jpg 400w,
    image-800.jpg 800w,
    image-1200.jpg 1200w,
    image-1600.jpg 1600w
  "
  sizes="
    (max-width: 640px) 100vw,
    (max-width: 1024px) 50vw,
    33vw
  "
  alt="Description"
/>
```

---

### Picture Element

```html
<picture>
  <source srcset="image.webp" type="image/webp" />
  <source srcset="image.jpg" type="image/jpeg" />
  <img src="image.jpg" alt="Description" />
</picture>
```

---

## Responsive Design Patterns

### Off-Canvas Navigation

```css
.mobile-menu {
  position: fixed;
  top: 0;
  left: 0;
  width: 80%;
  max-width: 300px;
  height: 100vh;
  background: var(--color-bg-primary);
  transform: translateX(-100%);
  transition: transform var(--duration-base) var(--ease-out);
  z-index: 1000;
}

.mobile-menu.active {
  transform: translateX(0);
}

.mobile-menu-backdrop {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.5);
  opacity: 0;
  visibility: hidden;
  transition: all var(--duration-base) var(--ease-out);
  z-index: 999;
}

.mobile-menu-backdrop.active {
  opacity: 1;
  visibility: visible;
}
```

---

### Collapsible Sections

```css
.collapsible {
  display: none;
}

@media (min-width: 1024px) {
  .collapsible {
    display: block;
  }
}

.collapsible-toggle {
  display: block;
}

@media (min-width: 1024px) {
  .collapsible-toggle {
    display: none;
  }
}
```

---

## Responsive Testing

### Device Testing Checklist
- [ ] iPhone SE (375px)
- [ ] iPhone 12/13/14 (390px)
- [ ] iPhone 12/13/14 Pro Max (428px)
- [ ] iPad (768px)
- [ ] iPad Pro (1024px)
- [ ] Desktop (1280px+)
- [ ] Large desktop (1536px+)

---

### Browser DevTools
```javascript
// Console logging for breakpoint testing
const logBreakpoint = () => {
  const width = window.innerWidth;
  let breakpoint = 'xs';
  if (width >= 640) breakpoint = 'sm';
  if (width >= 768) breakpoint = 'md';
  if (width >= 1024) breakpoint = 'lg';
  if (width >= 1280) breakpoint = 'xl';
  if (width >= 1536) breakpoint = '2xl';
  console.log(`Current breakpoint: ${breakpoint} (${width}px)`);
};

window.addEventListener('resize', logBreakpoint);
logBreakpoint();
```

---

## Best Practices

### DO
- Design mobile-first
- Test on real devices
- Use relative units (rem, em, %)
- Ensure touch targets are at least 44px
- Optimize images for each breakpoint
- Consider landscape orientations
- Test on various screen sizes

### DON'T
- Assume all mobile devices are the same size
- Use fixed pixel widths
- Hide content on mobile (reorganize instead)
- Ignore touch interactions
- Forget about landscape mode
- Use small fonts on mobile
- Overcrowd mobile screens

---

## Examples

### Responsive Card Grid

```html
<div class="card-grid">
  <div class="card"><!-- content --></div>
  <div class="card"><!-- content --></div>
  <div class="card"><!-- content --></div>
  <div class="card"><!-- content --></div>
  <div class="card"><!-- content --></div>
  <div class="card"><!-- content --></div>
</div>
```

```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: var(--spacing-24);
}

@media (min-width: 640px) {
  .card-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 1024px) {
  .card-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media (min-width: 1280px) {
  .card-grid {
    grid-template-columns: repeat(4, 1fr);
  }
}
```

### Responsive Hero

```html
<section class="hero">
  <div class="container">
    <h1 class="hero-title">Welcome to Piccolo</h1>
    <p class="hero-text">Experience authentic Italian cuisine</p>
    <div class="hero-actions">
      <button class="button button-primary">Reserve a Table</button>
      <button class="button button-secondary">View Menu</button>
    </div>
  </div>
</section>
```

```css
.hero {
  padding: var(--spacing-48) var(--spacing-16);
  text-align: center;
}

.hero-title {
  font-size: 28px;
}

.hero-actions {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-12);
  margin-top: var(--spacing-24);
}

@media (min-width: 768px) {
  .hero {
    padding: var(--spacing-80) var(--spacing-24);
  }

  .hero-title {
    font-size: 40px;
  }

  .hero-actions {
    flex-direction: row;
    justify-content: center;
  }
}

@media (min-width: 1024px) {
  .hero {
    padding: var(--spacing-120) var(--spacing-24);
  }

  .hero-title {
    font-size: 48px;
  }
}
```
