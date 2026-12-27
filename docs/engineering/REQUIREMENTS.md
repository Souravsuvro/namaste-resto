# Requirements completion register — namaste-resto

| Field | Value |
|---|---|
| Repository | [Souravsuvro/namaste-resto](https://github.com/Souravsuvro/namaste-resto) |
| Default branch | `main` |
| Visibility | public |
| Primary language | HTML |
| Last push seen | 2026-10-26 |
| Audit date | 2026-12-27 |
| Auditor | Requirements pass under the github-ops rules. Tree, README, and open PRs. Not a runtime test. |
| Source of truth | This file for scope. Existing non-boilerplate `AGENTS.md` / `CLAUDE.md` / `PLANNING.md` still win on contributor mechanics. |

## Purpose

Namaste Resto marketing site and related services for the Indian restaurant and pub in Gien, France. Shares business facts with the ordering app but is its own repo.

- **Live:** No homepage in metadata.
- **Host:** Not assumed. `frontend/`, `docker-compose.yml`, `business-data.json`.
- **Stack evidence:** HTML/JS frontend plus compose. Branch `shopify-theme` is a theme experiment, not the default.
- **GitHub description:** Namaste Resto - Premium Indian Restaurant & Pub Website / React.js + Node.js / Gien, France 🍛🍺

## How a human or an agent must use this file

1. Do not start work that has no requirement ID below.
2. If the task is missing, add a requirement with status `NOT_STARTED` in the same PR, before the code.
3. Do not move a requirement to `DONE` without evidence (path, test command, or URL).
4. Status values: `DONE`, `PARTIAL`, `NOT_STARTED`, `FROZEN`, `OUT_OF_SCOPE`, `OPEN`, `UNVERIFIED`.
5. `OPEN` means an existing branch or pull request already tracks it. Do not start a second solution.
6. Do not merge to the default branch unless the owner explicitly says to merge.
7. Bot branches are not product branches: `dependabot/*`, `imgbot`, `gh-pages`. Never commit product work onto them.

## Branches at audit time

Human or long-lived branches (this register is committed here):

- `fix/phase-1-real-business-data`
- `main` **(default)**
- `shopify-theme`

Bot or publish branches (left untouched on purpose):

- `dependabot/npm_and_yarn/frontend/npm_and_yarn-7ae87baf5f`
- `dependabot/npm_and_yarn/frontend/npm_and_yarn-e6386c2419`

## Open pull requests (do not merge from a docs pass)

- #3 Bump swiper from 11.2.10 to 14.3.0 in /frontend in the npm_and_yarn group across 1 directory (`dependabot/npm_and_yarn/frontend/npm_and_yarn-7ae87baf5f` → `main`)
- #2 Bump vite from 5.4.21 to 8.3.5 in /frontend in the npm_and_yarn group across 1 directory (`dependabot/npm_and_yarn/frontend/npm_and_yarn-e6386c2419` → `main`)

## Register

### REQ-NR-001 — business-data.json is the fact source

- **Status:** `PARTIAL`
- **Priority:** P0
- **Statement:** Name, address, phone, hours, and menu facts shall come from `business-data.json` (and the phase-1 branch if it is newer). Agents shall not invent a second address.
- **Rationale:** A fix branch `fix/phase-1-real-business-data` exists because facts were wrong before.
- **Acceptance:**
  - [x] `business-data.json` exists
  - [x] Branch `fix/phase-1-real-business-data` exists
  - [ ] Not merged; facts not re-proofed here
- **Evidence:** Root tree; branch list.
- **Stop rule:** Do not contradict namaste-gien's postcode 45500 facts. If files disagree, stop.

### REQ-NR-002 — Shopify theme branch is optional

- **Status:** `OPEN`
- **Priority:** P1
- **Statement:** `shopify-theme` shall not replace `main`. It is an experiment until a requirement promotes it.
- **Rationale:** Two storefronts would split the restaurant's source of truth.
- **Acceptance:**
  - [x] Both `main` and `shopify-theme` exist
- **Evidence:** Branch list.
- **Stop rule:** Do not merge `shopify-theme` into `main` as cleanup.

## Toolchain — what is allowed to touch this repository

These tools are connected to the owner. They are not all in scope here.

| Tool | Rule for this repo |
|---|---|
| GitHub (`github-ops`) | Source of truth. Read this register before editing. Do not merge to the default branch, force-push, delete branches, or close issues without an explicit instruction. |
| Python PEP 8 reviewer | Does not apply. Do not reformat this repo with PEP 8 or Black. |
| Vercel | Not evidenced at the repo root. Do not add Vercel as a drive-by. |
| Netlify | Not evidenced. Do not add Netlify beside an existing host. |
| Figma | Design reference only if a file URL is already in the repo. Do not redesign the UI from a blank file. |
| HyperFrames by HeyGen | Video only if a requirement ID in this register asks for video. |
| Metricool, Canva, Gamma | Marketing side-tools. Do not import their exports as application source, and do not put client tokens in git. |
| Whop | Not a payment rail unless a requirement names Whop. |
| ClickUp, Excalidraw, Google Drive | Notes, diagrams, and assets. They do not override this register. Do not dump Drive folders into the repo. |
| Wix | Only if this register or `wix.config.json` / `wix-blocks/` says this is a Wix app. |

If a tool is not named by a requirement, leave it alone.

## Verification note

This audit did not install dependencies, run test suites, or click through production. `DONE` means the repository already documents or contains the artifact. `PARTIAL` means the contract is written and the behavior was not re-executed. Re-check before telling a client the feature is finished.
