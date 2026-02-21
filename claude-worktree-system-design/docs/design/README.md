# Piccolo Design System

## Overview

The **Piccolo Design System** is a comprehensive set of guidelines, components, and standards for creating consistent, accessible, and beautiful digital experiences for Piccolo Italian Restaurant.

**Version:** 1.0.0
**Last Updated:** February 21, 2026

---

## Getting Started

### Design Philosophy

Our design system is built on these core principles:

- **Elegance**: Refined aesthetics that reflect upscale dining
- **Clarity**: Clear visual hierarchy and intuitive navigation
- **Accessibility**: WCAG 2.1 AA compliant for all users
- **Consistency**: Reusable components and predictable patterns
- **Performance**: Fast-loading, optimized experiences

---

## Documentation Contents

| Document | Description |
|----------|-------------|
| [Overview](./01-overview.md) | Design system introduction and quick reference |
| [Colors](./02-colors.md) | Color palette, semantics, and accessibility |
| [Typography](./03-typography.md) | Font families, sizes, weights, and usage |
| [Spacing & Layout](./04-spacing.md) | 8px grid system, spacing scale, and layouts |
| [Components](./05-components.md) | Modals, alerts, badges, tabs, accordions, loaders |
| [Buttons & CTAs](./06-buttons.md) | Button variants, sizes, states, and usage |
| [Forms](./07-forms.md) | Input fields, validation, and form patterns |
| [Navigation](./08-navigation.md) | Header, footer, breadcrumbs, and pagination |
| [Cards & Content Blocks](./09-cards.md) | Card types, grids, and content patterns |
| [Icons & Imagery](./10-icons.md) | Icon library, image guidelines, and optimization |
| [Animations & Interactions](./11-animations.md) | Motion principles, transitions, and effects |
| [Responsive Design](./12-responsive.md) | Breakpoints, mobile-first approach, patterns |
| [Accessibility](./13-accessibility.md) | WCAG compliance, keyboard navigation, ARIA |

---

## Quick Reference

### Primary Colors

```css
--color-primary: #D4AF37;        /* Gold accent */
--color-text-primary: #333333;   /* Main text */
--color-bg-primary: #FFFFFF;     /* Background */
```

### Typography

```css
--font-family-base: 'Inter', sans-serif;
--font-size-base: 16px;
--font-weight-regular: 400;
--font-weight-bold: 700;
```

### Spacing

```css
--spacing-8: 8px;       /* Base unit */
--spacing-16: 16px;     /* Default */
--spacing-24: 24px;     /* Section padding */
--spacing-48: 48px;     /* Component spacing */
```

### Border Radius

```css
--radius-sm: 4px;       /* Buttons, inputs */
--radius-md: 8px;       /* Cards */
--radius-lg: 12px;      /* Modals */
```

### Shadows

```css
--shadow-sm: 0 1px 2px rgba(0,0,0,0.05);
--shadow-md: 0 2px 8px rgba(0,0,0,0.08);
--shadow-lg: 0 8px 24px rgba(0,0,0,0.12);
```

---

## Component Library

### Interactive Components

