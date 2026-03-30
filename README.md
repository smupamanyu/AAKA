# aaka

> *aaka* — a word for drawing

A lightweight, browser-based visual architecture diagram editor. No install, no sign-up, no server. Just open `index.html`.

## Features

- **19 component types** — Server, Container, Function, Microservice, Database, Cache, Queue, Kafka, Load Balancer, API Gateway, CDN, Firewall, User, Browser, Mobile, External, Group, Box, Note, Actor
- **Drag & drop** components from the palette onto the infinite canvas
- **Connect** nodes by dragging from port dots, with smart bezier routing
- **Edit labels** by double-clicking any node or edge
- **Resize** nodes by dragging corner handles
- **Properties panel** — label, description, color, size, edge style
- **Description bubbles** — hover a node to reveal the ⓘ badge; click for a floating info card
- **Save / Open** — exports as `.aaka` (JSON) and reloads fully editable
- **Export PNG** — 2× resolution, respects current theme
- **Light & Dark mode** — warm beige light theme, dark default
- **Undo / Redo** — 80-step history
- **Snap to grid**, keyboard shortcuts, context menu, fit-to-view

## Keyboard Shortcuts

| Action | Key |
|---|---|
| Select | `V` |
| Connect | `C` |
| Text / Note | `T` |
| Pan | `H` or `Space + drag` |
| Delete | `Del` |
| Duplicate | `Ctrl+D` |
| Undo / Redo | `Ctrl+Z` / `Ctrl+Y` |
| Select all | `Ctrl+A` |
| Fit view | `Ctrl+0` |
| Save `.aaka` | `Ctrl+S` |
| Toggle grid | `G` |
| Toggle theme | `L` |
| Properties | `E` |
| Shortcuts help | `?` |

## Usage

Open `index.html` in any modern browser — or deploy to GitHub Pages, Netlify, or Vercel with zero configuration.

## Deploy to GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages → Source → Deploy from branch → `main` / `root`**
3. Your editor will be live at `https://<username>.github.io/<repo>/`
