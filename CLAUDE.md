# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Turkish-language, UI/UX-only website for **Karamürsel Tamirci** — an electrical & electronics repair shop in Karamürsel, Kocaeli. No backend, no build step, no dependencies. Everything is a single `index.html` with inline `<style>` and `<script>`.

## Running

Open `index.html` directly in a browser. No server required. If a live-reload server is needed: `npx serve .` or `python -m http.server 8080`.

## Architecture

All code is in `index.html`. Reading order: CSS custom properties → layout rules → JS at the bottom.

**Sidebar** — `position: fixed; width: var(--sw); transform: translateX(calc(-1 * var(--sw)))`. Toggle by adding/removing `.open`. The pull-tab (`#tab`) is `position: absolute; right: -38px` on the sidebar, so it protrudes into the viewport even when collapsed. Overlay (`#overlay`) dims the page and closes the sidebar on click.

**Carousel** — A flex `.track` whose `transform: translateX(-${cur * 100}%)` drives all navigation. Three slides in order:
1. **Konum** — Google Maps `<iframe>` pointed at the real shop (place ID `0x14cb17810bc0e27d:0x38c895602d4ed2e9`, coords `40.692845, 29.612398`).
2. **Hakkımızda** — About copy, service tags.
3. **İletişim** — Phone with `.call-btn` (`<a href="tel:05353523119">`), working hours. No email.

Controls: prev/next buttons, dot indicators (`.dot` / `.dot.on`), `ArrowLeft`/`ArrowRight` keyboard, touch swipe (50 px threshold).

**Status badge** — `.status.open` / `.status.closed` on a single `<div>`. To change state: swap the class and change the inner text span (`Açık` ↔ `Kapalı`). The pulsing green glow is a CSS `@keyframes pulse` animation on `.status.open .s-dot`.

**Circuit-grid background** — `body::before` with two perpendicular `linear-gradient` lines tiled at `48px 48px`.

## Design tokens (`:root`)

| Token | Value | Role |
|---|---|---|
| `--bg` | `#0d1117` | page background |
| `--accent` | `#f5b800` | amber highlights, call button |
| `--green` | `#00e676` | open-status glow |
| `--red` | `#ff5252` | closed-status |
| `--sw` | `280px` | sidebar width |

## Fonts (Google Fonts)

- **Orbitron** — headings, eyebrows (`// label` style), badges
- **Exo 2** — all body copy and UI buttons
