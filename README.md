# Kommerce docs

Documentation for [Kommerce](https://usekommerce.com), built on [Mintlify](https://mintlify.com).

Live site: [kommerce.mintlify.app](https://kommerce.mintlify.app)

## Development

The Mintlify CLI **does not run on Node 23+**. This repo pins Node 22 in `.nvmrc`.

```bash
nvm use && npm i -g mint && mint dev
```

The preview runs at `http://localhost:3000`.

Check links before pushing:

```bash
mint broken-links
```

## Project layout

| Path | Purpose |
| --- | --- |
| `docs.json` | Site config — name, colors, fonts, navigation, redirects, footer |
| `index.mdx` | The site's only page: how to generate static ads with Figma, Claude and Kommerce |
| `docs/specs/` | Internal design records. Mintignored, never published |
| `images/` | Screenshot assets, organised by subject. See `images/CAPTURE-LIST.md` |
| `favicon.ico`, `logo/` | Site favicon and wordmarks |
| `AGENTS.md` | Instructions for AI coding tools working in this repo. Mintignored |

The site was cut back to a single page on 2026-12-01. The previous twenty-four-page operator
wiki is in git history at `4384206`, and every one of its URLs now redirects to `/`.

Adding a page means creating the `.mdx` file **and** registering it under `navigation` in
`docs.json`. A page that isn't in `docs.json` won't appear in the sidebar.

## Access control

> **Everything on this site is PUBLIC.** There is no authentication. Anyone with the URL can
> read anything here, so treat every page and every screenshot as open to the internet.

Access control is **deliberately not applied**, because applying it without authentication
configured makes things worse rather than better: the `groups` frontmatter hides pages from
the site navigation, but does **not** block direct URL access. The result would be a site
whose sidebar had emptied for everyone while the pages stayed publicly readable.

### Turning it on

Two things must be true, in this order:

1. **Enable authentication in the Mintlify dashboard.** Private authentication, for members of
   the Mintlify org, is available on every plan. Password is Pro and above; JWT, OAuth and
   per-email access are Enterprise. Once enabled, every page requires login *except* those
   marked `public: true`.
2. **Have the app send the user's role as Mintlify `groups`** — in the JWT payload, or from the
   OAuth Info API endpoint. The app's `userType` (`brand` / `agency` / `agency_member`) maps
   onto these group names. Note that group-based page access is Enterprise only.

**Only then** add `groups` frontmatter to the pages that should be restricted. `index.mdx`
carries `public: true`, so it stays open.

Whenever operator access is granted, list **both** `agency` and `agency_member`. They are
distinct user types, and omitting `agency_member` locks out operator staff if the JWT emits the
raw `userType` instead of collapsing it to `agency`.

Those two names stay `agency` and `agency_member` even though the product calls the role
*operator*: they are the literal `userType` values the app emits, not labels we choose. Rename
them only if the app changes.

A user whose groups don't match a page gets a 404. Unauthenticated users can't reach any
non-public page.

## Branding

Colors in `docs.json` are taken from usekommerce.com:

- `primary` / `dark` — `#00071A`, the Kommerce action color (used in light mode)
- `light` — `#EAFF5E`, the accent (used in dark mode, where `#00071A` would be invisible)

The wordmarks in `logo/` are set via the `logo` key in `docs.json`, one for light mode and one for dark.

## Publishing

The Mintlify GitHub App is installed on this org. **Pushing to `main` deploys to production automatically** — open a PR if you want a preview first.

## AI-assisted writing

Install Mintlify's documentation skill for Claude Code, Cursor, and other tools:

```bash
npx skills add https://mintlify.com/docs
```

Project-specific conventions — terminology, style, and what must not be published — live in [`AGENTS.md`](./AGENTS.md).

## Troubleshooting

- **`mintlify is not supported on node versions 25+`** — run `nvm use` to switch to Node 22.
- **Dev server won't start** — run `mint update` for the latest CLI.
- **Page 404s** — confirm you're in the folder with `docs.json`, and that the page is listed in `navigation.pages`.
