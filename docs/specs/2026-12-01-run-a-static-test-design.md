# Static ads, end to end — design record

**Date:** 2026-12-01
**Status:** built
**Output:** six pages. One walkthrough at `/`, plus five one-time setup pages under it.

> **Revised twice on 2026-12-01.** First version: a new page above twenty-four existing ones.
> Second: the wiki cut back to that page alone. Third, this one: prerequisites pulled out of the
> walkthrough into five setup pages of their own, and screenshot slots marked through both.
> Section 2, the verified facts, has not changed and is still the source of every number.

---

## 1. What this is

One walkthrough and its setup. The walkthrough runs a single static test from nothing to live ads
with the engine watching the spend. The setup pages each cover one thing that must be true before
it can run, done once per operator or once per brand.

### Decisions taken

| Question | Decision |
| --- | --- |
| Deliverable | One walkthrough at `/`, five setup pages under it |
| Setup shape | A nested sidebar group, "Prerequisites & setup", not separate top-level pages |
| Site name | "Kommerce wiki" |
| Toolchain | Claude with Kommerce and Figma. ChatGPT is not mentioned. |
| Step 4 | Document the loop that exists today and name the gap. |
| Screenshots | Slots marked in place, blocked on a demo brand. See `images/CAPTURE-LIST.md`. |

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

---

## 3. The pages

```
/                          How to generate static ads with Figma, Claude and Kommerce
  Prerequisites & setup
    /setup/kommerce-mcp    1. Connect Claude to Kommerce
    /setup/figma-mcp       2. Connect Claude to Figma
    /setup/skills          3. Install the skills
    /setup/brand-setup     4. Set up the brand in Kommerce
    /setup/figma-board     5. Generate the brand's Figma board
```

The walkthrough opens with a five-card prerequisites section, then the four steps, then
concluding the test. The setup pages are numbered in the order they have to happen: both
connections, then the skills, then the brand, then the board, which needs all four.

**Where the setup content came from.** Three of the four are recovered from pages deleted in the
reset, at `4384206`: the Kommerce connection from `resources/mcp.mdx`, the brand setup from
`client-success/onboarding.mdx` and `client-success/the-brand.mdx`. That content was already
written and checked, so it was recovered rather than rewritten from memory. The board page is
drawn from `figma-board-generation/SKILL.md`.

**The Figma page is the one new finding.** Figma publishes two MCP servers, and the desktop one
cannot write to the canvas. Every step in this workflow writes to the canvas, so the remote
server is the only one that works, and writing outside your own drafts needs a Full seat. That
matches the board generator's own prerequisite, which asks for a team where the user holds a Full
seat. Figma does not publish a Claude desktop click path, so the page links to the connector
directory and Figma's remote-install guide instead of inventing one.

**The install page covers three skills and nothing else**, by the owner's decision:
`figma-board-generation`, `creative-brief-builder`, `figma-static-generation`, in that order,
which is also the order they are used in. An earlier draft opened by contrasting them with the
five Skills that run inside the product through the connection. That contrast was cut. It is
noted here only so the next person does not re-add it as a missing piece — the product's own
Skills exist, and they are deliberately out of scope for this page.

The page carries a section per skill rather than a table alone, because what each one does is the
thing a reader needs before deciding which to run. The brief builder's section names the four
sources its copy rests on — Schwartz on awareness, Caples on appeals, Ogilvy on the headline
carrying the ad, and Harry Dry's three-question gate — taken from `references/copywriting.md`,
which the skill reads on every run. The static generator's section describes the run: read the
board, plan each plate, generate text-free so the copy stays editable in Figma, crop in on the
label to check it, then append. Matched versions sharing one plate is called out, because it is
what makes the test fair rather than a detail of how images are made.

**The library repository is private; this site is public.** So the page names the library and
says access comes with an operator account, without publishing a clone URL. That is a judgment
call, not a rule: adding the URL is one line if the owner wants it there.

**Copy the folder, not the file.** Each library skill reads `references/` on every run and the
brief builder will not deliver until `check_brief.py` passes. Copying `SKILL.md` alone loads a
skill that fails partway through, which is the worst failure shape, so it is a callout.

**Client names are excluded.** The board generator names two real client boards and a Figma file
key as structural references. Neither appears on the page: `AGENTS.md` bars client names from
public copy.

