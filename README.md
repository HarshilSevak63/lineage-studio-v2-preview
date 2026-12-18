# Lineage Studio verification site

[Open the preview](https://harshilsevak63.github.io/lineage-studio-v2-preview/) · [Check the deployed commit](https://harshilsevak63.github.io/lineage-studio-v2-preview/preview-revision.txt) · [View deployment runs](https://github.com/HarshilSevak63/lineage-studio-v2-preview/actions/workflows/codex-pages.yml)

The preview builds the latest commit on [codex/graphite-ember](https://github.com/HarshilSevak63/lineage-studio-v2/tree/codex/graphite-ember) in the public Lineage Studio repository. The workflow runs TypeScript checks, unit tests and the production build before publishing the static app to GitHub Pages.

## Refresh the preview

Each push to the Codex branch automatically triggers a preview build. To refresh manually, open [Verify Codex on GitHub Pages](https://github.com/HarshilSevak63/lineage-studio-v2-preview/actions/workflows/codex-pages.yml), select **Run workflow**, leave the workflow branch set to **main** and run it. The checkout step always uses the Codex branch of the app. Changes to the workflow file also trigger a deployment.

This repository uses GitHub Actions as its Pages source. No cross-repository write credential is required. The production site remains separate. The database bridge must run locally if you wish to test live connections.
