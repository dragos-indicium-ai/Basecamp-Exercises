---
name: saas-redesign
description: Redesign a Vue 3 application's UI into a modern SaaS-style interface with vertical sidebar navigation, consistent spacing, and professional polish. Use when asked to modernize or redesign the frontend layout.
allowed-tools: [Read, Edit, Write, Bash, Agent, TaskCreate, TaskUpdate]
---

# SaaS UI Redesign

Transform the current Vue 3 application from a top-nav layout into a modern SaaS-style interface with a vertical sidebar, polished typography, consistent spacing, and a professional design system.

## Target: $ARGUMENTS

If no argument is provided, redesign the entire application layout.

## Design Principles

1. **Vertical sidebar navigation** — Fixed left sidebar (240-280px wide, collapsible) with icon + label nav items, active state indicator, and app branding at top
2. **Content area** — Full remaining width with a subtle top header bar (breadcrumb, user avatar, search) and padded main content zone
3. **Consistent spacing** — 8px grid system: padding/margins in multiples of 8 (8, 16, 24, 32, 48)
4. **Professional color palette** — Neutral base (slate/gray), single brand accent color, semantic status colors
5. **Typography hierarchy** — Clear heading sizes (24/20/16/14px), consistent font-weight usage (400/500/600/700)
6. **Depth and separation** — Use subtle borders or elevation (box-shadow) to separate sidebar, header, cards
7. **Responsive** — Sidebar collapses to icons-only on tablet, hidden behind hamburger on mobile

## Design Tokens (CSS Custom Properties)

```css
:root {
  /* Spacing */
  --space-xs: 4px;
  --space-sm: 8px;
  --space-md: 16px;
  --space-lg: 24px;
  --space-xl: 32px;
  --space-2xl: 48px;

  /* Sidebar */
  --sidebar-width: 260px;
  --sidebar-collapsed-width: 64px;
  --sidebar-bg: #0f172a;
  --sidebar-text: #cbd5e1;
  --sidebar-text-active: #ffffff;
  --sidebar-accent: #3b82f6;
  --sidebar-hover-bg: #1e293b;

  /* Surface */
  --surface-bg: #f8fafc;
  --surface-card: #ffffff;
  --surface-border: #e2e8f0;

  /* Text */
  --text-primary: #0f172a;
  --text-secondary: #475569;
  --text-muted: #94a3b8;

  /* Brand */
  --brand-primary: #3b82f6;
  --brand-primary-hover: #2563eb;

  /* Status */
  --status-success: #10b981;
  --status-warning: #f59e0b;
  --status-danger: #ef4444;
  --status-info: #3b82f6;

  /* Radius */
  --radius-sm: 6px;
  --radius-md: 8px;
  --radius-lg: 12px;

  /* Shadow */
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
  --shadow-md: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
  --shadow-lg: 0 10px 15px -3px rgba(0, 0, 0, 0.1);

  /* Transitions */
  --transition-fast: 150ms ease;
  --transition-normal: 250ms ease;
}
```

## Layout Structure

The target layout (in App.vue or a layout wrapper):

```
┌──────────────────────────────────────────────────────┐
│ ┌──────────┐ ┌─────────────────────────────────────┐ │
│ │          │ │  Header (breadcrumb, search, avatar) │ │
│ │  Sidebar │ ├─────────────────────────────────────┤ │
│ │          │ │                                     │ │
│ │  • Nav   │ │         Main Content Area           │ │
│ │  • Nav   │ │         (router-view)               │ │
│ │  • Nav   │ │                                     │ │
│ │          │ │                                     │ │
│ │          │ │                                     │ │
│ └──────────┘ └─────────────────────────────────────┘ │
└──────────────────────────────────────────────────────┘
```

## Execution Plan

### Phase 1: Audit & Plan

1. Read and understand the current layout structure:
   - `App.vue` — current top-nav and layout wrapper
   - `router/index.js` — navigation routes
   - All views in `src/views/` — page components
   - Current CSS/styling approach (scoped vs global, variables, etc.)
2. Inventory all navigation items and their icons/routes
3. Identify shared layout elements (filters bar, page headers, cards)

### Phase 2: Create Layout Components

Create or refactor these components:

1. **`AppSidebar.vue`** — Vertical nav sidebar
   - App logo/brand at top
   - Navigation items with icons (use inline SVG or a lightweight icon approach)
   - Active route indicator (left border accent or background highlight)
   - Collapse toggle button at bottom
   - User info/avatar section at bottom
2. **`AppHeader.vue`** — Slim top header for the content area
   - Page title / breadcrumb (derived from route meta)
   - Global search (optional)
   - Notification bell + user avatar dropdown
3. **`AppLayout.vue`** (or refactor App.vue directly)
   - CSS Grid or Flexbox: sidebar fixed, content scrollable
   - Sidebar state management (expanded/collapsed)

### Phase 3: Apply Design Tokens

1. Define CSS custom properties at `:root` level in App.vue or a dedicated `variables.css`
2. Update all views and components to use the token system
3. Ensure consistent card styling: white background, border-radius, subtle shadow, proper padding
4. Standardize page layout: page title → filters/actions bar → content grid

### Phase 4: Polish Existing Views

For each view/page:
1. Wrap content sections in properly-spaced card containers
2. Apply consistent heading hierarchy
3. Ensure data tables, charts, and stat cards follow the design system
4. Remove any hardcoded colors/spacing — replace with tokens
5. Add hover/focus states to interactive elements

### Phase 5: Responsive Behavior

1. Tablet (768-1024px): Sidebar collapses to icon-only (64px width)
2. Mobile (<768px): Sidebar hidden, hamburger menu in header to toggle overlay sidebar
3. Content reflows: grid columns reduce, cards stack

### Phase 6: Verify

1. Start the dev server and visually inspect in browser via Playwright
2. Check all routes render correctly with new layout
3. Verify filters still work
4. Test sidebar collapse/expand
5. Test mobile responsive behavior

## Sidebar Navigation Pattern

```vue
<nav class="sidebar-nav">
  <router-link
    v-for="item in navItems"
    :key="item.route"
    :to="item.route"
    class="nav-item"
    :class="{ active: isActive(item.route) }"
  >
    <span class="nav-icon" v-html="item.icon"></span>
    <span class="nav-label" v-show="!collapsed">{{ item.label }}</span>
  </router-link>
</nav>
```

## Card Component Pattern

```vue
<div class="card">
  <div class="card-header">
    <h3 class="card-title">{{ title }}</h3>
    <div class="card-actions"><slot name="actions" /></div>
  </div>
  <div class="card-body">
    <slot />
  </div>
</div>
```

## Key Constraints

- Keep Vue 3 Composition API + `<script setup>` pattern
- Do NOT introduce new dependencies (no Tailwind, no icon libraries) unless explicitly approved — use inline SVGs and CSS custom properties
- Preserve all existing functionality — filters, data flow, routing, API calls
- Do not change the backend or API layer
- Maintain the existing color semantics from CLAUDE.md (slate/gray base, green/blue/yellow/red status)
- No emojis in the UI

## Quality Checklist

Before reporting done:
- [ ] Sidebar renders with all nav items and correct active state
- [ ] Sidebar collapses/expands with smooth transition
- [ ] All pages render within the new layout without overflow issues
- [ ] Design tokens are applied consistently (no hardcoded colors/spacing)
- [ ] Cards have uniform styling (radius, shadow, padding)
- [ ] Typography hierarchy is clear and consistent
- [ ] Responsive: works at desktop, tablet, mobile widths
- [ ] All existing filters and data features still function
- [ ] No console errors, no broken routes
