# Component Patterns Reference

Concrete examples of how components look and behave in the 2017–2019 classic web style. Use these as your baseline — adapt to whatever technology the project uses, but preserve the aesthetic.

## Design Tokens

Use these as your starting point. Define them as CSS custom properties, Tailwind config, or whatever the tech stack uses.

```
Colors:
  primary:        #1976d2 (or any confident, saturated brand color)
  primary-dark:   #1565c0
  primary-light:  #e3f2fd
  text:           #212121
  text-secondary: #757575
  bg:             #fafafa
  bg-white:       #ffffff
  border:         #e0e0e0
  divider:        #eeeeee
  success:        #4caf50
  warning:        #ff9800
  danger:         #f44336
  info:           #2196f3

Spacing (8px scale):
  xs: 4px    sm: 8px    md: 16px    lg: 24px    xl: 32px    2xl: 48px

Typography:
  font-family:  -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif
  base size:    14px (apps/dashboards) or 16px (content pages)
  line-height:  1.5
  h1: 2rem     h2: 1.5rem    h3: 1.17rem

Radius:
  default: 3px (use this ONE value everywhere)

Shadows (elevation):
  z1 (cards):     0 1px 3px rgba(0,0,0,0.12), 0 1px 2px rgba(0,0,0,0.08)
  z2 (hover):     0 3px 6px rgba(0,0,0,0.15), 0 2px 4px rgba(0,0,0,0.10)
  z3 (dropdown):  0 2px 8px rgba(0,0,0,0.18)
  z4 (modal):     0 8px 17px rgba(0,0,0,0.20)

Transitions:
  default: 150ms ease
  properties: background-color, box-shadow, color, border-color (ONLY these)
```

## Components

### Card
The workhorse. White background, resting shadow, optional header/image, content body, optional action footer.

```css
/* Vanilla CSS */
.card {
  background: #fff;
  border-radius: 3px;
  box-shadow: 0 1px 3px rgba(0,0,0,0.12), 0 1px 2px rgba(0,0,0,0.08);
  overflow: hidden;
}
.card:hover {
  box-shadow: 0 3px 6px rgba(0,0,0,0.15), 0 2px 4px rgba(0,0,0,0.10);
  transition: box-shadow 150ms ease;
}
.card-header {
  padding: 16px;
  border-bottom: 1px solid #e0e0e0;
  font-weight: 600;
}
.card-body { padding: 16px; }
.card-footer {
  padding: 12px 16px;
  border-top: 1px solid #e0e0e0;
}
```

```jsx
/* React + Tailwind */
<div className="bg-white rounded-sm shadow hover:shadow-md transition-shadow duration-150">
  <div className="px-4 py-3 border-b border-gray-200 font-semibold">Title</div>
  <div className="p-4">Content</div>
  <div className="px-4 py-3 border-t border-gray-200">Actions</div>
</div>
```

### Button
Solid background, white text, small radius. Variants through color only.

```css
.btn {
  display: inline-block;
  padding: 8px 16px;
  font-size: 14px;
  font-weight: 500;
  color: #fff;
  background-color: #1976d2;
  border: 1px solid #1976d2;
  border-radius: 3px;
  cursor: pointer;
  transition: background-color 150ms ease;
  text-decoration: none;
}
.btn:hover { background-color: #1565c0; }
.btn:focus { outline: 2px solid #90caf9; outline-offset: 2px; }

/* Variants */
.btn-secondary { background: #fff; color: #212121; border-color: #e0e0e0; }
.btn-secondary:hover { background: #f5f5f5; }
.btn-danger { background: #f44336; border-color: #f44336; }
.btn-danger:hover { background: #d32f2f; }
.btn-sm { padding: 4px 10px; font-size: 13px; }
```

```jsx
/* React + Tailwind */
<button className="px-4 py-2 text-sm font-medium text-white bg-blue-600 border border-blue-600 rounded-sm hover:bg-blue-700 transition-colors duration-150">
  Save Changes
</button>
<button className="px-4 py-2 text-sm font-medium text-gray-700 bg-white border border-gray-300 rounded-sm hover:bg-gray-50 transition-colors duration-150">
  Cancel
</button>
```

### Navbar
Solid background, logo left, links right, subtle shadow.

```css
.navbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 24px;
  height: 56px;
  background: #1976d2; /* or #fff for light navbar */
  color: #fff;
  box-shadow: 0 1px 3px rgba(0,0,0,0.12);
}
.navbar-brand { font-weight: 600; font-size: 18px; }
.navbar-links { display: flex; gap: 24px; }
.navbar-links a {
  color: rgba(255,255,255,0.85);
  text-decoration: none;
  font-size: 14px;
  transition: color 150ms ease;
}
.navbar-links a:hover { color: #fff; }
.navbar-links a.active { color: #fff; font-weight: 600; }
```

### Table
Real `<table>` with borders, alternating rows, bold headers.

```css
.table {
  width: 100%;
  border-collapse: collapse;
  font-size: 14px;
}
.table th {
  text-align: left;
  padding: 12px 16px;
  font-weight: 600;
  color: #757575;
  font-size: 12px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  border-bottom: 2px solid #e0e0e0;
  background: #fafafa;
}
.table td {
  padding: 12px 16px;
  border-bottom: 1px solid #eeeeee;
}
.table tr:hover { background-color: #f5f5f5; }
```

### Form Inputs
Bordered rectangles, clear labels above, focus = border color + subtle ring.

