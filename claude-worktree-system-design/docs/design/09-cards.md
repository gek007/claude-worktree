# Cards & Content Blocks

## Card System

Cards are versatile containers that group related content and actions. They're used throughout the Piccolo website for menu items, events, gallery images, and more.

---

## Card Types

### Basic Card

```html
<div class="card">
  <div class="card-content">
    <h3 class="card-title">Card Title</h3>
    <p class="card-description">Card description goes here with supporting details.</p>
  </div>
</div>
```

---

### Image Card

```html
<div class="card card-image">
  <div class="card-image-wrapper">
    <img src="dish.jpg" alt="Margherita Pizza" class="card-image" />
    <span class="badge badge-primary">Featured</span>
  </div>
  <div class="card-content">
    <h3 class="card-title">Margherita Pizza</h3>
    <p class="card-description">Fresh mozzarella, tomatoes, and basil on our handmade crust</p>
    <div class="card-footer">
      <span class="card-price">$18.00</span>
      <button class="button button-primary button-small">Add to Order</button>
    </div>
  </div>
</div>
```

---

### Menu Item Card

```html
<div class="card card-menu">
  <div class="card-image-wrapper">
    <img src="pasta.jpg" alt="Spaghetti Carbonara" class="card-image" />
    <span class="badge badge-success">New</span>
  </div>
  <div class="card-content">
    <div class="card-header">
      <h3 class="card-title">Spaghetti Carbonara</h3>
      <span class="card-price">$22.00</span>
    </div>
    <p class="card-description">Classic Roman pasta with guanciale, egg, pecorino romano, and black pepper</p>
    <div class="card-meta">
      <span class="card-tag">🌾 Contains Gluten</span>
      <span class="card-tag">🥛 Contains Dairy</span>
    </div>
  </div>
</div>
```

---

### Event Card

```html
<div class="card card-event">
  <div class="card-image-wrapper">
    <img src="wine-dinner.jpg" alt="Wine Dinner" class="card-image" />
    <div class="card-date">
      <span class="date-month">MAR</span>
      <span class="date-day">15</span>
    </div>
  </div>
  <div class="card-content">
    <span class="card-category">Special Event</span>
    <h3 class="card-title">Italian Wine Pairing Dinner</h3>
    <p class="card-description">Join us for an exclusive evening featuring wines from Tuscany paired with our chef's tasting menu</p>
    <div class="card-footer">
      <span class="card-meta">7:00 PM - 10:00 PM</span>
      <a href="#" class="button button-secondary button-small">Learn More</a>
    </div>
  </div>
</div>
```

---

### Gallery Card

```html
<div class="card card-gallery">
  <div class="card-image-wrapper">
    <img src="restaurant.jpg" alt="Restaurant Interior" class="card-image" />
    <div class="card-overlay">
      <h3 class="card-title">Main Dining Room</h3>
      <p class="card-description">Our elegant main dining space with seating for 80 guests</p>
    </div>
  </div>
</div>
```

---

### Testimonial Card

```html
<div class="card card-testimonial">
  <div class="testimonial-content">
    <div class="testimonial-rating">
      <svg class="star">★</svg>
      <svg class="star">★</svg>
      <svg class="star">★</svg>
      <svg class="star">★</svg>
      <svg class="star">★</svg>
    </div>
    <p class="testimonial-text">"The best Italian food I've ever had! The pasta was perfectly cooked and the service was impeccable. Will definitely be coming back."</p>
    <div class="testimonial-author">
      <img src="avatar.jpg" alt="Sarah M." class="author-avatar" />
      <div class="author-info">
        <span class="author-name">Sarah M.</span>
        <span class="author-date">March 2024</span>
      </div>
    </div>
  </div>
</div>
```

---

## Card Styles (Complete CSS)

