# Tally

Project + resource scheduling for architecture firms. Timesheets, phase planning, and a Gantt timeline.

`index.html` is the whole app. The `vendor/` folder holds the PDF reader (pdf.js, Apache-2.0) that
Import schedule uses for .pdf files. Data lives in Supabase.

## Hosting on GitHub Pages

1. Upload to the repo root: `index.html`, the `vendor/` folder, and this `README.md`.
2. Settings → Pages → Source: **Deploy from a branch** → `main` / `(root)` → Save.
3. Live at https://pjohnsonai3.github.io/tally/

## Updating

Replace `index.html` (and `vendor/` if it changed) and commit. Pages redeploys in about a minute.
Hard-refresh (Cmd-Shift-R) if you still see the old version.

## Access

The repo is public, so the Supabase publishable key is readable. That is safe **only** because:

- RLS is enabled on `claire_state`
- both policies are scoped `to authenticated`, not `anon`
- self-signup is disabled in Supabase (invite users via Authentication → Users)

If any of those three change, the workspace becomes world-writable.
