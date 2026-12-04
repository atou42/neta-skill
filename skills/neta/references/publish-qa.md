# Web Work Experience & Pre-Launch QA

Validate according to the work's actual purpose before and after publishing, without imposing unrelated chrome or redesigns.

## Purpose-Specific Checks

| Category | Core Checks |
| --- | --- |
| Reports / Portfolios | Above-the-fold summary is clear; charts, media previews, and download links work |
| Games | Clear start entry; complete one core gameplay loop plus restart; verify touch controls and viewport on mobile |
| Editors / Generators | Test with real input; verify loading, error, and success states plus result export/download |
| Data / Interactive Tools | Helpful empty state on first visit; read, submit, and page reload preserve expected state |

## Platform & Share Preview Checks

- **Relative paths & routing**: Load all scripts, stylesheets, images, audio/video, and fonts via relative paths to avoid 404s under CDN subpaths. Studio opens works with `?lang=<locale>`; use `history.pushState` for internal view switches so query parameters stay intact.
- **World phone mode (when `data.phoneApp` is present)**: The world phone renders apps inside a 390×844 portrait iframe with no system top bar. Draw an in-app header back button; on the root view (`!history.state`), close the app via `parent.postMessage({ protocol: "cohub.app.runtime", version: 1, type: "close.request" }, "*")`.
- **External APIs & error states**: If calling remote endpoints, verify HTTPS, CORS (`*.cohub.run` / `neta.art` origins), and auth flows; preserve user input on error.
- **Social share preview**: Check `<title>`, description, favicon, and work cover (if auto-screenshot fails or a custom cover is preferred, set a PNG via `work thumbnail set`).
