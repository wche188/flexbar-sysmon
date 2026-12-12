# Flexbar SysMon

CPU, RAM and GPU progress bars for the ENIAC Flexbar, drawn live on a wide key.

Two key types:
- **CPU / RAM / GPU** — direct-draw page key
- **CPU / RAM / GPU (bar)** — normal display key for the home page / fixed bar, shows without selecting it first

Redraws once per second. RAM usage uses the macOS Activity Monitor method (app + wired + compressed), not total-minus-free.

## Install
Copy this folder to `~/Library/Application Support/FlexDesigner/data/plugins/com.jun.sysmon/` (canvas dependency required in node_modules), restart FlexDesigner, drag the key onto your bar and upload.

macOS only.
