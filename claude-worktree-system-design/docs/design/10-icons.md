# Icons & Imagery

## Icon System

The Piccolo design system uses icons to enhance user understanding, provide visual feedback, and create brand recognition. Icons should be used consistently and sparingly to support content, not replace it.

---

## Icon Guidelines

### Principles
1. **Clarity**: Icons should be instantly recognizable
2. **Consistency**: Use the same icon style throughout
3. **Accessibility**: Always provide text alternatives
4. **Purpose**: Use icons to support, not replace text

### When to Use Icons
- Navigation items
- Action buttons
- Status indicators
- Category labels
- Feature highlights

### When NOT to Use Icons
- As the only label for actions
- For complex concepts
- When text is clearer
- For decorative purposes only

---

## Icon Library

### Navigation Icons

#### Menu (Hamburger)
```html
<button class="icon-button" aria-label="Open menu">
  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
    <line x1="3" y1="6" x2="21" y2="6"></line>
    <line x1="3" y1="12" x2="21" y2="12"></line>
    <line x1="3" y1="18" x2="21" y2="18"></line>
  </svg>
</button>
```

#### Close
```html
<button class="icon-button" aria-label="Close">
  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
    <line x1="18" y1="6" x2="6" y2="18"></line>
    <line x1="6" y1="6" x2="18" y2="18"></line>
  </svg>
</button>
```

#### Chevron Left
```html
<a href="#" aria-label="Go back">
  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
    <polyline points="15 18 9 12 15 6"></polyline>
  </svg>
</a>
```

#### Chevron Right
```html
<a href="#" aria-label="Next page">
  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
    <polyline points="9 18 15 12 9 6"></polyline>
  </svg>
</a>
```

#### Search
```html
<button class="icon-button" aria-label="Search">
  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
    <circle cx="11" cy="11" r="8"></circle>
    <line x1="21" y1="21" x2="16.65" y2="16.65"></line>
  </svg>
</button>
```

---

### Action Icons

#### Calendar
```html
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
  <rect x="3" y="4" width="18" height="18" rx="2" ry="2"></rect>
  <line x1="16" y1="2" x2="16" y2="6"></line>
  <line x1="8" y1="2" x2="8" y2="6"></line>
  <line x1="3" y1="10" x2="21" y2="10"></line>
</svg>
```

#### Clock
```html
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
  <circle cx="12" cy="12" r="10"></circle>
  <polyline points="12 6 12 12 16 14"></polyline>
</svg>
```

#### Phone
```html
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
  <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"></path>
</svg>
```

#### Email
```html
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
  <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"></path>
  <polyline points="22,6 12,13 2,6"></polyline>
</svg>
```

#### Location
```html
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
  <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"></path>
  <circle cx="12" cy="10" r="3"></circle>
</svg>
```

---

### Social Icons

#### Facebook
```html
<a href="#" aria-label="Follow us on Facebook">
  <svg viewBox="0 0 24 24" fill="currentColor">
    <path d="M18 2h-3a5 5 0 0 0-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 0 1 1-1h3z"></path>
  </svg>
</a>
```

#### Instagram
```html
<a href="#" aria-label="Follow us on Instagram">
  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
    <rect x="2" y="2" width="20" height="20" rx="5" ry="5"></rect>
    <path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"></path>
    <line x1="17.5" y1="6.5" x2="17.51" y2="6.5"></line>
  </svg>
</a>
```

#### Twitter/X
```html
<a href="#" aria-label="Follow us on Twitter">
  <svg viewBox="0 0 24 24" fill="currentColor">
    <path d="M23 3a10.9 10.9 0 0 1-3.14 1.53 4.48 4.48 0 0 0-7.86 3v1A10.66 10.66 0 0 1 3 4s-4 9 5 13a11.64 11.64 0 0 1-7 2c9 5 20 0 20-11.5a4.5 4.5 0 0 0-.08-.83A7.72 7.72 0 0 0 23 3z"></path>
  </svg>
</a>
```

---

### Status Icons

#### Check (Success)
```html
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
  <polyline points="20 6 9 17 4 12"></polyline>
</svg>
```

#### Alert/Warning
```html
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
  <path d="M10.29 3.86L1.82 18a2 2 0 0 0 1.71 3h16.94a2 2 0 0 0 1.71-3L13.71 3.86a2 2 0 0 0-3.42 0z"></path>
  <line x1="12" y1="9" x2="12" y2="13"></line>
  <line x1="12" y1="17" x2="12.01" y2="17"></line>
</svg>
```

