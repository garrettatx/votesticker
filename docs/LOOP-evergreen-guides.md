# Loop: Evergreen Guides

Started Nov 9, 2026. Builds the `/voting/` guides in `docs/guides-plan.md`, to the standards in `docs/editorial-standards.md`.
This file holds the pass list, the log, and a Resume Here block at the end. The research details live in `docs/research/`.

## Method (Every Research Pass)

1. **Leads:** the same prompt to Perplexity (project "VoteSticker.org Research", Search mode), ChatGPT (project "Votesticker",
   GPT-5.6 Sol; ask for citations only, since it refuses state voting-rule questions) and Gemini, run in Chrome through
   Claude in Chrome. Use whichever answers best and keep testing the others. Where all three come up empty, run my own web
   search. Answers give leads only and are never a source.
2. **Sources:** every row is read on official pages: the statute on the legislature's site (or the state's official code), plus
   the election office's plain-language page where there is one. Use Chrome where WebFetch is blocked. No Firecrawl.
3. **Cross-check:** send the official findings back to Perplexity and ChatGPT (in their projects) to verify them and find
   other official sources or data; read anything new they turn up.
4. **Page link:** every pass ends by naming the page it feeds (new guide or live page to fix) and anything stale found there.
5. **Errors:** list where the Perplexity answer, NCSL or the EAC disagree with what the official pages say.
6. **Spanish:** follow `docs/spanish-style.md`. Polling place is "lugar de votación", never "casilla" (decided Oct 31).
7. **Writing review:** any reader-facing text written or changed (row rules, guide copy, EN and ES) goes to Perplexity in
   Search mode with the voice from `docs/brand-brief.md` and the Writing section of `docs/editorial-standards.md`. Ask for
   clarity, flow, help to the reader and AI tells, with exact rewrites. Apply what holds up against the sources.
8. **Visuals:** for any chart, map or table (new or existing), ask Perplexity (Search mode, never Computer) how to build or
   improve it on our stack (PHP templates, JSON data, `build/og_guides.mjs`), attaching code or screenshots. Log the answer.

## Passes

| Pass | What | Status |
|---|---|---|
| 1 | Editorial standards and guides plan | Done Nov 9 (`03a97d6`) |
| 2 to 4 | Runoff guide: state research, draft, three fact checks, visuals spec | Done Nov 9 to 10 |
| 5 | Runoff guide live in English and Spanish; share cards | Done Nov 10 (`8955355`, `c977022`) |
| 6 | Primaries research batch 1: AL to KS plus DC (17 rows) | Done Nov 14 (`eb0f6f3`) |
| 7 | Primaries research batch 2: KY to ND (18 rows) | Done Nov 16 (`064df88`) |
| 7a | Batch 2 open items: MA deadline, MS, MD, LA Act 7, 8 presidential rules, day counts | Done Nov 16 (`f743667`) |
| 7b | Last batch 2 presidential rules: LA, MA, NE, NJ | Done Nov 16 (`ef2ad58`); cross-check confirmed all four |
| 8 | Primaries research batch 3: OH to WY (16 rows). Leads from all three tools; test Gemini Deep Research with Google Search checked under Sources | Done Nov 16 |
| 8a | Batch 3 open items (same method as 7a) | Done Nov 16 |
| 8b | Accuracy check of live pages: the runoff guide (EN, ES) and any primary, party or deadline facts on the state pages, rechecked against current official sources and cross-checked in Perplexity and ChatGPT; fix what's stale | Done Nov 16 |
| 9 | Merge all 51 rows, recount types, apply the labeling rule across batches, settle AK (Ballot Measure 2) and DC (Initiative 83), sweep each row's open questions | Done Nov 16 |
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

### November 16: Pass 7b, Last Batch 2 Presidential Rules

