# Documentation generator selection

Status: **criteria fixed, prototypes not yet built.** Written 2026-11-21 from
main at `d1d9d5422`.

This record carries out the generator decision in the
[documentation specification](DOCUMENTATION_SPEC.md) (P05 in the
[post-migration program](POST_MIGRATION_PROGRAM.md)). It fixes how the two
candidates, **Docusaurus** and **Astro Starlight**, will be judged before either
prototype exists. The results and the decision are added to this file after
both prototypes are built. The choice takes effect only after maintainer
approval.

## Fairness rules

- Criteria, weights, and scoring anchors are fixed by this document before any
  prototype work. A change after building starts must be recorded below with a
  reason, and applied to both candidates.
- The evaluator's initial preference is Docusaurus. That is the reason the
  criteria are written first; record it rather than hide it.
- Both prototypes build the same six parts (below) from the same source text.
  Content written for one is copied, not rewritten, for the other.
- Use the repository runtime: Node 24.19.0 and npm 11.17.0. Record the exact
  generator, theme, and plugin versions used by each prototype.
- Take every timing on the same machine, with the same command sequence, and
  report the median of three runs.
- Each prototype lives on its own branch (for example
  `docs/prototype-docusaurus` and `docs/prototype-starlight`). Neither is merged
  to main as a result of this evaluation.

## Prototype scope

Each candidate implements exactly these parts from the specification:

1. A landing page with a framework selector (Angular, AngularJS, React, Angular
   Hybrid, React Hybrid).
2. One Angular and one React getting-started page.
3. One TypeDoc API section (Core is enough; a second package is a bonus).
4. One versioned release-notes page.
5. Local full-text search, responsive navigation, and an accessible theme.
6. A preview built from a pull request through GitHub Actions.

Placeholder text is fine where it does not affect a criterion. Branding and
visual polish are not scored.

## Required gates

A candidate that cannot meet a gate is rejected regardless of its score. Record
the evidence for each gate.

| Gate | Pass condition |
| --- | --- |
| G1 Static artifact deploy | The site builds to a static directory that a GitHub Actions job uploads and deploys through the `github-pages` environment. No `gh-pages` branch push, no committed build output. |
| G2 One TypeDoc source | API pages come from the existing per-package `typedoc.json` files and pinned root TypeDoc (`tools/generate-api-docs.mjs` today), or from a single replacement that the existing CI `docs` job also uses. No second, independent TypeDoc configuration. |
| G3 Generated files stay out of Git | Generated API pages and build output are ignored, and a clean checkout builds without them. |
| G4 Broken links fail the build | An intentionally broken internal link, including a guide-to-API link, makes the build exit non-zero. |
| G5 Pinned, offline-capable build | After `npm ci`, the build needs no network access or external service account. |

## Scored criteria

Score each criterion from 1 to 5 using the anchors, then multiply by the weight.
Maximum total is 500.

| # | Criterion | Weight |
| --- | --- | --- |
| C1 | Authoring ergonomics | 20 |
| C2 | TypeDoc integration | 20 |
| C3 | Versioning | 15 |
| C4 | Accessibility | 15 |
| C5 | Search | 10 |
| C6 | Monorepo fit and maintenance | 10 |
| C7 | Build time | 5 |
| C8 | Deployment and previews | 5 |
| | **Total** | **100** |

C6 is not named in the specification. It is added because the site will live
inside this monorepo and share its dependency and CI policy.

### C1 Authoring ergonomics (20)

Measure: write the two getting-started pages; add the front matter the
specification requires (framework, package, supported version line, last
verified release); show the same snippet in framework tabs; reuse one shared
snippet on two pages; edit with the dev server running.

- **1:** Required front matter cannot be enforced; no tabs or shared snippets
  without custom components; live reload unreliable.
- **3:** Markdown/MDX with tabs and live reload work; front matter is accepted
  but not validated, or snippet reuse needs a custom component.
- **5:** Front matter is schema-validated at build time; tabs and snippet reuse
  are built in; errors point at the source file and line.

### C2 TypeDoc integration (20)

Measure: render the Core API section; navigate between guides and API pages;
link from a guide to `StateService.go` and from an API page back to a guide;
make TypeDoc fail and observe the site build.

- **1:** API output is a separate site with its own navigation and styling;
  no guide-to-symbol links; TypeDoc failure is ignored.
