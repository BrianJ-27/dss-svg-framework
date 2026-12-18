# Interactive SVG Framework Module

An interactive diagram for a French-language safety consulting landing page. Visitors click a segment of a circular SVG framework, and the matching section's title and description animate into view. It's built with **inline SVG, CSS keyframe animation and vanilla JavaScript**, with no libraries.

**[View the live demo →](https://dss-svg-framework.netlify.app/)**

![The circular SVG framework next to its content panel](screenshots/interactive-svg.png)

---

## Overview

The client's safety methodology is a circular framework with six parts: two outer arcs (governance and roadmap, and turning intention into impact) around four inner quadrants. A static graphic can show the cycle but can't explain each stage without a wall of text. This module turns the diagram into the navigation:

- Each of the six SVG segments is clickable.
- The chosen segment keeps its brand color, and the others fade to grey, so it's clear what's selected.
- The content panel beside the diagram swaps to that part's heading and description with a slide-and-fade animation.
- Clicking anywhere outside the diagram resets it to the first part.

The repo also includes `LP_2.html`, a full **Bootstrap 5** landing page ("Culture et Performance SÉCURITÉ") that shows the kind of page this module was designed to sit in.

## Tech stack

| Layer | Used for |
| --- | --- |
| **Inline SVG** | The six-part circular framework, with each region as its own `<path>` |
| **CSS3** | Hover fills, `@keyframes` (fadeIn, fadeOut, pulse-sideways), responsive layout from 768px up, `@font-face` brand fonts |
| **Vanilla JavaScript (ES6)** | Click handling, state reset and region switching |
| **Bootstrap 5** | Layout for the companion landing page (`LP_2.html`) |

## How it's built

### Small, readable state management
The script is about 60 lines of plain functions with clear jobs:

```js
const handlePathClick = (clickedPath, index) => {
  svgPaths.forEach((path) =>
    path.style.fill = path === clickedPath ? initialColors[path.id] : '#dadada'
  );
  activateRegion(index);   // toggles .active on the matching content panel
};
```

- `initialColors` maps each path's `id` to its brand color, so resetting is a single loop.
- `activateRegion()` uses `classList.toggle('active', i === index)` to show exactly one panel.
- `event.stopPropagation()` on path clicks, plus one listener on `document`, gives "click outside to reset" with no extra bookkeeping.

### Animation in CSS only
JavaScript only switches classes. All motion lives in CSS. When a panel appears, its title slides in from the left and its body from the right with `@keyframes`, and a looping `pulse-sideways` animation nudges the "learn more" arrow. Titles use `clamp()` for fluid type sizes. That keeps the script small and the animation smooth.

### Responsive
The SVG scales with its container. From 768px up, the layout moves to a side-by-side diagram and panel.

## Project structure

```
dss-svg-framework/
├── index.html   # The interactive SVG module (markup, styles and script)
├── LP_2.html    # Companion Bootstrap 5 landing page
├── images/      # Page imagery and icons
└── fonts/       # Brand typeface files
```

## Run it locally

No build step is needed. Clone the repo and open `index.html` in a browser.

```bash
git clone https://github.com/BrianJ-27/dss-svg-framework.git
```

## What this project shows

- Turning a static infographic into an interactive, explorable component
- Working with SVG paths directly in the DOM
- Clean separation of concerns: JavaScript manages state, CSS handles motion
- Building for a non-English (French) audience

---

*Client names, content and typefaces belong to their owners. This repository is shared as a portfolio sample.*
