# OpsKit

Everyday calculators for storage, server &amp; network admins — all client-side, no backend.

**Tools**
- **RAID** — usable capacity, fault tolerance &amp; efficiency for RAID 0/1/5/6/10
- **Capacity** — predicts when a disk hits your warn %&nbsp;and 100% full, with a projection chart
- **Disk Viz** — paste `du -h` output and rank folders by size
- **Backup** — 3-2-1 rule, RPO/RTO, retention &amp; storage estimate
- **Subnet** — IPv4 + CIDR → network, broadcast, host range, mask, wildcard
- **Cron** — build a cron schedule and explain any expression in plain English

## Deploy on GitHub Pages

1. Put `index.html` (and `.nojekyll`) in the repo root.
2. Repo **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main` / root.
3. Live at `https://<username>.github.io/<repo>/` in a minute or two.

It's a single `index.html` with no build step — everything runs in the browser.
