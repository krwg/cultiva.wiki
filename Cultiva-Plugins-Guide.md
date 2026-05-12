
## 1. Repository layout (store)

Each plugin is a folder at the root of the CultivaPlugins repo, for example:

```
weather/
  manifest.json
  index.js
  styles.css        # optional, listed in manifest.styles
```

The **registry** (`registry.json` at repo root) lists each plugin with `id`, `baseUrl` (raw GitHub URL to that folder), `version`, `minAppVersion`, etc. The app fetches `registry.json`, then installs by downloading `manifest.json`, the entry script, and any `manifest.styles` files from `baseUrl`.

---

## 2. `manifest.json`

| Field | Required | Description |
|--------|----------|-------------|
| `id` | yes | Lowercase id, letters/digits/`_`/`-` only (must match install folder name). |
| `name`, `version`, `description`, `icon` | yes | Shown in Settings → Plugins. |
| `entry` | yes | Filename of the main script (e.g. `index.js`). |
| `styles` | no | Array of CSS paths relative to the plugin folder; the **app** injects them into the main window (you do not call `window.electron` from plugin code). |
| `minAppVersion` | recommended | Minimum Cultiva version. Use **`0.4.0`** if you rely on **main-window UI** (`openMainSheet`, `updateMainHeader`, etc.). |

Example:

```json
{
  "id": "weather",
  "name": "Weather Widget",
  "version": "2.0.0",
  "entry": "index.js",
  "styles": ["styles.css"],
  "minAppVersion": "0.4.0",
  "icon": "🌤️",
  "description": "Shows weather in the header and garden."
}
```

---

## 3. Entry script (sandbox)

Plugin code runs inside a **sandboxed iframe** (no `window.electron`, no access to the main DOM). The host loads your file as the **body** of a function:

```js
(function (context, hooks) {
  // YOUR FILE CONTENT HERE — must end by returning the plugin instance
})(context, hooks);
```

So your `index.js` should look like a **class + return**:

```javascript
class MyPlugin {
  constructor(context, hooks) {
    this.context = context;
    this.hooks = hooks;
  }

  async onEnable() {
    const saved = await this.context.storage.get('settings');
    this.context.ui.registerHeaderItem({
      label: 'Hello',
      icon: '👋',
      onClick: () => this.sayHi()
    });
  }

  sayHi() {
    this.context.ui.showNotification('👋', 'Hello from my plugin');
  }

  onDisable() {
    // cleanup timers, etc.
  }
}

return new MyPlugin(context, hooks);
```

### `context`

- **`context.manifest`** — parsed `manifest.json`.
- **`context.storage.get(key)` / `context.storage.set(key, value)`** — async key/value scoped per plugin (persisted by the app).
- **`context.ui.registerHeaderItem({ label, icon, onClick? })`** — header chip in the **main** window. When the user clicks, either the host calls a matching **instance method** (see below) or runs **`onClick`** inside the sandbox.
- **`context.ui.registerGardenWidget({ position, render, onTapMethod? })`** — registers a garden slot. In **`render(relay)`** set **`relay.innerHTML = '...'`** *or* **`relay.appendChild(node)`** (the host serializes `node.outerHTML` to the main window). Optional **`onTapMethod`**: name of an **instance method** (e.g. `'openWeatherModal'`) the main window will invoke when the user clicks the injected garden block.
- **`context.ui.updateGardenHtml(html)`** — after registration, push new HTML for the same garden wrapper (same as assigning `relay.innerHTML` from `render`).
- **`context.ui.showNotification(icon, text)`** — toast in the main app (`icon` first, then `text`).

#### Main-window UI (Cultiva **0.4.0+**)

The sandbox **cannot** use `document` of the main app. Modals, sheets, and live header text must go through:

| API | Purpose |
|-----|--------|
| **`context.ui.openMainSheet(html)`** | Renders `html` in the **main** window as a modal “sheet” (fixed overlay + your markup). Use **`data-*`** attributes so clicks reach your code (see below). |
| **`context.ui.closeMainSheet()`** | Removes the sheet for your plugin. |
| **`context.ui.updateMainHeader({ label?, icon?, labelColor? })`** | Updates the header chip for this plugin. Use **`icon: ''`** to hide emoji; **`labelColor`** optional CSS color for the label (e.g. rainbow clock). |

**Sheet markup — delegated actions (main window)**

The host listens on the sheet root for:

| Attribute | Event | Payload |
|-----------|--------|---------|
| **`data-cultiva-act="close"`** | click | — (closes sheet) |
| **`data-cultiva-act="yourAction"`** | click | Merged from **`data-cultiva-payload`** (JSON), **`data-lat` / `data-lon` / `data-city`**, **`data-tz`**, **`data-station`**, **`data-minutes`**, and optional **`data-cultiva-collect="1"`** on buttons (collects named fields in the nearest **`.cultiva-sheet-card`**) |
| **`data-cultiva-change-act="name"`** | `change` | `{ value, …dataset }` |
| **`data-cultiva-input-act="name"`** | `input` | `{ value }` → sandbox receives **`action`** = **`input:name`** |

Implement **`async onModalAction(action, payload)`** on your plugin class to handle these. Example: `pickCity`, `input:search`, `apply`.

**Escape** closes the sheet. Do not rely on inline `<script>` in injected HTML (it will not run).

### `hooks`

- **`hooks.on('onAppStart', fn)`**, **`hooks.on('onHabitComplete', fn)`**, etc. — subscribe to documented hooks; the sandbox notifies the host.

### Not allowed in the sandbox

- `window.electron`, `require`, `fetch` to `file:` URLs, or direct DOM access to the main window. Use `context` / `hooks` only. **CSS** goes through `manifest.styles` (injected by Cultiva).

---

## 4. Instance methods, header click, and `electron-builder` parity

- The host builds an **instance proxy** for `INVOKE_INSTANCE` (e.g. **`openWeatherModal`**). Methods are collected from the **prototype chain**, so **class** plugins work the same as plain objects.
- Known modal method names for the header chip include **`openWeatherModal`**, **`openSettingsModal`**, **`openRadioModal`**, **`openModal`**. You can still use **`registerHeaderItem({ onClick })`** for full control.

---

## 5. Versioning and store updates

1. Bump `version` in `manifest.json`.
2. Bump the same version in `registry.json` for that plugin’s entry.
3. Commit and push to `main` on CultivaPlugins.

Users install or update from **Settings → Plugins**; the app re-downloads files from `baseUrl` on install.

---

## 6. Quick checklist before PR

- [ ] Valid JSON in `manifest.json`; `entry` file exists.
- [ ] `return new YourPlugin(context, hooks);` at end of `index.js`.
- [ ] No `window.electron` or main-window DOM assumptions (use **`openMainSheet`** / **`updateMainHeader`** / garden relay instead).
- [ ] Styles listed in `manifest.styles` if you ship CSS (include rules for **`.cultiva-sheet-*`** if you use sheets).
- [ ] **`minAppVersion`** set to the lowest Cultiva build you tested (**`0.4.0`** if you use main-window UI APIs).
- [ ] `registry.json` updated with correct `baseUrl` and version.

For questions, open an issue on [CultivaPlugins](https://github.com/krwg/CultivaPlugins).
