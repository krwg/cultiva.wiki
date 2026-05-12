
This guide is for developers publishing plugins to **[CultivaPlugins](https://github.com/krwg/CultivaPlugins)**.

Cultiva downloads manifests and plugin files directly from GitHub and installs them under the user's profile (`userData/cultiva-plugins`). The `plugins/` folder in your local repository is for development and publishing only — the running app does not read plugin code from your project tree.

---

## Quick start

```
my-plugin/
  manifest.json   ← metadata + file list
  index.js        ← plugin code (runs in sandbox)
  styles.css      ← optional; listed in manifest.styles
```

1. Create your folder in the [CultivaPlugins](https://github.com/krwg/CultivaPlugins) repo.
2. Fill in `manifest.json` (see below).
3. Add your plugin to `registry.json` at the repo root.
4. Open a PR — that's it.

---

## `manifest.json`

```json
{
  "id": "my-plugin",
  "name": "My Plugin",
  "version": "1.0.0",
  "description": "A short description shown in Settings → Plugins.",
  "icon": "🔌",
  "entry": "index.js",
  "styles": ["styles.css"],
  "minAppVersion": "0.4.0"
}
```

| Field | Required | Notes |
|-------|----------|-------|
| `id` | ✅ | Lowercase, letters / digits / `_` / `-`. Must match the folder name. |
| `name`, `version`, `description`, `icon` | ✅ | Displayed in Settings → Plugins. |
| `entry` | ✅ | Filename of your main script. |
| `styles` | — | CSS files injected into the main window by Cultiva on install. |
| `minAppVersion` | Recommended | Set to `"0.4.0"` if you use main-window UI APIs (`openMainSheet`, `updateMainHeader`, etc.). |

---

## Writing your plugin

Plugin code runs inside a **sandboxed iframe**. Your `index.js` is wrapped by the host like this:

```js
(function (context, hooks) {
  // your file content here
})(context, hooks);
```

Your file must **return a plugin instance** — a class is the cleanest way to do that:

```js
class MyPlugin {
  constructor(context, hooks) {
    this.context = context;
    this.hooks   = hooks;
  }

  async onEnable() {
    // Called when the plugin is activated.
    // Register header items, garden widgets, hooks, etc.
    this.context.ui.registerHeaderItem({
      label: 'Hello',
      icon:  '👋',
    });
  }

  // Called when the header chip is tapped
  openModal() {
    this.context.ui.openMainSheet(`
      <div class="cultiva-sheet-card">
        <h2>Hello from My Plugin</h2>
        <button data-cultiva-act="close">Close</button>
      </div>
    `);
  }

  onDisable() {
    // Clean up timers, listeners, etc.
  }
}

return new MyPlugin(context, hooks);
```

---

## `context` API

### Storage

```js
await context.storage.get('key');        // → value | null
await context.storage.set('key', value); // persisted per plugin
```

### UI

#### Header chip

```js
context.ui.registerHeaderItem({
  label:   'My Plugin',
  icon:    '🔌',
  // onClick runs inside the sandbox (optional)
  // Omit onClick to use a named instance method instead (see below)
});
```

To update the chip after registration (e.g. show live data):

```js
context.ui.updateMainHeader({
  label:      '12°C',
  icon:       '🌤️',
  labelColor: '#60a5fa', // optional CSS color
});
```

When the user taps the chip, the host looks for a method named `openWeatherModal`, `openSettingsModal`, `openRadioModal`, or `openModal` on your instance — in that order — and calls it. Alternatively, pass `onClick` to `registerHeaderItem` for full control inside the sandbox.

#### Garden widget

```js
context.ui.registerGardenWidget({
  position:    'bottom-right',
  onTapMethod: 'openModal', // instance method to call on tap
  render(relay) {
    relay.innerHTML = `<div class="my-widget">…</div>`;
  },
});

// Push updated HTML any time after registration:
context.ui.updateGardenHtml('<div class="my-widget">updated</div>');
```

#### Sheets (modal overlays in the main window)

```js
context.ui.openMainSheet(html); // render a sheet in the main window
context.ui.closeMainSheet();    // remove it
```

Sheets cannot run inline `<script>` tags. Wire up interactions using `data-cultiva-*` attributes instead:

| Attribute | Event | Payload |
|-----------|-------|---------|
| `data-cultiva-act="close"` | click | Closes the sheet |
| `data-cultiva-act="yourAction"` | click | `data-cultiva-payload` (JSON) + any `data-*` on the element |
| `data-cultiva-change-act="name"` | change | `{ value, …dataset }` |
| `data-cultiva-input-act="name"` | input | `{ value }` → action becomes `"input:name"` |

Handle these in your plugin class:

```js
async onModalAction(action, payload) {
  if (action === 'save') {
    await this.context.storage.set('config', payload);
    this.context.ui.closeMainSheet();
  }
}
```

Pressing **Escape** also closes the sheet.

#### Notifications

```js
context.ui.showNotification('✅', 'Habit logged!');
```

### Hooks

```js
hooks.on('onAppStart',       ()      => { /* app launched */ });
hooks.on('onHabitComplete',  (habit) => { /* habit logged */ });
```

---

## What's not allowed in the sandbox

- `window.electron` — not available inside the iframe
- `require` or Node built-ins
- `fetch` to `file:` URLs
- Direct DOM access to the main window

Everything must go through `context` and `hooks`.

---

## Styling

Add CSS filenames to `manifest.styles`. Cultiva injects them into the main window when the plugin is installed — you do not need to load them yourself.

If you use sheets, scope your styles with a class prefix and include rules for `.cultiva-sheet-card` and similar wrapper elements so they inherit the app's spacing correctly.

---

## Publishing a new version

1. Bump `version` in `manifest.json`.
2. Update the same version in `registry.json` for your plugin's entry.
3. Commit and push to `main` on CultivaPlugins.

Users install or update from **Settings → Plugins**. The app re-downloads all files listed in `manifest.json` from `baseUrl` on install.

---

## Pre-publish checklist

- [ ] `manifest.json` is valid JSON; `id` matches the folder name; `entry` file exists
- [ ] `index.js` ends with `return new YourPlugin(context, hooks);`
- [ ] No `window.electron` calls or main-window DOM access in plugin code
- [ ] Styles are listed in `manifest.styles` (not loaded manually)
- [ ] Sheet HTML uses `data-cultiva-act` for interactions — no inline `<script>`
- [ ] `minAppVersion` reflects the lowest Cultiva build you have tested (`"0.4.0"` for main-window UI features)
- [ ] `registry.json` updated with correct `baseUrl` and matching version

---

For questions, open an issue on [CultivaPlugins](https://github.com/krwg/CultivaPlugins).
