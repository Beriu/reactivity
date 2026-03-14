# CLAUDE.md — AI Assistant Guide for `reactivity`

## Project Overview

This is an educational JavaScript project exploring **reactivity patterns** used in modern UI frameworks (like Vue and React), implemented without any external framework dependencies. It contains two standalone examples that each solve the same problem using different paradigms.

**Purpose:** Compare and understand the Observer pattern vs. ES6 Proxy-based reactivity, which are the core mechanisms behind frameworks like Vue 2 vs. Vue 3.

---

## Repository Structure

```
reactivity/
├── example1/
│   ├── index.html       # UI with input and list container
│   └── reactive.js      # Observer/Subject pattern implementation
├── example2/
│   ├── index.html       # UI with input and list container
│   └── reactive.js      # Proxy-based reactivity implementation
├── package.json         # npm scripts and dev dependencies
├── README.md            # Minimal project readme (WIP)
└── CLAUDE.md            # This file
```

---

## Running the Examples

```bash
npm install          # Install nodemon and serve

npm run example1     # Serves example1/ with auto-reload (default port 3000)
npm run example2     # Serves example2/ with auto-reload (default port 3000)
```

Both commands use `nodemon` to watch for file changes and `serve` to host the static files. Open `http://localhost:3000` in a browser after starting.

---

## Architecture: Two Reactivity Approaches

### Example 1 — Observer/Subject Pattern (`example1/reactive.js`)

Uses classical OOP with a class hierarchy to implement the [Observer design pattern](https://refactoring.guru/design-patterns/observer).

**Class hierarchy:**
- `Observable` — Base class; manages a list of `subscribers[]`; exposes `addSubscriber`, `removeSubscriber`, `notify(data)`
- `Subscriber` — Base observer class; defines `update()` interface
- `State extends Observable` — Holds application state as a plain object; `update(data)` merges new data via `Object.assign` and calls `notify`
- `ListElement extends Subscriber` — DOM renderer; `update(state)` re-renders a `<ul>` into a container element

**Data flow:**
```
User input → store.update({ fruits: [...] }) → notify(state) → subscriber.update(state) → DOM re-render
```

**Key behaviors:**
- State is merged (not replaced) on each update: `Object.assign(this.state, data)`
- `State.get(prop)` throws if the property doesn't exist
- Multiple subscribers can be added to the same `State` instance

**Known issue:** `removeSubscriber` has a bug — `slice(removeIndex, 1)` should be `splice(removeIndex, 1)`. Do not silently fix this; it is part of the learning material.

---

### Example 2 — ES6 Proxy Pattern (`example2/reactive.js`)

Uses JavaScript's built-in `Proxy` API to intercept state mutations directly.

**Components:**
- `stateBase` — Plain object holding actual state
- `subscribers[]` — Array of objects with a `render(state)` method
- `notify(state)` — Iterates subscribers and calls `render`; also logs to console
- `state` — A `Proxy` wrapping `stateBase`; the `set` trap triggers `notify` after every property assignment
- `ListElement` — DOM renderer subscribed to state changes

**Data flow:**
```
User input → state.list = [...] → Proxy set trap → notify(state) → subscriber.render(state) → DOM re-render
```

**Key behaviors:**
- Any assignment to the proxy (`state.x = value`) automatically triggers all subscribers
- `state.list.push()` does NOT trigger reactivity (commented out in code) — direct assignment is required
- State is module-level (not encapsulated in a class)

---

## Key Conventions

- **Vanilla JS only** — No TypeScript, no build step, no framework. All code runs directly in the browser.
- **ES6+ syntax** — Uses classes, arrow functions, spread operator, Proxy, optional chaining. Requires a modern browser.
- **DOM rendering via `innerHTML`** — Both examples overwrite the container's `innerHTML` on every state change. No virtual DOM.
- **Single state property per example** — Example 1 uses `fruits` key; example 2 uses `list` key. These are hardcoded in the respective `ListElement` renderers.
- **Immutable-style list updates** — New items are added using the spread operator (`[...existing, newItem]`), not `push`.
- **Input cleared after Enter** — `fruitInput.value = null` resets the input after adding an item.

---

## Development Notes

- There is no test suite.
- There is no linter or formatter configured.
- No TypeScript — do not add type annotations.
- No bundler (Webpack, Vite, Rollup) — files are served as-is.
- The two examples are intentionally isolated — do not introduce shared modules or imports between them.
- When making changes, keep each example self-contained within its own directory.

---

## What AI Assistants Should Know

- **Do not refactor across examples** — Each example demonstrates a distinct pattern; keep them separate.
- **Preserve educational intent** — The code is intentionally simple and slightly incomplete in places (e.g., the `removeSubscriber` bug in example 1). Avoid over-engineering.
- **No frameworks, no build tools** — Do not suggest or add React, Vue, Webpack, Vite, TypeScript, or testing libraries unless explicitly asked.
- **Proxy reactivity limitation** — In example 2, `state.list.push()` bypasses the Proxy trap. The spread-based assignment pattern is intentional.
- **Branch naming** — Development branches follow the pattern `claude/<description>-<id>`.
