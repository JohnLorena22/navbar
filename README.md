# Boilerplate — Navbar Layout

A plain HTML/CSS/JS starting point with a responsive top navbar (dropdown +
mobile menu) and a linked footer. No build step — open `index.html` and go.

## Folder structure

```
project/
├── index.html                 # Page shell: mounts navbar/footer + your content
├── README.md
├── assets/
│   └── favicon.svg
└── src/
    ├── css/
    │   ├── variables.css      # Design tokens: color, type, spacing (edit this first)
    │   ├── base.css           # Reset + global element styles
    │   ├── layout.css         # Page stack + generic content primitives (.section, .card, .btn)
    │   └── components/
    │       ├── navbar.css
    │       └── footer.css
    └── js/
        ├── main.js            # Entry point: mounts components, runs init()
        └── components/
            ├── navbar.js       # renderNavbar() + initNavbar() — links, dropdown, mobile toggle
            └── footer.js       # renderFooter() — link columns, socials
```

## Running it

```bash
python3 -m http.server 8080
# or
npx serve .
```

Then open `http://localhost:8080`. Double-clicking `index.html` also works
since markup is injected via JS, not `fetch()`.

## Customizing

- **Colors / fonts / spacing** → `src/css/variables.css`.
- **Nav links** → edit `NAV_LINKS` at the top of `src/js/components/navbar.js`.
  Give a link a `children` array to turn it into a dropdown automatically.
- **Footer columns** → edit `FOOTER_COLUMNS` in `src/js/components/footer.js`.
- **Page content** → replace the `<main>` sections in `index.html`.
  `.section`, `.card-grid` / `.card`, and `.btn--primary` / `.btn--ghost` in
  `layout.css` are reusable primitives.

## Behavior included

- Navbar collapses into a mobile menu below 860px (hamburger toggle).
- Dropdown menu (click-based, so it works on touch) with outside-click and
  Escape-to-close.
- Active link state (`.is-active`) and sticky positioning.
- Keyboard focus states, semantic landmarks (`nav`, `main`, `footer`).

## Related

A sidebar-based app-shell version of this boilerplate (header + collapsible
sidebar + footer) is also available if you need an admin/dashboard layout
instead of a marketing-site navbar.
