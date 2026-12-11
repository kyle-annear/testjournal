# Daybook: Journal & Todos

A notes-style journal and todo app built with vanilla JavaScript and [Vite](https://vite.dev).
It has light and dark themes and a responsive layout (desktop, tablet, phone).

## Getting started

```sh
npm install
npm run dev       # dev server at http://localhost:5173
npm run build     # production build in dist/
npm run preview   # serve the production build
```

Data is saved in the browser's `localStorage`.

## Structure

```
index.html              root element; inline script sets the theme before first paint
src/
  main.js               loads font + styles, builds the shell, registers routes
  shell.js              sidebar (New button, nav, counts, recent entries, theme toggle),
                        mobile top bar + drawer
  styles.css            design tokens (type, spacing, colours for both themes) and all components
  lib/
    router.js           hash router: mounts one view into #outlet, highlights the active link
    store.js            createCollection(): localStorage-backed list with subscribe(); date helpers
    data.js             the shared `entries` and `todos` collections
    theme.js            light/dark toggle, saved choice, follows the OS until you pick one
    toast.js            app-wide notice with an Undo action
    icons.js            inline SVG icon set
    dom.js              h(): a small helper for creating elements
  views/
    journal.js          entry list (grouped by month, search, sort) + editor that saves as you type
    todos.js            tasks with priority and due date, grouped by due date,
                        filters (status, due, priority, search), inline edit, undo
```

## Layout breakpoints

- **≥ 1180px**: sidebar, list and editor at full width
- **861–1180px**: narrower sidebar and list
- **≤ 860px**: sidebar becomes a slide-out drawer; the journal shows the list or the editor, one at a time
- **≤ 560px**: phone layout with full-width controls and sideways-scrolling filter chips

## Adding a section

1. Create `src/views/thing.js` exporting `function ThingView(root) { ... }`. It can return a cleanup function. Listen for the `app:new` window event to handle the sidebar's New button.
2. Register it in `src/main.js`: `"/thing": { view: ThingView, title: "Thing", newLabel: "New thing" }`.
3. Add a nav link in `src/shell.js` with `href="#/thing"` and `data-route="/thing"`.
