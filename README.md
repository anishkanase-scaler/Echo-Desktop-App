# Echo

**Inspect Element, but for desktop apps.**

Echo is a native macOS app that lets you point at any part of almost any desktop application — native *or* Electron — and turn it into clean, semantic **HTML + CSS**. It reads the app's Accessibility Tree, takes a pixel-precise screenshot, and drives **Claude Code** through a perceive → generate → verify loop until the replica visually matches the original.

> Think Chrome DevTools' "Inspect", except it works on Slack, Finder, Xcode, Figma, Spotify, and the rest of your Mac.

> **Status:** early and macOS-only (Apple Silicon). Feedback, bugs, and ideas are very welcome.

---

## ⬇️ Download & Setup

### Step 1 — Download
**[Download the latest `.dmg` →](https://github.com/anishkanase-scaler/Echo-Desktop-App/releases/latest)** (it's under **Assets** on that page).

### Step 2 — Install
1. Open the downloaded `.dmg` and **drag Echo Desktop into your Applications folder**.
2. The first launch is blocked because the app is self-signed. Click **Done**, then open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway**. (One time only.)

### Step 3 — Grant two permissions
Echo reads other apps' UI and captures their windows, so macOS gates it behind two permissions. In **System Settings → Privacy & Security**, turn **Echo Desktop** ON under **both**:

| Permission | Why it's needed |
|---|---|
| **Accessibility** | Read the app's UI (roles, labels, bounds) and power the global hotkeys |
| **Screen Recording** | Capture window/region screenshots — **without it, screenshots come back black** |

Then **quit and reopen** Echo.

### Step 4 — Prerequisites
- **Claude Code**, installed and signed in
- **Node.js** (used by the Playwright renderer)
- *(Python 3 already ships with macOS.)*

### Step 5 — First run
Open Echo once — it auto-installs the **`/replicate-ui`** skill and registers the `echo` + `playwright` MCP servers for you. Then **restart Claude Code** so it picks them up.

---

## Using Echo

On the target app (not on Echo), use the hotkeys:

| Hotkey | Action |
|---|---|
| **⌘⇧S** | Start picking — hover highlights elements |
| **Click** | Select the hovered element (⇧-click to add more) |
| **↑ / ↓** | Widen / narrow the hovered element |
| **Enter** | Lock the selection |
| **⌘⇧X** | Capture the whole frontmost window |
| **Esc** | Cancel |

Then, in **Claude Code**, run **`/replicate-ui`**:
- Selected a component → it replicates just that component.
- No selection → it replicates the whole window.

It produces a verified `index.html` + `assets/` under `.replicate-ui/<app>/`, iterating until the render matches the original, then shows it in Echo's result panel (Preview / HTML / AX Tree / Diagnostics). Saved files also land in `~/Documents/Echo Captures/`.

---

## Why this is hard

On the web you right-click and hit **Inspect**. On desktop apps you can't:

- **Native apps** (Finder, System Settings, Xcode) are built in Swift/AppKit and expose **no DOM at all**.
- **Electron apps** (VS Code, Slack, Discord) are really websites inside Chromium, but their web internals aren't exposed to you either.

Echo works on **both** because it doesn't depend on how the app was built. It leans on the macOS **Accessibility API** and **screenshots**, and reaches for deeper hooks (like the Chrome DevTools Protocol) whenever they're available.

## How it works

### 1. A strategy ladder (best available method wins)

| App type | How Echo reads it | Fidelity |
|---|---|---|
| 💻 **Electron** (with a debug port) | Injects over the **Chrome DevTools Protocol** and reads the real `getComputedStyle` | Pixel-perfect, not guessed |
| 🖥️ **Native / AppKit** | Reads the **Accessibility Tree** + samples real colors + screenshot | Structure-perfect + real colors |
| 🎮 **Opaque surfaces** (games, canvas) | Falls back to the plain screenshot | Visual only |

The idea: **grab source-level truth if we can, gracefully fall back to pixels if we can't.**

### 2. The replication loop

1. 📸 Echo takes a precise native screenshot of the region you selected.
2. 🌳 It extracts the matching part of the **Accessibility Tree (AXTree)**.
3. 🔗 It exposes both through a small local **MCP server** (`127.0.0.1:8765`, registered as `echo`) — a set of tools Claude drives directly (screenshots, AX tree, color sampling, asset extraction, visual diffing).
4. 🤖 You run **`/replicate-ui`** in Claude Code and Claude writes the first HTML/CSS version.
5. 🎭 A headless **Playwright** instance renders that HTML like a real browser.
6. 🔍 Echo **visually diffs** the render against the original screenshot.
7. 🔁 Claude keeps refining until the two match (SSIM ≥ ~0.92).

### 3. Real icons — never redrawn

Icons aren't hand-drawn or guessed. Echo digs into the app's **own install bundle** and pulls out the real icon files (Apple's `Assets.car`, Qt's `.rcc` packs, or Electron's inline SVGs), then visually matches each one to the pixels on screen. You get the exact artwork the developers shipped.

### 4. Semantic output — not a flat picture

Every element keeps its real accessibility **role and name inline** (`data-ax-*`), and each extraction ships with an `ax_tree.json` spec plus a collapsible tree viewer alongside the generated HTML.

### 5. The freeze trick (why dropdowns don't vanish)

Dropdowns, hovers, and menus normally close the instant an app loses focus — so you could never select them. Echo's fix: the moment you pick something, it **suspends the target app's process with `SIGSTOP`**. The app freezes (it can't close the menu or redraw), but macOS keeps compositing its last frame, so the screenshot still works — and your cursor keeps moving because the OS handles it, not the app. While frozen, Echo reads your clicks and ↑/↓ via a system-wide event tap, so you can fine-tune the selection box without ever handing focus back. **Enter/Esc** sends `SIGCONT` and resumes it.

---

## Under the hood

- **App:** native **Rust + Tauri 2**. The extractor core (AX picker, CDP injector, screenshot, bundle/resource extractors, strategy dispatcher, visual diff) lives in [`desktop/core`](desktop/core); the Tauri app is in [`desktop/app`](desktop/app).
- **Skill:** `/replicate-ui` is a self-contained Claude Code skill that drives the perceive → generate → verify loop.
- See [`desktop/README.md`](desktop/README.md) for the full strategy ladder and build instructions, and [`docs/REPLICATE_UI_PLAYBOOK.md`](docs/REPLICATE_UI_PLAYBOOK.md) for the replication method.

## Building from source

```bash
# one-time
cargo install tauri-cli --version "^2"

# build the app
cd desktop/app
cargo tauri build
# → desktop/app/src-tauri/target/release/bundle/dmg/Echo Desktop_<version>_aarch64.dmg
```

## Also in this repo: VibeExtract (Chrome extension)

Echo grew out of a web tool — **VibeExtract**, a Chrome extension that extracts any element on a *webpage* as a standalone component. Its code still lives at the repo root; see **[EXTENSION.md](EXTENSION.md)** for its docs.

## License

MIT