- **3:** API pages share site navigation and styling; guide-to-symbol links
  need hand-written URLs; TypeDoc failure fails the build.
- **5:** API pages are first-class site pages in navigation and search; symbol
  links are checked at build time; adding a package is a small, declarative
  change.

### C3 Versioning (15)

UI-Router packages release **independently** (for example Core 6.x, Angular
22.x, React 1.x). Measure: show the release-notes page and the getting-started
pages for more than one supported version line; show how a Core release that
does not change React would appear; show how release notes are sourced from the
package `CHANGELOG.md` files without copying them.

- **1:** Only whole-site snapshots; independent package version lines cannot be
  represented without duplicating the site.
- **3:** Whole-site versioning plus a workable convention (version notices in
  front matter, per-package release pages) that covers independent lines.
- **5:** Independent version lines per package or section are supported
  directly; release notes are generated from package changelogs.

### C4 Accessibility (15)

Measure: run axe (through Playwright, already in the repository) on the landing
page, one guide, one API page, and the search results; walk all four with the
keyboard only; check heading order and colour contrast in light and dark mode;
operate the framework selector by keyboard and screen reader labels.

- **1:** Serious or critical axe violations in the default theme that need
  theme overrides to fix; selector not keyboard-operable.
- **3:** No serious or critical violations after small, documented fixes; minor
  issues remain.
- **5:** No serious or critical violations out of the box; skip link, focus
  order, landmarks, and selector all correct without overrides.

### C5 Search (10)

Measure: with no external account, search for an API symbol (`StateService`), a
concept (`resolve`), and a framework-specific term (`uiSref`). Check result
quality and that results respect the selected framework or section.

- **1:** Search needs an external hosted service or does not index API pages.
- **3:** Local search indexes guides and API pages; ranking or filtering is
  weak.
- **5:** Local search returns all three in the top results and can scope by
  framework or section.

### C6 Monorepo fit and maintenance (10)

Measure: try the site as an npm workspace under the root lock; count added
packages in the lock; check for conflicts with the React and Angular versions
already used by the frameworks; check whether Turbo, syncpack, and CI can run it
like other workspaces; note the generator's release cadence and recent breaking
changes.

- **1:** Must stay outside the workspace with its own lock; conflicts with
  existing dependency policy.
- **3:** Works as a workspace with documented exceptions, or outside it with a
  clear, small CI job.
- **5:** Joins the workspace and normal Turbo/syncpack/CI policy with no
  exceptions and a modest dependency footprint.

### C7 Build time (5)

Measure, after `npm ci` and excluding installs: clean production build including
API generation; rebuild after editing one guide; dev server start to first page.

- **1:** Clean build over 5 minutes, or edits need a full rebuild.
- **3:** Clean build 1 to 5 minutes; incremental rebuild under 10 seconds.
- **5:** Clean build under 1 minute; incremental rebuild under 2 seconds.

### C8 Deployment and previews (5)

Measure: deploy the artifact through Actions with Pages-only permissions and a
separate build job; produce a reviewable preview for a pull request.

- **1:** Deployment needs repository write access or a publishing branch; no
  preview path.
- **3:** Artifact deployment works; previews need a downloadable artifact or a
  separate host.
- **5:** Artifact deployment and a browsable per-PR preview both work with
  least-privilege permissions.

If GitHub Pages cannot provide a required capability (previews, redirects, or
search), record the evidence here; that answers the specification's second
decision for both candidates.

## Results

Fill in after both prototypes are built. Link each score to evidence (commit,
workflow run, axe report, timing log).

### Versions tested

| | Docusaurus | Starlight |
| --- | --- | --- |
| Generator | Docusaurus 3.10.2 (React 18.3.1) | |
| Theme / plugins | `@docusaurus/preset-classic` 3.10.2, `typedoc-plugin-frontmatter` 1.3.3, `@easyops-cn/docusaurus-search-local` 0.55.3 | |
| TypeDoc bridge | `docusaurus-plugin-typedoc` 1.4.3, `typedoc-plugin-markdown` 4.14.1, TypeDoc 0.28.20 (root pin) | |
| Prototype branch and commit | `docs/prototype-docusaurus` at `55e445dc5` | |

### Gates

