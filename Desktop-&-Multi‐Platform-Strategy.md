Reference wiki for future implementation. FixMyText desktop installers + VS Code/browser extension roadmap.

## Technology Choice: Electron

Electron wraps the existing React+Vite frontend in a native desktop window with bundled Chromium. No rewrite needed.

### Why Electron over Tauri

| Factor | Electron | Tauri |
|--------|----------|-------|
| Code reuse with VS Code extension | Excellent (same Chromium engine) | Different engine (OS webview) |
| Build toolchain | JS/TS only (npm) | Requires Rust + Cargo + platform SDKs |
| Cross-platform packaging | Mature (electron-builder, 10+ years) | Newer, occasional platform issues |
| Bundle size | ~80-120 MB | ~10-20 MB |
| Community | VS Code, Slack, Discord, Figma | Growing but smaller |
| Native features needed | None (remote API) — overhead is negligible | Rust backend power is unused |

**Bundle size tradeoff is acceptable** because the app connects to a remote API (no local backend to keep small), and the code-sharing benefits across web/desktop/VS Code/browser extension are significant.

---

## Architecture Overview

The desktop app is a thin Electron shell that loads the existing React build. The backend remains hosted remotely — the desktop app connects to the same API as the web version.

```
FixMyText/
  frontend/                   # SHARED — React+Vite app (unchanged)
  backend/                    # UNCHANGED — remote FastAPI + PostgreSQL
  desktop/                    # NEW — Electron shell
    package.json              # Electron + electron-builder deps
    electron-builder.yml      # Packaging config (exe/deb/dmg)
    src/
      main.js                 # Electron main process
      preload.js              # Context bridge (isDesktop flag, native APIs)
    resources/
      icon.ico                # Windows icon
      icon.png                # Linux icon (512x512)
      icon.icns               # macOS icon
  extensions/                 # FUTURE
    vscode/                   # VS Code extension (webview loads same React app)
    browser/                  # Browser extension (MV3, shared React components)
  .github/workflows/
    desktop-release.yml       # CI: matrix build for 3 platforms
```

---

## Changes to Existing Codebase

Only 2 minor changes needed in the existing frontend:

### 1. Relative asset paths in Vite config

**File:** `frontend/vite.config.js`

Add `base: './'` so built assets use relative paths (required for `file://` protocol in Electron production mode). Does not affect the web version.

```js
export default defineConfig({
  base: './',
  plugins: [react()],
  // ... rest unchanged
})
```

### 2. Conditional router for Electron

**File:** `frontend/src/App.jsx`

`BrowserRouter` doesn't work with `file://` protocol. Use `HashRouter` when inside Electron.

```jsx
import { BrowserRouter, HashRouter, Routes, Route } from 'react-router-dom';
const Router = window.desktopAPI?.isDesktop ? HashRouter : BrowserRouter;
```

### 3. Share link URLs (minor)

When `window.desktopAPI?.isDesktop`, use the web app URL (e.g., `https://fixmytext.com`) instead of `window.location.origin` for shareable links.

---

## Desktop-Specific Features (via Electron)

These features are unavailable in the web version but possible in the desktop app:

- **File > Open** — `dialog.showOpenDialog()` opens native OS file picker
- **File > Save / Save As** — `dialog.showSaveDialog()` writes to disk
- **Native menu bar** — File, Edit, View, Help with keyboard shortcuts (Ctrl+S, Ctrl+O)
- **Drag & drop** files into the window
- **System tray** integration
- **Native OS notifications**
- **Auto-updates** via electron-updater

---

## New Files to Create

### `desktop/package.json`

```json
{
  "name": "fixmytext-desktop",
  "version": "0.1.0",
  "private": true,
  "main": "src/main.js",
  "scripts": {
    "dev": "concurrently \"npm run dev --prefix ../frontend\" \"wait-on http://localhost:3000 && electron .\"",
    "build": "npm run build --prefix ../frontend && electron-builder",
    "build:win": "npm run build --prefix ../frontend && electron-builder --win",
    "build:linux": "npm run build --prefix ../frontend && electron-builder --linux",
    "build:mac": "npm run build --prefix ../frontend && electron-builder --mac"
  },
  "devDependencies": {
    "electron": "^33.0.0",
    "electron-builder": "^25.0.0",
    "concurrently": "^9.0.0",
    "wait-on": "^8.0.0"
  }
}
```

### `desktop/src/main.js`

