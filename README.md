
# Streamer Journey — ReachConf Edition (GitHub Pages, No Build)

**What’s new**
- ReachConf branding (favicon + header logos)
- “How to Play” modal
- **Seeded RNG toggle** for reproducible demo runs
- v2 rules: 30 levels, boss every 6, stacking gear, rewards screen, scoring,
  energy drinks usable in shop and combat.

## Deploy
1) Create a public GitHub repository.
2) Upload `index.html`, `404.html`, `reachconf-shield.png`, and `reachconf-mark.png` to the **repo root** and commit.
3) In **Settings → Pages**, set **Source: Deploy from a branch**, choose `main` and `/ (root)`.
4) Your site will publish at `https://<your-username>.github.io/<repo>/`.

## Seeding
- Toggle **Seeded RNG** in the header and type any seed string (e.g., `reachconf-demo-1`) to make runs deterministic.
