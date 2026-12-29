# Debian Drive PWA

Deploy the **contents** of this folder to the root of a GitHub Pages site (or another HTTPS static host). Then open the HTTPS site in Chrome on Android and choose **Install app** / **Add to Home screen**.

The web app manifest supplies Debian Drive name, theme and custom red-on-black app icons (192px and 512px), avoiding the generic grey globe. The SVG is also used as the browser tab favicon.

The service worker caches only the app shell and icon assets. It does **not** cache GitHub API responses, tokens, or user files. The app still needs an internet connection for GitHub storage and its CDN preview libraries.

Camera QR scanning needs a secure context: use the HTTPS GitHub Pages URL, not a `file://` copy. Grant camera permission when Chrome asks. PWA installation and service workers do not work from a local file.

Keep `index.html`, `manifest.webmanifest`, `sw.js`, and the `icons/` folder together at the same site path. If deployed in a subfolder, the relative paths and service-worker scope are designed to work from that folder.