| Gate | Docusaurus | Starlight |
| --- | --- | --- |
| G1 Static artifact deploy | Pass: `.github/workflows/docs.yml` builds in a read-only job and deploys the uploaded artifact with `actions/deploy-pages` through the `github-pages` environment (Pages-only permissions, no branch push, nothing committed). Deployed successfully from a fork's `main` by manual run. | |
| G2 One TypeDoc source | Pass: each package's `typedoc.json` is loaded through TypeDoc's `options`; the site config adds only output settings (`sanitizeComments`, frontmatter). Angular Hybrid's new `typedoc.json` is also in `tools/generate-api-docs.mjs`, so CI's `docs` job (`npm run docs:verify`, 5 projects) uses the same configuration. | |
| G3 Generated files stay out of Git | Pass for current versions: `docs/.gitignore` covers `build/`, `.docusaurus/`, and each package's generated `packages/<id>/api/` and `release-notes.md`. A version snapshot would commit generated API pages (see C3 notes). | |
| G4 Broken links fail the build | Pass: `onBrokenLinks`, `onBrokenAnchors`, and `onBrokenMarkdownLinks` set to `throw`; real broken links in generated API pages failed the build (see C2 notes). | |
| G5 Pinned, offline-capable build | Pass: after removing all generated files and the cache, the build and the built-site check succeeded with networking disabled (`unshare -rn`). Search is local; no external service or account. | |

### Scores

| Criterion | Weight | Docusaurus (1-5) | Weighted | Starlight (1-5) | Weighted | Evidence |
| --- | --- | --- | --- | --- | --- | --- |
| C1 Authoring | 20 | 4 | 80 | | | C1 notes; `docs/plugins/frontMatter.ts` |
| C2 TypeDoc | 20 | 4 | 80 | | | C2 notes; `docs/sidebars/` |
| C3 Versioning | 15 | 4 | 60 | | | C3 notes; Core 6.1.3 release simulation |
| C4 Accessibility | 15 | 2 | 30 | | | C4 notes; axe-core 4.13.0 run |
| C5 Search | 10 | 4 | 40 | | | C5 notes; browser query tests |
| C6 Monorepo fit | 10 | 3 | 30 | | | C6 notes |
| C7 Build time | 5 | 5 | 25 | | | C7 notes; three timed runs each |
| C8 Deployment | 5 | 3 | 15 | | | C8 notes; fork deployment |
| **Total** | **100** | | **360** | | | of 500 |

#### Docusaurus score rationale

Scored against the anchors above at `55e445dc5`. All five gates pass.

- **C1 = 4.** Meets the 5 anchor in effect: front matter is validated at build
  time, tabs and partials are built in, and errors name the file and line.
  Held to 4 because the front matter check is custom code rather than built
  in, MDX's strictness forced workarounds for imported content (escaping,
  plain-Markdown release notes, README cleanups), and code samples are not
  checked.
- **C2 = 4.** API pages are first-class in navigation and search, symbol links
  are checked by the broken-link check, and adding a package is one list entry
  plus a sidebar file. Held to 4 by issues specific to Docusaurus and its
  TypeDoc bridge: the bridge logs TypeDoc errors without failing the build,
  MDX's strictness required escaping and failed on content imported from
  packages, Docusaurus drops `_`-prefixed paths, and unlisted pages needed an
  extra plugin to keep the sidebar. Core's pages duplicated in framework
  packages and unresolved links between packages come from TypeDoc
  configuration and are not counted (see "Applies to both candidates").
- **C3 = 4.** Independent version lines per package are supported directly
  and release notes come from changelogs (5 anchor). Held to 4 because
  snapshots commit generated API pages (a G3 exception), the version picker
  needed a custom navbar item, links to Core are not versioned, and the
  snapshot layout is fixed.
