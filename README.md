# Perkbox Homepage Redesign — Interactive Prototype

A clickable prototype of the redesigned Perkbox employee home screen, built as a single self-contained HTML page.

## Live Demo

**[Open the prototype](https://boyanpetkovperkbox.github.io/Perkbox-home/)**

## What's Inside

Three persona-based homepages that adapt content to how each employee type uses Perkbox:

- **Brief** — The generalist employee. Sees company benefits, perks picked for them, and a broad overview of everything available.
- **Mia** — The points-driven employee. Leads with her points balance, where to spend them, and rewards she's earning.
- **Dan** — The everyday-essentials employee. Focuses on grocery, fuel, and retail savings he uses daily.

Use the **switcher** (top-left) to toggle between personas. The **burger menu** opens the full Explore Perkbox navigation.

The rest of the app (Perks, Wellbeing, Celebration, Rewards, Culture Hub, My Wallet, Company Benefits, My Perkbox, Notifications) is shared across all three homepages.

## Tech

- Single `index.html` file — no build step, no dependencies
- Vanilla JS with a simple state-based router
- iPhone shell (393px viewport) with sticky header and bottom tab bar
- Design tokens from the Perkbox Native Design System

## Running Locally

Just open `index.html` in a browser. No server needed.
