# Components

## Component Overview

This section documents all reusable UI components in the Piccolo design system. Each component includes usage guidelines, accessibility requirements, and code examples.

---

## Component Categories

1. [Navigation](./08-navigation.md) - Header, footer, breadcrumbs
2. [Buttons & CTAs](./06-buttons.md) - Primary, secondary, tertiary buttons
3. [Forms](./07-forms.md) - Inputs, selects, checkboxes, radios
4. [Cards](./09-cards.md) - Menu cards, event cards, gallery cards
5. [Modals](#modals) - Dialogs, overlays
6. [Alerts](#alerts) - Success, warning, error messages
7. [Badges](#badges) - Tags, labels, indicators
8. [Tabs](#tabs) - Tabbed content navigation
9. [Accordions](#accordions) - Collapsible content sections
10. [Loaders](#loaders) - Spinners, skeletons

---

## Modals

### Usage
Modals are used for focused interactions that require user attention without leaving the current context.

**Use for:**
- Reservation forms
- Event booking details
- Menu item details
- Login/signup forms
- Confirmations

**Don't use for:**
- General information display
- Content that could be shown inline
- Critical error messages

---

### Basic Modal

```html
<div class="modal" role="dialog" aria-modal="true" aria-labelledby="modal-title">
  <div class="modal-backdrop"></div>
  <div class="modal-container">
    <div class="modal-header">
      <h2 id="modal-title" class="modal-title">Reservation Details</h2>
      <button class="modal-close" aria-label="Close modal">
        <svg><!-- close icon --></svg>
      </button>
    </div>
    <div class="modal-body">
      <!-- Modal content -->
    </div>
    <div class="modal-footer">
      <button class="button button-secondary">Cancel</button>
      <button class="button button-primary">Confirm</button>
    </div>
  </div>
</div>
```

---

### Modal Sizes

```css
.modal-small .modal-container { max-width: 400px; }
.modal-medium .modal-container { max-width: 600px; }
.modal-large .modal-container { max-width: 800px; }
.modal-full .modal-container { max-width: 100%; height: 100vh; }
```

---

### Modal Styles

```css
.modal {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  z-index: 1000;
  display: flex;
  align-items: center;
  justify-content: center;
}

.modal-backdrop {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: var(--color-overlay-dark);
}

.modal-container {
  position: relative;
  background: var(--color-bg-primary);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-xl);
  max-width: 600px;
  width: 90%;
  max-height: 90vh;
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

.modal-header {
  padding: var(--spacing-24);
  border-bottom: 1px solid var(--color-border);
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.modal-title {
  margin: 0;
  font-size: var(--font-size-h4);
  font-weight: var(--font-weight-semibold);
}

.modal-close {
  background: none;
  border: none;
  padding: var(--spacing-8);
  cursor: pointer;
  color: var(--color-text-secondary);
}

.modal-body {
  padding: var(--spacing-24);
  overflow-y: auto;
}

.modal-footer {
  padding: var(--spacing-24);
  border-top: 1px solid var(--color-border);
  display: flex;
  gap: var(--spacing-12);
  justify-content: flex-end;
}
```

---

## Alerts

### Usage
Alert messages provide feedback on user actions, system status, or important information.

---

### Alert Variants

#### Success Alert

```html
<div class="alert alert-success" role="alert">
  <svg class="alert-icon"><!-- success icon --></svg>
  <div class="alert-content">
    <strong>Success!</strong> Your reservation has been confirmed.
  </div>
  <button class="alert-close" aria-label="Close alert">×</button>
</div>
```

#### Warning Alert

```html
<div class="alert alert-warning" role="alert">
  <svg class="alert-icon"><!-- warning icon --></svg>
  <div class="alert-content">
    <strong>Notice:</strong> Limited seating available for this date.
  </div>
  <button class="alert-close" aria-label="Close alert">×</button>
</div>
```

#### Error Alert

```html
<div class="alert alert-error" role="alert">
  <svg class="alert-icon"><!-- error icon --></svg>
  <div class="alert-content">
    <strong>Error:</strong> Unable to process your request. Please try again.
  </div>
  <button class="alert-close" aria-label="Close alert">×</button>
</div>
```

#### Info Alert

```html
<div class="alert alert-info" role="alert">
  <svg class="alert-icon"><!-- info icon --></svg>
  <div class="alert-content">
    <strong>Did you know?</strong> We offer catering for special events.
  </div>
  <button class="alert-close" aria-label="Close alert">×</button>
</div>
```

---

### Alert Styles

```css
.alert {
  display: flex;
  gap: var(--spacing-16);
  padding: var(--spacing-16);
  border-radius: var(--radius-md);
  border: 1px solid;
  margin-bottom: var(--spacing-16);
}

.alert-success {
  background: var(--color-success-light);
  border-color: var(--color-success);
  color: var(--color-success-dark);
}

.alert-warning {
  background: var(--color-warning-light);
  border-color: var(--color-warning);
  color: var(--color-warning-dark);
}

.alert-error {
  background: var(--color-error-light);
  border-color: var(--color-error);
  color: var(--color-error-dark);
}

.alert-info {
  background: var(--color-info-light);
  border-color: var(--color-info);
  color: var(--color-info-dark);
}

.alert-icon {
  flex-shrink: 0;
  width: 20px;
  height: 20px;
}

.alert-content {
  flex: 1;
}

.alert-close {
  background: none;
  border: none;
  font-size: 20px;
  cursor: pointer;
  color: inherit;
  opacity: 0.6;
}

.alert-close:hover {
  opacity: 1;
}
```

---

## Badges

### Usage
Badges are used to display status, categories, or counts associated with content.

---

### Badge Variants

#### Default Badge

```html
<span class="badge">Kosher</span>
```

#### Primary Badge

```html
<span class="badge badge-primary">Featured</span>
```

#### Success Badge

```html
<span class="badge badge-success">Available</span>
```

#### Warning Badge

```html
<span class="badge badge-warning">Limited</span>
```

#### Error Badge

```html
<span class="badge badge-error">Sold Out</span>
```

#### Count Badge

```html
<div class="badge-wrapper">
  <button>Orders</button>
  <span class="badge badge-count">3</span>
</div>
```

---

### Badge Styles

```css
.badge {
  display: inline-flex;
  align-items: center;
  padding: var(--spacing-4) var(--spacing-12);
  font-size: var(--font-size-xsmall);
  font-weight: var(--font-weight-semibold);
  border-radius: 999px;
  background: var(--color-bg-secondary);
  color: var(--color-text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.02em;
}

.badge-primary {
  background: var(--color-primary);
  color: var(--color-text-inverse);
}

.badge-success {
  background: var(--color-success-light);
  color: var(--color-success-dark);
}

.badge-warning {
  background: var(--color-warning-light);
  color: var(--color-warning-dark);
}

.badge-error {
  background: var(--color-error-light);
  color: var(--color-error-dark);
}

.badge-count {
  position: absolute;
  top: -8px;
  right: -8px;
  min-width: 18px;
  height: 18px;
  padding: 0 var(--spacing-4);
  border-radius: 9px;
  background: var(--color-error);
  color: var(--color-text-inverse);
  font-size: 11px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.badge-wrapper {
  position: relative;
  display: inline-block;
}
```

---

## Tabs

### Usage
Tabs organize related content into separate views, allowing users to switch between them.

---

### Basic Tabs

```html
<div class="tabs" role="tablist">
  <button class="tab tab-active" role="tab" aria-selected="true" aria-controls="panel-1">
    Lunch
  </button>
  <button class="tab" role="tab" aria-selected="false" aria-controls="panel-2">
    Dinner
  </button>
  <button class="tab" role="tab" aria-selected="false" aria-controls="panel-3">
    Drinks
  </button>
</div>
<div class="tab-content">
  <div id="panel-1" class="tab-panel" role="tabpanel">
    <!-- Lunch menu content -->
  </div>
  <div id="panel-2" class="tab-panel" role="tabpanel" hidden>
    <!-- Dinner menu content -->
  </div>
  <div id="panel-3" class="tab-panel" role="tabpanel" hidden>
    <!-- Drinks menu content -->
  </div>
</div>
```

---

### Tab Styles

```css
.tabs {
  display: flex;
  gap: var(--spacing-8);
  border-bottom: 2px solid var(--color-border);
  margin-bottom: var(--spacing-24);
}

.tab {
  padding: var(--spacing-12) var(--spacing-24);
  background: none;
  border: none;
  border-bottom: 2px solid transparent;
  font-size: var(--font-size-base);
  font-weight: var(--font-weight-medium);
  color: var(--color-text-secondary);
  cursor: pointer;
  margin-bottom: -2px;
  transition: all 0.2s ease;
}

.tab:hover {
  color: var(--color-primary);
}

.tab:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}

.tab-active,
.tab[aria-selected="true"] {
  color: var(--color-primary);
  border-bottom-color: var(--color-primary);
}

.tab-panel {
  animation: fadeIn 0.2s ease;
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}
```

---

## Accordions

### Usage
Accordions allow users to expand and collapse content sections.

---

### Basic Accordion

```html
<div class="accordion">
  <div class="accordion-item">
    <button class="accordion-header" aria-expanded="true">
      <span>What are your opening hours?</span>
      <svg class="accordion-icon"><!-- chevron --></svg>
    </button>
    <div class="accordion-body">
      <p>We are open Monday to Thursday from 11am to 10pm, Friday from 11am to 3pm, and Sunday from 9am to 10pm. We are closed on Saturdays for Shabbat.</p>
    </div>
  </div>
  <div class="accordion-item">
    <button class="accordion-header" aria-expanded="false">
      <span>Do you offer vegetarian options?</span>
      <svg class="accordion-icon"><!-- chevron --></svg>
    </button>
    <div class="accordion-body" hidden>
      <p>Yes, we have a variety of vegetarian dishes available on our menu.</p>
    </div>
  </div>
</div>
```

---

### Accordion Styles

```css
.accordion {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-8);
}

.accordion-item {
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  overflow: hidden;
}

.accordion-header {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: var(--spacing-16);
  background: var(--color-bg-primary);
  border: none;
  cursor: pointer;
  font-size: var(--font-size-base);
  font-weight: var(--font-weight-medium);
  color: var(--color-text-primary);
  text-align: left;
}

.accordion-header:hover {
  background: var(--color-bg-secondary);
}

.accordion-icon {
  width: 20px;
  height: 20px;
  transition: transform 0.2s ease;
}

.accordion-header[aria-expanded="true"] .accordion-icon {
  transform: rotate(180deg);
}

.accordion-body {
  padding: var(--spacing-16);
  background: var(--color-bg-secondary);
  border-top: 1px solid var(--color-border);
}
```

---

## Loaders

### Usage
Loaders indicate that content is being loaded or processed.

---

### Spinner

```html
<div class="spinner" role="status" aria-label="Loading">
  <svg viewBox="0 0 50 50">
    <circle class="spinner-path" cx="25" cy="25" r="20"></circle>
  </svg>
</div>
```

---

### Spinner Styles

```css
.spinner {
  display: inline-block;
  width: 40px;
  height: 40px;
}

.spinner-path {
  fill: none;
  stroke: var(--color-primary);
  stroke-width: 4;
  stroke-dasharray: 90 150;
  stroke-dashoffset: 0;
  stroke-linecap: round;
  animation: spin 1.5s ease-in-out infinite;
}

@keyframes spin {
  0% { stroke-dasharray: 1 150; stroke-dashoffset: 0; }
  50% { stroke-dasharray: 90 150; stroke-dashoffset: -35; }
  100% { stroke-dasharray: 90 150; stroke-dashoffset: -124; }
}

/* Spinner sizes */
.spinner-sm { width: 20px; height: 20px; }
.spinner-md { width: 40px; height: 40px; }
.spinner-lg { width: 60px; height: 60px; }
```

---

### Skeleton Loading

```html
<div class="skeleton-card">
  <div class="skeleton-image"></div>
  <div class="skeleton-content">
    <div class="skeleton-title"></div>
    <div class="skeleton-text"></div>
    <div class="skeleton-text"></div>
  </div>
</div>
```

```css
.skeleton-image,
.skeleton-title,
.skeleton-text {
  background: linear-gradient(
    90deg,
    var(--color-bg-secondary) 25%,
    var(--color-bg-tertiary) 50%,
    var(--color-bg-secondary) 75%
  );
  background-size: 200% 100%;
  animation: skeleton-loading 1.5s ease-in-out infinite;
  border-radius: var(--radius-sm);
}

.skeleton-image {
  height: 200px;
  margin-bottom: var(--spacing-16);
}

.skeleton-title {
  height: 24px;
  margin-bottom: var(--spacing-12);
}

.skeleton-text {
  height: 16px;
  margin-bottom: var(--spacing-8);
}

@keyframes skeleton-loading {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}
```

---

## Accessibility

All components must meet WCAG 2.1 AA standards:

- Keyboard navigable
- Proper ARIA attributes
- Focus indicators
- Screen reader support
- Sufficient color contrast

---

## Component Status

| Component | Status | Documentation |
|-----------|--------|---------------|
| Modal | ✅ Complete | [Above](#modals) |
| Alert | ✅ Complete | [Above](#alerts) |
| Badge | ✅ Complete | [Above](#badges) |
| Tabs | ✅ Complete | [Above](#tabs) |
| Accordion | ✅ Complete | [Above](#accordions) |
| Loader | ✅ Complete | [Above](#loaders) |
| Navigation | 📝 In Progress | [Link](./08-navigation.md) |
| Buttons | 📝 In Progress | [Link](./06-buttons.md) |
| Forms | 📝 In Progress | [Link](./07-forms.md) |
| Cards | 📝 In Progress | [Link](./09-cards.md) |