- **C4 = 2.** The theme passed after small fixes to the prototype's own pages,
  and keyboard use works. Serious contrast failures remain from the starter
  palette and the chosen code theme (configurable), and the search plugin has
  critical ARIA violations that configuration cannot fix, so the 3 anchor ("no
  serious or critical violations after small, documented fixes") is not met.
  Expected to reach 3 or more with a compliant palette and code theme and a
  fixed or replaced search UI.
- **C5 = 4.** Local search finds `StateService` and `uiSref` first and scopes
  results by package (5 anchor). Held to 4 because concept queries rank guides
  below API pages (`resolve`: Features page 24th), the index is about 14 MB,
  and search only works in production builds. Duplicate results from
  re-exported Core pages (which also enlarge the index) are a shared
  configuration issue and are not counted.
- **C6 = 3.** Joins the root workspace, with documented exceptions: React is
  pinned to the root's hoisted 18.3.1, one shared package (`parse5`) changed,
  over 800 packages were added, docs are outside Turbo and syncpack, and a
  theme file is ejected. Repeated cache failures, including one build that
  passed with wrong output, are a significant maintenance concern; the
  built-site check mitigates but does not remove it.
- **C7 = 5.** Clean build 42.5 s (under 1 minute); live reload 0.7 s (under 2
  seconds).
- **C8 = 3.** Artifact deployment works with Pages-only permissions; previews
  are downloadable artifacts, because GitHub Pages cannot host per-pull-request
  previews.

### Prototype notes

Observations recorded while building, to support scoring.

#### Applies to both candidates

These come from the packages' TypeDoc configuration and content, or from
GitHub Pages, not from the site generator. Both prototypes read the same
`typedoc.json` files and content, so these issues are recorded once and do not
count against either candidate's score.

- **Core duplicated in framework packages.** Angular and React end
  `src/index.ts` with `export * from '@uirouter/core'`, and their
  `tsconfig.docgen.json` maps Core to its source, so TypeDoc documents Core's
  symbols as theirs (Angular 285 pages and React 274 versus Core's 243). The
  current HTML API docs show the same duplication. It also triples search
  results for Core symbols and enlarges search indexes. Possible fix in
  configuration: treat Core's source as external in those packages'
  `typedoc.json`.
- **Links between packages.** Each package is generated separately, so
  references to another package's types render as plain code. TypeDoc options
  (a combined multi-package run, or link mappings) decide this.
- **Legacy `[[Symbol]]` links.** TypeDoc dropped this syntax in 0.23; Core had
  657, Angular 61 (converted), React 52 (not converted). They render as
  literal text in any generator.
- **Content cleanups.** Package READMEs and changelogs contained HTML badge
  blocks, relative links, and links without URLs that had to be fixed or
  handled; Angular's README heading, with a build badge, is its API page
  title.
- **Previews on GitHub Pages.** Pages cannot host per-pull-request previews;
  previews are downloadable artifacts unless another host is used.

#### Docusaurus: C1 Authoring ergonomics

Scope tested: getting-started guides for Angular and React (plus short ones for
Core and Angular Hybrid), section landing pages, and a shared partial.

- **Required front matter is enforced at build time.** A
  `markdown.parseFrontMatter` hook (`docs/plugins/frontMatter.ts`, about 60
  lines) requires `framework`, `package`, `version_line`, and `last_verified`
  on hand-written package pages, and checks that `package` matches the
  package folder. A missing or malformed field fails the build with the file
  path and every problem listed. Generated pages and general pages are
  skipped. Docusaurus has no built-in schema for custom front matter; the hook
  is custom code.
- **Framework tabs** use the built-in `Tabs` component. `groupId` syncs the
  reader's choice across the site and remembers it, which is right on general
  pages but would show another framework's code inside a framework's own
  guide, so the shared partial only syncs when no `framework` prop is given.
- **Shared snippets** work as MDX partials. A `_`-prefixed file in the default
  instance (`docs/_partials/_define-states.mdx`) is not published on its own
  and can be imported by other instances' pages; it accepts props
  (`framework`) to choose the default tab.
- **Live reload and errors.** MDX errors and broken links name the source
  file and line. The link check caught three wrong API links while the guides
  were written (React's `UISref` is a variable and `UISrefActive` a function,
  not classes), and a link to a renamed `.md` file.
- **Code samples are not checked by Docusaurus.** Compiling the guides'
  samples against the built packages (Angular with `ngc` strict templates,
  React with `tsc` and React 19 types) found one error: the React guide passed
  `null` as hook parameters, which strict TypeScript rejects (fixed). This
  check used a throwaway script; it would need to become a CI job to keep
  `last_verified` honest.
- **Content imported from packages needs cleanup.** React's `DOCS.md` (its API
  landing page) had an HTML block MDX cannot compile; React's changelog had
  links without URLs (now rendered as text by the release-notes plugin).
  Angular's README heading, with a build badge, becomes its API page title.
  These affect both candidates.
- **Landing pages** (`/frameworks`, `/hybrid`, `/plugins`) are short MDX pages
  rendering package cards from one data file (`src/data/packages.ts`); version
  lines come from each `package.json` through `customFields`. The theme
  `Heading` component adds an anchor link to every heading, which had to be
  avoided for card titles (C4).

#### Docusaurus: C2 TypeDoc integration

Scope tested: Core, Angular, and Angular Hybrid API sections, a curated menu,
unlisted pages, and an API landing page (later replaced by section landing
pages).

- **Setup.** One `docusaurus-plugin-typedoc` entry per package, pointing TypeDoc's
  `options` at the package's existing `typedoc.json`. A small helper in
  `docusaurus.config.ts` makes adding a package one line. TypeDoc runs inside
  every `docusaurus build`; there is no separate generation step.
- **MDX escaping is required.** Doc comments containing `{ }` and `< >` failed MDX
  compilation until the markdown plugin's `sanitizeComments` output option was
  set.
- **Broken links surfaced real content problems.** Core uses 657 legacy
  `[[Symbol]]` links and Angular 61; TypeDoc dropped that syntax in 0.23, so they
  render as literal text in any generator, including the current HTML docs.
  Two produced invalid Markdown links and failed the build (fixed in source).
  Angular's 61 were converted to `{@link}`; five needed new targets because
  the named symbols no longer exist (`State`, `Ng2StateDeclaration.ngModule`,
  `UrlRouterProvider.deferIntercept`). This applies equally to both candidates.
- **Underscore paths are dropped.** Docusaurus ignores files and folders starting
  with `_`. A README's relative link to `CONTRIBUTING.md` (copied by TypeDoc to
  `_media/`) broke the build until changed to an absolute URL, and
  `_NgHybridStateDeclaration` is published as `NgHybridStateDeclaration-1`.