**Plain words, not tool names.** `AGENTS.md` governs: the reader is a media buyer, and an operator
working through Claude never types `creative_generate`. Numbers are spelled out — "two and a half
times break-even cost per order", not `2.5 × C`. The tool names stay in section 2, which is the
record of what was verified.

**Headings, not `<Steps>`.** The right-hand rail is the walkthrough's only in-page navigation, and
`<Steps>` titles do not appear in it. `<Steps>` is still used inside setup pages for short
sequences that need no anchors, such as the Meta partner-access flow.

### Callouts

Three on the walkthrough: generation is quoted, ads are created paused, and the engine does not
touch Meta yet. Two guard money; one prevents a false belief about what the product does. The
setup pages carry their own, each on a point where money moves or an account is mis-parented.

---

## 4. What the pages do not do

- **No pricing.** Unchanged content boundary.
- **No back-test numbers from `rules.ts`.** The 59% / 83% / $196-vs-$237 figures are real, but
  they are product-performance claims on a public site, and the back-test is named after a real
  account. Both are excluded by `AGENTS.md`.
- **No client names or Figma file keys**, from any source.
- **No invented Figma click path.** Figma's docs do not publish one for the Claude desktop app.
- **No ChatGPT path.** The skills call Kommerce directly.

---

## 5. Navigation and config

`docs.json`:

- `name` is "Kommerce wiki"; `description` is "Creative strategy with Kommerce — planning,
  building and testing static ads."
- `navigation` is one group, "Creative Strategy with Kommerce", holding `index` and a nested
  group, "Prerequisites & setup", holding the five setup pages. No `tabs` key: a single tab
  renders as a one-item tab bar, which looks like a mistake.
- Five wildcard redirects onto `/`: `/operator-wiki`, `/operator-wiki/:slug*`, `/brands-wiki`,
  `/brands-wiki/:slug*`, `/quickstart`. Inbound links from the old site land on something.

Deleted in the reset: the twenty-four pages under `operator-wiki/`, recoverable at `4384206`.

PR #11, the Kommerce 101 course frame, is still parked on its own branch and is built against a
site shape that no longer exists. Rebase or close.

---

## 6. How it was checked

| Check | Result |
| --- | --- |
| Every engine number matches `rules.ts` or `allocate.ts` | Pass |
| Skill names and behaviour match their `SKILL.md` frontmatter | Pass |
| Figma server facts match Figma's own published docs | Pass, sourced per claim |
| No client names or Figma file keys in any page | Pass |
| `mint broken-links` | No broken links |
| All six pages serve | 200 |
| All five redirects land on `/` | 307 then 200 |
| `/AGENTS` and `docs/specs/` do not serve | 404 |
| Walkthrough prose: em-dashes, callouts, sentence length | 0, 3, none over 35 words |

---

## 7. Known gaps, recorded not hidden

- **Screenshots are marked, not shot.** Nine slots sit in the pages as `{/* SCREENSHOT: … */}`
  comments, which render nothing. Each is listed in `images/CAPTURE-LIST.md` with what to shoot
  and what to scrub. All eight are blocked on the same thing: **no demo brand with fabricated
  data exists**, and the site is public, so no live client account may be captured.
- **The skill install path is described, not specified.** The library README gives two methods,
  copying the folder or pointing Claude at the repository, and neither names a directory. The page
  says "the directory Claude loads skills from" rather than naming one that may not match the
  reader's setup.
- **Auto mode.** When live writes ship, step 4 needs one paragraph changed and one callout
  removed. Nothing else depends on it.
- **All three library skills are drafts.** `status: draft` in their frontmatter, and the
  library's own scale says draft means still changing. The whole documented workflow rests on
  them. The install page says so plainly and tells the reader to trust the skill over the page.
  If they are revised, steps 1 and 2 and the board page need rechecking.
- **The Claude-side Figma connector steps are unverified.** Figma's docs point at Claude's
  connector directory without reproducing its steps, so the page links rather than instructs. If
  that entry moves, the page needs a new link, not new instructions.
- **Everything the old twenty-four pages carried** — the account audit, delivery process, video
  and creators, scaling, the glossary, templates — is now only in git history.
