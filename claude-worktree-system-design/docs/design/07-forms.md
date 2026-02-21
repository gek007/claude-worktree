# Forms

## Form System

Forms in the Piccolo design system are used for reservations, event bookings, contact inquiries, and user accounts. They prioritize clarity, ease of use, and helpful feedback.

---

## Form Structure

### Basic Form Layout

```html
<form class="form" novalidate>
  <div class="form-header">
    <h2>Make a Reservation</h2>
    <p>Fill in the details below to reserve your table.</p>
  </div>

  <div class="form-body">
    <!-- Form fields -->
  </div>

  <div class="form-actions">
    <button class="button button-secondary" type="button">Cancel</button>
    <button class="button button-primary" type="submit">Submit</button>
  </div>
</form>
```

---

## Form Fields

### Text Input

```html
<div class="form-group">
  <label for="name" class="form-label">
    Full Name <span class="required">*</span>
  </label>
  <input
    type="text"
    id="name"
    name="name"
    class="form-input"
    placeholder="Enter your full name"
    required
    aria-describedby="name-helper"
  />
  <span id="name-helper" class="form-helper">
    Please include your first and last name
  </span>
</div>
```

---

### Email Input

```html
<div class="form-group">
  <label for="email" class="form-label">
    Email Address <span class="required">*</span>
  </label>
  <input
    type="email"
    id="email"
    name="email"
    class="form-input"
    placeholder="your@email.com"
    required
    autocomplete="email"
  />
</div>
```

---

### Phone Input

```html
<div class="form-group">
  <label for="phone" class="form-label">
    Phone Number <span class="required">*</span>
  </label>
  <input
    type="tel"
    id="phone"
    name="phone"
    class="form-input"
    placeholder="(555) 123-4567"
    required
    autocomplete="tel"
  />
</div>
```

---

### Textarea

```html
<div class="form-group">
  <label for="message" class="form-label">
    Special Requests
  </label>
  <textarea
    id="message"
    name="message"
    class="form-textarea"
    rows="4"
    placeholder="Let us know about any dietary restrictions or special occasions..."
  ></textarea>
</div>
```

---

### Select Dropdown

```html
<div class="form-group">
  <label for="guests" class="form-label">
    Number of Guests <span class="required">*</span>
  </label>
  <select
    id="guests"
    name="guests"
    class="form-select"
    required
  >
    <option value="">Select party size</option>
    <option value="1">1 Guest</option>
    <option value="2">2 Guests</option>
    <option value="3">3 Guests</option>
    <option value="4">4 Guests</option>
    <option value="5">5 Guests</option>
    <option value="6">6 Guests</option>
    <option value="7+">7+ Guests (call us)</option>
  </select>
</div>
```

---

### Date Input

```html
<div class="form-group">
  <label for="date" class="form-label">
    Reservation Date <span class="required">*</span>
  </label>
  <input
    type="date"
    id="date"
    name="date"
    class="form-input"
    required
    min="2024-01-01"
  />
</div>
```

---

### Time Input

```html
<div class="form-group">
  <label for="time" class="form-label">
    Preferred Time <span class="required">*</span>
  </label>
  <select
    id="time"
    name="time"
    class="form-select"
    required
  >
    <option value="">Select time</option>
    <option value="11:00">11:00 AM</option>
    <option value="12:00">12:00 PM</option>
    <option value="13:00">1:00 PM</option>
    <option value="14:00">2:00 PM</option>
    <option value="18:00">6:00 PM</option>
    <option value="19:00">7:00 PM</option>
    <option value="20:00">8:00 PM</option>
  </select>
</div>
```

---

## Checkboxes

### Single Checkbox

```html
<div class="form-group">
  <label class="form-checkbox">
    <input type="checkbox" name="newsletter" value="1" />
    <span>Subscribe to our newsletter for special offers</span>
  </label>
</div>
```

---

### Checkbox Group