- **Curated menu.** `@category` tags in source plus `categoryOrder` and
  `defaultCategory: "Unlisted"` in `typedoc.json` shape TypeDoc's generated
  `typedoc-sidebar.cjs`; each package's `sidebars/<id>.ts` filters out
  "Unlisted", adds standalone items (`UIRouter`), and composes package menus.
  Constraints found:
  - Once any category exists, untagged items become one flat list (230 in
    Core); kind groups disappear unless TypeDoc's `navigation` options are used
    (not yet tested).
  - Undocumented types inherit the comment, and the `@category`, of what they
    extend or implement (`LocationPlugin`, `ServicesPlugin`,
    `UIRouterPluginBase` followed `UIRouterPlugin`); giving them their own
    comments fixed it.
  - A symbol carries one category in every package that documents it. Angular
    reads Core from source, so per-package grouping of Core symbols has to be
    done in the package's sidebar file.
- **Unlisted pages.** Pages left out of the menu are still built, linked, and
  link-checked, but Docusaurus shows no sidebar on them. `typedoc-plugin-frontmatter`
  setting `displayed_sidebar` fixed this for all 540 generated pages.
- **Duplicated pages.** Angular ends `src/index.ts` with
  `export * from '@uirouter/core'`, so its section repeats Core's API (285 pages
  versus Core's 243). The current HTML docs have the same duplication.
- **No links between packages.** Each package is generated separately, so
  references to another package's types (for example Angular Hybrid to
  `Ng2StateDeclaration`) render as plain code, producing most of Angular Hybrid's
  18 TypeDoc warnings. `externalSymbolLinkMappings` could map them, but that puts
  site URLs into package configuration (a G2 conflict). Unresolved.
- **TypeDoc errors do not fail the site build.** An invalid option was logged as
  `[error]` and the build continued. The plugin also returns without failing
  when TypeDoc conversion produces no project (`typedoc.cjs`). A failed
  conversion has not been tested end to end yet.

#### Docusaurus: C3 Versioning

Scope tested: one docs instance per package (Core, Angular, Angular Hybrid),
release notes from each `CHANGELOG.md`, a test "21.x" snapshot of Angular
(removed after testing), and a simulated Core 6.1.3 release.

- **Nested URLs per section.** Instance URLs are independent of instance ids
  (`routeBasePath: 'frameworks/angular'`, `'hybrid/angular'`), so packages are
  grouped under `/frameworks`, `/hybrid`, `/core`, and `/plugins`, with each
  package's Getting started page at its root (`slug: /`). Snapshots would be
  served under the package URL (`/frameworks/angular/21.x/...`).