```css
.form-group { margin-bottom: 16px; }
.form-label {
  display: block;
  margin-bottom: 4px;
  font-size: 14px;
  font-weight: 500;
  color: #212121;
}
.form-input {
  display: block;
  width: 100%;
  padding: 8px 12px;
  font-size: 14px;
  border: 1px solid #e0e0e0;
  border-radius: 3px;
  background: #fff;
  transition: border-color 150ms ease, box-shadow 150ms ease;
}
.form-input:focus {
  outline: none;
  border-color: #1976d2;
  box-shadow: 0 0 0 2px #e3f2fd;
}
```

### Tabs
Bottom-border active indicator, simple text links.

```css
.tabs {
  display: flex;
  border-bottom: 1px solid #e0e0e0;
}
.tab {
  padding: 12px 16px;
  font-size: 14px;
  color: #757575;
  text-decoration: none;
  border-bottom: 2px solid transparent;
  transition: color 150ms ease;
  cursor: pointer;
}
.tab:hover { color: #212121; }
.tab.active {
  color: #1976d2;
  border-bottom-color: #1976d2;
  font-weight: 500;
}
```

### Badge
Small, inline, rectangular. Never pill-shaped.

```css
.badge {
  display: inline-block;
  padding: 2px 8px;
  font-size: 12px;
  font-weight: 500;
  color: #fff;
  background: #1976d2;
  border-radius: 3px;
}
.badge-success { background: #4caf50; }
.badge-danger { background: #f44336; }
.badge-warning { background: #ff9800; }
.badge-secondary { background: #757575; }
```

### Modal
Centered, shadow-elevated card over semi-transparent backdrop.

```css
.modal-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}
.modal {
  background: #fff;
  border-radius: 3px;
  box-shadow: 0 8px 17px rgba(0,0,0,0.20);
  width: 100%;
  max-width: 500px;
  max-height: 80vh;
  overflow-y: auto;
}
.modal-header {
  padding: 16px 24px;
  border-bottom: 1px solid #e0e0e0;
  font-size: 18px;
  font-weight: 600;
}
.modal-body { padding: 24px; }
.modal-footer {
  padding: 12px 24px;
  border-top: 1px solid #e0e0e0;
  display: flex;
  justify-content: flex-end;
  gap: 8px;
}
```

### Sidebar Navigation
For dashboards. Bordered right, active item highlighted with primary color.

```css
.sidebar {
  width: 240px;
  background: #fff;
  border-right: 1px solid #e0e0e0;
  padding: 16px 0;
  height: 100%;
}
.sidebar-item {
  display: block;
  padding: 8px 24px;
  font-size: 14px;
  color: #757575;
  text-decoration: none;
  transition: background-color 150ms ease, color 150ms ease;
}
.sidebar-item:hover {
  background: #f5f5f5;
  color: #212121;
}
.sidebar-item.active {
  color: #1976d2;
  background: #e3f2fd;
  border-right: 3px solid #1976d2;
  font-weight: 500;
}
```

### Footer
Dark background, light text, organized in columns.

```css
.footer {
  background: #263238;
  color: rgba(255,255,255,0.7);
  padding: 48px 24px 24px;
  font-size: 14px;
}
.footer a {
  color: rgba(255,255,255,0.85);
  text-decoration: none;
}
.footer a:hover { color: #fff; }
.footer-bottom {
  margin-top: 32px;
  padding-top: 16px;
  border-top: 1px solid rgba(255,255,255,0.12);
  font-size: 13px;
}
```

## Page Layout Patterns

### Dashboard
```
┌─────────────────────────────────────────────────┐
│  Navbar (primary bg, logo left, user menu right) │
├──────────┬──────────────────────────────────────┤
│ Sidebar  │  Content area                        │
│ nav      │  ┌─────────┐ ┌─────────┐ ┌────────┐│
│ items    │  │ Stat     │ │ Stat    │ │ Stat   ││
│          │  │ Card     │ │ Card    │ │ Card   ││
│          │  └─────────┘ └─────────┘ └────────┘│
│          │  ┌──────────────────────────────────┐│
│          │  │ Data Table                       ││
│          │  │ with sortable columns            ││
│          │  └──────────────────────────────────┘│
└──────────┴──────────────────────────────────────┘
```

### Content/Landing Page
```
┌──────────────────────────────────────────────────┐
│  Navbar (white bg, logo left, links right)        │
├──────────────────────────────────────────────────┤
│  Hero: heading + subtitle + CTA button           │
│  (centered, on light gray bg, NO parallax)        │
├──────────────────────────────────────────────────┤
│  Feature cards in a row of 3                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐       │
│  │ Icon     │  │ Icon     │  │ Icon     │       │
│  │ Title    │  │ Title    │  │ Title    │       │
│  │ Desc     │  │ Desc     │  │ Desc     │       │
│  └──────────┘  └──────────┘  └──────────┘       │
├──────────────────────────────────────────────────┤
│  Footer (dark bg, columns of links)               │
└──────────────────────────────────────────────────┘
```

### Settings / Admin Page
```
┌──────────────────────────────────────────────────┐
│  Navbar                                           │
├──────────────────────────────────────────────────┤
│  Breadcrumbs: Home > Settings > Profile           │
├──────────────────────────────────────────────────┤
│  ┌─ Tabs ─────────────────────────────────┐      │
│  │ Profile | Security | Notifications      │      │
│  ├─────────────────────────────────────────┤      │
│  │  Card with form                         │      │
│  │  Label: [  Input field  ]               │      │
│  │  Label: [  Input field  ]               │      │
│  │  Label: [  Textarea     ]               │      │
│  │                      [ Cancel ] [ Save ] │      │
│  └─────────────────────────────────────────┘      │
└──────────────────────────────────────────────────┘
```