- [Buttons](./06-buttons.md) - Primary, secondary, tertiary, ghost, destructive
- [Forms](./07-forms.md) - Inputs, selects, checkboxes, radios, validation
- [Navigation](./08-navigation.md) - Header, footer, breadcrumbs, pagination
- [Modals](./05-components.md#modals) - Dialogs and overlays
- [Tabs](./05-components.md#tabs) - Tabbed content navigation
- [Accordions](./05-components.md#accordions) - Collapsible content

### Content Components

- [Cards](./09-cards.md) - Image cards, menu cards, event cards
- [Alerts](./05-components.md#alerts) - Success, warning, error, info
- [Badges](./05-components.md#badges) - Status tags and labels
- [Loaders](./05-components.md#loaders) - Spinners and skeleton screens

---

## Design Tokens

### Color Tokens

#### Primary & Brand
- Primary Gold: `#D4AF37`
- Primary Hover: `#C9A630`
- Primary Active: `#B89528`

#### Neutral
- Text Primary: `#333333`
- Text Secondary: `#666666`
- Text Muted: `#999999`
- Background Primary: `#FFFFFF`
- Background Secondary: `#F8F8F8`

#### Semantic
- Success: `#2E7D32`
- Warning: `#F57C00`
- Error: `#D32F2F`
- Info: `#1976D2`

---

### Typography Tokens

#### Font Families
```css
font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
```

#### Font Sizes
- Display/H1: 48px
- H2: 36px
- H3: 28px
- H4: 24px
- H5: 20px
- H6: 18px
- Body: 16px
- Small: 14px
- XSmall: 12px

#### Font Weights
- Regular: 400
- Medium: 500
- Semibold: 600
- Bold: 700

---

### Spacing Tokens

#### Scale (8px grid)
- 4px: `var(--spacing-4)`
- 8px: `var(--spacing-8)`
- 12px: `var(--spacing-12)`
- 16px: `var(--spacing-16)`
- 20px: `var(--spacing-20)`
- 24px: `var(--spacing-24)`
- 32px: `var(--spacing-32)`
- 40px: `var(--spacing-40)`
- 48px: `var(--spacing-48)`
- 64px: `var(--spacing-64)`
- 80px: `var(--spacing-80)`
- 96px: `var(--spacing-96)`
- 120px: `var(--spacing-120)`

---

### Breakpoint Tokens

```css
--breakpoint-xs: 0px;
--breakpoint-sm: 640px;
--breakpoint-md: 768px;
--breakpoint-lg: 1024px;
--breakpoint-xl: 1280px;
--breakpoint-2xl: 1536px;
```

---

## Usage Guidelines

### Implementing Components

1. **Use the CSS variables** - Reference design tokens instead of hardcoding values
2. **Follow the patterns** - Use documented component structures
3. **Test accessibility** - Ensure keyboard navigation and screen reader support
4. **Check responsiveness** - Test on mobile, tablet, and desktop
5. **Validate with tools** - Use axe DevTools, Lighthouse, etc.

### Customization

When customizing components:
1. Check if a variant already exists
2. Follow established patterns
3. Update documentation
4. Test thoroughly
5. Get design review approval

---

## Browser Support

| Browser | Minimum Version |
|---------|-----------------|
| Chrome | Latest 2 versions |
| Firefox | Latest 2 versions |
| Safari | Latest 2 versions |
| Edge | Latest 2 versions |
| iOS Safari | iOS 14+ |
| Android Chrome | Android 10+ |

---

## Accessibility Standards

All components meet:
- **WCAG 2.1 Level AA** compliance
- Keyboard navigation support
- Screen reader compatibility
- Color contrast requirements
- Focus management
- Semantic HTML

---

## Changelog

### Version 1.0.0 (2026-02-21)
- Initial design system release
- Complete color, typography, and spacing documentation
- Core component library (buttons, forms, cards, navigation)
- Accessibility guidelines and patterns
- Responsive design breakpoints and utilities
- Animation and interaction patterns

---

## Contributing

To suggest changes or additions to the design system:

1. Check existing documentation first
2. Create an issue describing the change
3. Discuss with the design team
4. Implement with proper documentation
5. Submit for review

---

## Resources

### External References
- [WCAG 2.1 Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)
- [MDN Web Docs](https://developer.mozilla.org/)
- [WebAIM](https://webaim.org/)

### Design Tools
- Figma Design File
- Storybook Component Library
- Accessibility Testing Tools

---

## Support

For questions or issues with the design system:
- Contact: design@piccolo.com
- Slack: #design-system
- Issue Tracker: GitHub Issues

---

## License

© 2024 Piccolo Restaurant. All rights reserved.

Internal use only. Do not distribute outside the organization.