- **Independent version lines.** Each package is its own
  `@docusaurus/plugin-content-docs` instance holding its guides, release notes,
  and API reference, so they version together. Each instance's label comes from
  its `package.json` major (22.0.0 becomes "22.x"), so a release-tooling major
  bump updates it. General pages (About, Features, and the section landing
  pages) are in the unversioned default instance, served from the site root
  so `/about` and `/about/features` keep the current site's URLs. The current
  site's API landing URL (`/docs`) is not kept and will need a redirect.
- **Snapshots work per package.** `docusaurus docs:version:angular 21.x` created
  `/angular/21.x/...` with an "unmaintained" banner on every page, including API
  pages; Core and Angular Hybrid were unaffected. Relative links inside a
  version follow it (`/angular/21.x/api/...`).
- **`lastVersion: 'current'` is required.** Without it, Docusaurus treated the
  newest snapshot as the released version and moved current docs to
  `/angular/next` with an "unreleased" banner.
- **Release notes come from `CHANGELOG.md`.** A small local plugin
  (`docs/plugins/changelog.ts`) regenerates each package's release-notes page
  on every build (ignored by Git), demoting headings one level. Changelogs are
  not valid MDX (for example `<base>` in text), so the page sets
  `mdx: { format: md }` front matter to parse it as plain Markdown. Angular's
  page shows 59 releases.
- **Release scenario.** Adding a Core 6.1.3 changelog entry and bumping Core's
  version changed exactly 1 of 838 built pages (Core's release notes). No other
  package's pages changed and nothing site-wide was versioned.
- **Snapshots commit generated files (G3 conflict).** A snapshot copies the
  whole instance, including generated API pages and release notes, into
  `angular_versioned_docs/` (288 files, 1.6 MB for one Angular version), all
  tracked by Git. Options: accept frozen API snapshots for old majors as a
  recorded exception, link old majors to archived API docs, or regenerate old
  API pages from release tags (complex). Undecided.
- **Snapshot layout is fixed.** Docusaurus always reads
  `<id>_versioned_docs/`, `<id>_versioned_sidebars/`, and `<id>_versions.json`
  at the site root (`plugin-content-docs/lib/versions/files.js`); a
  `versioned_docs/<id>/` layout would need custom code. The default layout is
  kept.
- **Version dropdown is global by default.** The built-in dropdown is tied to
  one instance but appears on every page (Angular's versions showed on Core
  pages). A custom navbar item using `useActivePlugin` renders the current
  package's dropdown and nothing on general pages (see C6 for the theme
  customization this needed).
- **Links to other packages are unversioned.** Links from Angular docs to Core
  (`/core/api/...`) point at current Core in every Angular version. Correct
  today; once Core has a second major, older framework docs would link to the
  wrong Core version.
- **Banner wording is generic.** It reads "documentation for UI-Router 21.x"
  rather than naming the package; changing it needs a customized theme
  component.

#### Docusaurus: C4 Accessibility

Scope tested: axe-core 4.13.0 (WCAG 2.1 A and AA, plus best-practice rules
including heading order) in Chromium through Playwright on the home page, a
section landing page, a guide, the Features page, an API landing page, an API
class page, the search results page, and the open search dropdown; plus a
keyboard-only walkthrough. Light mode only (the color mode switch is
disabled).

- **Fixed in the prototype's own code.** Section landing pages jumped from h1 to
  h3 card titles (cards now take a heading level); the navbar logo's alt text
  repeated the title next to it (now empty, decorative); the home page
  introduction was outside `<main>`, so "Skip to main content" skipped it (now
  inside). The theme `Heading` component adds an anchor link to every heading,
  which had to be avoided for card titles.
- **Color contrast (serious), from configurable choices.** Most failures are
  the `oneLight` code theme's token colors (contrast 2.46 to 3.93; 147 of 160
  failures on an API page). The starter green `#2e8555` fails on the dark
  navbar (active link, 3.36) and on light gray (inline code and active sidebar
  item, 4.07 to 4.25). The search plugin's shortcut hint fails on the dark
  navbar (3.45). Choosing the palette and a code theme that meet 4.5:1 should
  clear these; the palette is a placeholder until the prototype is approved.
- **Search plugin issues (critical and moderate), not fixable by
  configuration.** The search dropdown's input lacks `aria-controls` and its
  listbox contains links (both critical); the results page has an unlabeled
  context `<select>` (critical) and no `main` landmark. Fixing them would mean
  customizing the plugin's components or contributing upstream.
