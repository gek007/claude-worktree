# Buttons & CTAs

## Button System

Buttons are the primary interactive elements in the Piccolo design system. They guide users toward key actions like reservations, orders, and navigation.

---

## Button Types

### Primary Button
The most prominent button, used for the main call-to-action on a page.

```html
<button class="button button-primary">
  Reserve a Table
</button>

<a href="#" class="button button-primary">
  Book Now
</a>
```

**Use for:**
- Main page CTAs (reservation, booking)
- Primary form actions
- Critical conversion points

**Don't use for:**
- Secondary actions
- Cancel/close actions
- Destructive actions

---

### Secondary Button
Used for alternative or less prominent actions.

```html
<button class="button button-secondary">
  View Menu
</button>

<a href="#" class="button button-secondary">
  Learn More
</a>
```

**Use for:**
- Alternative actions
- Navigation within flows
- Less critical CTAs

---

### Tertiary Button
Minimal styling, used for actions that need less visual weight.

```html
<button class="button button-tertiary">
  Cancel
</button>

<button class="button button-tertiary">
  Back
</button>
```

**Use for:**
- Cancel actions
- Back navigation
- Low-priority actions

---

### Ghost Button
Transparent background with border only.

```html
<button class="button button-ghost">
  Skip
</button>
```

**Use for:**
- Optional actions
- "Skip" or "Maybe later" options

---

### Destructive Button
Used for actions that delete or remove content.

```html
<button class="button button-destructive">
  Delete Reservation
</button>

<button class="button button-destructive">
  Cancel Order
</button>
```

**Use for:**
- Delete actions
- Cancel actions that can't be undone
- Remove actions

---

## Button Sizes

### Small Button

```html
<button class="button button-primary button-small">
  Add to Order
</button>
```

```css
.button-small {
  padding: var(--spacing-8) var(--spacing-16);
  font-size: var(--font-size-xsmall);
}
```

**Use for:**
- Compact layouts
- Table actions
- Card actions

---

### Default Button (Medium)

```html
<button class="button button-primary">
  Reserve a Table
</button>
```

```css
.button {
  padding: var(--spacing-12) var(--spacing-24);
  font-size: var(--font-size-small);
}
```

**Use for:**
- Most use cases
- Form submissions
- Standard CTAs

---

### Large Button

```html
<button class="button button-primary button-large">
  Book an Event
</button>
```

```css
.button-large {
  padding: var(--spacing-16) var(--spacing-32);
  font-size: var(--font-size-base);
}
```

**Use for:**
- Hero section CTAs
- Prominent landing page actions
- Marketing CTAs

---

## Button States

### Default State

```css
.button {
  /* Base styles */
  cursor: pointer;
  transition: all 0.2s ease;
}
```

---

### Hover State

```css
.button:hover {
  /* Variant-specific hover styles */
}

/* Primary button hover */
.button-primary:hover {
  background: var(--color-primary-hover);
}

/* Secondary button hover */
.button-secondary:hover {
  background: var(--color-bg-secondary);
}
```

---

### Active State

```css
.button:active {
  transform: translateY(1px);
}

.button-primary:active {
  background: var(--color-primary-active);
}
```

---

### Focus State

```css
.button:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}
```

---

### Disabled State

```html
<button class="button button-primary" disabled>
  Book Now
</button>
```

```css
.button:disabled,
.button[disabled] {
  opacity: 0.5;
  cursor: not-allowed;
  pointer-events: none;
}
```

---

### Loading State

```html
<button class="button button-primary" disabled>
  <span class="spinner spinner-sm"></span>
  Processing...
</button>
```

---

## Button Styles (Complete CSS)

```css
:root {
  --button-border-radius: 4px;
  --button-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  --button-shadow-hover: 0 4px 8px rgba(0, 0, 0, 0.15);
}

/* Base Button */
.button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: var(--spacing-8);
  padding: var(--spacing-12) var(--spacing-24);
  font-size: var(--font-size-small);
  font-weight: var(--font-weight-semibold);
  line-height: 1;
  text-align: center;
  text-decoration: none;
  border: 2px solid transparent;
  border-radius: var(--button-border-radius);
  cursor: pointer;
  transition: all 0.2s ease;
  white-space: nowrap;
}

.button:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}

.button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  pointer-events: none;
}

/* Primary Button */
.button-primary {
  background: var(--color-primary);
  color: var(--color-text-inverse);
  border-color: var(--color-primary);
  box-shadow: var(--button-shadow);
}

.button-primary:hover {
  background: var(--color-primary-hover);
  border-color: var(--color-primary-hover);
  box-shadow: var(--button-shadow-hover);
}

.button-primary:active {
  background: var(--color-primary-active);
  border-color: var(--color-primary-active);
  transform: translateY(1px);
}

/* Secondary Button */
.button-secondary {
  background: var(--color-bg-primary);
  color: var(--color-primary);
  border-color: var(--color-primary);
}

.button-secondary:hover {
  background: var(--color-bg-secondary);
}

.button-secondary:active {
  background: var(--color-bg-tertiary);
}

/* Tertiary Button */
.button-tertiary {
  background: transparent;
  color: var(--color-text-primary);
  border-color: transparent;
}

.button-tertiary:hover {
  background: var(--color-bg-secondary);
}

.button-tertiary:active {
  background: var(--color-bg-tertiary);
}

/* Ghost Button */
.button-ghost {
  background: transparent;
  color: var(--color-text-secondary);
  border-color: var(--color-border);
}

.button-ghost:hover {
  background: var(--color-bg-secondary);
  border-color: var(--color-text-secondary);
  color: var(--color-text-primary);
}

/* Destructive Button */
.button-destructive {
  background: var(--color-error);
  color: var(--color-text-inverse);
  border-color: var(--color-error);
  box-shadow: var(--button-shadow);
}

.button-destructive:hover {
  background: var(--color-error-dark);
  border-color: var(--color-error-dark);
  box-shadow: var(--button-shadow-hover);
}

.button-destructive:active {
  background: var(--color-error-dark);
  transform: translateY(1px);
}

/* Button Sizes */
.button-small {
  padding: var(--spacing-8) var(--spacing-16);
  font-size: var(--font-size-xsmall);
}

.button-large {
  padding: var(--spacing-16) var(--spacing-32);
  font-size: var(--font-size-base);
}

/* Full Width Button */
.button-full {
  width: 100%;
}

@media (max-width: 767px) {
  .button-mobile-full {
    width: 100%;
  }
}
```