```html
<div class="form-group">
  <fieldset>
    <legend class="form-label">Dietary Restrictions</legend>
    <label class="form-checkbox">
      <input type="checkbox" name="dietary" value="vegetarian" />
      <span>Vegetarian</span>
    </label>
    <label class="form-checkbox">
      <input type="checkbox" name="dietary" value="vegan" />
      <span>Vegan</span>
    </label>
    <label class="form-checkbox">
      <input type="checkbox" name="dietary" value="gluten-free" />
      <span>Gluten-Free</span>
    </label>
    <label class="form-checkbox">
      <input type="checkbox" name="dietary" value="nut-free" />
      <span>Nut-Free</span>
    </label>
  </fieldset>
</div>
```

---

## Radio Buttons

```html
<div class="form-group">
  <fieldset>
    <legend class="form-label">
      Seating Preference <span class="required">*</span>
    </legend>
    <label class="form-radio">
      <input type="radio" name="seating" value="indoor" checked />
      <span>Indoor Dining</span>
    </label>
    <label class="form-radio">
      <input type="radio" name="seating" value="outdoor" />
      <span>Outdoor Patio</span>
    </label>
    <label class="form-radio">
      <input type="radio" name="seating" value="private" />
      <span>Private Room</span>
    </label>
  </fieldset>
</div>
```

---

## Form States

### Default State

```css
.form-input,
.form-textarea,
.form-select {
  /* Default styles */
}
```

---

### Focus State

```css
.form-input:focus,
.form-textarea:focus,
.form-select:focus {
  border-color: var(--color-primary);
  box-shadow: 0 0 0 3px rgba(212, 175, 55, 0.1);
  outline: none;
}
```

---

### Error State

```html
<div class="form-group form-group-error">
  <label for="email" class="form-label">
    Email Address <span class="required">*</span>
  </label>
  <input
    type="email"
    id="email"
    name="email"
    class="form-input form-input-error"
    value="invalid-email"
    aria-invalid="true"
    aria-describedby="email-error"
  />
  <span id="email-error" class="form-error">
    Please enter a valid email address
  </span>
</div>
```

```css
.form-input-error,
.form-textarea-error,
.form-select-error {
  border-color: var(--color-error);
}

.form-error {
  display: block;
  color: var(--color-error);
  font-size: var(--font-size-small);
  margin-top: var(--spacing-8);
}
```

---

### Success State

```html
<div class="form-group form-group-success">
  <label for="email" class="form-label">
    Email Address
  </label>
  <input
    type="email"
    id="email"
    name="email"
    class="form-input form-input-success"
    value="user@example.com"
    aria-describedby="email-success"
  />
  <span id="email-success" class="form-success">
    ✓ Email available
  </span>
</div>
```

```css
.form-input-success,
.form-textarea-success,
.form-select-success {
  border-color: var(--color-success);
}

.form-success {
  display: block;
  color: var(--color-success);
  font-size: var(--font-size-small);
  margin-top: var(--spacing-8);
}
```

---

### Disabled State

```html
<div class="form-group">
  <label for="promo" class="form-label">
    Promo Code
  </label>
  <input
    type="text"
    id="promo"
    name="promo"
    class="form-input"
    value="SUMMER2024"
    disabled
  />
  <span class="form-helper">This field is read-only</span>
</div>
```

---

## Form Styles (Complete CSS)