- **Keyboard.** The skip link is first and moves focus to the main content;
  the tab order is logical with visible focus on every stop; Ctrl+K focuses
  search and arrow keys plus Enter open a result; sidebar categories toggle
  with Enter. With a single version the version picker renders as a plain
  link, so the keyboard behavior of its dropdown is untested.
- **Not tested.** Screen readers, the mobile navigation menu, and dark mode.

#### Docusaurus: C5 Search

Scope tested: `@easyops-cn/docusaurus-search-local` 0.55.3 over Core, Angular,
React, and Angular Hybrid, queried in a real browser (Chromium through
Playwright) against the built site.

- **Fully local.** The index is built with the site; no external service or
  account (G5). The plugin's optional AI widget dependency is not installed.
  It added 17 packages, including platform-specific builds of a native
  Chinese tokenizer (`@node-rs/jieba`).
- **Per-package search contexts.** Each package's docs is a search context
  (`searchContextByPaths`, generated from the package list): on a package's
  pages results come from that package, with a link to results outside it;
  general pages search everything. `useSrefActive` from an Angular page
  returned no Angular results and offered results outside Angular.
- **Spec queries.** `StateService` and `uiSref` return the matching API page
  first, everywhere. `resolve` returns API pages first (`Resolvable`); the
  Features page's "Resolve data" section ranks 24th of 40 pages, but first for
  `resolve data`. The plugin has no way to rank guides above API pages.
- **Unlisted API pages are searchable** (`StateObject`), so search supports
  discovering pages that are not in the menu.
- **Duplicate results.** From general pages, `StateService` shows "Class:
  StateService" three times (Core, Angular, React copies) with no package in
  the dropdown title. This is the Angular/React re-export duplication (C2);
  removing it would also remove these duplicates.
- **Index size.** About 14 MB uncompressed: 6.8 MB for the whole site plus 0.5
  to 2.5 MB per package context, mostly API pages. A reader downloads only the
  index for the current context.
- **Legacy link syntax shows in results.** React's unconverted `[[...]]` links
  appear in result snippets.
- **Production builds only.** The index is generated after the pages are
  built, so search does not work with the dev server (`docusaurus start`);
  testing it needs `build` then `serve`.

#### Docusaurus: C6 Monorepo fit and maintenance

- **Joins the root workspace.** `docs` is an npm workspace under the root lock.
  Docusaurus added 794 packages, the TypeDoc bridge 3, and the frontmatter
  plugin 2 (root lock entries 4,276 to 5,075). The first install changed about
  51,000 lock lines, mostly npm re-marking shared packages.
- **React version is constrained by hoisting.** With React 19.2.8 (the version
  used by the React packages), npm hoisted Docusaurus to the root, where it
  resolved the root's React 18.3.1 while site code used React 19: two React
  copies. The site uses React 18.3.1 to share the hoisted copy, so its React
  version follows whatever the root resolves. npm also kept stale nested React
  19 lock entries after the change; a clean reinstall from the previous lock was
  needed.
- **One existing package changed.** Docusaurus requires `parse5@^8.1.0`, so the
  root `parse5` moved from 8.0.1 to 8.1.1. `jsdom`, used by other packages'
  tests, shares it (within its `^8.0.0` range).
- **CI and tooling.** Root `build`, `test`, and `lint` scripts filter to package
  directories, so CI is unaffected until a docs job is added. `syncpack lint`
  passes; its source globs do not include `docs/`. The sidebar files needed
  Docusaurus's own sidebar types to pass `tsc`.
