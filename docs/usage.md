# Usage

[Back to README](../README.md)

## Multiple windows

`Ctrl+N`, the floating **⋯** button (lower-right) → New Window, or tray
right-click → New Window opens another window on the same `dsh web` host. The
three routes are deliberately redundant: the button is discoverable, the tray
works when the window is hidden, and `Ctrl+N` works even if the button is
disabled. Each window gets its own Electron session
partition, so it can show a different workspace and session independently;
selections, drafts and cookies are not shared between windows. The host stays a
single process, so there is no second server to manage.

Closing one of several windows closes just that view. Closing the last window
keeps the existing behaviour: hide to tray when available, otherwise minimize
(or quit when `closeToTray` is false).

Windows are not restored after a restart; only the primary window's geometry and
the shared zoom are remembered.

## Tray and app menu

- **Left-click** the tray icon: show/restore all windows.
- **Right-click** the tray icon: Open, New Window, Hide Windows, Restart Host,
  Quit (grouped with separators).
- Floating **⋯** button in the lower-right corner: New Window, Close Window,
  Hide All Windows, Restart Host, Reload, DevTools, Zoom, About, Quit.
- Hide the **⋯** button with `appMenuButton: false`.

## Plugins and pnpm

Plugin installs and updates are the one feature that needs software beyond `dsh`
+ Node. The Plugin Market and `dsh plugin` operate on the web profile
(`~/.dsh/profiles/web`) and call `pnpm` directly. The app does not bundle pnpm.

Install pnpm with `npm install -g pnpm@12` (step 3 of the
[prerequisites](install.md#3-pnpm-only-for-plugins)); pnpm 12 is the supported line.
Verify the setup with:

```bash
pnpm --version                                  # 12.x
pnpm -C ~/.dsh/profiles/web list --depth 0      # lists profile dependencies
```

### "pnpm needs to be set up" / "A pnpm executable already exists"

A corepack shim counts as an existing executable but fails `pnpm --version` when
it cannot download pnpm (for example an HTTP 429 from the registry). Since the
shim occupies the name, `npm install -g pnpm` refuses to overwrite it. Either:

```bash
# activate the shim already there
corepack prepare pnpm@latest --activate

# or replace the shim with a real global install
npm install -g pnpm@12 --force
```

Then reload the UI (`Ctrl+R`) or use **⋯ → Restart Host** — the setup check is
cached per host process.

### Plugin updates vs harness updates

- **Plugins:** the Plugin Market / `dsh plugin` installs through pnpm into
  `~/.dsh/profiles/web`. Reload the UI afterwards; some plugins need a host
  restart.
- **Harness (`dsh`):** `npm install -g @deepseek-ai/dsh@latest`, then
  **⋯ → Restart Host**.
- The two are independent: updating `dsh` does not update plugins, and plugin
  updates do not change `dsh`.

## Configuration

Created on first run at `~/.config/dsh-linux-app/config.json` (or under
`$XDG_CONFIG_HOME`). An invalid file is reported and left untouched while
defaults are used.

| Key | Default | Meaning |
|---|---|---|
| `window.width` / `window.height` | `1280` / `860` | Initial window size (600×400 floor) |
| `window.x` / `window.y` | `null` | Saved position; ignored if off-screen |
| `window.maximized` | `false` | Restore maximized |
| `menuBar` | `hidden` | `hidden`, `auto` (Alt reveals) or `visible` |
| `appMenuButton` | `true` | The in-window **⋯** app-menu button |
| `trayIcon` | `auto` | `auto`, `light` or `dark` tray variant |
| `zoom` | `1` | UI zoom factor, 0.5–3 |
| `closeToTray` | `true` | Hide to tray when available, otherwise minimize (never quits) |
| `confirmQuit` | `true` | Ask before quitting, warning that running work will stop |
| `tray` | `true` | Create the tray icon when the desktop supports one |
| `dshPath` / `nodePath` | `null` | Explicit launchers; otherwise auto-resolved |
| `workingDirectory` | `null` | Host working directory; defaults to `$HOME` |
| `hostTimeoutMs` | `120000` | Startup deadline before the error page appears |

Environment overrides take precedence over the config file:

| Variable | Purpose |
|---|---|
| `DSH_LINUX_APP_DSH` | Path to the `dsh` executable (overrides `dshPath`) |
| `DSH_LINUX_APP_NODE` | Path to the Node executable (overrides `nodePath`) |
| `DSH_LINUX_APP_CWD` | Host working directory (overrides `workingDirectory`) |
| `DSH_LINUX_APP_CONFIG_DIR` | Config directory (default `$XDG_CONFIG_HOME/dsh-linux-app`) |
| `DSH_LINUX_APP_STATE_DIR` | Log/state directory (default `$XDG_STATE_HOME/dsh-linux-app`) |
| `DSH_LINUX_APP_USER_DATA` | Electron user-data directory |
| `DSH_LINUX_APP_NO_SANDBOX` | Set to `1` to launch Chromium with `--no-sandbox` |
| `DSH_LINUX_APP_TRAY_HOST` | Set to `1`/`0` to force the tray-host probe (mainly for tests) |

## Troubleshooting

- **Nothing appears on `npm start`.** The app starts the host first; check
  `~/.local/state/dsh-linux-app/app.log` for `window: loaded visible=…` and
  `host: launching …`. A host failure opens the in-window error page with Retry.
- **`Node X is too old for this dsh`.** You are on Node 18 (the distro package).
  Install Node 24 as described in
  [Prerequisites](install.md#prerequisites); if several Node installations coexist, pin
  `dshPath`/`nodePath` to the matching pair.
- **`npm install -g` asks for sudo / `EACCES`.** With nvm this must not happen;
  the shell is using a system npm. Open a new terminal or `nvm use 24` and check
  `command -v npm`. With NodeSource, `sudo` is expected (or set a user prefix as
  described in the prerequisites).
- **`dsh: command not found` after installing it.** The shell cannot see the
  npm global bin directory — load nvm (`command -v node`) or check
  `npm prefix -g`.
- **AppImage: `error loading libfuse.so.2`.** Install `libfuse2` (Zorin 17 /
  Ubuntu 22.04) or `libfuse2t64` (Zorin 18 / Ubuntu 24.04), or run with
  `APPIMAGE_EXTRACT_AND_RUN=1`.
- **No tray icon.** GNOME needs the `gnome-shell-extension-appindicator`
  extension. The app only hides to the tray when a StatusNotifier host is
  present; without one, closing **minimizes** the window (dock/overview) instead,
  and a second launch focuses it. It also retries tray creation for the first
  minute, so an icon can appear once the panel finishes starting.
- **A second launch does nothing / no tray icon after relaunching.** The
  single-instance lock focused an older instance that is probably still running —
  closing the window hides or minimizes, it does not quit. Quit it fully from the
  tray or **⋯ → Quit**, confirm `pgrep -af dsh-linux-app` is empty, then relaunch.
  A run started with `DSH_LINUX_APP_TRAY_HOST=0` never creates a tray by design.
- **Plugin Market says "pnpm needs to be set up"** — see
  [Plugins and pnpm](#plugins-and-pnpm).
- **`crypto/nss_util.cc … NSS error code`** is Chromium complaining about
  `~/.pki/nssdb`; the UI is loaded over loopback HTTP, so it only affects
  renderer TLS.
- **Logs:** `app.log` / `host.log` under `~/.local/state/dsh-linux-app`; the
  previous megabyte is kept as `.1`.

