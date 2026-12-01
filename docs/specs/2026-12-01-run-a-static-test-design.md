# Static ads, end to end — page design

**Date:** 2026-12-01
**Status:** built
**Output:** the site's only page, at `/`

> **Revised 2026-12-01, after the reset.** The first version of this spec placed a
> new page above twenty-four existing ones. The wiki has since been stripped back to a
> single page, so sections 1 and 3 to 7 are rewritten. Section 2, the verified facts,
> is unchanged and is still the source of every number on the page.

---

## 1. What this is

One page, and for now the whole site. It runs a single static test from nothing to live
ads with the engine watching the spend, using Claude to plan and write it, Figma to build
it, and Kommerce to fund and judge it.

### Decisions taken

| Question | Decision |
| --- | --- |
| Deliverable | One page. It is the site. |
| Placement | `index.mdx`, served at `/`, under the group "Creative Strategy with Kommerce" |
| Site name | "Kommerce wiki" |
| Toolchain | Claude with Kommerce and Figma. ChatGPT is not mentioned. |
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

---

## 3. The page

```
Opening              two sittings, one place money moves
Before you start     four prerequisites
Step 1               Plan the test and write the brief
Step 2               Build the statics on the board
Step 3               Launch it paused
Step 4               Watch it and move the money
When the window closes
```

1,217 words. No em-dashes. Three callouts.

**Headings, not `<Steps>`.** The first version of this spec called for `<Steps>`. With the
page standing alone, the right-hand "on this page" rail is the site's only navigation, and
`<Steps>` titles do not appear in it. Four `##` headings do. The tables inside each step
also breathe better outside a step wrapper.

**Plain words, not tool names.** The first version listed twenty-two MCP tool names to be
checked against `tools_served`. `AGENTS.md` overrides that: the reader is a media buyer, the
rule is "use the words the product shows on screen, not the names in the code", and an
operator working through Claude never types `creative_generate`. So the page says what the
operator asks for and what comes back. The tool names stay in section 2, where they are
the record of what was verified.

Numbers are spelled out for the same reason: "two and a half times break-even cost per
order", not `2.5 × C`.

**Self-contained.** The first version linked down to eleven slice pages for depth. Those
pages are gone, so the page carries what the reader needs and links nowhere internally.
`mint broken-links` passes because there is nothing left to break.

### Three callouts, and why each one is there

| Callout | Guards |
| --- | --- |
| **Generation is quoted before it spends** (Warning) | The only step where credits move |
| **Ads are created paused** (Warning) | The only step where ad spend can start |
| **The engine does not touch Meta yet** (Note) | A capability a reader would otherwise assume exists |

That is above the house average of about 1.2 a page and it is deliberate. Two guard money,
one prevents a false belief about what the product does. No fourth.

---

## 4. What the page does not do

- **No pricing.** Unchanged content boundary.
- **No back-test numbers from `rules.ts`.** The 59% / 83% / $196-vs-$237 figures are real,
  but they are product-performance claims on a public site, and the back-test is named
  after a real account. Both are excluded by the content boundaries in `AGENTS.md`.
- **No ChatGPT path.** The skills call Kommerce directly.
- **No screenshots.** Still blocked on a demo brand with fabricated data, and the site is
  public. The page ships as prose and gains frames later. It adds no empty `<Frame>`.

---

## 5. Navigation and config

`docs.json`:

- `name` is now "Kommerce wiki".
- `description` is now "Creative strategy with Kommerce — planning, building and testing
  static ads."
- `navigation` is one group, "Creative Strategy with Kommerce", holding one page, `index`.
  No `tabs` key: a single tab renders as a one-item tab bar, which looks like a mistake.
- The fifty-two redirects are replaced by five. Every old destination is gone, so they are
  wildcards onto `/`: `/operator-wiki`, `/operator-wiki/:slug*`, `/brands-wiki`,
  `/brands-wiki/:slug*` and `/quickstart`. Inbound links from the old site land on the one
  page that exists instead of a 404.

Deleted: the twenty-four pages under `operator-wiki/`. They remain in git history at
`4384206` and are recoverable in full.

PR #11, the Kommerce 101 course frame, is parked on its own branch and is now built against
a site shape that no longer exists. It needs a decision: rebase onto this, or close it.

---

## 6. How it was checked

| Check | Result |
| --- | --- |
| Every engine number matches `rules.ts` or `allocate.ts` | Pass |
| Both skill names and behaviour match their `SKILL.md` frontmatter | Pass |
| `mint broken-links` | No broken links |
| `/` serves | 200 |
| All five redirects land on `/` | 307 then 200 |
| `/AGENTS` and `docs/specs/` do not serve | 404 |
| Em-dashes, callout count, sentence length | 0, 3, none over 35 words |

---

## 7. Known gaps, recorded not hidden

- **Auto mode.** When live writes ship, step 4 needs one paragraph changed and one callout
  removed. Nothing else on the page depends on it.
- **Both library skills are drafts.** `status: draft` in their frontmatter. The page
  documents them because they are what the operator runs, but if they are revised, steps 1
  and 2 need rechecking.
- **No screenshots.** The demo-brand blocker is unchanged.
- **The site is one page.** Anything the old twenty-four pages carried — onboarding, the
  account audit, video and creators, the glossary — is now only in git history.
