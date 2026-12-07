# 🎅 Wichteln 2026

Static secret Santa page. Each person picks their name, enters `Xmas-2026-<Name>` and sees who they gift.
Results are AES-GCM encrypted per person in `assignments.js`, so the draw is not readable in the source.

## Deploy
GitHub → Settings → Pages → Deploy from branch → `main` / root.

## New draw
```
node tools/build.mjs
```
(Prints nothing about the draw. Commit the new `assignments.js`.)

## Rules
Fun secret Santa, max. 5 € per person.
