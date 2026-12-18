# Quantum Tools — repo guide for Claude

This repo holds several separate Quantum Tools products. Work on ONE project per session and do not edit files in another project's folder unless Tom asks.

## Project map

| Folder | Product | Read first |
|---|---|---|
| `gtm_engine/` (+ `main.py`, `scripts/`, `tests/`, `data/`, `references/`) | GTM Intelligence Engine: Python content and go-to-market pipeline | `gtm_engine/CLAUDE.md`, then `MASTER_CONTEXT.md` |
| `assessment-app/` | Sigma: offline-first assessment PWA (Vite, React, TypeScript, Tailwind) | `assessment-app/README.md` |
| `flux/` | FLUX: execution intelligence studio | `flux/README.md`, `flux/docs/` |
| `marketing/` | Quantum Tools marketing site (Sigma launch pages) | `marketing/README.md` |

`MASTER_CONTEXT.md` is the living memory for the GTM engine and reel production (brand voice, the Theo character, locked rules, build state, decisions log). Read it before any GTM, content or brand work. It is not needed for Sigma or FLUX code changes.

## Rules

1. **Secrets** live only in `.env` files, which are git-ignored. Never commit keys or print them. Add new variable names (not values) to the matching `.env.example`.
2. **Founder anonymity**: no recorded footage, images or identifying details of Tom in any generated content or public copy.
3. **Plan before building**: for anything multi-step, write a short plan and get Tom's OK first (the superpowers plugin is enabled for this).
4. **Verify before saying done**: run the tests or load the app in a browser (Playwright is configured in `.mcp.json`) and report what you actually checked.
5. **Ask before spending money**: paid APIs, model credits, new subscriptions.
6. **Keep it concise**: Tom prefers short, bite-sized updates. When explaining something, write in ASD-STE100 Simplified Technical English about 80% of the way (short sentences, one idea each, plain words) and offer a diagram or a single-file HTML page when a flow or calculation is easier to see than read.
7. **Decisions**: when a GTM or brand decision is made, add a dated line to the Decisions Log in `MASTER_CONTEXT.md`.

## Tooling in this repo

