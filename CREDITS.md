# Credits

Outside sources and tools used in this repo, with license and commit.

- `package-lock.json` security refresh (2026-12-08): vulnerable transitive packages found with https://github.com/google/osv-scanner (Apache-2.0) v2.7.1, commit 287ee96f01a6d7c13ae69960495e200257541a9a; fixed with `npm audit fix` (no `--force`, `package.json` unchanged). No code copied.
- `.github/dependabot.yml` (npm) — written fresh from GitHub's documented schema; pattern as in https://github.com/dependabot/dependabot-core (MIT), commit fa4269e73b825f77578f742635423b4f2ad9ea72.
- History secret scan with https://github.com/gitleaks/gitleaks (MIT) v8.30.1, commit 5f6ec56cfa6f8c67648d863582c7ae2f206d5c1c, redacted output.
- `AGENTS.md` (2026-12-08): layout follows the AGENTS.md convention, https://github.com/agentsmd/agents.md (MIT), commit d001185d792eb6402a58e4cbef1c228b309ec25d. Content written fresh from this repo's own package.json/README and verified commands; no text copied.
- public/404.html (2026-12-16, coil gather n=16): written fresh; the closest-page suggestion pattern is after https://github.com/OpenNebula/one-docs layouts/_default/404.html (Apache-2.0), commit 6d09d5d2bab5eeb1abf362eed640b4bfecef6185. Idea only, no code copied.

- `.lockfile-lintrc.json`: lockfile policy (npm registry host only, https, integrity hashes, package names match) for lockfile-lint by lirantal/lockfile-lint (Apache-2.0), https://github.com/lirantal/lockfile-lint/tree/f1326633d39deead3b7da949d3286aa55c547444. Config written fresh; no code copied. Run: `npx lockfile-lint@5.1.1`. (coil gather n=18, 2026-12-16)