---

## Button Groups

### Horizontal Button Group

```html
<div class="button-group">
  <button class="button button-primary">
    Confirm
  </button>
  <button class="button button-secondary">
    Cancel
  </button>
</div>
```

```css
.button-group {
  display: flex;
  gap: var(--spacing-12);
}

.button-group.vertical {
  flex-direction: column;
}

.button-group.vertical .button {
  width: 100%;
}
```

---

### Icon Buttons

### Button with Icon

```html
<button class="button button-primary">
  <svg><!-- calendar icon --></svg>
  <span>Reserve a Table</span>
</button>
```

```css
.button svg {
  width: 16px;
  height: 16px;
}
```

---

### Icon-Only Button

```html
<button class="button-icon" aria-label="Close">
  <svg><!-- close icon --></svg>
</button>
```

```css
.button-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  padding: var(--spacing-8);
  background: transparent;
  border: none;
  border-radius: var(--radius-sm);
  cursor: pointer;
  color: var(--color-text-secondary);
  transition: all 0.2s ease;
}

.button-icon:hover {
  background: var(--color-bg-secondary);
  color: var(--color-text-primary);
}

.button-icon:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}

.button-icon svg {
  width: 20px;
  height: 20px;
}
```

---

## Button Placement

### Standard Layout

```html
<div class="card">
  <h3>Card Title</h3>
  <p>Card content goes here...</p>
  <div class="card-actions">
    <button class="button button-secondary">Cancel</button>
    <button class="button button-primary">Confirm</button>
  </div>
</div>
```

```css
.card-actions {
  display: flex;
  gap: var(--spacing-12);
  justify-content: flex-end;
  margin-top: var(--spacing-24);
}
```

---

### Centered Buttons

```html
<div class="text-center">
  <button class="button button-primary">Primary Action</button>
  <button class="button button-secondary">Secondary</button>
</div>
```

---

## Link Buttons

For navigation that looks like a button but semantically is a link:

```html
<a href="/menu" class="button button-primary">
  View Menu
</a>

<a href="/reservation" class="button button-secondary">
  Make Reservation
</a>
```

---

## Button Accessibility

### ARIA Attributes

```html
<!-- Loading state -->
<button class="button" aria-busy="true">
  Processing...
</button>

<!-- With description -->
<button class="button" aria-describedby="delete-description">
  Delete
</button>
<span id="delete-description" class="sr-only">
  This action cannot be undone
</span>

<!-- Expanded/collapsed state -->
<button class="button" aria-expanded="false" aria-controls="menu-panel">
  Show Menu
</button>
```

---

### Keyboard Navigation

All buttons must be:
- Accessible via Tab key
- Activatable via Enter or Space key
- Have visible focus indicators
- Have descriptive text or aria-label

---

### Screen Reader Support

```html
<!-- Icon-only button needs aria-label -->
<button class="button-icon" aria-label="Close modal">
  <svg><!-- close icon --></svg>
</button>

<!-- Button with icon and text -->
<button class="button">
  <svg aria-hidden="true"><!-- icon --></svg>
  <span>Reserve a Table</span>
</button>
```

---

## Best Practices

### DO
- Use clear, action-oriented button text
- Show primary actions first (left-to-right)
- Use appropriate button variants for context
- Ensure sufficient contrast for accessibility
- Include loading states for async actions
- Group related buttons together

### DON'T
- Use vague text like "Submit" or "Click Here"
- Use multiple primary buttons in one section
- Make buttons too small to tap on mobile
- Remove focus indicators
- Use buttons for navigation (use links instead)
- Overuse destructive button styling

---

## Examples

### Hero CTA

```html
<div class="hero">
  <h1>Experience Authentic Italian Cuisine</h1>
  <p>Join us for an unforgettable dining experience</p>
  <div class="hero-actions">
    <button class="button button-primary button-large">
      Reserve a Table
    </button>
    <button class="button button-secondary button-large">
      View Menu
    </button>
  </div>
</div>
```

---

### Form Actions

```html
<form>
  <!-- Form fields -->
  <div class="form-actions">
    <button class="button button-secondary" type="button">
      Cancel
    </button>
    <button class="button button-primary" type="submit">
      Make Reservation
    </button>
  </div>
</form>
```

---

### Card Actions

```html
<div class="card">
  <h3>Private Events</h3>
  <p>Host your next event with us</p>
  <div class="card-actions">
    <button class="button button-secondary">Learn More</button>
    <button class="button button-primary">Book Now</button>
  </div>
</div>
```

---

### Confirmation Dialog

```html
<div class="modal">
  <h2>Cancel Reservation?</h2>
  <p>This action cannot be undone.</p>
  <div class="modal-actions">
    <button class="button button-secondary">Keep Reservation</button>
    <button class="button button-destructive">Cancel Reservation</button>
  </div>
</div>
```