```css
:root {
  --form-border-radius: 4px;
  --form-border-width: 1px;
}

/* Form Group */
.form-group {
  margin-bottom: var(--spacing-20);
}

.form-group:last-child {
  margin-bottom: 0;
}

/* Label */
.form-label {
  display: block;
  font-size: var(--font-size-small);
  font-weight: var(--font-weight-medium);
  color: var(--color-text-primary);
  margin-bottom: var(--spacing-8);
}

.required {
  color: var(--color-error);
}

fieldset {
  border: none;
  padding: 0;
  margin: 0;
}

legend {
  font-size: var(--font-size-small);
  font-weight: var(--font-weight-medium);
  color: var(--color-text-primary);
  margin-bottom: var(--spacing-12);
}

/* Input Base */
.form-input,
.form-textarea,
.form-select {
  width: 100%;
  padding: var(--spacing-12) var(--spacing-16);
  font-size: var(--font-size-base);
  font-family: inherit;
  color: var(--color-text-primary);
  background: var(--color-bg-primary);
  border: var(--form-border-width) solid var(--color-border);
  border-radius: var(--form-border-radius);
  transition: all 0.2s ease;
}

.form-input::placeholder,
.form-textarea::placeholder {
  color: var(--color-text-muted);
}

.form-input:focus,
.form-textarea:focus,
.form-select:focus {
  border-color: var(--color-primary);
  box-shadow: 0 0 0 3px rgba(212, 175, 55, 0.1);
  outline: none;
}

.form-input:disabled,
.form-textarea:disabled,
.form-select:disabled {
  background: var(--color-bg-secondary);
  color: var(--color-text-muted);
  cursor: not-allowed;
}

/* Textarea */
.form-textarea {
  min-height: 100px;
  resize: vertical;
}

/* Select */
.form-select {
  appearance: none;
  background-image: url("data:image/svg+xml,...");
  background-repeat: no-repeat;
  background-position: right var(--spacing-16) center;
  padding-right: var(--spacing-48);
  cursor: pointer;
}

/* Helper Text */
.form-helper {
  display: block;
  font-size: var(--font-size-small);
  color: var(--color-text-secondary);
  margin-top: var(--spacing-8);
}

/* Error */
.form-input-error,
.form-textarea-error,
.form-select-error {
  border-color: var(--color-error);
}

.form-input-error:focus,
.form-textarea-error:focus,
.form-select-error:focus {
  box-shadow: 0 0 0 3px rgba(211, 47, 47, 0.1);
}

.form-error {
  display: flex;
  align-items: center;
  gap: var(--spacing-4);
  font-size: var(--font-size-small);
  color: var(--color-error);
  margin-top: var(--spacing-8);
}

/* Success */
.form-input-success,
.form-textarea-success,
.form-select-success {
  border-color: var(--color-success);
}

.form-success {
  display: flex;
  align-items: center;
  gap: var(--spacing-4);
  font-size: var(--font-size-small);
  color: var(--color-success);
  margin-top: var(--spacing-8);
}

/* Checkbox */
.form-checkbox {
  display: flex;
  align-items: center;
  gap: var(--spacing-8);
  cursor: pointer;
  font-size: var(--font-size-base);
  color: var(--color-text-primary);
}

.form-checkbox input[type="checkbox"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
  accent-color: var(--color-primary);
}

.form-checkbox + .form-checkbox {
  margin-top: var(--spacing-8);
}

/* Radio */
.form-radio {
  display: flex;
  align-items: center;
  gap: var(--spacing-8);
  cursor: pointer;
  font-size: var(--font-size-base);
  color: var(--color-text-primary);
}

.form-radio input[type="radio"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
  accent-color: var(--color-primary);
}

.form-radio + .form-radio {
  margin-top: var(--spacing-8);
}

/* Form Actions */
.form-actions {
  display: flex;
  gap: var(--spacing-12);
  margin-top: var(--spacing-32);
  padding-top: var(--spacing-24);
  border-top: 1px solid var(--color-divider);
}

.form-actions.right {
  justify-content: flex-end;
}

.form-actions.center {
  justify-content: center;
}

/* Full Width Form */
@media (max-width: 767px) {
  .form-actions {
    flex-direction: column;
  }

  .form-actions .button {
    width: 100%;
  }
}
```

---

## Form Validation

### Client-Side Validation

```javascript
// Example validation logic
function validateEmail(email) {
  const regex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return regex.test(email);
}

function validatePhone(phone) {
  const regex = /^\(\d{3}\) \d{3}-\d{4}$/;
  return regex.test(phone);
}

function showError(input, message) {
  const formGroup = input.closest('.form-group');
  formGroup.classList.add('form-group-error');
  input.classList.add('form-input-error');
  input.setAttribute('aria-invalid', 'true');

  let error = formGroup.querySelector('.form-error');
  if (!error) {
    error = document.createElement('span');
    error.className = 'form-error';
    formGroup.appendChild(error);
  }
  error.textContent = message;
  error.id = input.id + '-error';
  input.setAttribute('aria-describedby', error.id);
}

function clearError(input) {
  const formGroup = input.closest('.form-group');
  formGroup.classList.remove('form-group-error');
  input.classList.remove('form-input-error');
  input.removeAttribute('aria-invalid');

  const error = formGroup.querySelector('.form-error');
  if (error) {
    error.remove();
  }
}
```

---

## Inline Form

