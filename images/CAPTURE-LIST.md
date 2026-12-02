# Screenshot capture list

Not published. `.mintignore` excludes this file.

## The rule that gates every shot

**The site is public and has no authentication.** Capture from a demo brand with fabricated
data, never a live client account. Brands can read this site, so one real portfolio screenshot
leaks a client's figures to another client and to the open internet.

Before any file is committed, check the frame for:

- [ ] Client or brand names
- [ ] Spend, revenue, ROAS, CPA or order figures
- [ ] Meta ad account ids (`act_…`), Business Manager ids, pixel ids
- [ ] Member names and email addresses
- [ ] Browser chrome, tab titles, bookmarks, OS notifications
- [ ] Figma file names and team names in the breadcrumb

Work in progress goes in `images/_wip/` or carries `.wip.png`. Both are mintignored, so an
unreviewed frame cannot reach a public deploy.

## The source that works

**Kommerce running the workflow on its own brand.** No client account, no fabricated data
needed. That is the source to use for the outstanding shots.

Two placed shots are exceptions the owner made by name, each recorded in the table below:
`statics-on-the-board.png` publishes pricing, and `test-engine-read.png` publishes a live
account's figures. Neither sets a precedent — ask before publishing a third.

Captures from a client account are excluded outright. Five were offered on 2026-12-01 and all
five were rejected: two product dashboards carrying blended ROAS, profit per order and a brand
name, and two account views carrying 271 ads, $11,936 of spend and per-persona CPA and ROAS.
The fifth was a brief on Kommerce's own brand that cited a named client with revenue figures in
its evidence.

## Outstanding

### Placed

| File | Page | Shot |
| --- | --- | --- |
| `creative/brief-builder-start.png` | `index`, step 1 | The skill invoked by name, and the plan it states before touching the account |
| `creative/brief-builder-strategy-check.png` | `index`, step 1 | Round two of the strategy check, three complete packages |
| `creative/brief-creative-table.png` | `index`, step 1 | The creative table from a finished brief. **Cropped: row B1 removed because it cited a named client with revenue figures** |
| `creative/static-generator-start.png` | `index`, step 2 | The skill invoked by name; it renumbers around the existing test, defaults to Figma only, and stops for the board link |
| `creative/statics-on-the-board.png` | `index`, step 2 | Two finished test sections on the Ad Statics page. **Shows a $49 offer, competitor price ranges and own cost per lead — placed on the owner's explicit instruction, against the no-pricing boundary in AGENTS.md** |
| `creative/test-engine-read.png` | `index`, step 4 | The Test engine panel: mode and strictness, both versions' reads, and the action log. **Carries a live account's spend, order counts, cost-per-order ranges and break-even — placed on the owner's explicit instruction, against the no-client-data rule above. Not Kommerce's own brand: that brand has no tests. No brand name, `act_` id or email is in frame** |

### Outstanding

| Slot | Page | Shot | Watch for |
| --- | --- | --- | --- |
| `kommerce-connector-approval` | `setup/kommerce-mcp` | The Kommerce consent screen in Claude, showing the four scopes | The signed-in operator's email |
| `figma-connector-signin` | `setup/figma-mcp` | The Figma sign-in prompt raised by Claude | Figma account name, team list |
| `skills-loaded` | `setup/skills` | Claude listing the three skills by name | Local file paths, repository names, other projects' skills |
| `brands-add-a-brand` | `setup/brand-setup` | The **Add a brand** form, filled with demo values | Other brands visible behind the modal |
| `figma-board-pages` | `setup/figma-board` | The finished page list in the Figma sidebar | File name and team in the breadcrumb |
| `step3-publish-plan` | `index` | The publish plan before it is applied | `act_` id, campaign names, budgets |

## Where files go

`images/<subject>/` — `onboarding`, `creative`, `media-buying`, `meta-audit`. Organised by
subject rather than by page, because one file often serves more than one place.

Root-relative paths only: `/images/creative/foo.png`. Relative paths are unsupported.

Always wrap in `<Frame>` with a `caption` saying what to notice, and always write real `alt`
text. Replace the `{/* SCREENSHOT: … */}` comment in the page with the `<Frame>` when the file
lands.

## Do not screenshot

Reporting dashboards, the brands list, or anything mostly numeric. They carry client data and
go stale fastest. A stale screenshot is worse than none, because it still looks authoritative.