- Read on official pages: LA R.S. 18:1280.21 (last Saturday in March every four years, own party only; 2026 HB 906 stalled
  at Senate final passage), MA c.53 §28 (first Tuesday in March), NE 32-401 (presidential vote in the May primary;
  nonpartisan voters only if a party opens), NJ (June primary in presidential years, per the Division's 2024 timeline).
  All 18 batch 2 rows now have a presidential rule.
- Cross-check: ChatGPT declined twice ("can't verify U.S. primary voting dates or voter eligibility rules") and gave only
  portal links; don't rely on it for voting rules. Perplexity's check ran in Computer mode (the composer had switched from
  Search); read its answer at the start of pass 8.
- Feeds: the open and closed primaries guide (`/voting/open-and-closed-primaries/`), "presidential rules differ" rows.

### November 16: Pass 8, Primaries Batch 3

- Cross-check of 7b (Perplexity, Computer mode) confirmed all four; added Acts 2025 No. 386 for Louisiana and the New
  Jersey first-primary exception as open questions.
- Batch 3: 16 rows in `docs/research/primaries-states-batch3.json`; summary and open items in the research doc.
  Perplexity Search was best. Gemini Deep Research failed ("Sorry, something went wrong"). ChatGPT not sent.
- Feeds: the open and closed primaries guide; Texas, Utah, Washington and Vermont show why presidential rules get their
  own column.

### November 16: Pass 8a, Batch 3 Open Items

- Resolved PA, WI, UT (2026 certification), WV (2026 party split), OK and OR change rules, SD deadline; four presidential
  rules (OK, SC, TX, VA). Details in the research doc. Tennessee stays on hold.
- Feeds: the open and closed primaries guide; Utah and West Virginia show "each party decides" rows that change by cycle,
  so the guide needs a checked date per row.

### November 16: Pass 8b, Live Page Accuracy Check

- Runoff guide (`build/guides/runoff-elections.json`), EN and ES:
  - Louisiana: closed party primary offices now include U.S. House "(except in 2026)"; the note says Act 7's open
    primary was for 2026 only and House returns to closed party primaries from 2028 (Act 7 digest read).
  - Mississippi: the no-crossover runoff rule now rests on §23-15-575 (current text, amended 2017), not AG opinions.
  - `updated` set to 2026-11-16; `guide_check.py` passes. Not pushed; the next daily build or push publishes it.
- State pages: no primary type or party-rule facts on them (searched all 51 state-facts files), so nothing stale there.
- Other runoff rows (GA, OK, SC, TX) match the batch 2 and 3 reads.

### November 16: Pass 9, Merge

- `docs/research/primaries-states.json`: 51 rows. Counts: partial 16, open 11, closed 10, open_record 7, other 4, top2 2, top4 1.
- Nevada relabeled partial (NRS 293.5832); DC partial from 2028 (Initiative 83 funded); Alaska on hold until 24ESEG is
  certified. Open questions in `docs/research/primaries-open-questions.md`.
- Feeds: `/voting/open-and-closed-primaries/` and `/voting/primary-elections/` (pass 10, drafts).

### November 19: Paused

- Loop stopped after pass 9, as planned. Everything is committed; nothing is pushed (8 commits, `064df88` to `8157ba3`).
- Paused until Garrett is ready. The list below is the whole handoff.

### November 27: Resumed, 39 Items

- Pushed the 9 research commits, rebased onto the daily builds (hashes in this file and `change-log.csv` updated). The
  runoff guide fix goes live with the next daily build.
- Alaska: Ballot Measure 2 failed in the official results (Nov. 23): No 148,104 (53.8%). Row stays top4, questions closed.
- DC: labeled partial from June 2028. Semi-open primaries are funded in enacted law (L26-0179, Henderson amendment;
  L26-0189 Subtitle VII(W)). Perplexity advised "closed"; overruled, reasons in the research doc. New rule for every row:
  label by the next primary once a change is enacted and funded.
- Tennessee: row filled, `open_record`, from a county election commission page quoting T.C.A. 2-7-115 and the SOS
  presidential page. Bills and the LWV lawsuit are open questions.
- Presidential rules read for all 10 missing states, plus dates for FL, MI, VT, IL, CT, TX. No row has a null
  `presidential` now.
- Open questions 92 to 60: read on official pages for AL, CA, CT, DE, GA, IA, IL, KS (label rule), MI, MN, MT, ND, NE,
  NJ, NV, SC, TX, VA, VT, WY.
- Writing: two Perplexity writing reviews (Search mode) on all new reader-facing text; edits applied. Long prompts
  freeze its input box for about 30 seconds, then send fine.
- Counts now: partial 16, open 11, closed 10, open_record 8, other 3, top2 2, top4 1.
- Blocked: Indiana code viewer (no section text), Kentucky statute IDs (116.055 not found), Montana and Iowa pages
  refuse curl (Chrome works), Georgia executive order is a scanned image, West Virginia code site redirects Chrome.

## Resume Here

State on Nov 27, 2026: research is complete enough to draft; 60 open questions remain, mostly minor. Everything is
committed and pushed. Pass 10 (drafts) is scheduled for Mar to Jun 2027 in the guides plan.

**Before pass 10**
1. **DC:** look for the CFO's Section 3 certification in the DC Register and any DCBOE notice on how unaffiliated voters
   choose a ballot. Update the polling-place line.
2. **Tennessee:** 2027 session (closed-primary bill expected), the LWV lawsuit docket, and T.C.A. 2-7-115 on the state's
   code portal.
3. **Utah presidential:** whether parties admit unaffiliated voters to the presidential primary.
4. **West Virginia:** read W. Va. Code chapter 3, article 5 when the code site loads.
5. **Sweep the remaining 60 open questions** in `docs/research/primaries-open-questions.md`. Quick wins left: KY 116.055
   (find the statute ID from the chapter page), IN 3-10-1-6, OH SOS manual ch. 15, NY 2024 date act, LA R.S. 18:410.3.

**Files**
- Merged data, 51 rows: `docs/research/primaries-states.json`. Open questions: `docs/research/primaries-open-questions.md`
  (regenerated from the JSON; edit the JSON).
- Findings and decisions: `docs/research/guide-open-closed-primaries.md` (Labeling Rule, plus the Nov 27 update).
- Prompts: `docs/research/primaries-*-prompt.md`.

**How to restart**
- Run `/loop` with: "Work the evergreen-guides loop for votesticker: open docs/LOOP-evergreen-guides.md, work the
  Resume Here items in order using the Method section, update the log and Resume Here, commit (don't push), stop when
  the items are done or blocked on a decision for Garrett."
- Perplexity "VoteSticker.org Research": switch Computer to Search before every new session; follow-ups keep Search.
  Official code sites that block curl usually open in Chrome. No Firecrawl.
- Scratchpad helpers (`totext.py`, `kw.py`, `rows.py`) are gone after a reboot; `rows.py` applies a JSON patch to rows
  and regenerates the open-questions file.
