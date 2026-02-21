# Spacing & Layout

## Spacing System

The Piccolo design system uses an 8px grid for consistent spacing throughout the interface. All spacing values should be multiples of 8px to maintain visual harmony and rhythm.

---

## The 8px Grid

### Spacing Scale

```css
--spacing-0: 0;
--spacing-4: 4px;      /* 0.5x - Micro adjustments */
--spacing-8: 8px;      /* 1x - Base unit */
--spacing-12: 12px;    /* 1.5x - Tight spacing */
--spacing-16: 16px;    /* 2x - Default spacing */
--spacing-20: 20px;    /* 2.5x - Comfortable spacing */
--spacing-24: 24px;    /* 3x - Section padding */
--spacing-32: 32px;    /* 4x - Large spacing */
--spacing-40: 40px;    /* 5x - XL spacing */
--spacing-48: 48px;    /* 6x - XXL spacing */
--spacing-64: 64px;    /* 8x - Hero spacing */
--spacing-80: 80px;    /* 10x - Section spacing */
--spacing-96: 96px;    /* 12x - Container spacing */
--spacing-120: 120px;  /* 15x - Page spacing */
```

---

## Spacing Utilities

### Padding

```css
/* All sides */
.p-0 { padding: var(--spacing-0); }
.p-8 { padding: var(--spacing-8); }
.p-16 { padding: var(--spacing-16); }
.p-24 { padding: var(--spacing-24); }
.p-32 { padding: var(--spacing-32); }
.p-40 { padding: var(--spacing-40); }
.p-48 { padding: var(--spacing-48); }
.p-64 { padding: var(--spacing-64); }

/* Vertical */
.py-8 { padding-top: var(--spacing-8); padding-bottom: var(--spacing-8); }
.py-16 { padding-top: var(--spacing-16); padding-bottom: var(--spacing-16); }
.py-24 { padding-top: var(--spacing-24); padding-bottom: var(--spacing-24); }
.py-32 { padding-top: var(--spacing-32); padding-bottom: var(--spacing-32); }
.py-40 { padding-top: var(--spacing-40); padding-bottom: var(--spacing-40); }
.py-64 { padding-top: var(--spacing-64); padding-bottom: var(--spacing-64); }

/* Horizontal */
.px-16 { padding-left: var(--spacing-16); padding-right: var(--spacing-16); }
.px-24 { padding-left: var(--spacing-24); padding-right: var(--spacing-24); }
.px-32 { padding-left: var(--spacing-32); padding-right: var(--spacing-32); }
.px-48 { padding-left: var(--spacing-48); padding-right: var(--spacing-48); }

/* Individual sides */
.pt-16 { padding-top: var(--spacing-16); }
.pb-16 { padding-bottom: var(--spacing-16); }
.pl-16 { padding-left: var(--spacing-16); }
.pr-16 { padding-right: var(--spacing-16); }
```

---

### Margin

```css
/* All sides */
.m-0 { margin: var(--spacing-0); }
.m-8 { margin: var(--spacing-8); }
.m-16 { margin: var(--spacing-16); }
.m-24 { margin: var(--spacing-24); }
.m-32 { margin: var(--spacing-32); }
.m-40 { margin: var(--spacing-40); }

/* Vertical */
.my-8 { margin-top: var(--spacing-8); margin-bottom: var(--spacing-8); }
.my-16 { margin-top: var(--spacing-16); margin-bottom: var(--spacing-16); }
.my-24 { margin-top: var(--spacing-24); margin-bottom: var(--spacing-24); }
.my-32 { margin-top: var(--spacing-32); margin-bottom: var(--spacing-32); }
.my-64 { margin-top: var(--spacing-64); margin-bottom: var(--spacing-64); }

/* Horizontal */
.mx-8 { margin-left: var(--spacing-8); margin-right: var(--spacing-8); }
.mx-16 { margin-left: var(--spacing-16); margin-right: var(--spacing-16); }
.mx-24 { margin-left: var(--spacing-24); margin-right: var(--spacing-24); }
.mx-auto { margin-left: auto; margin-right: auto; }

/* Individual sides */
.mt-8 { margin-top: var(--spacing-8); }
.mt-16 { margin-top: var(--spacing-16); }
.mt-24 { margin-top: var(--spacing-24); }
.mt-32 { margin-top: var(--spacing-32); }
.mt-64 { margin-top: var(--spacing-64); }

.mb-8 { margin-bottom: var(--spacing-8); }
.mb-16 { margin-bottom: var(--spacing-16); }
.mb-24 { margin-bottom: var(--spacing-24); }
.mb-32 { margin-bottom: var(--spacing-32); }
.mb-64 { margin-bottom: var(--spacing-64); }
```

