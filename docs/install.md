# Install

[Back to README](../README.md)

After installing an update, quit the app fully (tray or **⋯ → Quit**) and
relaunch; closing the window only hides it, so the old process keeps running.

## Prerequisites

Both install formats below need these. The app is only the desktop shell: it does
**not** bundle Node, `dsh` or `pnpm`. Install them first, as the same user that
will run the app.

### 1. Node.js 24

Current `dsh` requires Node **24.9 or newer**. Distribution repositories —
including Zorin's — ship Node 18, which is too old and produces
`Node 18 … is too old for this dsh`.

**nvm (recommended; per-user, no sudo for Node):**

```bash
sudo apt update && sudo apt install -y curl git
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.41.0/install.sh | bash
# open a new terminal so nvm is loaded, then:
nvm install 24
nvm alias default 24
node -v          # must print v24.x
```

**NodeSource (system-wide):**

```bash
sudo apt update && sudo apt install -y curl ca-certificates
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt install -y nodejs
node -v          # must print v24.x
```

If `node -v` still prints v18, an older Node comes first on `PATH`. Ensure nvm
is loaded (`command -v node` should point inside `~/.nvm/...`), or remove the
distribution package if nothing else depends on it (`sudo apt remove nodejs`).

**Never use `sudo` with nvm.** `sudo npm` runs a different (system) Node and npm,
installs outside your nvm prefix, and leaves root-owned files. If npm reports
`EACCES`, you are not in an nvm shell: open a new terminal or run `nvm use 24`,
then check `command -v npm` points into `~/.nvm/...`.

NodeSource installs Node and npm system-wide under `/usr`, so its global npm
installs **do** need `sudo` (or a user prefix — see below).

### 2. dsh

```bash
npm install -g @deepseek-ai/dsh@latest
dsh --version
```

npm 11+ blocks lifecycle scripts by default and will warn that `node-pty`,
`koffi` and similar packages were not prepared. Re-run the install with the exact
`--allow-scripts=…` argument npm prints, or set it once with
`npm config set allow-scripts=… --location=user`. Without that, native pieces
such as the terminal can be missing.

Then confirm the app will find the same pair:

```bash
command -v node   # ~/.nvm/.../bin/node, or /usr/bin/node
command -v dsh    # ideally the matching prefix
node -v           # v24.x
dsh --version
npm prefix -g     # the prefix both live under
```

If npm refuses with an engine error, you are still on Node 18 — go back to step 1.

**Prefer no sudo?** Keep global installs in your home directory instead of
`/usr`:

```bash
npm config set prefix "$HOME/.local"
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
npm install -g @deepseek-ai/dsh@latest
command -v dsh    # ~/.local/bin/dsh
```

The app searches `~/.local/bin` as well, so this works from the desktop too;
the Node it runs is the `node` on the app's `PATH`.

**Already installed with sudo?** It can still work — the app uses whatever
`dsh` it resolves and checks the Node version. To see what it will choose:

```bash
command -v dsh
npm prefix -g
tail -5 ~/.local/state/dsh-linux-app/app.log   # "host: launching …"
```

If `dsh` lives under a root-owned prefix but resolves to Node 24, it is fine;
updates will need `sudo` too. To move to a user prefix, remove the system copy
first (`sudo npm rm -g @deepseek-ai/dsh`) and reinstall as above.

### 3. pnpm (only for plugins)

```bash
npm install -g pnpm@12
pnpm --version
```

The app runs `dsh` with the Node in the same npm prefix, so install both with
the same tool and user. A desktop launch does not read shell profiles; the app
resolves `dsh` and its Node explicitly.

## Install: AppImage

1. Complete the [prerequisites](#prerequisites) above.
2. Download `dsh-linux-app-<version>-x86_64.AppImage` and `SHA256SUMS` from
   [Releases](https://github.com/jt-at-home/dsh-linux-app/releases), then verify
   the download:
   ```bash
   sha256sum -c --ignore-missing SHA256SUMS
   ```
   `--ignore-missing` verifies whichever release assets you downloaded; the
   checksum file lists every asset.
3. Make it executable:
   ```bash
   chmod +x dsh-linux-app-<version>-x86_64.AppImage
   ```
4. Install FUSE 2, which AppImages need to mount themselves:
   - Zorin 17 / Ubuntu 22.04: `sudo apt install libfuse2`
   - Zorin 18 / Ubuntu 24.04+: `sudo apt install libfuse2t64`

   Without root, extract instead:
   ```bash
   APPIMAGE_EXTRACT_AND_RUN=1 ./dsh-linux-app-<version>-x86_64.AppImage
   ```
5. Run it:
   ```bash
   ./dsh-linux-app-<version>-x86_64.AppImage
   ```
6. The AppImage does not install a menu entry by itself. Launch it from the
   file manager or pin it to your dock/taskbar after the first run. Login start
   is described [below](#enable-login-start).

The build is unsigned, so your desktop may show an "untrusted application"
prompt on first launch.

## Install: deb

1. Complete the [prerequisites](#prerequisites) above.
2. Download `dsh-linux-app_<version>_amd64.deb` and `SHA256SUMS` from
   [Releases](https://github.com/jt-at-home/dsh-linux-app/releases), then verify
   the download:
   ```bash
   sha256sum -c --ignore-missing SHA256SUMS
   ```
   `--ignore-missing` verifies whichever release assets you downloaded; the
   checksum file lists every asset.
3. Install it (this also resolves the GUI libraries):
   ```bash
   sudo apt install ./dsh-linux-app_<version>_amd64.deb
   ```
   Node, `dsh` and `pnpm` are still required from the prerequisites and are not
   bundled.
4. The package installs:
   - `/opt/DeepSeek Harness/` — application and Electron runtime
   - `/usr/bin/dsh-linux-app` — command (symlink installed by the package)
   - a **DeepSeek Harness** entry in the application menu
5. Launch it from the menu, or run `dsh-linux-app`.

## Enable login start

Every install can start hidden in the tray. From source, `npm run install:autostart`
writes this entry for you; otherwise create `~/.config/autostart/dsh-linux-app.desktop`:

```ini
[Desktop Entry]
Type=Application
Name=DeepSeek Harness
Exec=/usr/bin/dsh-linux-app --hidden
Icon=dsh-linux-app
StartupWMClass=deepseek-harness
Terminal=false
X-GNOME-Autostart-enabled=true
```

For an AppImage, replace `Exec` with the AppImage path followed by `--hidden`, and
point `Icon` at the extracted icon (or a path to `assets/icon.png`), since no icon
is installed system-wide. GNOME (Zorin) needs the
`gnome-shell-extension-appindicator` extension for the tray; without a tray the
hidden start falls back to showing the window after about twenty seconds, so the
app cannot become unreachable.

## Uninstall

- **deb:** `sudo apt remove dsh-linux-app`
- **AppImage:** delete the downloaded AppImage, plus any launcher or autostart
  entry you created for it.

Your data stays in `~/.dsh` (sessions, workspaces, plugins, credentials) and
`~/.config/dsh-linux-app` (app configuration). Remove those only if you want a
clean slate.
