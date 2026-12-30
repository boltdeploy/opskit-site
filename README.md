# StorageKit

Everyday calculators for storage &amp; server admins — all client-side, no backend.

**Tools**
- **RAID Calc** — usable capacity, fault tolerance &amp; efficiency for RAID 0/1/5/6/10
- **Capacity Planner** — predicts when a disk hits 85% and 100% full, with a projection chart
- **Disk Viz** — paste `du -h` output and rank folders by size
- **Backup Planner** — 3-2-1 rule, RPO/RTO, retention &amp; storage estimate

## Deploy on GitHub Pages

1. Create a new repo, e.g. **`storagekit-site`**.
2. Upload `index.html` (and `.nojekyll`) to the repo root.
3. Repo **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main` / root.
4. Live at `https://<username>.github.io/storagekit-site/` in a minute or two.

### Or with git

```bash
git clone https://github.com/<username>/storagekit-site.git
cd storagekit-site
# copy index.html and .nojekyll in here
git add .
git commit -m "Add StorageKit"
git push origin main
```

It's a single `index.html` with no build step — everything runs in the browser.
