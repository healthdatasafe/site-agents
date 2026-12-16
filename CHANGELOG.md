# Changelog

## [Unreleased]

### Changed
- **`llms-full.txt` §4a names `get_lab_result_stream`** (hds-mcp-js 0.31.0, 2026-12-16): the MCP tool that says which
  coded lab stream a LOINC result goes to, by the pack's `labResultThemes` table (B-2026-12-16-5).

### Security
- **Astro 7** (2026-12-11): astro 6.4.6 → 7.5.0, @astrojs/starlight 0.40.0 → 0.43.3, sharp 0.34.5 → 0.35.6, which
  brings vite 8 and devalue 6. Lockfile updates for js-yaml, nanoid, postcss, source-map-js, svgo, zod and
  brace-expansion. Fixes the open advisories on the site's build chain. Same 9 pages, same text; Starlight 0.43 adds a
  "Menu" label to the mobile menu button.

### Changed
- Lint toolchain: eslint 10 and neostandard 0.14.1 (dev only, no code change).

### Added
- **Easy-import** (2026-12-01): Partner services documents how an app sends its user to a `bridge-cycles-files`
  importer (`cyclefem`, `femm`, `ryb`, or the list) with `returnUrl`, `state` and an optional `username` hint, the
  answer (`result`, `reason`) and the app-side rules. `llms-full.txt` §4e and `llms.txt` to match.
- **Documents on the root** (2026-11-27, plan 144): §4a and §5g say a document is written on `["documents"]` alone,
  never on a class stream below it (data-model 4.35.0 `documents-clinical`, `documents-admin`) or a share: filing and
  sharing are the person's, in their HDS app (DOCUMENTS.md § Filing). A re-run of the import kit never moves a
  document. Matches hds-mcp 0.29.0.
- **No known allergy** (2026-11-22, plan 133): §4a says a "no known allergies" statement (NKA, NKDA, no known drug,
  food or environmental allergies) is the `allergy-none-known` item, with its scope, the time it was stated and no
  allergen beside it; a no-known animal, insect or latex allergy is not written. Matches hds-mcp's `letter` and
  `app-export` guides.
- **Allergy reactions** (2026-11-21, plan 133): §4a names the `manifestation` dataset (data-model 4.23.0); a
  reaction's manifestations come from it, else as `{ text }`; copy a search entry as `search_dataset` returns it.
- **Allergies** (2026-11-20, plan 133): `llms-full.txt` §4a names the `allergen` dataset and the `allergy-coded` /
  `allergy-basic` rules (status required, never defaulted; no `confirmed` by default), with hds-mcp's import guide.
  The item categories list is brought up to date with data-model 4.21.0.

### Changed
- **Licence: PolyForm Shield 1.0.0** (2026-11-20, plan 132): the documentation is under PolyForm Shield 1.0.0, with
  the competitor definition in `NOTICE`. Code samples, configuration snippets and agent instructions are also
  BSD-3-Clause.

