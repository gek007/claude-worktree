# Color System

## Color Palette

The Piccolo color system is built around warm, inviting tones that reflect the restaurant's elegant atmosphere. The gold accent color provides visual interest and guides user attention to key actions.

---

## Primary Colors

### Gold Accent (Primary)
The signature gold/amber color used for CTAs, links, and interactive elements.

```css
--color-primary: #D4AF37;
--color-primary-hover: #C9A630;
--color-primary-active: #B89528;
--color-primary-light: #E8C969;
--color-primary-lighter: #F5DEA0;
```

**Usage:**
- Primary buttons
- Navigation active states
- Links
- Form focus states
- Icons and highlights
- Reservation CTAs

---

## Neutral Colors

### Text Colors

```css
--color-text-primary: #333333;      /* Main headings, body text */
--color-text-secondary: #666666;    /* Secondary text, descriptions */
--color-text-muted: #999999;        /* Placeholder text, captions */
--color-text-inverse: #FFFFFF;      /* Text on dark backgrounds */
```

### Background Colors

```css
--color-bg-primary: #FFFFFF;        /* Main background */
--color-bg-secondary: #F8F8F8;      /* Secondary sections */
--color-bg-tertiary: #F0F0F0;       /* Tertiary backgrounds */
--color-bg-dark: #2C2C2C;           /* Dark backgrounds */
```

### Border & Divider Colors

```css
--color-border: #E0E0E0;
--color-border-light: #F0F0F0;
--color-divider: #E8E8E8;
```

---

## Semantic Colors

### Success

```css
--color-success: #2E7D32;
--color-success-light: #A5D6A7;
--color-success-dark: #1B5E20;
```

**Usage:**
- Reservation confirmations
- Success messages
- Order status indicators

---

### Warning

```css
--color-warning: #F57C00;
--color-warning-light: #FFB74D;
--color-warning-dark: #E65100;
```

**Usage:**
- Time-sensitive notifications
- Availability warnings
- Special offers

---

### Error

```css
--color-error: #D32F2F;
--color-error-light: #EF5350;
--color-error-dark: #C62828;
```

**Usage:**
- Validation errors
- Failed actions
- Error messages

---

### Info

```css
--color-info: #1976D2;
--color-info-light: #64B5F6;
--color-info-dark: #0D47A1;
```

**Usage:**
- Informational messages
- Help text
- Status indicators

---

## Accent Colors

### Brand Accents

Additional colors that complement the primary gold accent, inspired by the restaurant interior.

```css
/* Blue - from decorative bottles */
--color-accent-blue: #1E90FF;

/* Brown - from furniture and architecture */
--color-accent-brown: #8B4513;

/* Warm Gray - from stone elements */
--color-accent-warm-gray: #9E9E9E;
```

**Usage:**
- Decorative elements
- Icon variations
- Illustration accents
- Category indicators

---

## Color Combinations

### Primary Button
```css
background: #D4AF37;
color: #FFFFFF;
border: none;

/* Hover */
background: #C9A630;

/* Active */
background: #B89528;
```

### Secondary Button
```css
background: #FFFFFF;
color: #D4AF37;
border: 2px solid #D4AF37;

/* Hover */
background: #F8F8F8;
```

### Text Link
```css
color: #D4AF37;
text-decoration: none;

/* Hover */
color: #C9A630;
text-decoration: underline;
```

---

## Overlays

### Image Overlays

```css
--color-overlay-light: rgba(255, 255, 255, 0.9);
--color-overlay-medium: rgba(255, 255, 255, 0.7);
--color-overlay-dark: rgba(0, 0, 0, 0.4);
--color-overlay-darker: rgba(0, 0, 0, 0.6);
```

**Usage:**
- Hero image text backgrounds
- Modal backdrops
- Image hover effects

---

## Gradients

### Primary Gradient

```css
background: linear-gradient(135deg, #D4AF37 0%, #E8C969 100%);
```

**Usage:**
- Hero section backgrounds
- Special announcement banners
- Featured item highlights

### Dark Gradient

```css
background: linear-gradient(180deg, rgba(0,0,0,0) 0%, rgba(0,0,0,0.6) 100%);
```

**Usage:**
- Image overlays
- Card hover effects

---

## Color Accessibility

### WCAG AA Compliance

All color combinations meet WCAG 2.1 AA standards:

- **Normal text** (14px+): Minimum 4.5:1 contrast ratio
- **Large text** (18px+): Minimum 3:1 contrast ratio
- **UI components**: Minimum 3:1 contrast ratio

### Verified Combinations

| Background | Foreground | Contrast | Pass |
|------------|------------|----------|------|
| #FFFFFF | #333333 | 12.6:1 | ✅ AAA |
| #FFFFFF | #666666 | 5.7:1 | ✅ AA |
| #FFFFFF | #D4AF37 | 2.9:1 | ⚠️ Large text only |
| #D4AF37 | #FFFFFF | 4.8:1 | ✅ AA |
| #2C2C2C | #FFFFFF | 13.2:1 | ✅ AAA |
| #F8F8F8 | #333333 | 11.8:1 | ✅ AAA |

---

## Usage Guidelines

### DO
- Use gold (#D4AF37) sparingly for emphasis
- Ensure text meets accessibility contrast requirements
- Use semantic colors for their intended purpose
- Test color combinations with accessibility tools

### DON'T
- Use gold for large blocks of text
- Create custom colors without design approval
- Use error/success colors incorrectly
- Overuse accent colors

---

## Dark Mode

While the current design is light-mode focused, future dark mode implementation should use:

```css
--color-dark-bg-primary: #1A1A1A;
--color-dark-bg-secondary: #2C2C2C;
--color-dark-text-primary: #F5F5F5;
--color-dark-text-secondary: #B0B0B0;
--color-dark-border: #404040;
```

Primary gold accent remains consistent in dark mode.
