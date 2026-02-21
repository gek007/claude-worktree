# Navigation

## Navigation System

The Piccolo navigation system guides users through the website with clear, consistent pathways. It includes the main header navigation, footer links, breadcrumbs, and in-page navigation.

---

## Header Navigation

### Structure

The header consists of:
- Logo (left)
- Navigation links (center)
- Action buttons (right)
- Language selector (far right)

```html
<header class="header">
  <div class="header-container">
    <a href="/" class="header-logo">
      <img src="logo.svg" alt="Piccolo" />
    </a>

    <nav class="header-nav" role="navigation" aria-label="Main navigation">
      <ul class="header-nav-list">
        <li><a href="/members-club" class="header-nav-link">Members' Club</a></li>
        <li><a href="/kosher" class="header-nav-link">Kosher</a></li>
        <li><a href="/gallery" class="header-nav-link">Gallery</a></li>
        <li><a href="/events" class="header-nav-link">Events</a></li>
        <li><a href="/menus" class="header-nav-link">Menus</a></li>
        <li><a href="/orders" class="header-nav-link">Orders</a></li>
        <li><a href="/about" class="header-nav-link">About</a></li>
        <li><a href="/piccolo" class="header-nav-link">Piccolo</a></li>
        <li><a href="/contact" class="header-nav-link">Contact Us</a></li>
      </ul>
    </nav>

    <div class="header-actions">
      <button class="button button-primary button-small">
        Table Reservation
      </button>
      <button class="button button-secondary button-small">
        Book an Event
      </button>
      <div class="header-language">
        <button class="language-toggle" aria-label="Select language">
          <span>EN</span>
        </button>
      </div>
    </div>
  </div>
</header>
```

---

### Header Styles

```css
.header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 100;
  background: var(--color-bg-primary);
  border-bottom: 1px solid var(--color-border);
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
}

.header-container {
  display: flex;
  align-items: center;
  justify-content: space-between;
  max-width: 1440px;
  margin: 0 auto;
  padding: var(--spacing-20) var(--spacing-24);
}

/* Logo */
.header-logo {
  display: flex;
  align-items: center;
  text-decoration: none;
  flex-shrink: 0;
}

.header-logo img {
  height: 32px;
  width: auto;
}

/* Navigation */
.header-nav {
  flex: 1;
  display: flex;
  justify-content: center;
}

.header-nav-list {
  display: flex;
  list-style: none;
  margin: 0;
  padding: 0;
  gap: var(--spacing-24);
}

.header-nav-link {
  font-size: var(--font-size-small);
  font-weight: var(--font-weight-medium);
  color: var(--color-text-primary);
  text-decoration: none;
  padding: var(--spacing-8) var(--spacing-12);
  border-radius: var(--radius-sm);
  transition: all 0.2s ease;
  white-space: nowrap;
}

.header-nav-link:hover {
  color: var(--color-primary);
  background: var(--color-bg-secondary);
}

.header-nav-link.active {
  color: var(--color-primary);
}

.header-nav-link:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}

/* Actions */
.header-actions {
  display: flex;
  align-items: center;
  gap: var(--spacing-12);
  flex-shrink: 0;
}

.header-language {
  position: relative;
}

.language-toggle {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 36px;
  height: 36px;
  background: var(--color-bg-secondary);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-sm);
  font-size: var(--font-size-small);
  font-weight: var(--font-weight-semibold);
  cursor: pointer;
  transition: all 0.2s ease;
}

.language-toggle:hover {
  background: var(--color-bg-tertiary);
}
```

---

### Sticky Header

```css
.header.sticky {
  position: sticky;
  top: 0;
  animation: slideDown 0.2s ease;
}

@keyframes slideDown {
  from {
    transform: translateY(-100%);
  }
  to {
    transform: translateY(0);
  }
}
```

---

### Mobile Navigation

```html
<header class="header">
  <div class="header-container">
    <a href="/" class="header-logo">
      <img src="logo.svg" alt="Piccolo" />
    </a>

    <button class="mobile-menu-toggle" aria-expanded="false" aria-label="Toggle menu">
      <span class="hamburger"></span>
    </button>
  </div>

  <div class="mobile-menu" hidden>
    <nav class="mobile-nav">
      <ul class="mobile-nav-list">
        <li><a href="/members-club" class="mobile-nav-link">Members' Club</a></li>
        <li><a href="/kosher" class="mobile-nav-link">Kosher</a></li>
        <li><a href="/gallery" class="mobile-nav-link">Gallery</a></li>
        <!-- ... more links -->
      </ul>
      <div class="mobile-actions">
        <button class="button button-primary button-full">Table Reservation</button>
        <button class="button button-secondary button-full">Book an Event</button>
      </div>
    </nav>
  </div>
</header>
```

