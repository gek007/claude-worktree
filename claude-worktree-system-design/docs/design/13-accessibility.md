# Accessibility

## Accessibility Commitment

The Piccolo design system is committed to creating inclusive experiences that work for everyone. We follow WCAG 2.1 AA guidelines and strive to exceed them wherever possible.

---

## WCAG 2.1 Compliance

### Compliance Level: AA

Our design system meets WCAG 2.1 Level AA requirements across all pages and components.

### Key Principles (POUR)

1. **Perceivable**: Information must be presentable in ways users can perceive
2. **Operable**: Interface components must be operable by users
3. **Understandable**: Information and operation must be understandable
4. **Robust**: Content must be robust enough to be interpreted by assistive technologies

---

## Color Accessibility

### Contrast Ratios

All text and interactive elements meet minimum contrast requirements:

#### Normal Text (< 18px)
- **Minimum**: 4.5:1 contrast ratio
- **Target**: 7:1 or higher (AAA)

#### Large Text (≥ 18px or ≥ 14px bold)
- **Minimum**: 3:1 contrast ratio
- **Target**: 4.5:1 or higher (AAA)

#### UI Components & Graphics
- **Minimum**: 3:1 contrast ratio against adjacent colors

---

### Color Combinations

| Foreground | Background | Ratio | Level |
|------------|------------|-------|-------|
| #333333 | #FFFFFF | 12.6:1 | AAA |
| #666666 | #FFFFFF | 5.7:1 | AA |
| #D4AF37 | #FFFFFF | 4.8:1 | AA |
| #D4AF37 | #333333 | 1.6:1 | Fail |
| #FFFFFF | #D4AF37 | 4.8:1 | AA |
| #2C2C2C | #FFFFFF | 13.2:1 | AAA |

---

### Color Independence

Don't rely on color alone to convey information:

```html
<!-- Bad: Color only -->
<span class="error">Required field</span>
<span class="success">Available</span>

<!-- Good: Color + icon + text -->
<span class="badge badge-error">
  <svg aria-hidden="true"><!-- error icon --></svg>
  Required field
</span>
<span class="badge badge-success">
  <svg aria-hidden="true"><!-- check icon --></svg>
  Available
</span>
```

---

## Typography Accessibility

### Font Sizing

```css
/* Base font size - user can scale */
html {
  font-size: 16px;
}

/* Support 200% zoom without horizontal scroll */
body {
  max-width: 100%;
  overflow-x: hidden;
}
```

### Relative Units

```css
/* Use rem for accessibility */
h1 {
  font-size: 3rem; /* 48px */
}

p {
  font-size: 1rem; /* 16px */
}

/* Don't disable text scaling */
body {
  /* Don't use: font-size: 16px; */
  font-size: 1rem;
}
```

---

### Line Height

```css
/* Minimum 1.5 for body text */
body {
  line-height: 1.5;
}

/* Minimum 1.2 for headings */
h1, h2, h3, h4, h5, h6 {
  line-height: 1.2;
}
```

---

### Text Spacing

```css
/* Allow users to adjust spacing (per WCAG 2.1) */
.focusable {
  line-height: 1.5;
  letter-spacing: 0.12em;
  word-spacing: 0.16em;
}
```

---

## Keyboard Accessibility

### Focus Indicators

All interactive elements must have visible focus indicators:

```css
/* Clear, visible focus */
:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}

/* Don't remove focus */
:focus {
  /* Don't use: outline: none; */
}

/* Custom focus styles are okay if visible */
.button:focus-visible {
  box-shadow: 0 0 0 3px rgba(212, 175, 55, 0.3);
}
```

---

### Keyboard Navigation

Support standard keyboard navigation:

| Key | Action |
|-----|--------|
| Tab | Move focus to next element |
| Shift + Tab | Move focus to previous element |
| Enter/Space | Activate buttons, links |
| Arrow Keys | Navigate within components |
| Escape | Close modals, dropdowns |
| Home/End | Jump to start/end of list |

---

### Skip Links

Allow users to skip to main content:

```html
<a href="#main-content" class="skip-link">
  Skip to main content
</a>

<main id="main-content">
  <!-- Main content -->
</main>
```

```css
.skip-link {
  position: absolute;
  top: -40px;
  left: 0;
  background: var(--color-primary);
  color: var(--color-text-inverse);
  padding: var(--spacing-8) var(--spacing-16);
  text-decoration: none;
  z-index: 9999;
}

.skip-link:focus {
  top: 0;
}
```

---

### Tab Order

Maintain logical tab order:

```html
<!-- Logical tab order -->
<form>
  <label for="name">Name</label>
  <input type="text" id="name" />
  <label for="email">Email</label>
  <input type="email" id="email" />
  <button type="submit">Submit</button>
</form>

<!-- Don't use tabindex to randomize order -->
<!-- Bad: <button tabindex="5">Late in order</button> -->
```

---

## Screen Reader Support

### Semantic HTML

Use proper semantic elements:

```html
<!-- Good: Semantic -->
<header>...</header>
<nav>...</nav>
<main>...</main>
<article>...</article>
<section>...</section>
<aside>...</aside>
<footer>...</footer>

<!-- Bad: Non-semantic -->
<div class="header">...</div>
<div class="nav">...</div>
<div class="main">...</div>
```

---

### ARIA Labels

Provide accessible labels where needed:

```html
<!-- Icon buttons need labels -->
<button class="icon-button" aria-label="Close modal">
  <svg><!-- close icon --></svg>
</button>

<!-- Decorative icons hide from screen readers -->
<span class="icon" aria-hidden="true">
  <svg><!-- decorative icon --></svg>
</span>

<!-- Labels for form inputs -->
<input type="search" aria-label="Search menus" />

<!-- Descriptive labels -->
<button aria-describedby="delete-help">Delete</button>
<span id="delete-help">This action cannot be undone</span>
```

---

### Landmarks

Use landmark roles for navigation:

```html
<nav aria-label="Main navigation">
  <ul>
    <li><a href="/menu">Menu</a></li>
    <li><a href="/reservation">Reservations</a></li>
  </ul>
</nav>

<nav aria-label="Page navigation">
  <a href="#section-1">Section 1</a>
  <a href="#section-2">Section 2</a>
</nav>
```

---

### Live Regions

Announce dynamic content changes:

```html
<div aria-live="polite" aria-atomic="true">
  <!-- Success messages, form errors, etc. -->
</div>

<div aria-live="assertive">
  <!-- Critical alerts that need immediate attention -->
</div>
```

---

## Form Accessibility

### Labels

All form inputs need labels:

```html
<!-- Good: Explicit label -->
<label for="email">Email Address</label>
<input type="email" id="email" name="email" />

<!-- Good: Wrapped label -->
<label>
  Email Address
  <input type="email" name="email" />
</label>

<!-- Bad: No label -->
<input type="email" placeholder="Email" />

<!-- Bad: aria-label as last resort -->
<input type="email" aria-label="Email Address" />
<!-- Only use when visible label not possible -->
```

---

### Required Fields

```html
<label for="name">
  Full Name
  <span class="required" aria-label="required">*</span>
</label>
<input type="text" id="name" required aria-required="true" />
```

---

### Error Messages

```html
<div class="form-group">
  <label for="email">Email</label>
  <input
    type="email"
    id="email"
    aria-invalid="true"
    aria-describedby="email-error"
  />
  <span id="email-error" class="error-message" role="alert">
    Please enter a valid email address
  </span>
</div>
```

---

### Fieldsets

```html
<fieldset>
  <legend>
    Seating Preference
    <span class="required" aria-label="required">*</span>
  </legend>
  <label>
    <input type="radio" name="seating" value="indoor" />
    Indoor
  </label>
  <label>
    <input type="radio" name="seating" value="outdoor" />
    Outdoor
  </label>
</fieldset>
```

---

## Image Accessibility

### Alt Text

Provide meaningful alt text:

```html
<!-- Good: Descriptive -->
<img src="pizza.jpg" alt="Margherita pizza with fresh basil on white plate" />

<!-- Good: Short but accurate -->
<img src="chef.jpg" alt="Chef Mario preparing pasta" />

<!-- Good: Decorative image -->
<img src="background.jpg" alt="" role="presentation" />

<!-- Bad: Filename as alt text -->
<img src="image1.jpg" alt="image1.jpg" />

<!-- Bad: Redundant -->
<img src="pizza.jpg" alt="Image of pizza" />

<!-- Bad: Missing alt text -->
<img src="pizza.jpg" />
```

---

### Complex Images

```html
<img src="floor-plan.jpg" alt="Restaurant floor plan" />
<div class="sr-only">
  <p>Long description: The restaurant has 20 tables arranged in rows
  with a central aisle. The entrance is at the front left...</p>
</div>
```

---

## Link Accessibility

### Descriptive Link Text

```html
<!-- Good: Descriptive -->
<a href="/menu">View our lunch menu</a>
<a href="tel:+15551234567">Call us at (555) 123-4567</a>

<!-- Bad: Vague -->
<a href="/menu">Click here</a>
<a href="/menu">Read more</a>

<!-- Good: Screen reader only context -->
<a href="/menu">
  <span class="sr-only">Read more about</span>
  Lunch Menu
</a>
```

