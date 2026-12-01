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

## Blocker

**No demo brand with fabricated data exists yet.** Every shot below needs one. Until it is
seeded, the pages ship as prose and the slots stay as MDX comments, which render nothing.

## Outstanding

| Slot | Page | Shot | Watch for |
| --- | --- | --- | --- |
| `kommerce-connector-approval` | `setup/kommerce-mcp` | The Kommerce consent screen in Claude, showing the four scopes | The signed-in operator's email |
| `figma-connector-signin` | `setup/figma-mcp` | The Figma sign-in prompt raised by Claude | Figma account name, team list |
| `skills-loaded` | `setup/skills` | Claude listing the three library skills by name | Local file paths, repository names, other projects' skills |
| `brands-add-a-brand` | `setup/brand-setup` | The **Add a brand** form, filled with demo values | Other brands visible behind the modal |
| `figma-board-pages` | `setup/figma-board` | The finished page list in the Figma sidebar | File name and team in the breadcrumb |
| `step1-strategy-check` | `index` | The two-round strategy question in Claude | Brand name, real persona labels |
| `step2-ad-statics-page` | `index` | Finished statics on the Ad Statics page | Real product shots, brand marks |
| `step3-publish-plan` | `index` | The publish plan before it is applied | `act_` id, campaign names, budgets |
| `step4-shadow-proposals` | `index` | The engine's logged proposals in shadow mode | Spend and CPA figures |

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
