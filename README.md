# UCSDWatch

Watches [UCSD Surplus](https://surplus.ucsd.edu) for new Apple Silicon Mac minis
and sends a push notification (via ntfy) when one appears.

- `check.py` — the watcher (Python stdlib only).
- `seen.json` — listing IDs already reported.
- `.github/workflows/surplus.yml` — runs the check on a schedule.