---

### Link Purpose

Make link purpose clear from context:

```html
<div class="card">
  <h3><a href="/menu/lunch">Lunch Menu</a></h3>
  <p>Available Monday-Friday, 11am-3pm</p>
</div>
```

---

## Modal Accessibility

### Proper Modal Structure

```html
<div
  class="modal"
  role="dialog"
  aria-modal="true"
  aria-labelledby="modal-title"
  aria-describedby="modal-description"
>
  <div class="modal-backdrop"></div>
  <div class="modal-container">
    <h2 id="modal-title">Reservation Details</h2>
    <p id="modal-description">Review your reservation details below.</p>
    <!-- Modal content -->
    <button class="modal-close" aria-label="Close modal">
      <svg><!-- close icon --></svg>
    </button>
  </div>
</div>
```

---

### Focus Management

```javascript
// Trap focus within modal
const trapFocus = (element) => {
  const focusableElements = element.querySelectorAll(
    'a[href], button, textarea, input, select, [tabindex]:not([tabindex="-1"])'
  );
  const firstFocusable = focusableElements[0];
  const lastFocusable = focusableElements[focusableElements.length - 1];

  element.addEventListener('keydown', (e) => {
    if (e.key === 'Tab') {
      if (e.shiftKey && document.activeElement === firstFocusable) {
        e.preventDefault();
        lastFocusable.focus();
      } else if (!e.shiftKey && document.activeElement === lastFocusable) {
        e.preventDefault();
        firstFocusable.focus();
      }
    }
  });
};

// Focus close button on open
modal.querySelector('.modal-close').focus();

// Return focus to trigger on close
const triggerElement = document.activeElement;
modal.addEventListener('close', () => {
  triggerElement.focus();
});
```

---

## Video & Audio

### Captions

```html
<video controls>
  <source src="video.mp4" type="video/mp4" />
  <track kind="captions" src="captions.vtt" srclang="en" label="English" />
</video>
```

---

### Audio Descriptions

```html
<video controls>
  <source src="video-with-ad.mp4" type="video/mp4" />
  <track kind="descriptions" src="descriptions.vtt" srclang="en" />
</video>
```

---

### Media Controls

```html
<!-- Don't autoplay media without user consent -->
<video controls>
  <!-- Good: User controls playback -->
</video>

<video autoplay muted>
  <!-- Acceptable: Autoplay with muted is okay -->
</video>

<video autoplay>
  <!-- Bad: Autoplay with sound not okay -->
</video>
```

---

## Animation Accessibility

### Respect Motion Preferences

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

### Pause Controls

```html
<div class="carousel">
  <button class="carousel-pause" aria-label="Pause carousel">
    Pause
  </button>
  <!-- Carousel content -->
</div>
```

---

## Tables Accessibility

### Proper Headers

```html
<table>
  <caption>Opening Hours</caption>
  <thead>
    <tr>
      <th scope="col">Day</th>
      <th scope="col">Hours</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Monday - Thursday</th>
      <td>11:00 AM - 10:00 PM</td>
    </tr>
  </tbody>
</table>
```

---

## Accessibility Testing

### Automated Testing Tools

1. **axe DevTools** - Browser extension for accessibility testing
2. **WAVE** - Web Accessibility Evaluation Tool
3. **Lighthouse** - Built into Chrome DevTools
4. **pa11y** - Automated accessibility testing

### Manual Testing Checklist

- [ ] Navigate entire site with keyboard only
- [ ] Test with screen reader (NVDA, JAWS, VoiceOver)
- [ ] Test at 200% zoom
- [ ] Verify all images have alt text
- [ ] Check form labels and error messages
- [ ] Test color contrast with Color Contrast Analyzer
- [ ] Verify focus indicators are visible
- [ ] Test with prefers-reduced-motion

### Screen Reader Testing

- Windows: NVDA (free), JAWS (paid)
- macOS: VoiceOver (built-in)
- iOS: VoiceOver (built-in)
- Android: TalkBack (built-in)

---

## Best Practices

### DO
- Use semantic HTML elements
- Provide alt text for all images
- Ensure keyboard accessibility
- Test with screen readers
- Maintain color contrast requirements
- Provide visible focus indicators
- Include skip links
- Use proper heading hierarchy
- Test with real users with disabilities

### DON'T
- Rely on color alone
- Remove focus indicators
- Use placeholder text as labels
- Use auto-playing media with sound
- Ignore keyboard navigation
- Use vague link text
- Forget ARIA labels where needed
- Override user's font size settings

---

## Resources

- [WCAG 2.1 Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)
- [ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/)
- [Deque University](https://www.deque.com/axe/devtools/)
