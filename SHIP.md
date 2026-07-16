# Ship Orbit

Run releases from `C:\Users\david\Laboratory\orbit`.

## Required pipeline

1. Verify the standalone site and all local assets.
2. Commit on `main`.
3. Push `origin main`.
4. Create a `.7z` backup in `D:\BACKUP\CODE Backups\orbit\`.

Backup names must follow:

```text
orbit_YYYY-MM-DD_<short-sha>_<commit-slug>.7z
```

Exclude `.git`, `node_modules`, `dist`, `.next`, and `.vercel` from the archive. Never push a release without its backup. Report the commit, remote, and full backup path.

## Verification

- `/` returns the Orbit Veil shell.
- `assets/index-2YwmtxR8.js` loads.
- `assets/propagator.worker-3-mRdXyn.js` loads.
- `data/tle-snapshot.txt` remains fixed-width and parseable.
- `textures/earth-day.jpg`, `textures/earth-night.jpg`, and `logo.svg` load.
- The rendered page reports tracked objects and exposes the Layers controls.