#### Error/X
```html
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
  <circle cx="12" cy="12" r="10"></circle>
  <line x1="15" y1="9" x2="9" y2="15"></line>
  <line x1="9" y1="9" x2="15" y2="15"></line>
</svg>
```

#### Info
```html
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
  <circle cx="12" cy="12" r="10"></circle>
  <line x1="12" y1="16" x2="12" y2="12"></line>
  <line x1="12" y1="8" x2="12.01" y2="8"></line>
</svg>
```

---

### Rating Icons

#### Star (Filled)
```html
<svg viewBox="0 0 24 24" fill="currentColor" class="star-icon">
  <polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"></polygon>
</svg>
```

#### Star (Empty)
```html
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="star-icon">
  <polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"></polygon>
</svg>
```

#### Star (Half)
```html
<svg viewBox="0 0 24 24" class="star-icon">
  <defs>
    <linearGradient id="half">
      <stop offset="50%" stop-color="currentColor"/>
      <stop offset="50%" stop-color="currentColor" stop-opacity="0.3"/>
    </linearGradient>
  </defs>
  <polygon fill="url(#half)" points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"></polygon>
</svg>
```

---

## Icon Styles

### Size Variants

```css
/* Icon sizes */
.icon-xs { width: 12px; height: 12px; }
.icon-sm { width: 16px; height: 16px; }
.icon-md { width: 20px; height: 20px; }
.icon-lg { width: 24px; height: 24px; }
.icon-xl { width: 32px; height: 32px; }
.icon-2xl { width: 48px; height: 48px; }

/* Usage */
.icon-button svg {
  width: 20px;
  height: 20px;
}

.feature-icon svg {
  width: 32px;
  height: 32px;
}
```

---

### Color Variants

```css
/* Icon colors */
.icon-primary { color: var(--color-primary); }
.icon-secondary { color: var(--color-text-secondary); }
.icon-muted { color: var(--color-text-muted); }
.icon-success { color: var(--color-success); }
.icon-warning { color: var(--color-warning); }
.icon-error { color: var(--color-error); }
.icon-inverse { color: var(--color-text-inverse); }
```

---

### Icon Button

```html
<button class="icon-button" aria-label="Close modal">
  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
    <line x1="18" y1="6" x2="6" y2="18"></line>
    <line x1="6" y1="6" x2="18" y2="18"></line>
  </svg>
</button>
```

```css
.icon-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  background: transparent;
  border: none;
  border-radius: var(--radius-sm);
  cursor: pointer;
  color: var(--color-text-secondary);
  transition: all 0.2s ease;
}

.icon-button:hover {
  background: var(--color-bg-secondary);
  color: var(--color-text-primary);
}

.icon-button:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}

.icon-button svg {
  width: 20px;
  height: 20px;
}
```

---

## Imagery

### Image Guidelines

#### Principles
1. **High Quality**: Use high-resolution, professional images
2. **Relevance**: Images should relate to the content
3. **Consistency**: Maintain consistent style and tone
4. **Performance**: Optimize images for web loading
5. **Accessibility**: Always include alt text

### Image Types

#### Restaurant Photography
- Interior shots showing ambiance
- Food photography for menu items
- Staff/team photos
- Event documentation

#### Product Photography
- Menu items on clean backgrounds
- Consistent lighting and styling
- Multiple angles when helpful
- Lifestyle/context shots

---

### Image Components

#### Responsive Image

```html
<img
  src="image-800.jpg"
  srcset="image-400.jpg 400w,
          image-800.jpg 800w,
          image-1200.jpg 1200w"
  sizes="(max-width: 767px) 100vw,
         (max-width: 1023px) 50vw,
         33vw"
  alt="Delicious Margherita Pizza with fresh basil and mozzarella"
  loading="lazy"
  class="responsive-image"
/>
```

```css
.responsive-image {
  width: 100%;
  height: auto;
  display: block;
}
```

---

#### Cover Image

```html
<div class="image-cover">
  <img src="hero.jpg" alt="" class="image-cover-img" />
</div>
```

```css
.image-cover {
  position: relative;
  width: 100%;
  aspect-ratio: 16 / 9;
  overflow: hidden;
  border-radius: var(--radius-md);
}

.image-cover-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
```

---

#### Avatar

