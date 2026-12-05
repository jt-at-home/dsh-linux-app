# Development

[Back to README](../README.md)

## Run from source

Install the [prerequisites](install.md#prerequisites) first.

```bash
npm install
npm start          # real ~/.dsh, real window
npm test           # full suite; needs a display, dsh and ImageMagick

npm run install:desktop    # launcher in ~/.local/bin + menu entry
npm run install:autostart  # start hidden in the tray at login
```

`--hidden` starts the app in the tray without showing the window. If no tray host
appears, it retries for about twenty seconds while the panel starts and then
shows the window so the app cannot become unreachable.

## Build packages

```bash
npm run package:dir    # unpacked app in dist/linux-unpacked (fast)
npm run package        # AppImage + deb in dist/
npm run smoke:packaged # run the newest build with an isolated home
```

Building uses the same Node 24 from the prerequisites (`electron-builder` requires
22+). Artifacts are ~120 MB (AppImage) and ~95 MB (deb) because Chromium travels
with the app.

## Icons

The mark is the whale from the DSH web frontend (`assets/whale.svg`), drawn on a
transparent background — no square plate:

![Icons: blue app whale on dark, white tray whale on dark, near-black tray whale on light](icon-preview.png)

| File | Use |
|---|---|
| `assets/icon.png` | App/window/desktop icon, 1024×1024, DeepSeek blue `#4D6BFE`, transparent |
| `assets/tray-light.png` | Tray on dark panels, white, 64×64 |
| `assets/tray-dark.png` | Tray on light panels, near-black `#1B1C1F`, 64×64 |

The tray follows `nativeTheme` and swaps between the two variants live; override
with `trayIcon: "light"` or `"dark"` (or `"auto"`, the default). Regenerate
everything from the SVG with:

```bash
npm run make-icons   # requires ImageMagick
```

## Project layout

| Path | Purpose |
|---|---|
| `src/bootstrap.js` | Lifecycle: single instance, host start/retry, window, menu/tray wiring, quit |
| `src/host.js` | Resolves `dsh`/`node`, spawns the host, parses the URL, stops it |
| `src/host-supervisor.mjs` | Parent-death watchdog for the host (stdin pipe) |
| `src/window.js` | Window, partition, cookie cleanup, navigation guards, zoom, error page |
| `src/context-menu.js` | Editing/selection/link/image context menu (pure template builder) |
| `src/config.js` | `config.json` load/normalize/save |
| `src/menu.js` | Application menu and accelerators |
| `src/tray.js` | Tray icon and menu (degrades gracefully without a tray host) |
| `src/preload-app.cjs` | Sandboxed preload that injects the **⋯** app-menu button |
| `src/error-page.js` | Local failure document with Retry/Quit |
| `src/log.js` | App and host logs under the state directory |
| `bin/dsh-linux-app` | Launcher used by the `.desktop` entry |
| `assets/` | Generated icons and their SVG sources |
| `scripts/` | Installers, icon generation, smoke and unit tests |

## Non-goals

- Bundled Node/pnpm/Python runtime, or provisioning the harness's workspace
  dependencies
- Auto-update, `dsh-app://`, `dsh://` protocol handler
- The reserved `profiles/desktop` profile, frameless/glass chrome
- Replacing the official Desktop on Windows/macOS