```css
:root {
  --card-border-radius: 8px;
  --card-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  --card-shadow-hover: 0 8px 24px rgba(0, 0, 0, 0.12);
  --card-border: 1px solid var(--color-border);
}

/* Base Card */
.card {
  background: var(--color-bg-primary);
  border: var(--card-border);
  border-radius: var(--card-border-radius);
  overflow: hidden;
  transition: all 0.3s ease;
}

.card:hover {
  box-shadow: var(--card-shadow-hover);
  transform: translateY(-2px);
}

.card-content {
  padding: var(--spacing-24);
}

/* Card Header */
.card-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: var(--spacing-16);
  margin-bottom: var(--spacing-12);
}

/* Card Title */
.card-title {
  font-size: var(--font-size-h5);
  font-weight: var(--font-weight-semibold);
  color: var(--color-text-primary);
  margin: 0 0 var(--spacing-8) 0;
  line-height: 1.4;
}

.card-title a {
  color: inherit;
  text-decoration: none;
  transition: color 0.2s ease;
}

.card-title a:hover {
  color: var(--color-primary);
}

/* Card Description */
.card-description {
  font-size: var(--font-size-base);
  color: var(--color-text-secondary);
  line-height: 1.6;
  margin: 0 0 var(--spacing-16) 0;
}

.card-description:last-child {
  margin-bottom: 0;
}

/* Card Image */
.card-image-wrapper {
  position: relative;
  width: 100%;
  aspect-ratio: 16 / 9;
  overflow: hidden;
}

.card-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s ease;
}

.card:hover .card-image {
  transform: scale(1.05);
}

/* Card Badge */
.card-image-wrapper .badge {
  position: absolute;
  top: var(--spacing-12);
  left: var(--spacing-12);
  z-index: 1;
}

/* Card Price */
.card-price {
  font-size: var(--font-size-h5);
  font-weight: var(--font-weight-semibold);
  color: var(--color-primary);
  white-space: nowrap;
}

/* Card Footer */
.card-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--spacing-16);
  padding-top: var(--spacing-16);
  border-top: 1px solid var(--color-divider);
}

/* Card Meta */
.card-meta {
  font-size: var(--font-size-small);
  color: var(--color-text-muted);
}

/* Card Tags */
.card-meta-tags {
  display: flex;
  flex-wrap: wrap;
  gap: var(--spacing-8);
  margin-top: var(--spacing-12);
}

.card-tag {
  display: inline-flex;
  align-items: center;
  padding: var(--spacing-4) var(--spacing-8);
  font-size: var(--font-size-xsmall);
  background: var(--color-bg-secondary);
  color: var(--color-text-secondary);
  border-radius: var(--radius-sm);
}

/* Card Category */
.card-category {
  display: inline-block;
  font-size: var(--font-size-xsmall);
  font-weight: var(--font-weight-semibold);
  color: var(--color-primary);
  text-transform: uppercase;
  letter-spacing: 0.02em;
  margin-bottom: var(--spacing-8);
}

/* Event Card Date */
.card-date {
  position: absolute;
  top: var(--spacing-12);
  right: var(--spacing-12);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  width: 56px;
  height: 64px;
  background: var(--color-primary);
  color: var(--color-text-inverse);
  border-radius: var(--radius-md);
  box-shadow: var(--card-shadow);
}

.date-month {
  font-size: 10px;
  font-weight: var(--font-weight-semibold);
  text-transform: uppercase;
}

.date-day {
  font-size: 24px;
  font-weight: var(--font-weight-bold);
  line-height: 1;
}

/* Gallery Card Overlay */
.card-overlay {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  padding: var(--spacing-24);
  background: linear-gradient(transparent, rgba(0, 0, 0, 0.8));
  color: var(--color-text-inverse);
}

.card-overlay .card-title {
  color: var(--color-text-inverse);
}

.card-overlay .card-description {
  color: rgba(255, 255, 255, 0.9);
}

/* Testimonial Card */
.card-testimonial {
  background: var(--color-bg-secondary);
  border: none;
}

.testimonial-content {
  padding: var(--spacing-32);
}

.testimonial-rating {
  display: flex;
  gap: var(--spacing-4);
  margin-bottom: var(--spacing-16);
  color: var(--color-primary);
}

.star {
  font-size: 18px;
}

.testimonial-text {
  font-size: var(--font-size-base);
  font-style: italic;
  color: var(--color-text-primary);
  line-height: 1.6;
  margin-bottom: var(--spacing-24);
}

.testimonial-author {
  display: flex;
  align-items: center;
  gap: var(--spacing-12);
}

.author-avatar {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  object-fit: cover;
}

.author-info {
  display: flex;
  flex-direction: column;
}

.author-name {
  font-size: var(--font-size-small);
  font-weight: var(--font-weight-semibold);
  color: var(--color-text-primary);
}

.author-date {
  font-size: var(--font-size-xsmall);
  color: var(--color-text-muted);
}

/* Horizontal Card */
.card-horizontal {
  display: flex;
  flex-direction: column;
}

@media (min-width: 768px) {
  .card-horizontal {
    flex-direction: row;
  }

  .card-horizontal .card-image-wrapper {
    width: 240px;
    flex-shrink: 0;
  }

  .card-horizontal .card-content {
    flex: 1;
  }
}
```

---

## Card Grids

### Two Column Grid

```html
<div class="grid grid-cols-2">
  <div class="card">
    <!-- Card content -->
  </div>
  <div class="card">
    <!-- Card content -->
  </div>
</div>
```

```css
.grid {
  display: grid;
  gap: var(--spacing-24);
}

.grid-cols-2 {
  grid-template-columns: repeat(2, 1fr);
}

@media (max-width: 767px) {
  .grid-cols-2 {
    grid-template-columns: 1fr;
  }
}
```

---

### Three Column Grid

```css
.grid-cols-3 {
  grid-template-columns: repeat(3, 1fr);
}

@media (max-width: 1023px) {
  .grid-cols-3 {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 767px) {
  .grid-cols-3 {
    grid-template-columns: 1fr;
  }
}
```

---

### Four Column Grid

