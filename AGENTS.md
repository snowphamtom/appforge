<!-- Format follows the AGENTS.md convention, https://github.com/agentsmd/agents.md (MIT), commit d001185d792eb6402a58e4cbef1c228b309ec25d. Text written fresh from this repo's package.json/README; nothing copied. -->
# AGENTS.md — AppForge

Guidance for coding agents working in this repo. Humans: see README.md.

## What this is
Vite + React + TypeScript app: prompt → one self-contained HTML app you can remix in a sandboxed iframe. Includes StoryForge mode. The LLM route (`server/`, Vite middleware) works only under `npm run dev`; static builds and GitHub Pages use the local templates in `src/lib/generator.ts`.

## Commands (from package.json)
| Command | Purpose |
|---|---|
| `npm ci` | Install from the lockfile |
| `npm run dev` | Dev server on 0.0.0.0:5173 with the `/api/generate` middleware |
| `npm run build` | `tsc -b && vite build` (static, no LLM route) |
| `npm run build:pages` | Same with `GITHUB_PAGES=1` (base `/appforge/`) |
| `npm run lint` | oxlint |
| `npm run preview` | Serve the build |

There is no test script. Before committing, run `npm run build` and `npm run lint` (both exit 0 on 2026-12-08; lint reports warnings only).

## Rules
- Never read, print or commit `.env` / `.env.local`. API keys stay server-side; `.env.example` lists the variable names.
- Keep the template fallback working: a missing key, network error or static host must still produce an app.
- Convex (`convex/`), Firecrawl and AgentMail parts are stubs; don't describe them as live.
- Small, reversible commits. Update `package-lock.json` with any dependency change. Record outside code in CREDITS.md.
