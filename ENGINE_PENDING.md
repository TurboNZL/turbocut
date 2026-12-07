# Engine changes that need a decision

The engine moved 845cd00 -> b87d5e1. The pin was not moved because of the files below.

## Edited here and changed in the engine (could not be merged by machine; the app's copy was left alone)
- `device-share/electron/share.cjs`
- `device-share/src/app/share.ts`
- `device-share/src/app/receive.ts`
- `device-share/src/app/pull.ts`
- `device-share/test/share.test.ts`
- `device-share/test/pull.test.ts`
- `recent-projects/src/app/recent.ts`
- `recent-projects/src/app/projectFiles.ts`
- `recent-projects/electron/projectFiles.cjs`
- `recent-projects/test/projectFiles.test.ts`

See what changed: `node scripts/engine-diff.mjs . --show` from an engine checkout (or `git diff 845cd00 b87d5e1 -- modules/` in the engine). Merge by hand, then run `engine-sync.mjs --write` again.
## Also available, not applied (clean, but code that nobody has run here)
- `prebuilt-release/scripts/ci/reuse-build.mjs`, `prebuilt-release/test/reuseBuild.test.ts` (this app's copy still equals the old engine version; `engine-sync.mjs --write` takes them).
- TurboCut is the **source** of `device-share`, `recent-projects` and `prebuilt-release`: for those, a conflict can mean the engine's copy needs the app's newer code (port back), not the other way round. Decide per file.
