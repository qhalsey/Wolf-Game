# Wolf Game - The Wolf Golf Tracker

## Project Overview

A React-based golf scoring web app for "The Wolf" golf format. Four players rotate as the "wolf" across 18 holes, accumulating points based on outcomes (solo wins, partner wins, straddles, ties, losses). The app tracks scores, handles carryovers from ties, and calculates minimum-transaction payouts at the end of a round.

## Tech Stack

- **Framework:** React 18.2.0
- **Build Tool:** Vite 5.1.4
- **Language:** JavaScript (JSX/ES6+)
- **Styling:** CSS-in-JS (inline styles object)
- **Deployment:** Netlify
- **Module System:** ES Modules

## Project Structure

```
Wolf-Game/
└── wolf-golf/              # Main application directory
    ├── src/
    │   ├── main.jsx        # React entry point
    │   └── App.jsx         # Entire application (~577 lines, single component)
    ├── index.html           # HTML shell
    ├── package.json
    ├── vite.config.js
    └── netlify.toml         # Netlify deploy config
```

The app is a single-component architecture — nearly all logic lives in `wolf-golf/src/App.jsx`.

## Commands

```bash
# Install dependencies
cd wolf-golf && npm install

# Development server (http://localhost:5173)
cd wolf-golf && npm run dev

# Production build (outputs to wolf-golf/dist/)
cd wolf-golf && npm run build

# Preview production build locally
cd wolf-golf && npm run preview
```

There are no tests or linters configured in this project.

## Key Concepts

- **Screens:** The app has 3 screens controlled by `screen` state: `"setup"`, `"game"`, `"summary"`
- **Tee Order Rotation:** `getOrder()` rotates player positions each hole; the wolf is always the last position
- **9 Outcome Types:** Wolf can win (partner/solo/straddle), tie (partner/solo/straddle), or lose (partner/solo/straddle) — each with different point values
- **Carryover:** Tied holes carry points forward to the next hole
- **Payout Settlement:** Greedy algorithm minimizes the number of transactions between players
- **Undo:** `undoLastHole()` reverts the last recorded hole using the `history` array

## Styling Conventions

- All styles are defined in a `styles` object at the bottom of `App.jsx` (inline CSS-in-JS)
- Color scheme: beige background (`#f2f2ef`), black text (`#111`), lime green wolf accent (`#c8f56a`), green wins, red losses, orange carryovers
- Font: Georgia (serif) primary, system sans-serif secondary
- Max width: 420px card layout, mobile-first