```css
.grid-cols-4 {
  grid-template-columns: repeat(4, 1fr);
}

@media (max-width: 1023px) {
  .grid-cols-4 {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 767px) {
  .grid-cols-4 {
    grid-template-columns: 1fr;
  }
}
```

---

## Content Blocks

### Feature Block

```html
<div class="feature-block">
  <div class="feature-icon">
    <svg><!-- icon --></svg>
  </div>
  <h3 class="feature-title">Kosher Certified</h3>
  <p class="feature-description">All our ingredients and preparation methods strictly follow kosher dietary laws.</p>
</div>
```

```css
.feature-block {
  text-align: center;
  padding: var(--spacing-32);
}

.feature-icon {
  width: 64px;
  height: 64px;
  margin: 0 auto var(--spacing-16);
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--color-primary-lighter);
  border-radius: var(--radius-md);
  color: var(--color-primary);
}

.feature-icon svg {
  width: 32px;
  height: 32px;
}

.feature-title {
  font-size: var(--font-size-h4);
  font-weight: var(--font-weight-semibold);
  margin-bottom: var(--spacing-12);
}

.feature-description {
  font-size: var(--font-size-base);
  color: var(--color-text-secondary);
  line-height: 1.6;
}
```

---

### Info Block

```html
<div class="info-block">
  <h3 class="info-block-title">Opening Hours</h3>
  <dl class="info-block-list">
    <div class="info-block-item">
      <dt>Monday - Thursday</dt>
      <dd>11:00 AM - 10:00 PM</dd>
    </div>
    <div class="info-block-item">
      <dt>Friday</dt>
      <dd>11:00 AM - 3:00 PM</dd>
    </div>
    <div class="info-block-item">
      <dt>Saturday</dt>
      <dd>Closed for Shabbat</dd>
    </div>
    <div class="info-block-item">
      <dt>Sunday</dt>
      <dd>9:00 AM - 10:00 PM</dd>
    </div>
  </dl>
</div>
```

```css
.info-block {
  padding: var(--spacing-24);
  background: var(--color-bg-secondary);
  border-radius: var(--radius-md);
}

.info-block-title {
  font-size: var(--font-size-h4);
  font-weight: var(--font-weight-semibold);
  margin-bottom: var(--spacing-16);
}

.info-block-list {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-12);
}

.info-block-item {
  display: flex;
  justify-content: space-between;
  padding-bottom: var(--spacing-12);
  border-bottom: 1px solid var(--color-divider);
}

.info-block-item:last-child {
  border-bottom: none;
  padding-bottom: 0;
}

.info-block-item dt {
  font-weight: var(--font-weight-medium);
  color: var(--color-text-primary);
}

.info-block-item dd {
  color: var(--color-text-secondary);
}
```

---

### Stat Block

```html
<div class="stat-block">
  <div class="stat-value">25+</div>
  <div class="stat-label">Years of Excellence</div>
</div>
```

```css
.stat-block {
  text-align: center;
  padding: var(--spacing-24);
}

.stat-value {
  font-size: 48px;
  font-weight: var(--font-weight-bold);
  color: var(--color-primary);
  line-height: 1;
  margin-bottom: var(--spacing-8);
}

.stat-label {
  font-size: var(--font-size-base);
  color: var(--color-text-secondary);
}
```

---

## Card Best Practices

### DO
- Use consistent image aspect ratios
- Include clear, descriptive titles
- Show relevant metadata (price, date, etc.)
- Add hover states for interactive cards
- Maintain consistent spacing in grids
- Use badges for important tags

### DON'T
- Overcrowd cards with too much content
- Use inconsistent card sizes in grids
- Hide important information
- Use low-quality images
- Ignore mobile responsiveness
- Make cards too deep in nesting

---

## Examples

### Menu Grid

```html
<div class="section">
  <h2 class="section-title">Our Menu</h2>
  <div class="grid grid-cols-3">
    <div class="card card-menu">
      <!-- Menu item -->
    </div>
    <div class="card card-menu">
      <!-- Menu item -->
    </div>
    <div class="card card-menu">
      <!-- Menu item -->
    </div>
  </div>
</div>
```

---

### Events Section

```html
<section class="section">
  <div class="section-header">
    <h2>Upcoming Events</h2>
    <a href="/events" class="link">View All Events →</a>
  </div>
  <div class="grid grid-cols-2">
    <div class="card card-event">
      <!-- Event card -->
    </div>
    <div class="card card-event">
      <!-- Event card -->
    </div>
  </div>
</section>
```

---

### Testimonials

```html
<section class="section section-gray">
  <h2 class="section-title">What Our Guests Say</h2>
  <div class="grid grid-cols-3">
    <div class="card card-testimonial">
      <!-- Testimonial -->
    </div>
    <div class="card card-testimonial">
      <!-- Testimonial -->
    </div>
    <div class="card card-testimonial">
      <!-- Testimonial -->
    </div>
  </div>
</section>
```
