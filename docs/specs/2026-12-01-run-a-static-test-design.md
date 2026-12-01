# Run a static test end to end — page design

**Date:** 2026-12-01
**Status:** approved design, not yet written
**Output:** one new page at `/operator-wiki/run-a-static-test`

---

## 1. What this is

A single page that walks one static test from nothing to a running test with the engine
watching it. It is the spine the Reference tab does not currently have: eleven pages cover
slices of this pipeline (six under Creative Testing, five under Performance) and none of them
runs the whole thing, or mentions Figma, or describes how budget moves between ad sets while a
test is live.

The reader is an operator with Claude, the Kommerce MCP and Figma connected.

### Decisions taken

| Question | Decision |
| --- | --- |
| Deliverable | One how-to page. Nothing else touched. |
| Placement | New page above the existing slices, not inside either group. |
| Toolchain | Claude with Kommerce MCP and Figma. ChatGPT is not mentioned. |
| Step 4 | Document the loop that exists today and name the gap. |
| Figma board | Treated as a normal prerequisite; at least one brand has one. |

---

## 2. Facts this page rests on

All verified against `origin/main` of `juno-mvp` and MCP `server_get` on 2026-12-01.

### The MCP surface

Version **2.0.0**, released 2026-11-20, 56 tools. Every tool name in the page must appear in
`tools_served`. The ones this page uses:

`brand_list`, `brand_get`, `learning_list`, `pattern_get`, `test_list`, `test_idea_list`,
`competitor_research_run`, `brief_write`, `creative_generate`, `creative_review`,
`creative_comment`, `creative_import`, `test_create`, `test_update`, `test_get`, `ad_publish`,
`meta_get`, `meta_update`, `test_conclude`, `learning_create`.

### The two library skills

Both live in `kommerce-library/creative-generation/skills/`, both `status: draft`, both
`owner: som`, both updated 2026-11-24.

- `creative-brief-builder` — plans the test and writes the brief. No Figma. Four modes; this
  page uses **statics**. Confirms strategy once, through a multiple-choice check, before
  writing anything.
- `figma-static-generation` (v2) — appends **one new test** to a brand's existing Figma board.
  It calls `creative-brief-builder` itself to get the test planned. It never rebuilds a board,
  never edits an existing test section, and never publishes to Meta.

These are Claude skills (markdown procedures), not Kommerce Skills. The page must not conflate
them with the five live Kommerce Skills that run through `skill_run`.

### Approval gates in the pipeline

1. **Strategy** — persona, angle, variable and volume confirmed before the brief is final.
2. **Wallet spend** — `creative_generate` without `confirm` returns a quote. Image count and
   dollars shown before credits move. Every edit or reroll is a new quote. The wallet is a hard
   ceiling: a run that would exceed it is refused outright, never half-completed.
3. **Saving to Kommerce** — `test_create` and `brief_write` only if the operator opts in.
   `figma-static-generation` defaults to **Figma only**.
4. **Publishing** — `ad_publish` plans first, then applies with `plan_hash`. Ads go in paused
   unless `go_live`. A live change needs the brand to allow MCP writes, a person's approval
   through the link, and room under the brand's daily cap.

### The engine

Two layers, both current.

**`testEngine/rules.ts`** — `RULES.version: 'test-engine-3'`. Funding and verdicts:

| Rule | Value |
| --- | --- |
| Funding per idea | 2.5× break-even CPA (C) |
| Test window | 6 days |
| Minimum before a verdict | 72 hours |
| Pause | at 2× C, when the chance of CPA ≤ C is under 5% |
| Kill | at 3× C, on zero orders or under 5% |
| Pass | 90% chance that true CPA is at or under C |
| Confirm a pass | must hold over the next 2× C of fresh spend |
| Earned extension | an idea estimated under C, and at least 60% likely, gets another C at a time |
| Funding cap | 10× C |

**`testEngine/allocate.ts`** — engine v2, the layer documented nowhere:

| Cap | Value |
| --- | --- |
| Cycle | an ad set changes at most once per 48 hours |
| Step | a budget moves by at most 20% |
| Floor | no running ad set below half its even share |
| Raises | stop at the test's max daily spend |

Actions it produces: `pause`, `set_budget`, `raise_winner`, `recommend_min_spend`. Under ABO,
money moves toward each ad set's chance of being the best, total unchanged. Under CBO it only
pauses and flags a starved version, because Meta owns the money there.

Account brakes (`guardOf`), any of which stop new launches:

- yesterday's spend with no purchases
- CPM over 2× its 14-day median
- account CPA over 1.5× break-even for 3 days

### Auto mode is not shipped

`engineV2UseCases.ts`:

```
export const AUTO_MODE_AVAILABLE = false;
export const AUTO_MODE_NOT_YET =
  'Auto mode isn’t available yet: the engine doesn’t change anything in Meta until its live
   writes ship. Use shadow: it logs what it would change and changes nothing.';
```

`engineV2.ts`: *"it never calls Meta to change anything: there is no live mode yet."*

`test_create` and `test_update` accept `off` and `shadow`. `auto` is refused. The page states
this plainly rather than documenting a capability that does not exist.

---