---

## Component Spacing

### Header

```css
.header {
  padding-top: var(--spacing-20);
  padding-bottom: var(--spacing-20);
  padding-left: var(--spacing-24);
  padding-right: var(--spacing-24);
}

.header-nav-item {
  margin-left: var(--spacing-16);
  margin-right: var(--spacing-16);
}

.header-button {
  margin-left: var(--spacing-12);
}
```

---

### Hero Section

```css
.hero {
  padding-top: var(--spacing-120);
  padding-bottom: var(--spacing-120);
  padding-left: var(--spacing-24);
  padding-right: var(--spacing-24);
}

.hero-content {
  max-width: 800px;
  margin: 0 auto;
}

.hero-title {
  margin-bottom: var(--spacing-24);
}

.hero-description {
  margin-bottom: var(--spacing-32);
}

.hero-cta {
  margin-bottom: var(--spacing-16);
}
```

---

### Cards

```css
.card {
  padding: var(--spacing-24);
  margin-bottom: var(--spacing-24);
}

.card-title {
  margin-bottom: var(--spacing-12);
}

.card-description {
  margin-bottom: var(--spacing-16);
}

.card-footer {
  margin-top: var(--spacing-16);
  padding-top: var(--spacing-16);
}
```

---

### Buttons

```css
.button {
  padding-top: var(--spacing-12);
  padding-bottom: var(--spacing-12);
  padding-left: var(--spacing-24);
  padding-right: var(--spacing-24);
}

.button-small {
  padding-top: var(--spacing-8);
  padding-bottom: var(--spacing-8);
  padding-left: var(--spacing-16);
  padding-right: var(--spacing-16);
}

.button-large {
  padding-top: var(--spacing-16);
  padding-bottom: var(--spacing-16);
  padding-left: var(--spacing-32);
  padding-right: var(--spacing-32);
}

.button + .button {
  margin-left: var(--spacing-12);
}
```

---

### Forms

```css
.form-group {
  margin-bottom: var(--spacing-20);
}

.form-label {
  margin-bottom: var(--spacing-8);
}

.form-input {
  padding-top: var(--spacing-12);
  padding-bottom: var(--spacing-12);
  padding-left: var(--spacing-16);
  padding-right: var(--spacing-16);
}

.form-helper {
  margin-top: var(--spacing-8);
}

.form-error {
  margin-top: var(--spacing-8);
}
```

---

### Navigation

```css
.nav-link {
  padding-left: var(--spacing-12);
  padding-right: var(--spacing-12);
}

.nav-item + .nav-item {
  margin-left: var(--spacing-24);
}

.nav-dropdown {
  padding-top: var(--spacing-8);
  padding-bottom: var(--spacing-8);
}

.nav-dropdown-item {
  padding-top: var(--spacing-12);
  padding-bottom: var(--spacing-12);
  padding-left: var(--spacing-16);
  padding-right: var(--spacing-16);
}
```

---

## Layout System

### Container

```css
.container {
  width: 100%;
  max-width: 1280px;
  margin-left: auto;
  margin-right: auto;
  padding-left: var(--spacing-24);
  padding-right: var(--spacing-24);
}

.container-narrow {
  max-width: 800px;
}

.container-wide {
  max-width: 1440px;
}
```

---

### Grid System

Based on a 12-column grid:

```css
.grid {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  gap: var(--spacing-24);
}

/* Column spans */
.col-1 { grid-column: span 1; }
.col-2 { grid-column: span 2; }
.col-3 { grid-column: span 3; }
.col-4 { grid-column: span 4; }
.col-5 { grid-column: span 5; }
.col-6 { grid-column: span 6; }
.col-7 { grid-column: span 7; }
.col-8 { grid-column: span 8; }
.col-9 { grid-column: span 9; }
.col-10 { grid-column: span 10; }
.col-11 { grid-column: span 11; }
.col-12 { grid-column: span 12; }

/* Responsive columns */
@media (max-width: 767px) {
  .col-md-6 { grid-column: span 6; }
  .col-md-12 { grid-column: span 12; }
}

@media (max-width: 1023px) {
  .col-sm-12 { grid-column: span 12; }
}
```

---

### Flexbox Layouts

```css
.flex {
  display: flex;
}

.flex-col {
  display: flex;
  flex-direction: column;
}

.flex-wrap {
  flex-wrap: wrap;
}

.items-center {
  align-items: center;
}

.items-start {
  align-items: flex-start;
}

.items-end {
  align-items: flex-end;
}

.justify-center {
  justify-content: center;
}

.justify-between {
  justify-content: space-between;
}

.justify-start {
  justify-content: flex-start;
}

.justify-end {
  justify-content: flex-end;
}

.gap-8 { gap: var(--spacing-8); }
.gap-16 { gap: var(--spacing-16); }
.gap-24 { gap: var(--spacing-24); }
.gap-32 { gap: var(--spacing-32); }
```

---

## Section Spacing

### Page Sections

```css
.section {
  padding-top: var(--spacing-80);
  padding-bottom: var(--spacing-80);
}

.section-compact {
  padding-top: var(--spacing-48);
  padding-bottom: var(--spacing-48);
}

.section-spacious {
  padding-top: var(--spacing-120);
  padding-bottom: var(--spacing-120);
}
```

---

### Content Flow

```css
/* Vertical spacing between content blocks */
.content-block + .content-block {
  margin-top: var(--spacing-48);
}

/* Tighter spacing for related items */
.related-item + .related-item {
  margin-top: var(--spacing-16);
}

/* List spacing */
.list-item + .list-item {
  margin-top: var(--spacing-12);
}
```

---

## Breakpoints

```css
/* Mobile First Approach */
--breakpoint-xs: 0px;       /* Extra small devices */
--breakpoint-sm: 640px;     /* Small devices */
--breakpoint-md: 768px;     /* Medium devices (tablets) */
--breakpoint-lg: 1024px;    /* Large devices (desktops) */
--breakpoint-xl: 1280px;    /* Extra large devices */
--breakpoint-2xl: 1536px;   /* Extra extra large devices */
```

---

## Responsive Spacing

### Mobile (< 768px)

```css
.section {
  padding-top: var(--spacing-48);
  padding-bottom: var(--spacing-48);
}

.container {
  padding-left: var(--spacing-16);
  padding-right: var(--spacing-16);
}
```

---

### Tablet (768px - 1023px)

```css
.section {
  padding-top: var(--spacing-64);
  padding-bottom: var(--spacing-64);
}

.container {
  padding-left: var(--spacing-20);
  padding-right: var(--spacing-20);
}
```

---

### Desktop (≥ 1024px)

```css
.section {
  padding-top: var(--spacing-80);
  padding-bottom: var(--spacing-80);
}

.container {
  padding-left: var(--spacing-24);
  padding-right: var(--spacing-24);
}
```

---

## Best Practices

### DO
- Use spacing scale values consistently
- Maintain consistent spacing between related elements
- Use larger spacing for section separation
- Consider responsive spacing for mobile devices
- Use flexbox/grid gaps instead of margins when possible

### DON'T
- Use arbitrary pixel values not in the scale
- Use spacing that's too tight (< 8px between elements)
- Ignore spacing consistency across components
- Overcrowd content with insufficient spacing
- Use margins for padding (and vice versa)

---

## Examples

### Card Grid

```html
<div class="grid">
  <div class="col-4 card">
    <h3>Title</h3>
    <p>Description</p>
  </div>
  <div class="col-4 card">
    <h3>Title</h3>
    <p>Description</p>
  </div>
  <div class="col-4 card">
    <h3>Title</h3>
    <p>Description</p>
  </div>
</div>
```

### Hero Section

```html
<section class="hero">
  <div class="container">
    <div class="hero-content">
      <h1 class="hero-title">Welcome to Piccolo</h1>
      <p class="hero-description">Experience authentic Italian cuisine</p>
      <div class="hero-cta">
        <button class="button">Reserve a Table</button>
      </div>
    </div>
  </div>
</section>
```

### Form Layout

```html
<form class="form">
  <div class="form-group">
    <label class="form-label">Name</label>
    <input type="text" class="form-input" />
  </div>
  <div class="form-group">
    <label class="form-label">Email</label>
    <input type="email" class="form-input" />
  </div>
</form>
```