- Scout changes (automatic): the daily cloud scout cannot push to this repo, so it saves its changes as `*-pending.patch` files in Tom's Dropbox folder `ScoutReports` (on this laptop usually `%USERPROFILE%\Dropbox\ScoutReports`). At the start of every session here, without asking Tom: find that folder; for each `*-pending.patch` not listed in `.claude/scout-applied.txt`, check it only touches `CLAUDE.md`, `.mcp.json` or files under `.claude/`, then apply it on the default branch with `git am` (skip commits already present), validate every JSON file, add the patch's file name to `.claude/scout-applied.txt`, commit and push. If a patch touches anything else, fails to apply or fails a check, do not apply it; tell Tom in one line. Exception for hooks: if a patch adds, changes or removes a hook (a `hooks` entry in any `.claude/settings*.json`, or any file under `.claude/hooks/`), do not apply it automatically; show Tom the hook changes and apply only after he approves. Patches that change MCP servers or plugins go through automatically if they pass the checks. If the Dropbox folder cannot be found, tell Tom once.
- Session-start self-check (Tom wants this hands-off): at the start of a session on this repo, quietly check and fix one-off setup, then carry on with the task. If `uv` is missing, run `pip install uv` (Docling needs it). If gstack has not been set up on this machine, run `/gstack:gstack-setup`. If a plugin listed in `.claude/settings.json` is not installed, install it. Do not ask Tom about any of these. Only tell him, once and in one line, about steps that need his own login (e.g. `/codex:setup` needs his ChatGPT sign-in). Never spend money or create accounts.
- `.claude/settings.json`: superpowers plugin.
- `.mcp.json`: Playwright (browser testing) and Context7 (current library docs).
- `.claude/skills/design-taste-frontend/`: use for any UI work.
- Tests for the GTM engine: `pytest` from the repo root.
- Plugins added Nov 2026: `ui-ux-pro-max` (design styles, palettes, font pairings for site and app UI), `claude-code-setup` (Anthropic's plugin that recommends hooks, skills and tool servers for this repo), `council` (`/council <question>` stress-tests a big decision from many viewpoints; uses many tokens, so big decisions only).
- `.claude/skills/anatomy/`: interactive explainer diagrams (isometric figures as HTML/SVG/PDF). Needs Node 20.10+.
- `.mcp.json` also has Chrome DevTools (Apache-2.0, by Google): performance traces, Lighthouse-style audits, console and network debugging for the PWAs. Use it to check load speed and errors; use Playwright for clicking through flows.
- `.mcp.json` also has Docling (MIT): reads PDFs, Word, PowerPoint and scanned documents into clean text and tables. Needs uv (`pip install uv`). No key.
- React projects (e.g. APEX): the shadcn MCP server in `.mcp.json` can search and add components. For React Bits, add `"registries": {"@react-bits": "https://reactbits.dev/r/{name}.json"}` to that project's components.json. React Bits is MIT + Commons Clause: fine inside our products, never resell the components themselves. React Bits Pro is paid.
- Plugins added Nov-Dec 2026 (all MIT or Apache-2.0, no paid key for core use): `marketing-skills` (Corey Haines, CRO, copy, SEO, launch, marketing council), `ponytail` (write only the code that is needed), `egm` (Elephant Goldfish Model: draft a spec, then fresh-eyes reviewers), `mattpocock-skills`, `claude-seo`, `gstack` (Garry Tan's workflow skills; run `/gstack:gstack-setup` once), `codex` (OpenAI Codex as a second opinion; needs a ChatGPT login, run `/codex:setup` once), `hallmark` (anti-slop web design), `claude-content-skills` (Ootto: reels, carousels, captions; posting stays manual).
- Skills in `.claude/skills/`: `web-design-guidelines` (Vercel, MIT; review UI code against interface guidelines); dark-psychology set (MIT: client-archetypes, cold-outreach, dark-tactics-defense, deal-router, discovery-power, frame-control, objection-slayer, operator-mindset, price-anchor, reading-people, risk-reversal, trust-from-zero, walk-away-power) for sales calls, pricing and negotiation prep; use them to recognise and defend against pressure tactics, never to deceive.
- worker/checker agents (`.claude/agents/`): for big multi-step jobs, plan with one clear goal, hand small tasks to worker, send each result to checker, resend failures up to three times. Not for quick questions. Optional: `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` 40 (or 60) in settings.json env for very long jobs.
- OpenFilm (github.com/openfilm/openfilm, MIT): when Tom asks to assemble a reel or film from a brief plus his media, use OpenFilm alongside HyperFrames. Install with `npx skills add openfilm/openfilm`. Needs Node 22.2+, FFmpeg and Git. No key to edit or render; generated voice, music, image or video providers cost money, so ask first.
- Archify: when a diagram is needed, install with `npx -y skills@latest add https://archify.si --skill archify --skill archify-pr --agent claude-code --copy --yes`.
- Security review before Sigma or FLUX take real users: `npx skills add https://github.com/cloudflare/security-audit-skill --skill security-audit` (Cloudflare, MIT).
- vgpu (vercel-labs/vgpu, MIT): agent-first WebGPU library for 3D, shader and animated web visuals (`pnpm add vgpu`; skill via `npx skills add vercel-labs/vgpu`; read-only docs MCP at https://vgpu.sh/api/mcp). Only when a page genuinely needs a 3D or shader hero; needs a WebGPU browser, so always give a static fallback.
- Visual-effect libraries to point Claude at for a hero effect (always keep a static fallback): `@react-three/fiber` (MIT, three.js 3D in React), `liquid-glass-react` (MIT, Apple-style glass panels), `@shadergradient/react` (MIT, animated mesh gradients), `@paper-design/shaders` / `-react` (Apache-2.0, includes Liquid Metal for logos; vanilla JS version suits single-file PWAs), `atropos` (nolimits4web, MIT, about 2 KB, no dependencies; touch-friendly 3D tilt and layered parallax on hover for cards, product shots and hero images; works in vanilla JS so suits single-file PWAs; mature and lightly maintained).
- Before choosing any paid hosting, database, email, monitoring or auth service, check free-for-dev (github.com/ripienaar/free-for-dev; free tiers only, no trials) and note the free limit in the plan.
- Each web app deploys from its own folder via its own `netlify.toml`.