### Fixed
- **Build warnings** (2026-11-27): Starlight 0.40 (Astro 6.4's markdown processor API) replaces 0.38, which set the
  deprecated `markdown.remarkPlugins`; the deprecated `markdown.gfm` is dropped (the default processor enables GFM,
  @astrojs/mdx 6 inherits it); the 404 page is `src/pages/404.astro` with `disable404Route`, so the build no longer
  warns `Entry docs → 404 was not found`. Same rendered pages.
- **`deploy.sh` checks dist/ is on `gh-pages`** (2026-11-27), as dev-site's does, and quotes `$(dirname "$0")`.
- **`StreamsAutoCreate.ensureExistsForItems` needs hds-lib 2.54.2** (2026-11-17, B-2026-11-17-1): earlier releases
  threw `forbidden` for an app whose access covers only some model streams (`forItemKeys`), because they asked to
  create parents the access cannot see. Building apps § Helpful exports and `llms-full.txt` §3 say so.
- **No more backloop.dev** (2026-11-17): it was discontinued on 2026-09-04 and its public certificate no longer
  works. Building apps, `llms-full.txt` §4b, §4b-i, §5b and the links table now say what was verified on demo the same
  day: `npm run dev` on `http://localhost` is enough for hds-lib sign-in; another hostname needs a locally trusted
  certificate (mkcert). §4b-i no longer claims sign-in refuses `http://` (only `file://` fails).
- **`eventTemplate()` on items with variations** (2026-11-17): every `body-weight` example passes
  `{ eventType: 'mass/kg' }`; hds-lib throws without it. The "picks the first variation" wording is gone.
- **Tables render again** (2026-11-17): Astro 6.4 leaves `markdown.gfm` undefined and `@astrojs/mdx` 5.0.x then skips
  remark-gfm, so every table in an `.mdx` page (Building apps, Partner services, Connect from Claude.ai / ChatGPT)
  showed as raw `|` rows. `astro.config.mjs` sets `markdown: { gfm: true }`.

### Changed
- **Connect & permissions** (2026-11-17): the shipped-app request is built from the app's item keys with
  `model.authorizations.forItemKeys` (with `defaultLevel` and `preRequest`) instead of a hand-written list of roots;
  the grant-time provisioning caveat is narrowed to streams the model does not know.
- **`llms-full.txt`** (2026-11-17): the browser and CLI hello examples load the model first and build their request
  with `forItemKeys`; the §7 root note says the consent screen creates model streams in their tree on the first grant
  and on an update (app-web-user-account since 2026-10-03), and only custom roots stay initial-grant only.

### Added
- **Import kit and one-click extension, MCP 0.26.0** (2026-11-19, plan 130, site-agents#36 A4/A5): the landing page
  answers "Connector or local server?"; the install page leads with the Claude Desktop extension
  (`hds-mcp-<version>.mcpb` on the hds-mcp-js release); `bootstrap.txt` says when to use the local server;
  `llms-full.txt` § 4a lists the six `import_*` tools (local server only, behind `HDS_MCP_IMPORT=true`), § 5f.3 and
  § 5g describe importing a package of records after a review page in the browser.
- **MCP 0.24.0 `attach_file`** (2026-11-17, site-agents#36): `llms-full.txt` §4a lists it (local server only) and
  says how the local server stores a document's original file (create the `file/xds-v1` event, then `attach_file`);
  §4a-remote, §6 and §7 match (the connector stores values only; new error rows). Connect from Claude.ai / ChatGPT,
  Install and Connect & permissions no longer say documents cannot be stored or that the MCP reads no file. The §4a
  tool catalogue also gains `report_problem` and `open_account`, which it had missed.
- **Runnable examples** (2026-11-17): Building apps and `llms-full.txt` point at
  `healthdatasafe/dev-examples` (`weight-quickstart`).
- **No-account problem reports** (2026-11-13): the Feedback page, the `agent-problem` template and `llms-full.txt`
  say that `report_problem` opens an HDS review page (`issues.hds.ngo`) where the person checks and sends the
  report, no GitHub account needed; GitHub stays the second route, with a warning that its issues are public.
- **Catalogue fields** on the Partner services page and `llms-full.txt` §4d (2026-11-11, B-2026-10-28-14): a
  connector's `deviceName` / `deviceItems`, and the `partnerApps[]` list (apps used in their own window, not
  connectors), pointing to data-model `APP-DESCRIPTION.md` for vouching.
- **MCP 0.4.0** in `llms-full.txt` §4a, §5f and §7: scoped `connect` (`roots`, `importName`) and the read-back,
  update and removal tools, so the §5f import contract can be followed through the MCP (site-agents#36 A3, A6).
- **MCP 0.3.0** in `llms-full.txt` §4a, §6 and §7: data model and datasets read tools (code and French-label item
  search, `get_event_type`, `list_model_streams`, `list_datasources`, `search_dataset`), that dataset search text
  reaches the HDS datasets service, and the new error messages.
- **Privacy disclosure before reading records** (site-agents#36 A1): `bootstrap.txt` step 4, `llms-full.txt` §6 and
  the Connect page say what the agent must tell the person before reading any record (the model provider sees what it
  reads, what the account and later apps see, what stays local, the safer provider choice) and to repeat it before the
  first production read.
- **MCP 0.2.0** in `llms-full.txt` §4a and §7: content schemas from `get_item`, `description` / `clientData` on the
  write tools, validation before writing, ids returned in order, the new refusal messages (site-agents#36 A2).
- **Partner services (easy-connect)** page and `llms-full.txt` §4d: how an app connects, reconnects or
  disconnects a user's Mira / Tempdrop through the account app's `/connect`, the answer it gets back, and how it
  reads the connector's status from the user's account (`sync-status-<connector>`, `sync-status/connector-v1`).
  Never calling a bridge. (site-agents#19)

### Fixed
- **A deploy waits until the site serves it** (2026-11-08, B-2026-11-06-12): `scripts/deploy.sh` used to report success once
  the Pages branch was pushed, even when GitHub's own Pages deploy then failed and the previous build kept serving.
  It now runs `scripts/verify-pages.sh` (same helper as hds-webapp), which waits until the site's `version.json`
  names the commit just built, re-runs a failed `pages-build-deployment` run once, and fails (non-zero, with the
  run link) otherwise. `VERIFY_PAGES_TIMEOUT` (default 900 s).
- **The HTTPS-origin requirement is now scoped to the flow it belongs to**
  (`llms-full.txt` §4b, §4b-i, §5b, plus a new note in §4c). It was stated as a
  property of HDS sign-in in general. It holds for the `hds-lib` sign-in button,
  which runs sign-in **inside the caller's page**; it does **not** hold for the
  auth-request + server-side key-exchange flow in §4c, which is what a non-JS
  backend uses. That flow sends no `returnURL` and no origin, the user signs in
  on the HDS domain, and the key is exchanged server-side, so the caller's
  scheme never reaches HDS.

  Reported after a reporter verified the server-side flow end to end with PHP +
  vanilla JS on `http://127.0.0.1:8870` — no TLS, no tunnel, no certificate —
  through connect, write, disconnect and revocation detection. The wording is
  scoped rather than deleted: recommending HTTPS for production pages remains
  correct, it is simply not a precondition of this flow.

  The cost of the error was real: a backend integrator following it stands up a
  tunnel and a Node toolchain they do not need, and the claim had already been
  copied into a partner-facing integration guide. The same claim was also
  carried by the rendered build guide (`src/content/docs/build.mdx`), which the
  report did not name — fixed there too. `B-2026-09-15-4`,
  [site-agents#15](https://github.com/healthdatasafe/site-agents/issues/15).

### Changed
- itemDef-first rewritten as an end-to-end **provision → write → read** rule
  across `llms-full.txt`, the build guide, and the connect guide. Apps must
  derive streams and event shapes from the model
  (`toolkit.StreamsAutoCreate.ensureExistsForItems`, `getNecessaryListForItems`,
  `itemDef.eventTemplate`) and never hand-maintain a stream tree or hardcode
  `streamId`/`eventType` strings — the mistake the first two HDS apps both made.
  Adds an anti-pattern callout, the custom-itemDef via `initHDSModel({ overload })`
  path, a multi-item worked example, the coach↔patient sharing lifecycle, the
  `events.get` unknown-stream read trap + root/`defaultName` provisioning notes,
  browser-app session-persistence guidance, and a hardened Pryv-docs caveat
  (2026-06-19).

### Fixed
- Dark mode: inverted the Starlight accent scale for `[data-theme='dark']` —
  links were near-invisible dark blue on dark background (2026-06-11).

## 0.1.0 — 2026-06-11

- Initial site: agent-facing HDS documentation moved out of dev-site to
  `agents.datasafe.dev` so it can iterate faster.
- Pages: start here (minimal bootstrap prompt), install, connect &
  permissions, recording data right, building apps, feedback.
- `public/bootstrap.txt` — agent bootstrap instructions fetched by the
  minimal copy-paste prompt.
- `public/llms-full.txt` — canonical agent reference (moved from
  `docs.datasafe.dev/developers/llms-full.txt`).
- New guidance vs. the dev-site version: development permissions
  (`manage` on `*`, shrink when done), structured-data-over-notes rule,
  feedback via GitHub issues on this repo.
