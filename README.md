# orbit-ac

Auto-update channel for the **Orbit** loader (Animal Company).

`Orbit.exe` checks `manifest.json` on launch and pulls a newer `Code/bridge.js` /
`Code/orbit.protected.js` into `%LOCALAPPDATA%\Orbit\Code` only when the SHA-256
changes. When a game update breaks the bridge, push a fresh build here and every
copy of `Orbit.exe` self-updates — no need to re-share the exe.

## Files
- `manifest.json` — version + sha256 of each file (the exe reads this first)
- `Code/bridge.js` — current frida-il2cpp-bridge (live for this game build)
- `Code/orbit.protected.js` — obfuscated menu (the shareable build)

## Publishing an update
After regenerating `orbit.protected.js` (`node build/protect.js`) and confirming a
working `bridge.js`, run `publish_update.ps1` from the Orbit folder — it recomputes
the hashes, bumps `manifest.json`, and pushes here.
