# Kothari Camera Bridge

A tiny static page that opens the device camera and sends the captured photo back to the
Kothari Attendance System (Google Apps Script web app) via `window.postMessage`.

Apps Script web apps run inside a sandboxed iframe that is not allowed to use the camera,
so the app opens this page (hosted on GitHub Pages, https) in a popup window instead.

Messages sent to `window.opener`:

| type | payload |
|---|---|
| `kothari-camera-ready` | - |
| `kothari-camera-photo` | `dataUrl` (JPEG, max 960px wide) |
| `kothari-camera-cancel` | - |

The page stores nothing and uploads nothing; the photo only goes to the window that opened it.
