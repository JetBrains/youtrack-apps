# AGENTS.md

Monorepo for YouTrack apps tooling (`create-youtrack-app`, `youtrack-app`, `youtrack-workflow-types`), agent skills (`skills/`), and JetBrains-maintained YouTrack apps (`packages/`, `migrated-hub-widgets/`).

## Repository Layout

- `packages/` — npm workspaces with full source code (CLIs, type definitions, and apps/widgets).
- `migrated-hub-widgets/` — compiled legacy Hub widgets without source builds; packed with `./build-app.sh`.
  - Do not edit `migrated-hub-widgets/quick-notes` or `migrated-hub-widgets/report-dashboard-widgets`; their sources are maintained outside this repository.
- `skills/` — the `youtrack-apps-skill` agent skill and its generator.

## Development

1. Use the Node.js version from `.nvmrc` (`nvm use`) and run `npm install` at the repo root.
2. Run lint/build/test scripts inside the relevant package under `packages/`.
3. For `migrated-hub-widgets/*`, pack with `./build-app.sh` inside the widget directory.

## Publishing Apps to JetBrains Marketplace

Publishing is triggered manually on public TeamCity: https://teamcity.jetbrains.com/project/JetBrainsUi_YouTrackApps

- **`packages/*` apps:** each `Publish` configuration runs `npm run release:ci`, which bumps the patch version in `manifest.json` (`public/manifest.json` for `article-feedback`), builds and packs the ZIP, uploads it to JetBrains Marketplace, and pushes a `chore(release)` commit to `main`. Do not bump `manifest.json` manually for these packages.
- **`migrated-hub-widgets/*` apps:** bump `version` in `manifest.json` manually before publishing. `time-tracking-dashboard-widgets` has a manual `Publish` configuration on TeamCity; other widgets in `migrated-hub-widgets/` are packed with `./build-app.sh` and uploaded manually on JetBrains Marketplace.
- **JetBrains maintainers:** after publishing a widget or bundled app to JetBrains Marketplace, complete the internal post-publish steps (bundled archives and production updates) — see internal YouTrack `AGENTS.md`.