```css
@media (max-width: 1023px) {
  .header-nav,
  .header-actions .button:not(.mobile-menu-toggle) {
    display: none;
  }

  .mobile-menu-toggle {
    display: flex;
    flex-direction: column;
    gap: 4px;
    width: 32px;
    height: 32px;
    background: none;
    border: none;
    cursor: pointer;
    padding: 4px;
  }

  .hamburger {
    display: block;
    width: 24px;
    height: 2px;
    background: var(--color-text-primary);
    transition: all 0.2s ease;
  }

  .hamburger::before,
  .hamburger::after {
    content: '';
    display: block;
    width: 24px;
    height: 2px;
    background: var(--color-text-primary);
    transition: all 0.2s ease;
  }

  .mobile-menu-toggle[aria-expanded="true"] .hamburger {
    background: transparent;
  }

  .mobile-menu-toggle[aria-expanded="true"] .hamburger::before {
    transform: rotate(45deg) translate(4px, 4px);
  }

  .mobile-menu-toggle[aria-expanded="true"] .hamburger::after {
    transform: rotate(-45deg) translate(4px, -4px);
  }

  .mobile-menu {
    position: absolute;
    top: 100%;
    left: 0;
    right: 0;
    background: var(--color-bg-primary);
    border-top: 1px solid var(--color-border);
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
  }

  .mobile-nav {
    padding: var(--spacing-24);
  }

  .mobile-nav-list {
    list-style: none;
    margin: 0 0 var(--spacing-24) 0;
    padding: 0;
  }

  .mobile-nav-link {
    display: block;
    padding: var(--spacing-12) 0;
    font-size: var(--font-size-base);
    color: var(--color-text-primary);
    text-decoration: none;
    border-bottom: 1px solid var(--color-divider);
  }

  .mobile-actions {
    display: flex;
    flex-direction: column;
    gap: var(--spacing-12);
  }
}
```

---

## Footer Navigation

### Structure

```html
<footer class="footer">
  <div class="footer-container">
    <div class="footer-main">
      <div class="footer-brand">
        <img src="logo.svg" alt="Piccolo" class="footer-logo" />
        <p class="footer-tagline">Experience authentic Italian cuisine in the heart of the city.</p>
      </div>

      <div class="footer-section">
        <h3 class="footer-heading">Quick Links</h3>
        <ul class="footer-links">
          <li><a href="/menus">Menus</a></li>
          <li><a href="/reservation">Reservations</a></li>
          <li><a href="/events">Events</a></li>
          <li><a href="/gallery">Gallery</a></li>
        </ul>
      </div>

      <div class="footer-section">
        <h3 class="footer-heading">Information</h3>
        <ul class="footer-links">
          <li><a href="/about">About Us</a></li>
          <li><a href="/kosher">Kosher Certification</a></li>
          <li><a href="/careers">Careers</a></li>
          <li><a href="/contact">Contact</a></li>
        </ul>
      </div>

      <div class="footer-section">
        <h3 class="footer-heading">Contact</h3>
        <address class="footer-address">
          <p>123 Restaurant Street</p>
          <p>City, State 12345</p>
          <p><a href="tel:+15551234567">(555) 123-4567</a></p>
          <p><a href="mailto:info@piccolo.com">info@piccolo.com</a></p>
        </address>
      </div>
    </div>

    <div class="footer-bottom">
      <div class="footer-copyright">
        © 2024 Piccolo Restaurant. All rights reserved.
      </div>
      <div class="footer-legal">
        <a href="/privacy">Privacy Policy</a>
        <span>•</span>
        <a href="/terms">Terms of Service</a>
        <span>•</span>
        <a href="/accessibility">Accessibility Statement</a>
      </div>
      <div class="footer-social">
        <a href="#" aria-label="Facebook">
          <svg><!-- facebook icon --></svg>
        </a>
        <a href="#" aria-label="Instagram">
          <svg><!-- instagram icon --></svg>
        </a>
        <a href="#" aria-label="Twitter">
          <svg><!-- twitter icon --></svg>
        </a>
      </div>
    </div>
  </div>
</footer>
```

---

### Footer Styles