```js
const { app, BrowserWindow } = require('electron');
const path = require('path');

const isDev = !app.isPackaged;

function createWindow() {
  const win = new BrowserWindow({
    width: 1280,
    height: 800,
    webPreferences: {
      preload: path.join(__dirname, 'preload.js'),
      contextIsolation: true,
      nodeIntegration: false,
    },
  });

  if (isDev) {
    win.loadURL('http://localhost:3000');
    win.webContents.openDevTools();
  } else {
    win.loadFile(path.join(__dirname, '../../frontend/dist/index.html'));
  }
}

app.whenReady().then(createWindow);
app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') app.quit();
});
```

### `desktop/src/preload.js`

```js
const { contextBridge } = require('electron');

contextBridge.exposeInMainWorld('desktopAPI', {
  isDesktop: true,
  platform: process.platform,
});
```

### `desktop/electron-builder.yml`

```yaml
appId: com.fixmytext.desktop
productName: FixMyText
directories:
  output: dist-installers
files:
  - src/**/*
extraResources:
  - from: "../frontend/dist"
    to: "frontend"
    filter: ["**/*"]
win:
  target:
    - nsis
  icon: resources/icon.ico
linux:
  target:
    - deb
    - AppImage
  icon: resources/icon.png
  category: Utility
mac:
  target:
    - dmg
  icon: resources/icon.icns
  category: public.app-category.utilities
nsis:
  oneClick: false
  allowToChangeInstallationDirectory: true
```

---

## Implementation Phases

### Phase 1: Desktop App (Electron)
1. Create `desktop/` directory with package.json, main.js, preload.js
2. Create app icons (ico, icns, png from single source)
3. Write electron-builder.yml
4. Apply 2 frontend changes (vite base path + conditional router)
5. Test dev mode: Vite + Electron together
6. Test production build: build frontend, then electron-builder
7. Verify .exe installer works on Windows

### Phase 2: Cross-Platform CI
8. GitHub Actions matrix workflow (windows/ubuntu/macos runners)
9. Test .deb and AppImage on Linux
10. Test .dmg on macOS (requires Apple Developer account for signing)
11. Configure electron-updater for auto-updates via GitHub Releases

### Phase 3: VS Code Extension (future)
12. Scaffold extension with `yo code`
13. Register WebviewPanel that loads `frontend/dist/`
14. Add message passing for editor integration (insert transformed text)
15. Publish to VS Code Marketplace

### Phase 4: Browser Extension (future)
16. Create MV3 manifest
17. Separate Vite entry point for extension popup/sidepanel
18. Import shared components from `frontend/src/`
19. Publish to Chrome Web Store, Firefox Add-ons, Edge Add-ons

---

## FAQ

### Performance
The app runs identically to Chrome — Electron bundles the same Chromium engine. Memory usage is ~100-150MB (one Chrome tab). For a text tool, this is excellent.

### Offline Capabilities
Core text operations (case conversion, whitespace, word count) work offline since they run client-side. AI features, auth, gamification, history, and payments require the backend (internet connection). The desktop app shows a "no connection" message for backend-dependent features when offline.

### Billing & User Accounts
Desktop users use the **same accounts and subscriptions** as web users. The desktop app connects to the same backend API with the same JWT auth. A premium web user is premium on desktop (and vice versa). The backend cannot distinguish between web and desktop requests. No separate billing system needed.

To add desktop-specific pricing in the future, add a new pass type in the backend subscription system.

### Security
- Frontend code is bundled/minified but still JavaScript (visible to determined users, same as any web app via browser DevTools)
- All business logic, API keys, payment processing, and secrets live on the backend (not exposed)
- Electron runs with `contextIsolation: true` and `nodeIntegration: false` for security
- The preload script acts as a controlled bridge between Node.js and the renderer

### Auto-Updates & Distribution
- **Distribution:** Website downloads, GitHub Releases (free), or app stores (Windows Store, Snap, Mac App Store)
- **Auto-updates:** `electron-updater` checks GitHub Releases for new versions. Users get a notification to restart and update.
- **Signing:** macOS requires Apple Developer account ($99/year) for notarization. Windows Authenticode signing is optional but recommended. Linux needs no signing.

---

## Extension Strategy: Code Sharing

All targets consume the same React build from `frontend/`:

| Target | How it loads the UI | Runtime |
|--------|-------------------|---------|
| Web app | Browser navigates to hosted site | Chrome/Firefox/Edge |
| Desktop app | Electron window loads `frontend/dist/` | Bundled Chromium |
| VS Code extension | WebviewPanel loads `frontend/dist/` | VS Code's Chromium |
| Browser extension | Popup/sidepanel loads subset of React components | Browser engine |

The React codebase is the single source of truth. Platform-specific features are added via:
- `window.desktopAPI` — Electron preload bridge
- `acquireVsCodeApi()` — VS Code webview API
- `chrome.runtime` / `browser.runtime` — Browser extension APIs
