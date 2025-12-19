# Scratch Addons AI Coding Instructions

Important: Always reply in Vietnamese in chat.

Scratch Addons is a modular browser extension for the Scratch website and editor.

## Architecture & Big Picture
- **Modular Addons**: Each feature is an "addon" located in `addons/<addon-id>/`.
- **Manifest**: `addons/<addon-id>/addon.json` defines metadata, settings, and injection rules (`userscripts`, `userstyles`).
- **API**: Addons interact with Scratch via the `addon.*` API (implemented in `addon-api/`).
- **Injection**: Userscripts run in the "main world" of the page, allowing access to Scratch's internal state (Redux, VM, Blockly).

## Core Developer Workflows
- **No Build Step**: The extension is loaded "unpacked" in the browser.
- **Adding an Addon**:
  1. Create `addons/<addon-id>/`.
  2. Add `addon.json`, `userscript.js`, and/or `style.css`.
  3. Register the addon ID in `addons/addons.json`.
- **Formatting**: Code is formatted with Prettier. Run `npx prettier --write .` if needed.
- **Linting**: ESLint is used. Check `eslint.config.mjs` for project-specific globals like `scratchAddons`.

## Project-Specific Patterns
- **Userscript Entry Point**:
  ```javascript
  export default async function ({ addon, console, msg, safeMsg }) {
    // addon.tab.redux - Access Redux state/dispatch
    // addon.tab.traps - Access VM, Blockly, etc.
    // msg("key") - Get localized string from addons-l10n/en/<addon-id>.json
  }
  ```
- **Redux Interaction**:
  - Read state: `addon.tab.redux.state.scratchGui.mode.isPlayerOnly`
  - Dispatch: `addon.tab.redux.dispatch({ type: '...', payload: '...' })`
  - Listen: `addon.tab.redux.addEventListener("statechanged", (e) => { ... })`
- **DOM Waiting**: Use `await addon.tab.waitForElement(".selector", { markAsSeen: true })` to wait for Scratch's dynamic UI.
- **Localization**:
  - Addon strings: `addons-l10n/en/<addon-id>.json`.
  - Access via `msg("key")` (automatically prefixes with `<addon-id>/`).
  - Global strings: `_locales/en/messages.json`.

## Key Directories
- `addons/`: Individual addon implementations.
- `addon-api/`: Implementation of the `addon.*` APIs.
- `addons-l10n/`: Translation files for addons.
- `content-scripts/`: Extension logic for injecting addons.
- `libraries/`: Third-party libraries (manually managed).

## Common Pitfalls
- **Cross-browser compatibility**: Use `addon.tab.clientVersion` to distinguish between `scratch-www` and `scratchr2`.
- **Late Enabling**: Addons can be enabled after the page has loaded. Use `addon.self.enabledLate` to check.
- **CSS Scoping**: Use specific selectors or addon-specific classes to avoid style leakage.