```css
.footer {
  background: var(--color-bg-dark);
  color: var(--color-text-inverse);
  padding: var(--spacing-64) 0 var(--spacing-24);
}

.footer-container {
  max-width: 1440px;
  margin: 0 auto;
  padding: 0 var(--spacing-24);
}

.footer-main {
  display: grid;
  grid-template-columns: 2fr repeat(3, 1fr);
  gap: var(--spacing-48);
  margin-bottom: var(--spacing-48);
}

.footer-brand {
  max-width: 300px;
}

.footer-logo {
  height: 40px;
  margin-bottom: var(--spacing-16);
}

.footer-tagline {
  font-size: var(--font-size-base);
  line-height: 1.6;
  color: rgba(255, 255, 255, 0.8);
}

.footer-heading {
  font-size: var(--font-size-base);
  font-weight: var(--font-weight-semibold);
  margin-bottom: var(--spacing-16);
  color: var(--color-text-inverse);
}

.footer-links {
  list-style: none;
  margin: 0;
  padding: 0;
}

.footer-links li {
  margin-bottom: var(--spacing-12);
}

.footer-links a {
  font-size: var(--font-size-small);
  color: rgba(255, 255, 255, 0.7);
  text-decoration: none;
  transition: color 0.2s ease;
}

.footer-links a:hover {
  color: var(--color-primary);
}

.footer-address {
  font-style: normal;
  font-size: var(--font-size-small);
  color: rgba(255, 255, 255, 0.7);
}

.footer-address p {
  margin-bottom: var(--spacing-8);
}

.footer-address a {
  color: var(--color-primary);
  text-decoration: none;
}

.footer-bottom {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-top: var(--spacing-24);
  border-top: 1px solid rgba(255, 255, 255, 0.1);
}

.footer-copyright,
.footer-legal {
  font-size: var(--font-size-small);
  color: rgba(255, 255, 255, 0.6);
}

.footer-legal {
  display: flex;
  gap: var(--spacing-16);
}

.footer-legal span {
  color: rgba(255, 255, 255, 0.3);
}

.footer-legal a {
  color: rgba(255, 255, 255, 0.6);
  text-decoration: none;
}

.footer-legal a:hover {
  color: var(--color-primary);
}

.footer-social {
  display: flex;
  gap: var(--spacing-16);
}

.footer-social a {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  color: rgba(255, 255, 255, 0.7);
  transition: all 0.2s ease;
}

.footer-social a:hover {
  color: var(--color-primary);
  background: rgba(255, 255, 255, 0.1);
  border-radius: var(--radius-sm);
}

.footer-social svg {
  width: 20px;
  height: 20px;
}

@media (max-width: 1023px) {
  .footer-main {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 767px) {
  .footer-main {
    grid-template-columns: 1fr;
    gap: var(--spacing-32);
  }

  .footer-bottom {
    flex-direction: column;
    gap: var(--spacing-16);
    text-align: center;
  }

  .footer-legal {
    flex-direction: column;
    gap: var(--spacing-8);
  }
}
```

---

## Breadcrumbs

### Usage
Breadcrumbs show the user's location within the site hierarchy.

```html
<nav class="breadcrumbs" aria-label="Breadcrumb">
  <ol class="breadcrumbs-list">
    <li class="breadcrumbs-item">
      <a href="/">Home</a>
    </li>
    <li class="breadcrumbs-item">
      <a href="/menus">Menus</a>
    </li>
    <li class="breadcrumbs-item">
      <a href="/menus/lunch">Lunch Menu</a>
    </li>
    <li class="breadcrumbs-item active" aria-current="page">
      Pizzas
    </li>
  </ol>
</nav>
```

```css
.breadcrumbs {
  margin-bottom: var(--spacing-24);
}

.breadcrumbs-list {
  display: flex;
  list-style: none;
  margin: 0;
  padding: 0;
  gap: var(--spacing-8);
  font-size: var(--font-size-small);
  color: var(--color-text-secondary);
}

.breadcrumbs-item + .breadcrumbs-item::before {
  content: '/';
  color: var(--color-text-muted);
}

.breadcrumbs-item a {
  color: var(--color-text-secondary);
  text-decoration: none;
  transition: color 0.2s ease;
}

.breadcrumbs-item a:hover {
  color: var(--color-primary);
}

.breadcrumbs-item.active {
  color: var(--color-text-primary);
}
```

---

## Pagination

```html
<nav class="pagination" aria-label="Pagination">
  <a href="?page=1" class="pagination-link" aria-label="Previous page">
    <svg><!-- chevron left --></svg>
  </a>
  <ol class="pagination-list">
    <li><a href="?page=1" class="pagination-link">1</a></li>
    <li><a href="?page=2" class="pagination-link active" aria-current="page">2</a></li>
    <li><a href="?page=3" class="pagination-link">3</a></li>
    <li><a href="?page=4" class="pagination-link">4</a></li>
    <li><span class="pagination-ellipsis">...</span></li>
    <li><a href="?page=10" class="pagination-link">10</a></li>
  </ol>
  <a href="?page=3" class="pagination-link" aria-label="Next page">
    <svg><!-- chevron right --></svg>
  </a>
</nav>
```

