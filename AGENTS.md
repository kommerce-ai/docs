# Documentation project instructions

## About this project

- This is the documentation site for [Kommerce](https://usekommerce.com), built on [Mintlify](https://mintlify.com)
- Kommerce is an AI brand department: angle research, copywriting, creative production, media buying, and weekly reporting, run as one system with a human operator on every account
- Pages are MDX files with YAML frontmatter
- **The site is currently one page**, `index.mdx`, served at `/`. The twenty-four-page
  operator wiki was removed on 2026-12-01 and is recoverable from git history at `4384206`.
  Its design record is `docs/specs/2026-12-01-run-a-static-test-design.md` (not published)
- Configuration lives in `docs.json`
- Requires an LTS Node version — the Mintlify CLI rejects Node 23+. `.nvmrc` pins 22; run `nvm use` before `mint dev`
- Pushing to `main` deploys to production automatically via the Mintlify GitHub App
- Use the Mintlify MCP server, `https://mcp.mintlify.com`, to edit content and settings via MCP
- Use the Mintlify docs MCP server, `https://www.mintlify.com/docs/mcp`, to query information about using Mintlify via MCP

## Terminology

- **Department** — the Kommerce system as a whole. It is "installed", not "signed up for".
- **Operator** — the party running accounts on the brand's behalf, and also the individual human assigned to an account. Not "agency", "account manager" or "rep". Both the `/operator-wiki` and `/brands-wiki` trees have been removed; their URLs now redirect to `/`.
- **Do not say "agency"** in published copy. The one exception is the product's own control labelled **Copy agency ID** in the Meta connection flow — quote that label verbatim, because renaming it in the docs would contradict what the user sees on screen. If the product UI is ever renamed, drop the exception.
- **The lifecycle** — client onboarding, audit and research, creative testing, scaling. This is how the product works. It no longer drives the site's structure, but keep these names for these stages rather than inventing others.
- **Angle** — a claim, audience, or positioning hypothesis worth testing.
- Say **brand**, not "client" or "customer account".
- Kommerce is a managed service. Never describe it as a tool, app, platform, SaaS, or something a user "installs" themselves.

## Audience

The wiki is read by **media buyers and account managers, not engineers**. Write for them:

- Use the words the product shows on screen, not the names in the code. "Winner: move it to scale", not `propose_graduation`.
- Spell out numbers in context — "two and a half times break-even CPA" beats `2.5 × C`.
- No state-machine arrows, enum values, or backticked internal identifiers. Exceptions are things a reader actually types or sees, like an `act_` ad account id.

## Style preferences

- Use active voice and second person ("you")
- Keep sentences concise — one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths, and code references
- No hype adjectives ("revolutionary", "seamless", "cutting-edge"). The source site is plain and direct — match it.

## Screenshots

Full workflow and the outstanding shot list live in `images/CAPTURE-LIST.md` (not published).

- **Both wikis are public with no authentication.** Capture from a demo brand with fabricated data — never a live client account. Brands can read the operator wiki, so a real portfolio screenshot leaks one client's figures to another and to the open internet.
- Check every frame for client names, spend/revenue/ROAS figures, Meta account or pixel IDs, member emails, and browser chrome before committing.
- Files live in `images/<subject>/` — `onboarding`, `creative`, `media-buying`, `meta-audit`. Organised by subject, not by wiki, because most surfaces are identical for both roles and one file serves both pages.
- Root-relative paths only: `/images/creative/foo.png`. Relative paths are unsupported.
- Always wrap in `<Frame>` with a `caption` that says what to notice, and always write real `alt` text.
- Work-in-progress captures go in `images/_wip/` or carry a `.wip.png` suffix — both are mintignored, so an unreviewed frame cannot reach a public deploy.
- **Do not screenshot** reporting dashboards, the brands list, or anything mostly numeric. They carry client data and go stale fastest. A stale screenshot is worse than none because it still looks authoritative.

## Content boundaries

- **Do not publish pricing.** Pricing depends on scope and is set on the call by design. Do not infer, estimate, or reproduce numbers.
- **Do not invent metrics, results, or case studies.** No CAC figures, ROAS claims, or client names unless supplied and approved.
- **Do not document an SDK, CLI, or self-serve signup.** None exist; onboarding runs through a call.
- **The MCP connection is real**, and brands can connect it as well as operators. The earlier
  "operator-only, brand logins are refused" note here was wrong; it was corrected by the product
  owner on 2026-12-01 and removed from `/setup/kommerce-mcp`. What a brand account sees and may
  do through the connection is not documented — do not describe it until it is confirmed.
- Do not add integrations to the documented stack (Shopify, Meta, Google, TikTok, Slack, ClickUp) without confirmation.
- Verify claims against [usekommerce.com](https://usekommerce.com) before publishing. When a detail cannot be verified, leave it out rather than hedging in public copy.
