# Loop: Evergreen Guides

Started Nov 9, 2026. Builds the `/voting/` guides in `docs/guides-plan.md`, to the standards in `docs/editorial-standards.md`.
This file holds the pass list, the log, and a Resume Here block at the end. The research details live in `docs/research/`.

## Method (Every Research Pass)

1. **Leads:** one prompt to Perplexity (project "VoteSticker.org Research", Search mode) or ChatGPT, run in Chrome through the
   Claude in Chrome extension. The answer gives leads only and is never a source.
2. **Sources:** every row is read on official pages: the statute on the legislature's site (or the state's official code), plus
   the election office's plain-language page where there is one. Use Chrome where WebFetch is blocked. No Firecrawl.
3. **Errors:** list where the Perplexity answer, NCSL or the EAC disagree with what the official pages say.
4. **Spanish:** follow `docs/spanish-style.md`. Polling place is "lugar de votación", never "casilla" (decided Oct 31).

## Passes

| Pass | What | Status |
|---|---|---|
| 1 | Editorial standards and guides plan | Done Nov 9 (`03a97d6`) |
| 2 to 4 | Runoff guide: state research, draft, three fact checks, visuals spec | Done Nov 9 to 10 |
| 5 | Runoff guide live in English and Spanish; share cards | Done Nov 10 (`8955355`, `c977022`) |
| 6 | Primaries research batch 1: AL to KS plus DC (17 rows) | Done Nov 14 (`eb0f6f3`) |
| 7 | Primaries research batch 2: KY to ND (18 rows) | Done Nov 16 |
| 8 | Primaries research batch 3: OH to WY (16 rows) | Next |
| 9 | Merge all 51 rows, recount types, settle AK (Ballot Measure 2) and DC (Initiative 83) | After 8 |
| 10 | Drafts: primary elections guide, open and closed primaries guide (EN, then ES) | Mar to Jun 2027 per plan |

Dates outside this loop: Dec 1 review (between-elections mode, 2026 archive labels, `build/election.json` for the next cycle).

## Log

### November 16: Pass 7 Setup

- Wrote this file. The guides work had no loop doc; the last Resume Here block, in `LOOP-county-and-mail.md`, points to the
  election-season loops.
- Batch 1 Spanish fix: six "casilla" phrases in `primaries-states-batch1.json` changed to "lugar de votación".

### November 16: Pass 7, Primaries Batch 2

- Leads from Perplexity, ChatGPT and Gemini with one prompt (`docs/research/primaries-batch2-prompt.md`). Perplexity was
  best; ChatGPT answered only a citations-only version; Gemini had no search. Added standing instructions to the ChatGPT
  "Votesticker" project.
- 18 rows read on official pages: `docs/research/primaries-states-batch2.json`. Findings, conflicts and the tool
  comparison are in the Batch 2 section of `docs/research/guide-open-closed-primaries.md`.

### November 16: Batch 2 Open Items

- Researched the batch 2 open items (Batch 2 Open Items section of the research doc). Corrections: Mississippi's
  §23-15-575 is now a crossover ban, not an intent rule; Louisiana's U.S. House exception is for 2026 only.
- Gemini (regular chat) had no live search again. Next time, test Deep Research with Google Search checked under Sources.

## Resume Here

Next: pass 8, batch 3 (OH to WY, 16 rows). Send the prompt to Perplexity first, and to ChatGPT and Gemini for comparison.
Before the merge (pass 9): presidential rules for LA, MA, NE and NJ, and the open questions left in each batch 2 row.