```html
<div class="form-inline">
  <input
    type="email"
    placeholder="Enter your email"
    class="form-input"
  />
  <button class="button button-primary">Subscribe</button>
</div>
```

```css
.form-inline {
  display: flex;
  gap: var(--spacing-12);
  align-items: stretch;
}

.form-inline .form-input {
  flex: 1;
}

@media (max-width: 767px) {
  .form-inline {
    flex-direction: column;
  }
}
```

---

## Form Best Practices

### DO
- Provide clear labels for all inputs
- Show helper text for complex fields
- Validate input inline with helpful error messages
- Group related fields together
- Use appropriate input types (email, tel, date, etc.)
- Include autocomplete attributes for common fields
- Provide feedback for all actions

### DON'T
- Use placeholder text as the only label
- Show errors only on form submit
- Make users guess the required format
- Use non-standard input patterns
- Remove focus indicators
- Ignore mobile keyboard considerations

---

## Examples

### Reservation Form

```html
<form class="form" novalidate>
  <div class="form-grid">
    <div class="form-group">
      <label for="date" class="form-label">
        Date <span class="required">*</span>
      </label>
      <input type="date" id="date" name="date" class="form-input" required />
    </div>
    <div class="form-group">
      <label for="time" class="form-label">
        Time <span class="required">*</span>
      </label>
      <select id="time" name="time" class="form-select" required>
        <option value="">Select time</option>
        <option value="18:00">6:00 PM</option>
        <option value="19:00">7:00 PM</option>
        <option value="20:00">8:00 PM</option>
      </select>
    </div>
  </div>

  <div class="form-group">
    <label for="guests" class="form-label">
      Number of Guests <span class="required">*</span>
    </label>
    <select id="guests" name="guests" class="form-select" required>
      <option value="">Select party size</option>
      <option value="2">2 Guests</option>
      <option value="3">3 Guests</option>
      <option value="4">4 Guests</option>
      <option value="5">5 Guests</option>
      <option value="6">6 Guests</option>
      <option value="7+">7+ Guests</option>
    </select>
  </div>

  <div class="form-group">
    <label for="name" class="form-label">
      Full Name <span class="required">*</span>
    </label>
    <input type="text" id="name" name="name" class="form-input" placeholder="John Doe" required />
  </div>

  <div class="form-group">
    <label for="email" class="form-label">
      Email <span class="required">*</span>
    </label>
    <input type="email" id="email" name="email" class="form-input" placeholder="john@example.com" required />
  </div>

  <div class="form-group">
    <label for="phone" class="form-label">
      Phone <span class="required">*</span>
    </label>
    <input type="tel" id="phone" name="phone" class="form-input" placeholder="(555) 123-4567" required />
  </div>

  <div class="form-group">
    <label for="requests" class="form-label">Special Requests</label>
    <textarea id="requests" name="requests" class="form-textarea" rows="3" placeholder="Any dietary restrictions or special occasions?"></textarea>
  </div>

  <div class="form-actions">
    <button type="button" class="button button-secondary">Cancel</button>
    <button type="submit" class="button button-primary">Complete Reservation</button>
  </div>
</form>
```

```css
.form-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: var(--spacing-20);
}

@media (max-width: 767px) {
  .form-grid {
    grid-template-columns: 1fr;
  }
}
```

---

### Contact Form

```html
<form class="form">
  <div class="form-group">
    <label for="name" class="form-label">Name</label>
    <input type="text" id="name" name="name" class="form-input" placeholder="Your name" />
  </div>

  <div class="form-group">
    <label for="email" class="form-label">Email</label>
    <input type="email" id="email" name="email" class="form-input" placeholder="your@email.com" />
  </div>

  <div class="form-group">
    <label for="subject" class="form-label">Subject</label>
    <select id="subject" name="subject" class="form-select">
      <option value="general">General Inquiry</option>
      <option value="catering">Catering</option>
      <option value="events">Private Events</option>
      <option value="feedback">Feedback</option>
    </select>
  </div>

  <div class="form-group">
    <label for="message" class="form-label">Message</label>
    <textarea id="message" name="message" class="form-textarea" rows="5" placeholder="How can we help?"></textarea>
  </div>

  <div class="form-actions">
    <button type="submit" class="button button-primary">Send Message</button>
  </div>
</form>
```
