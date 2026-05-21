# zeo-site / assets branch

This branch holds the **blog post images** scraped from zeo.nl, served via
raw.githubusercontent.com to the Next.js site on the `main` branch.

Do **not** merge this branch into main. It's an orphan branch — no shared history.

## Layout

```
<slug>/<filename>
```

## Refresh

Run `node scripts/stage-assets-branch.mjs` from the main branch, then follow
`GITHUB-SETUP.md` to force-push this directory to the `assets` branch.

## Stats

- 276 files
- 34.87 MB total
