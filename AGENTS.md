# AGENTS.md — OnChain-Aviation (onchain.aero)

Public marketing site for OnChain Aviation LLC. GitHub Pages + `CNAME` → `onchain.aero`.
This is **not** the maintenance product (`OCAviation/amt-agent`) and **not** the private context pack (`OCAviation/onchain-context`).

Business facts: `OCAviation/onchain-context` → `00_START_HERE.md` then `00_SHARED_SURFACES.md`.
Prefer a PR for copy changes. `main` is live.

## What this repo is

Static HTML with one shared stylesheet (`assets/site.css`) and one script (`assets/d2-page.js`):

- `index.html` — homepage
- `aircraft-management.html`, `aog.html`, `technical-services.html`, `consulting.html` — the four services
- `platform.html`, `about.html`, `fleet.html`, `government.html`, `faq.html`, `contact.html`, `journal/`
- `gulfstreamguru.html` — founder page
- `login.html`, `privacy.html`, `eula.html`, `404.html`

No app server. Do not turn this into amt-agent.

## Brand lock — E2 (8 Dec 2026; replaces the 31 Aug 2026 lock)

Master copy: Knowledge Base `08_Branding_&_Assets/BRAND_LOCK.md` and `OnChain Aviation - Brand Standard v5 (E2).md`.

Words

- Tagline: **Elite Gulfstream Maintenance. *Future-Forward.***
- Experience: **25 years in aviation maintenance, 20 of them on Gulfstream.** Never "25 years on Gulfstream". "22+" is retired.
- Coverage: GIV through G800, including the G280 family.
- Credentials: FAA A&P · USMC veteran · VOSB · NBAA member · Part 145 application in progress.
- Public location: Savannah, Georgia · KSAV. One geography line: "Mobile across the Southeast by road; elsewhere in the continental U.S. by arrangement."
- Services, fixed names and order: Aircraft Management · 24/7 AoG Response · Technical Services · Ops & AI Consulting.
- "AoG" in prose and buttons; "AOG" only in all-caps mono labels. US spelling throughout.
- "Powered by IronFleet" is on the shop brand. OnChain leads; IronFleet endorses.
- Do **not** claim: IA, SDVOSB, Part 145 as held, a hangar or facility, combat veteran, Navy, staffed CAMO/135, fleet DoM.
- No blockchain / on-chain / immutable / token language beyond the two existing "Is this blockchain?" answers. No AI-predictive or percentage claims.
- No customer names, tail numbers, contract dollars or books.

Look

- Type: Instrument Serif (display; one italic cognac phrase per headline, class `grad`), Instrument Sans (body, buttons), Space Mono (labels, data). Outfit is retired.
- Grounds: dark `#0A0A0B` and paper `#FAFAF8`. Hairline rules, square corners, no shadows, no gradients on type or panels.
- Photography: black and white, one hero photograph per page.
- Logo (interim, 8 Dec 2026): the PAPI mark — four squares in service-color order over a runway line — with the Instrument Serif wordmark. Inline SVG `.brand-mark` in the header; files in `assets/logos/`. The boxed OA is retired.
- Four colors, one job each. Use the tokens, not hex values:

| Token | Job | Service |
|---|---|---|
| `--accent` (cognac) | Brand accent, progress | Aircraft Management |
| `--aog` (red) | Live, urgent, the hotline | AoG Response |
| `--teal` (green) | Verified, current, available | Technical Services |
| `--purple` | Intelligence layer, booking | Ops & AI Consulting |

- Color appears as a short rule, a label, a chip (`.chip`) or a bar. Never as a background or card fill.
- A service page sets its color once: `<main id="main" data-svc="mgmt|aog|tech|ai">`.

If copy or styling conflicts with the lock, the lock wins. Ask Mike before changing the lock.

## Agent seats

| Seat | Use |
|---|---|
| Grok app | Messaging, positioning, draft copy. |
| Cursor / Grok CLI | Edit HTML in this folder only. `grok -c` from this clone. |
| Grok Bot | GitHub `OCAviation/OnChain-Aviation` PRs. |

Do not edit site copy inside `~/Documents/Claude/Projects/OnChain Aviation` and call it shipped. Ship is this repo.

## Do

- Match existing voice and layout. Small diffs.
- Keep legal pages (`privacy.html`, `eula.html`) boring and accurate.
- After a change, fill `HANDOFF.md` or the same skeleton in the PR.

## Do not

- Add blockchain / tokenization / live-ledger claims to shop pages.
- Publish customer tails, contract dollars, or books.
- Point homepage CTAs at unfinished product as if it were generally available.
- Mix amt-agent Python into this tree.

## Done looks like

- Pages still open as static HTML.
- Lock lines above still true on every page.
- CNAME still `onchain.aero`.
