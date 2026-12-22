# Quiwe Web Receiver

Modern multi-device Web Receiver for **Quiwe**, redesigned from `web-receiver` with the official **Quiwe** dark-forest theme, weather-cloud icon (`app-logo.png`), and pre-entry authentication gate.

## Credentials
- **User ID:** `0001`
- **Password:** `0001`
*(Default legacy `admin` / `admin` login is blocked on the portal gate; real non-admin Sub-Receiver accounts still authenticate directly against `/api/auth/receiver/login`.)*

## Files
- `web-receiver/index.html` — Single-file Quiwe Web Receiver (sign-in gate, 6-digit pairing OTP panel with progress timer, responsive multi-device card grid, WebRTC + Socket.IO auto-reconnect, camera/quality/data-saver controls, audio/video toggles, snapshot & `.webm` local recording, collapsible diagnostics).
- `web-receiver/app-logo.png` — Official Quiwe app icon (`300x300` PNG).
- `Quiwe-Web-Receiver.zip` — Ready-to-deploy archive matching the `web-receiver/` folder layout.

## Deployment
- **On your existing backend (`https://3naq2cty2dtb7iu5c6x5mneyv4.srv.us/receiver`):** Replace the server's `web-receiver/` directory with `web-receiver/index.html` and `web-receiver/app-logo.png` (same-origin `/api` and `/socket.io/socket.io.js` are detected automatically).
- **Standalone / local preview:** Opening `web-receiver/index.html` elsewhere automatically targets `https://3naq2cty2dtb7iu5c6x5mneyv4.srv.us` and embeds a fallback PNG icon.