## 3. The page

### Structure

```
Opening              two sittings, one place money moves
<Steps>
  1 Plan the test and write the brief
  2 Make the statics on the board
  3 Into Kommerce, published paused
  4 Watch it and move the money
</Steps>
Table: the engine's cycle caps
Table: the account brakes
Closing              conclude the test, record the learning
```

Target 1,000 words. One idea a sentence, em-dashes kept near one per 500 words.

Three callouts: the quote gate, the paused default, the auto-mode gap. That is above the site
average of about 1.2 a page and it is deliberate — each one guards a point where real money
moves or a reader would otherwise believe a capability exists. No fourth callout.

### Step 1 — Plan the test and write the brief

Run `creative-brief-builder` in statics mode. What it reads before it thinks: the brand guide,
personas and economics, then learnings, patterns, past tests and competitor research. Labels
come from the brand's own Kommerce values, never invented.

It confirms the strategy once — persona, awareness, angle, the one variable, volume — then
writes the test plan with a brief per version.

Links down to `/operator-wiki/creative-testing/briefs` and `.../strategy`.

### Step 2 — Make the statics on the board

Run `figma-static-generation`. Say plainly that it calls step 1 itself, so the operator runs one
thing, not two. It needs the brand's existing board; `figma-board-generation` builds one, once,
at onboarding.

It makes backplates with Kommerce's generate tools, QAs each plate with `creative_review` crops,
comments on the region at fault and edits, then builds the 4:5, 1:1 and 9:16 statics on the Ad
Statics page using the board's own components.

**Callout:** generation is quoted first. The image count and the dollars appear before credits
move, and every reroll is its own quote.

Note the default: Figma only. Nothing reaches Kommerce or Meta from this step unless asked.

Links down to `/operator-wiki/creative-testing/images`.

### Step 3 — Into Kommerce, published paused

`creative_import` the approved statics, `test_create` for the draft, `brief_write` per version,
then `ad_publish` against the test id.

**Callout:** ads go in paused. Publishing plans first and applies with `plan_hash`, and anything
that can raise spend needs three things at once — the brand allowing MCP writes, a person's
approval through the link, and room under the daily cap.

Links down to `/operator-wiki/performance/publishing` and `.../creative-testing/tests`.

### Step 4 — Watch it and move the money

Set the engine with `test_update`: `engine.mode: "shadow"` and a `max_daily_spend`.

Each 48-hour cycle it judges every ad set and proposes what to change. Carry the two tables here
— the cycle caps and the account brakes — and explain the ABO/CBO difference in two sentences.

Then the operator applies it with `meta_update`, which plans first and needs approval through
the link.

**Callout:** auto mode is not available yet. Quote the engine's own sentence. The engine logs
what it would change and changes nothing.

Links down to `/operator-wiki/performance/monitoring`, `.../decisions` and `.../scaling`.

### Closing

`test_conclude` for the verdict, `learning_create` to record what was settled, so the next
brief reads it as evidence.

---

## 4. What the page will not do

- **No pricing.** Unchanged content boundary.
- **No back-test numbers from `rules.ts`.** The 59% / 83% / $196-vs-$237 figures are real, but
  they are product-performance claims on a public site, and the back-test is named after a real
  account. Both are excluded by the content boundaries in `AGENTS.md`.
- **No re-explaining the slices.** Awareness levels, OLSEN levers, Meta safe zones, the brief
  shape and the 1-2-3 read stay where they are and get linked.
- **No ChatGPT path.** The skills call MCP tools directly.
- **No screenshots in this pass.** Still blocked on a demo brand with fabricated data, and the
  site is public. The page ships as prose and gains frames later.

---

## 5. Navigation and config

`docs.json` gains one group at the head of the Reference tab, above `01 · Client Success`:

```json
{ "group": "The full run", "pages": ["operator-wiki/run-a-static-test"] }
```

No redirects needed: the URL is new and nothing moves.

PR #11 (the Kommerce 101 course frame) stays parked on its own branch. This work branches from
`main` and does not stack on it.

---

## 6. How it gets checked

1. Every tool name in the page appears in `server_get` → `tools_served`.
2. Every engine number matches `testEngine/rules.ts` or `testEngine/allocate.ts`.
3. Both skill names and their stated behaviour match the `SKILL.md` frontmatter in
   `kommerce-library`.
4. `mint broken-links` clean.
5. The page and all 24 existing pages return 200 locally.
6. `docs/specs/` does not serve — same check that caught `AGENTS.md` deploying at `/AGENTS`.
7. Prose measured against the house standard: callouts a page, em-dashes per word, sentences
   over 35 words.

---

## 7. Known gaps, recorded not hidden

- **Auto mode.** When live writes ship, step 4 needs one paragraph changed and one callout
  removed. Nothing else on the page depends on it.
- **Both library skills are drafts.** `status: draft` in their frontmatter. The page documents
  them as the procedure because they are what the operator runs, but if they are revised the
  page's step 1 and step 2 descriptions need rechecking.
- **No screenshots.** Fifteen `<Frame>` placeholders already exist elsewhere in the wiki with
  no images behind them. This page does not add more empty frames; it adds none.
