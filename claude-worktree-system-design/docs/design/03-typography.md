# Typography

## Type System

The Piccolo typography system uses clean, modern sans-serif fonts that convey elegance and readability. The font scale is designed to create clear visual hierarchy and maintain consistency across all interfaces.

---

## Font Families

### Primary Font Family

```css
font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto,
             'Helvetica Neue', Arial, sans-serif;
```

**Fallback Stack:**
1. Inter (Google Fonts) - Primary choice
2. -apple-system (macOS/iOS)
3. BlinkMacSystemFont (Chrome)
4. Segoe UI (Windows)
5. Roboto (Android)
6. Helvetica Neue
7. Arial (Universal fallback)

### Font Import

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
```

---

## Font Weights

```css
--font-weight-regular: 400;    /* Body text, descriptions */
--font-weight-medium: 500;     /* Emphasized text, navigation */
--font-weight-semibold: 600;   /* Subheadings, buttons */
--font-weight-bold: 700;       /* Headings, important CTAs */
```

---

## Type Scale

### Headings

| Scale | Size | Weight | Line Height | Usage |
|-------|------|--------|-------------|-------|
| H1 | 48px | 700 | 1.2 | Main page titles, hero headings |
| H2 | 36px | 700 | 1.3 | Section headings |
| H3 | 28px | 600 | 1.4 | Subsection headings |
| H4 | 24px | 600 | 1.4 | Card titles, widget headings |
| H5 | 20px | 500 | 1.5 | Small headings |
| H6 | 18px | 500 | 1.5 | Minor headings |

```css
--font-size-h1: 48px;
--font-size-h2: 36px;
--font-size-h3: 28px;
--font-size-h4: 24px;
--font-size-h5: 20px;
--font-size-h6: 18px;
```

### Body Text

| Scale | Size | Weight | Line Height | Usage |
|-------|------|--------|-------------|-------|
| Large | 18px | 400 | 1.6 | Emphasized body text, lead paragraphs |
| Base | 16px | 400 | 1.5 | Standard body text |
| Small | 14px | 400 | 1.5 | Secondary information, captions |
| XSmall | 12px | 400 | 1.5 | Fine print, legal text |

```css
--font-size-large: 18px;
--font-size-base: 16px;
--font-size-small: 14px;
--font-size-xsmall: 12px;
```

### UI Elements

| Element | Size | Weight | Usage |
|---------|------|--------|-------|
| Buttons | 14px | 600 | All button sizes |
| Navigation | 14px | 500 | Header, footer links |
| Labels | 14px | 500 | Form labels |
| Inputs | 16px | 400 | Form input fields |
| Links | 14px | 500 | Inline links |
| Code | 14px | 400 | Code snippets |

---

## Typography CSS Variables

```css
:root {
  /* Font Families */
  --font-family-base: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;

  /* Font Sizes */
  --font-size-h1: 48px;
  --font-size-h2: 36px;
  --font-size-h3: 28px;
  --font-size-h4: 24px;
  --font-size-h5: 20px;
  --font-size-h6: 18px;

  --font-size-large: 18px;
  --font-size-base: 16px;
  --font-size-small: 14px;
  --font-size-xsmall: 12px;

  /* Font Weights */
  --font-weight-regular: 400;
  --font-weight-medium: 500;
  --font-weight-semibold: 600;
  --font-weight-bold: 700;

  /* Line Heights */
  --line-height-tight: 1.2;
  --line-height-snug: 1.3;
  --line-height-normal: 1.4;
  --line-height-relaxed: 1.5;
  --line-height-loose: 1.6;

  /* Letter Spacing */
  --letter-spacing-tight: -0.02em;
  --letter-spacing-normal: 0;
  --letter-spacing-wide: 0.02em;
}
```

---

## Text Styles

### Display Heading

```css
.font-display {
  font-size: var(--font-size-h1);
  font-weight: var(--font-weight-bold);
  line-height: var(--line-height-tight);
  letter-spacing: var(--letter-spacing-tight);
  color: var(--color-text-primary);
}
```

**Usage:** Hero sections, main page titles

---

### Section Heading

```css
.font-heading {
  font-size: var(--font-size-h2);
  font-weight: var(--font-weight-bold);
  line-height: var(--line-height-snug);
  color: var(--color-text-primary);
}
```

**Usage:** Section titles, page headings

---

### Body Text

```css
.font-body {
  font-size: var(--font-size-base);
  font-weight: var(--font-weight-regular);
  line-height: var(--line-height-relaxed);
  color: var(--color-text-primary);
}
```

**Usage:** Paragraphs, descriptions, content

---

### Caption

```css
.font-caption {
  font-size: var(--font-size-small);
  font-weight: var(--font-weight-regular);
  line-height: var(--line-height-relaxed);
  color: var(--color-text-secondary);
}
```

**Usage:** Image captions, metadata, helper text

---

### Button Text

```css
.font-button {
  font-size: var(--font-size-small);
  font-weight: var(--font-weight-semibold);
  line-height: var(--line-height-normal);
  letter-spacing: 0.01em;
}
```

**Usage:** All button variants

---

## Text Transformations

### Text Case

```css
--text-transform-uppercase: uppercase;     /* Navigation, labels, badges */
--text-transform-lowercase: lowercase;     /* Email addresses, URLs */
--text-transform-capitalize: capitalize;   /* Titles, proper nouns */
--text-transform-none: none;               /* Default body text */
```

**Usage Guidelines:**
- **Uppercase**: Use sparingly for navigation, labels, and badges only
- **Capitalize**: Use for titles and proper nouns
- **None**: Default for all body text and content

---

## Responsive Typography

### Mobile (0px - 767px)

```css
--font-size-h1: 32px;
--font-size-h2: 28px;
--font-size-h3: 24px;
--font-size-base: 16px;
--font-size-small: 14px;
```

### Tablet (768px - 1023px)

```css
--font-size-h1: 40px;
--font-size-h2: 32px;
--font-size-h3: 26px;
--font-size-base: 16px;
--font-size-small: 14px;
```

### Desktop (1024px+)

```css
/* Full size scale as shown above */
```

---

## Text Alignment

```css
.text-left { text-align: left; }      /* Default for LTR languages */
.text-center { text-align: center; }  /* CTAs, short headings */
.text-right { text-align: right; }    /* RTL languages, specific layouts */
.text-justify { text-align: justify; } /* Avoid - poor readability */
```

---

## Text Decoration

### Links

```css
/* Default link style */
a {
  color: var(--color-primary);
  text-decoration: none;
  transition: color 0.2s ease;
}