- **Build reliability.** Five times, a build after a failed build, a change to
  sidebar configuration, or building the packages failed ("Module parse
  failed: Unexpected end of JSON input", "Unable to build website for locale
  en", or "Client bundle compiled with errors") until `docusaurus clear`
  removed the cache or the build was rerun unchanged. Once, a clean build
  after changing package URLs **succeeded but produced inconsistent output**:
  pages were written at the new URLs while the client-side site data still
  had the old ones, so the version picker was missing on every package page.
  An unchanged rebuild was correct. A passing build is therefore not enough
  evidence that the output is right; deployment needs a clean build and
  checks on the built site. Relevant to C7 and C8 as well.
- **Theme customization.** The package-aware version picker required ejecting
  `NavbarItem/ComponentTypes` from `@docusaurus/theme-classic` (listed as a safe
  eject) to register a custom navbar item type. The ejected file is a copy of
  the theme's mapping and must be compared with the theme on each Docusaurus
  upgrade. Custom navbar item types also skip Docusaurus's config validation,
  so defaults the built-in item expects (`dropdownItemsBefore` and others) had
  to be set in the component; without them every package page failed to
  render.
- **Minor.** Two built pages (`core/classes/UIRouter`, `angular/interfaces/$QLike`)
  contain stray control characters that make tools treat the HTML as binary.
  They are not in the generated Markdown or the source. Not investigated
  further.

#### Docusaurus: C7 Build time

Measured on a 16-core Linux machine with Node 24.19.0 and npm 11.17.0, with
four package sections (Core, Angular, React, Angular Hybrid), their API
reference and release notes, and search.

- **Clean production build:** 43.7, 42.3, and 42.5 seconds; median 42.5 s.
  Each run started without the cache, build output, or generated API pages and
  release notes. TypeDoc runs for every package on every build, so adding the
  remaining packages will add to this.
- **Dev server start to first page:** 18.2, 14.2, and 14.0 seconds; median
  14.2 s.
- **Live reload after editing a guide:** 0.7, 1.7, and 0.7 seconds; median
  0.7 s.
- **Reliability** affects build time in practice: after configuration changes,
  builds sometimes failed until the cache was cleared or the build was rerun
  (C6).

#### Docusaurus: C8 Deployment and previews

Scope tested: `.github/workflows/docs.yml` and `docs/scripts/verify-build.mjs`,
run locally for seven scenarios and on GitHub from a fork, including a real
GitHub Pages deployment.

- **Workflow shape.** A read-only build job (pinned Node and npm, `npm ci`,
  `docusaurus build`, built-site check) and a deploy job with only
  `pages: write` and `id-token: write` in the `github-pages` environment. All
  actions are pinned to commit SHAs. It runs for pull requests and pushes to
  `main` that change the site or its inputs (package sources, `typedoc.json`,
  `package.json`, `CHANGELOG.md`), and on manual runs.
- **Deploys are manual.** Only a manual run on `main` uploads the Pages
  artifact and deploys; pull requests and pushes to `main` build and check
  only. Maintainers deploy after a release (feature and release pull requests
  merged) or after a docs correction; the root README's release section lists
  this step. A deployment publishes everything on `main`, including merged but
  unreleased docs of other packages (accepted for the current, small number of
  concurrent changes).
- **Previews are artifacts.** Pull requests upload the built site as a
  downloadable `docs-preview` artifact to serve locally. GitHub Pages cannot
  host per-pull-request previews; a browsable preview URL would need another
  host and account. This applies to both candidates.
- **Built-site check.** Because one build passed with inconsistent output (C6),
  `verify-build.mjs` checks the result: every package version in the
  browser-side site data has a built page showing its version label, an API
  reference, and a search index, plus required general pages. Damaging the
  output three ways (stale site data, missing version picker, missing search
  index) made it fail, listing each problem.
- **Scenarios verified locally.** Clean build from no generated files; offline
  build with the deployment base URL; a broken link and a missing front matter
  field each failing the build; a simulated Release Please major release
  (`package.json` and `CHANGELOG.md`) matching the workflow's path filters and
  updating the version picker, home page card, and release notes.
- **Verified on GitHub from a fork.** Pull request build with the preview
  artifact and a skipped deploy; manual run on `main` deploying to the fork's
  GitHub Pages site.
- **Base URL per host.** GitHub Pages serves a repository under its name
  (`/ui-router/` for `ui-router/ui-router`, `/uirouter-monorepo/` for the fork),
  set with the `DOCS_BASE_URL` variable. Absolute metadata URLs (canonical
  links, sitemap) still use the configured `url`. Serving the new site at the
  domain root means moving the custom domain or publishing into the
  `ui-router/ui-router.github.io` repository: a switchover decision.

### Criteria changes after building started

None.

## Decision

Tie-break: if both candidates pass every gate and their totals are within 25
points (5%), decide on C2 and C3 together and explain why.

- Selected generator:
- Why the other candidate was not chosen:
- Open follow-ups (hosting, versioning convention, workspace exception):
- Maintainer approval:
