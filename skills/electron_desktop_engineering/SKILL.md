# Electron Desktop Engineering

## Process model
- Main process owns OS, network, filesystem and secrets. Renderer is untrusted UI.
- contextIsolation and sandbox on, nodeIntegration off, default-deny permission handlers.
- Preload exposes a minimal, typed API surface — named operations, never raw ipcRenderer.

## IPC discipline
- Validate every IPC payload in main as if it came from the network; the renderer can be compromised by injected content.
- Model messages as discriminated unions with exhaustive handling; unknown variants fail closed.
- Long work runs async with progress and cancellation; never block the main process UI loop.

## Secrets, updates, release
- Secrets stay main-side, encrypted with safeStorage/OS keychain; never in renderer storage or logs.
- Updates over HTTPS with signature verification where certificates exist; for unsigned test builds say so plainly instead of implying trust.
- Crash reporting only with consent and PII scrubbing.
- Test the installed artifact on each OS/architecture, including upgrade with stale cache/profile data, not just the dev build.