a:hover {
  color: var(--color-primary-hover);
  text-decoration: underline;
}

a:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}
```

---

## Text Truncation

### Single Line

```css
.truncate {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
```

**Usage:** Card titles, navigation items, table cells

---

### Multi-Line (Line Clamp)

```css
.line-clamp-2 {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.line-clamp-3 {
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
```

**Usage:** Descriptions, excerpts, preview text

---

## Typography Best Practices

### DO
- Use consistent font sizes from the type scale
- Maintain proper line height for readability
- Ensure sufficient contrast between text and background
- Use appropriate font weights for hierarchy
- Keep text lines under 75 characters for optimal readability

### DON'T
- Use font sizes smaller than 14px for body text
- Use all-caps for body text or long content
- Stretch or condense text artificially
- Use more than 3 font weights in a single layout
- Ignore line height for headings

---

## Examples

### Hero Heading

```html
<h1 class="font-display">
  Experience Authentic Italian Cuisine
</h1>
```

### Section with Description

```html
<h2 class="font-heading">Our Menu</h2>
<p class="font-body">
  Discover our carefully crafted dishes made with the finest ingredients...
</p>
```

### Card Component

```html
<div class="card">
  <h3 class="font-h5">Margherita Pizza</h3>
  <p class="font-caption">$18.00</p>
  <p class="font-body line-clamp-2">
    Fresh mozzarella, tomatoes, and basil on our handmade crust
  </p>
</div>
```

---

## Accessibility

### Font Size

- Minimum 14px for body text (16px recommended)
- Minimum 18px for large text importance
- Support user's browser font size settings

### Line Height

- Minimum 1.5 for body text
- Minimum 1.2 for headings

### Character Spacing

- Avoid tight letter spacing (< -0.02em)
- Use wide spacing (0.02em) for uppercase text only

### Text Resize

All layouts must accommodate:
- 200% zoom without loss of content
- User-specified minimum font sizes
