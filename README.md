# dsh-linux-app

[![ci](https://github.com/jt-at-home/dsh-linux-app/actions/workflows/ci.yml/badge.svg)](https://github.com/jt-at-home/dsh-linux-app/actions/workflows/ci.yml)

A dedicated Linux desktop app for the
[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) Web UI. A
small Electron shell starts the normal `dsh web` host and shows it in a real
application window, so the Harness behaves like an app rather than another
browser tab. The harness itself is unmodified.

> **Unofficial community project.** Not affiliated with or endorsed by DeepSeek.
> "DeepSeek Harness" and the DeepSeek name and marks belong to DeepSeek. The
> whale icon is derived from the DSH web frontend artwork.

![The app window on first launch, with the one-time Preview Notice](docs/screenshot.png)

## Quick start

The app does not bundle a runtime. You need **Node 24**, `dsh`, and — only for
plugins — `pnpm`. See [Prerequisites](docs/install.md#prerequisites) for the
commands, including the Node 18/24 trap.

1. Download the latest assets from
   [Releases](https://github.com/jt-at-home/dsh-linux-app/releases).
2. Verify the download:
   ```bash
   sha256sum -c --ignore-missing SHA256SUMS
   ```
3. Run the AppImage or install the deb:

   ```bash
   # AppImage
   chmod +x dsh-linux-app-<version>-x86_64.AppImage
   ./dsh-linux-app-<version>-x86_64.AppImage

   # deb
   sudo apt install ./dsh-linux-app_<version>_amd64.deb
   ```

AppImages need FUSE 2 (`libfuse2` on Ubuntu 22.04/Zorin 17,
`libfuse2t64` on 24.04/Zorin 18); without root, run with
`APPIMAGE_EXTRACT_AND_RUN=1`. Full steps, checksums, login start and uninstall
are in the [install guide](docs/install.md).

## Features

- One or more windows on the same Harness host, each with an independent
  workspace/session view
- Tray with left-click Open and a grouped right-click menu; a floating **⋯**
  button with the in-window app menu
- Owns the host's lifetime with crash-safe supervision — no orphaned `dsh` after
  the app exits
- Native right-click editing/link/image menu and a compact app menu
- Remembers window geometry and zoom; hidden login start with `--hidden`
- Browser back/forward never leaves the app
- In-window error page with Retry; logs rotate at 1 MiB
- AppImage and deb packaging

## Multiple windows

`Ctrl+N`, the floating **⋯** button, or the tray menu can open another window on
the same host. Each window has its own session partition, so different
workspaces and sessions can be used side by side without sharing selections or
drafts. The host stays a single process. See
[Multiple windows](docs/usage.md#multiple-windows).

## Documentation

| Guide | Contents |
|---|---|
| [Install](docs/install.md) | Node/dsh/pnpm prerequisites, AppImage and deb steps, login start, uninstall |
| [Usage](docs/usage.md) | Multiple windows, tray/**⋯** menu, configuration, plugins/pnpm, troubleshooting |
| [Development](docs/development.md) | Run from source, tests, build packages, icons, project layout, non-goals |
| [Why this app?](docs/why.md) | Motivation and how it differs from heavier ports |

## License

MIT — see [LICENSE](LICENSE). The whale artwork is derived from the DeepSeek
Harness web frontend; see the attribution note above.
