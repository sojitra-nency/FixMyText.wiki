# Desktop Strategy

Electron desktop app, VS Code extension, and browser extension roadmap.

---

## Architecture

All targets wrap the same React + Vite frontend and connect to the same remote FastAPI backend. No local backend is needed.

```
┌──────────────────────────────────────────────────────────┐
│                    React + Vite Frontend                  │
│                    (shared codebase)                      │
└──────────┬──────────┬──────────┬──────────┬──────────────┘
           │          │          │          │
     ┌─────▼────┐ ┌───▼───┐ ┌───▼───┐ ┌───▼──────┐
     │ Browser  │ │Electron│ │VS Code│ │ Browser  │
     │ (Web)    │ │Desktop │ │Ext.   │ │ Extension│
     └──────────┘ └────────┘ └───────┘ └──────────┘
           │          │          │          │
           └──────────┴──────────┴──────────┘
                          │
                    ┌─────▼──────┐
                    │  FastAPI   │
                    │  Backend   │
                    └────────────┘
```

| Target | Load Method | Runtime |
|--------|-------------|---------|
| Web | Browser navigates | Chrome / Firefox / Edge |
| Desktop | Electron window | Bundled Chromium |
| VS Code | WebviewPanel | VS Code's Chromium |
| Browser Extension | Popup / sidepanel | Browser engine |

Accounts are shared — web and desktop users authenticate with the same JWT system.

---

## Why Electron

| Factor | Electron | Tauri |
|--------|----------|-------|
| **Code reuse** | Same React build, shares code with VS Code extension | Requires separate frontend adapter |
| **Ecosystem** | Mature packaging, auto-updater, large community | Smaller ecosystem |
| **Bundle size** | ~80–120 MB (acceptable for remote API architecture) | ~5–10 MB |
| **Web APIs** | Full Chromium — no compatibility issues | WebView2/WebKitGTK — potential gaps |

The larger bundle size is acceptable since the app relies on a remote backend — no local processing overhead.

---

## Phase 1: Electron Desktop App

### Required Frontend Changes

1. **Vite config** — set `base: './'` for relative asset paths (`file://` protocol)
2. **React Router** — conditional `HashRouter` in Electron, `BrowserRouter` on web
3. **Share links** — use `https://fixmytext.com` instead of `window.location.origin`

### Desktop-Specific Features

- **File dialogs** — File > Open / Save for text files
- **Native menu bar** — File, Edit, View, Help menus
- **Drag & drop** — Drop text files onto the app
- **System tray** — Quick access from taskbar
- **Native notifications** — OS-level alerts
- **Auto-updates** — via `electron-updater`

### Packaging

| Platform | Format |
|----------|--------|
| Windows | `.exe` (NSIS installer) |
| macOS | `.dmg` |
| Linux | `.deb`, `.AppImage` |

---

## Phase 2: Cross-Platform CI/CD

### GitHub Actions Matrix Build

```yaml
strategy:
  matrix:
    os: [windows-latest, ubuntu-latest, macos-latest]
```

- Build Electron app for all three platforms
- Publish releases with installers
- Auto-update feed via `electron-updater` + GitHub Releases

---

## Phase 3: VS Code Extension

### Architecture

- **WebviewPanel** loads the same React build from `frontend/dist/`
- Panel opens in a VS Code tab (like the built-in Markdown preview)

### Editor Integration

- **Insert transformed text** — apply transformation to selected text, replace in editor
- **Command palette** — `FixMyText: Uppercase`, `FixMyText: Summarize`, etc.
- **Context menu** — right-click selected text → FixMyText submenu
- **Keyboard shortcuts** — configurable bindings for frequent tools

### Shared Code

The VS Code extension reuses the same React components and API client. Only the shell (WebviewPanel setup, VS Code API bridge) is extension-specific.

---

## Phase 4: Browser Extension

### Manifest V3

Compatible with Chrome, Firefox, and Edge.

### UI Options

| Surface | Description |
|---------|-------------|
| **Popup** | Click extension icon → mini tool panel |
| **Sidepanel** | Full sidebar with complete tool set |
| **Context menu** | Right-click selected text → transform |

### Shared Components

Reuses the same React components as the web app. Only the extension shell (popup/sidepanel setup, `chrome.tabs` API) is extension-specific.

### Permissions

- `activeTab` — access selected text on the current page
- `contextMenus` — right-click integration
- `storage` — persist preferences locally
- No broad host permissions needed (backend handles all processing)

---

## Implementation Priority

| Phase | Effort | Value | Status |
|-------|--------|-------|--------|
| Phase 1: Electron | Medium | Desktop presence, offline-capable UI | Planned |
| Phase 2: CI/CD | Low | Automated releases for all platforms | Planned |
| Phase 3: VS Code | Medium | Developer audience, editor integration | Planned |
| Phase 4: Browser Ext. | Medium | Broadest reach, context menu UX | Planned |
