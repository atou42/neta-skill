# Publishing Neta World Web Works

Work `<slug>` segments must use lowercase letters, digits, and hyphens only (e.g., `my-game`). Online work registration, CDN publishing, and cover screenshots require `COHUB_SPACE_ID` and `COHUB_EXECUTION_TOKEN` inside the target world sandbox—**never run `neta work publish web` bare in an ordinary local directory** (registration is skipped and `previewUrl` will be absent).

## 1. End-to-End Publish from a Local Host

Resolve the target world `<target>` (`world_...` or `<spaceId>`) via `neta spaces ls --json` or the user's Studio URL. For projects with a build step, run the build locally first (e.g., producing `./dist`).

```bash
target=world_xxxxxxxxxxxxxxxxxxxxxxxxxx

# 1) Initialize the web work stub in the target world and read data.workDir (normalized to works/webs/<slug> in newer worlds)
neta -s "$target" run -- node /mods/neta/neta work init web works/web/my-game --title "My Game"

# 2) Upload static files into data.workDir on the target world (directory contents land under --dir)
work_dir=works/webs/my-game
neta -s "$target" spaces files upload ./dist --dir "$work_dir/dist" --json

# 3) Publish inside the target world sandbox and write meta.json.preview
neta -s "$target" run -- node /mods/neta/neta work publish web "$work_dir" --from "$work_dir/dist"
```

When already running inside the target world's cloud sandbox, omit the outer `neta -s "$target" run --` wrapper and run `node /mods/neta/neta …` directly.

## 2. Key Rules & Troubleshooting

- **Layout & entry**: If `index.html` and static assets sit directly in `$work_dir`, upload to `$work_dir` and omit `--from`. Pass `--entry <relative-file>` when the entry file is not named `index.html`.
- **Missing world slug (`world_slug_required`)**: Derive a short, readable kebab-case slug from the world's name or theme (romanize non-Latin names; never use `world_...` or a UUID), set it, and retry publish:
  ```bash
  neta -s "$target" run -- node /mods/neta/neta world slug set misty-harbor
  ```
- **In-place updates**: Re-upload updated static files and re-run `work publish web` on the same `$work_dir` to preserve the existing work ID and metadata. Never hand-edit `meta.json` or write into `/public`.
- **Relative paths & world phone**: Always reference assets with relative paths (`./assets/app.js`), never root-relative `/assets/...` (the CDN serves works under a subpath). If the world phone is enabled, first publish places the app on the home screen and draws an icon (`data.phoneApp`); for widgets and opening apps, see `neta help work-web`, `phone-widget`, and `opening-app`.
- **QA & handoff**: Verify against [publish-qa.md](publish-qa.md), confirm the returned `data.previewUrl` opens cleanly, and deliver using [publish-card.md](publish-card.md).