```css
.pagination {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: var(--spacing-8);
  margin-top: var(--spacing-48);
}

.pagination-list {
  display: flex;
  gap: var(--spacing-4);
  list-style: none;
  margin: 0;
  padding: 0;
}

.pagination-link {
  display: flex;
  align-items: center;
  justify-content: center;
  min-width: 40px;
  height: 40px;
  padding: 0 var(--spacing-8);
  font-size: var(--font-size-small);
  font-weight: var(--font-weight-medium);
  color: var(--color-text-primary);
  text-decoration: none;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-sm);
  transition: all 0.2s ease;
}

.pagination-link:hover {
  background: var(--color-bg-secondary);
  border-color: var(--color-text-secondary);
}

.pagination-link.active,
.pagination-link[aria-current="page"] {
  background: var(--color-primary);
  border-color: var(--color-primary);
  color: var(--color-text-inverse);
}

.pagination-ellipsis {
  display: flex;
  align-items: center;
  justify-content: center;
  min-width: 40px;
  height: 40px;
  color: var(--color-text-muted);
}
```

---

## Tabs Navigation

See [Tabs Section](./05-components.md#tabs) in Components documentation.

---

## Anchor Navigation (In-page)

```html
<nav class="anchor-nav" aria-label="Page navigation">
  <ul class="anchor-nav-list">
    <li><a href="#overview" class="anchor-nav-link">Overview</a></li>
    <li><a href="#menu" class="anchor-nav-link">Menu</a></li>
    <li><a href="#reviews" class="anchor-nav-link">Reviews</a></li>
    <li><a href="#location" class="anchor-nav-link">Location</a></li>
  </ul>
</nav>
```

```css
.anchor-nav {
  position: sticky;
  top: 80px;
  margin-bottom: var(--spacing-40);
  z-index: 10;
}

.anchor-nav-list {
  display: flex;
  gap: var(--spacing-24);
  list-style: none;
  margin: 0;
  padding: var(--spacing-16);
  background: var(--color-bg-primary);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  overflow-x: auto;
}

.anchor-nav-link {
  font-size: var(--font-size-small);
  font-weight: var(--font-weight-medium);
  color: var(--color-text-secondary);
  text-decoration: none;
  white-space: nowrap;
  transition: color 0.2s ease;
}

.anchor-nav-link:hover {
  color: var(--color-primary);
}

.anchor-nav-link.active {
  color: var(--color-primary);
}

@media (max-width: 767px) {
  .anchor-nav {
    top: 70px;
  }

  .anchor-nav-list {
    padding: var(--spacing-12);
    gap: var(--spacing-16);
  }
}
```

---

## Navigation Best Practices

### DO
- Keep navigation labels clear and concise
- Use consistent navigation across pages
- Show current location with active states
- Make navigation keyboard accessible
- Use semantic HTML elements
- Include ARIA labels for screen readers

### DON'T
- Hide navigation behind unclear icons
- Use too many navigation items
- Change navigation order between pages
- Remove focus indicators
- Make navigation items too small to tap
- Ignore mobile responsiveness

---

## Accessibility

All navigation components must:
- Support keyboard navigation (Tab, Arrow keys)
- Have visible focus indicators
- Use semantic HTML (`<nav>`, `<ul>`, `<li>`)
- Include ARIA labels where needed
- Support screen readers
- Have sufficient color contrast
- Announce current location

---

## Examples

### Standard Header

```html
<header class="header">
  <div class="header-container">
    <a href="/" class="header-logo">
      <img src="logo.svg" alt="Piccolo" />
    </a>

    <nav class="header-nav">
      <ul class="header-nav-list">
        <li><a href="/menu" class="header-nav-link">Menu</a></li>
        <li><a href="/reservations" class="header-nav-link">Reservations</a></li>
        <li><a href="/events" class="header-nav-link">Events</a></li>
        <li><a href="/about" class="header-nav-link">About</a></li>
        <li><a href="/contact" class="header-nav-link">Contact</a></li>
      </ul>
    </nav>

    <div class="header-actions">
      <button class="button button-primary button-small">Reserve</button>
    </div>
  </div>
</header>
```

### Simple Footer

```html
<footer class="footer">
  <div class="footer-container">
    <div class="footer-main">
      <div class="footer-section">
        <h3 class="footer-heading">Piccolo</h3>
        <p class="footer-tagline">Authentic Italian cuisine</p>
      </div>
      <div class="footer-section">
        <h3 class="footer-heading">Explore</h3>
        <ul class="footer-links">
          <li><a href="/menu">Menu</a></li>
          <li><a href="/events">Events</a></li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      <p class="footer-copyright">© 2024 Piccolo</p>
    </div>
  </div>
</footer>
```
