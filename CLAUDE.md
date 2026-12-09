# Gymplan

Single-file web app (index.html) served by GitHub Pages at https://coorpclaudelex.github.io/Gymplan/.

- All app code, data and the inlined html5-qrcode library live in index.html. No build step.
- Bump `APP_VERSION` in index.html on every change: open apps compare it with the deployed file and offer a reload.
- User data lives only in the browser's localStorage (keys `ep3-*`). Never rename those keys without a migration.
- UI text is German.
