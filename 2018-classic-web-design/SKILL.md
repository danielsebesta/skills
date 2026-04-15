---
name: 2018-classic-web-design
description: Create beautiful, simple, component-driven web interfaces with the soul of 2017–2019 web design (Bootstrap, Bulma, MaterializeCSS era). Use this skill when the user wants clean, elegant, thoughtful UIs — or expresses dislike for modern over-designed trends like glassmorphism, bouncy hover animations, gradient chaos, or pill badges. Triggers on "simple design", "classic web", "clean UI", "no bloat", "flat design", "component-based", "Bootstrap/Bulma/Materialize vibes", "no fancy animations", "functional design", or any sentiment preferring clarity and simplicity over visual experimentation. Works with any technology (React, Vue, Tailwind, vanilla CSS, shadcn/ui) — the constraint is aesthetic, not technological.
license: MIT
---

# Classic Web Design (2017–2019 Era)

This skill produces beautiful, simple, component-driven web interfaces that capture the soul of the 2017–2019 CSS framework era — Bootstrap 4, Bulma, MaterializeCSS. Apps that looked great because every component was thoughtfully designed, every interaction was predictable, and nothing existed just for show.

**Use any technology you want** — React, Vue, Tailwind, shadcn/ui, vanilla CSS, whatever fits the task. The constraint is purely aesthetic. You must make it look and feel like this era, regardless of the tools.

Before writing any code, read `references/component-patterns.md` for concrete examples of how components should look and behave in this style.

## The Soul of This Era

Internalize what made 2017–2019 web design work:

- **Component thinking**: Cards, navbars, buttons, tables, modals, tabs, breadcrumbs — everything is a clear, reusable building block with defined boundaries. The page is a composition of these blocks.
- **Beauty through simplicity**: A white card with a subtle elevation shadow, a clear title, clean body text, and a single action link — that IS beautiful. It doesn't need a gradient mesh or a scroll-triggered reveal to be good.
- **Predictability as UX**: Users never wonder "what does this do?" or "where am I?". Navigation is obvious. Hierarchy is clear. Interactive elements look interactive. Everything is where you'd expect it.
- **Accessibility as design**: High contrast, readable sizes, semantic HTML, proper focus states. These weren't afterthoughts — they were core to the aesthetic.

**CRITICAL**: This is NOT about making something boring or ugly. It's about a DIFFERENT kind of beauty — beauty through thoughtfulness, clarity, and restraint. A well-structured dashboard with clean cards, readable data, and intuitive navigation is genuinely beautiful. The goal is "I immediately understand this and it feels good to use."

## Design Principles

### Color
Solid, purposeful colors. ONE primary brand color used consistently, supported by neutral grays and standard semantic colors (red/green/yellow/blue for danger/success/warning/info). The palette feels warm — `#fafafa` backgrounds, not sterile pure white everywhere. Color communicates meaning, never decoration.

### Typography
Clean, readable sans-serifs. System font stacks are ideal — they're what Bootstrap and Bulma used. Build hierarchy through size and weight, not through multiple decorative font families. Body text at 14–16px with generous line-height (1.5+). The content is the star, not the typeface.

### Shadows & Elevation
Shadows are encouraged — they show depth and layering, like Material Design's z-depth system. Cards have a resting shadow. Hover lifts the shadow slightly. Dropdowns and modals have stronger shadows. But shadows are always subtle and functional — never colored, never massive, never layered for decoration.

### Shapes
Moderate, consistent border-radius everywhere — 2px to 4px. Enough to feel friendly, not enough to feel trendy. Pick one value and use it on everything (buttons, cards, inputs, badges). Borders (`1px solid`) are a primary structural tool for defining sections and separating content.

### Hover & Interaction
Simple, immediate feedback: background color darkens, shadow lifts, text color shifts. All transitions under 200ms. That's the full vocabulary. No `scale()`, no `translateY()`, no bounce, no pulse. The interaction says "yes, this is clickable" — nothing more.

### Layout
Grid-based, logical, predictable. Think 12-column grid mentality — cards in rows of 2/3/4, sidebar + main for dashboards, centered max-width container for content pages. Consistent spacing on an 8px scale (8, 16, 24, 32px). Content density is good — don't waste space with excessive whitespace.

### Animation
Practically none. Content appears immediately, fully rendered. No page-load reveals, no staggered entrances, no scroll-triggered anything. The only motion is hover feedback (color/shadow transitions, max 200ms). The interface is fast because there's nothing between the user and the content.

## What to AVOID

These are the hallmarks of modern (2023–2026) over-design that this skill rejects:

- **Gradient backgrounds** on buttons, cards, or page sections (`linear-gradient`, `radial-gradient`)
- **Glassmorphism** (`backdrop-filter: blur()`, frosted glass effects)
- **Pill shapes** on buttons and badges (`border-radius: 50px/9999px/50%`)
- **Bouncy/zoomy hovers** (`transform: scale(1.05)`, `translateY(-4px)`)
- **Entrance animations** (`@keyframes fadeInUp`, staggered reveals, scroll-triggered motion)
- **Noise textures, grain overlays, gradient meshes** as background decoration
- **Asymmetric/artistic layouts** — diagonal splits, overlapping elements, broken grids
- **Unicode emoji** as UI elements
- **Dark mode as default** — this era was light-themed
- **Giant hero sections** with parallax and full-bleed imagery
- **Overly stylized fonts** — no display typefaces, no Google Fonts vanity picks

## Reference Aesthetic

Your north stars:
- **MaterializeCSS** — cards with clean elevation, warm color palette, component-first
- **Bootstrap 4** — the grid, button variants, tables, navbars, forms
- **Bulma** — friendly flat components, clean spacing, approachable feel
- **GitHub (2017–2019)** — bordered panels, data-dense layouts, clear navigation
- **DigitalOcean old control panel** — blue primary, white cards, dashboard simplicity
- **Gitea / Gogs** — utilitarian but clean admin interfaces
- **Netlify early dashboard** — straightforward deployment management UI
- **Stripe old dashboard** — clean data tables, clear hierarchy

The common thread: component-driven, predictable, light-themed, shadow-for-depth, color-for-meaning, zero decoration.

## Final Checklist

Before finishing any implementation, verify:
1. Every element earns its place — nothing decorative, nothing "just for show"
2. Consistent radius, shadow, and spacing everywhere — predictability IS the system
3. Content first — data, text, and actions are what matter; the UI is the frame
4. Accessible — sufficient contrast, keyboard navigable, semantic HTML, readable sizes
5. Immediately understandable — a new user knows exactly what everything does on first glance