```html
<img src="avatar.jpg" alt="Chef Mario" class="avatar" />
<img src="avatar.jpg" alt="Chef Mario" class="avatar avatar-lg" />
<img src="avatar.jpg" alt="Chef Mario" class="avatar avatar-sm" />
```

```css
.avatar {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  object-fit: cover;
}

.avatar-sm {
  width: 32px;
  height: 32px;
}

.avatar-lg {
  width: 64px;
  height: 64px;
}
```

---

#### Hero Image

```html
<div class="hero">
  <div class="hero-background">
    <img src="restaurant-interior.jpg" alt="" class="hero-image" />
    <div class="hero-overlay"></div>
  </div>
  <div class="hero-content">
    <h1>Welcome to Piccolo</h1>
    <p>Experience authentic Italian cuisine</p>
  </div>
</div>
```

```css
.hero {
  position: relative;
  height: 600px;
}

.hero-background {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
}

.hero-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.hero-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(
    to bottom,
    rgba(0, 0, 0, 0.3) 0%,
    rgba(0, 0, 0, 0.6) 100%
  );
}

.hero-content {
  position: relative;
  z-index: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 100%;
  color: var(--color-text-inverse);
  text-align: center;
  padding: var(--spacing-24);
}
```

---

## Image Optimization

### Best Practices
1. Use appropriate file formats (WebP, AVIF with JPEG fallback)
2. Compress images without losing quality
3. Use responsive images with srcset
4. Implement lazy loading for below-fold images
5. Serve appropriate sizes for each breakpoint
6. Use CDN for image delivery

### Lazy Loading

```html
<img
  src="placeholder.jpg"
  data-src="actual-image.jpg"
  alt="Description"
  loading="lazy"
  class="lazy-image"
/>
```

---

## Accessibility

### Alt Text Guidelines

**Good alt text:**
```html
<img src="pizza.jpg" alt="Margherita pizza with fresh basil on white plate" />
```

**Bad alt text:**
```html
<img src="pizza.jpg" alt="image1.jpg" />
<img src="pizza.jpg" alt="Delicious food" />
```

### Decorative Images

```html
<img src="decorative.jpg" alt="" role="presentation" />
```

---

## Icon & Image Best Practices

### DO
- Provide meaningful alt text for all images
- Use consistent icon style throughout
- Optimize images for web performance
- Use appropriate image sizes for context
- Include focus indicators on icon buttons
- Test with screen readers

### DON'T
- Use "image of..." in alt text
- Use icons as the only label
- Ignore loading performance
- Use low-quality images
- Forget keyboard accessibility
- Overuse decorative icons

---

## SVG Sprite System

For better performance, use SVG sprites:

```html
<!-- Sprite sheet (hidden) -->
<svg style="display: none;">
  <defs>
    <symbol id="icon-calendar" viewBox="0 0 24 24">
      <rect x="3" y="4" width="18" height="18" rx="2" ry="2"></rect>
      <line x1="16" y1="2" x2="16" y2="6"></line>
      <line x1="8" y1="2" x2="8" y2="6"></line>
      <line x1="3" y1="10" x2="21" y2="10"></line>
    </symbol>
  </defs>
</svg>

<!-- Usage -->
<svg class="icon" aria-hidden="true">
  <use href="#icon-calendar"></use>
</svg>
```

---

## Examples

### Feature Icons

```html
<div class="feature-grid">
  <div class="feature-item">
    <div class="feature-icon">
      <svg><!-- icon --></svg>
    </div>
    <h3>Kosher Certified</h3>
  </div>
  <div class="feature-item">
    <div class="feature-icon">
      <svg><!-- icon --></svg>
    </div>
    <h3>Fresh Ingredients</h3>
  </div>
</div>
```

### Social Links

```html
<div class="social-links">
  <a href="#" class="social-link" aria-label="Facebook">
    <svg><!-- facebook icon --></svg>
  </a>
  <a href="#" class="social-link" aria-label="Instagram">
    <svg><!-- instagram icon --></svg>
  </a>
  <a href="#" class="social-link" aria-label="Twitter">
    <svg><!-- twitter icon --></svg>
  </a>
</div>
```

### Rating Display

```html
<div class="rating">
  <div class="rating-stars">
    <svg class="star-filled">★</svg>
    <svg class="star-filled">★</svg>
    <svg class="star-filled">★</svg>
    <svg class="star-filled">★</svg>
    <svg class="star-empty">★</svg>
  </div>
  <span class="rating-text">4.0 out of 5</span>
</div>
```
