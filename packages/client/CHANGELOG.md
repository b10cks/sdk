# @b10cks/client

## 2.3.1

### Patch Changes

- [#52](https://github.com/b10cks/sdk/pull/52) [`5a03e20`](https://github.com/b10cks/sdk/commit/5a03e2078a98d56b5301c13e6fa76134f4ebaac8) Thanks [@badmike](https://github.com/badmike)! - `getRedirects` asks for 1000 redirects per page, the most the API returns, when it loads every page. A list of 1,300 redirects takes 2 requests instead of 26. An explicit `per_page` still wins, and `allPages: false` keeps the API's own page size.

## 2.3.0

### Minor Changes

- [#47](https://github.com/b10cks/sdk/pull/47) [`273a4bc`](https://github.com/b10cks/sdk/commit/273a4bcf47e5903ce0a8c146488600defb1ae167) Thanks [@badmike](https://github.com/badmike)! - Add `createRedirectCache`, `withRequestQuery`, `withBaseURL` and `withoutBaseURL`, the server-side redirect handling that framework integrations share.

- [#47](https://github.com/b10cks/sdk/pull/47) [`ee204a1`](https://github.com/b10cks/sdk/commit/ee204a1c0faadfed358dc34eedde1066213554d5) Thanks [@badmike](https://github.com/badmike)! - `getContent` rejects with a `ContentRedirectError` (`target`, `status`) for a slug that has a redirect. Before, clients that do not reject a 301, like Nuxt's `$fetch`, returned the redirect body typed as `IBContent`, which rendered as an empty page. Add `resolveContent`, which returns the entry, the redirect or `not_found` as a typed result.
  
  **Behaviour change:** code that reads `redirect` or `to` from the result of `getContent` must catch `ContentRedirectError` or use `resolveContent`.

- [#47](https://github.com/b10cks/sdk/pull/47) [`d243234`](https://github.com/b10cks/sdk/commit/d2432340844c470e2d3ef6eafebb31867f6f9f09) Thanks [@badmike](https://github.com/badmike)! - `getRedirects` and `useRedirects` fetch every page by default. They returned only the first page unless `allPages: true` was passed, so redirect maps were silently incomplete. Pass `allPages: false` to get a single page.

## 2.2.0

### Minor Changes

- [#45](https://github.com/b10cks/sdk/pull/45) [`3c9efaa`](https://github.com/b10cks/sdk/commit/3c9efaa056269d5825ef64d96a23fea04d72084a) Thanks [@badmike](https://github.com/badmike)! - Type the fields the delivery API already returns on content entries: `canonical_id`, `external_id`, `position` and `cache` (`IBContentCache`). Add optional `resolved_language_iso` and `is_fallback`, which tell which language an entry was actually served in, for single-language entries whose canonical version is not in the default language.

## 2.1.0

### Minor Changes

- [#30](https://github.com/b10cks/sdk/pull/30) [`02c2a5e`](https://github.com/b10cks/sdk/commit/02c2a5e16694a040cc33b4b65ac026bfc0b6b840) Thanks [@badmike](https://github.com/badmike)! - `timeoutMs` now covers reading the response body. Every request method takes a `signal` that cancels the request, its retries and the remaining pages. Retries only cover network errors, timeouts, 429 and 5xx on GET requests, and wait for `Retry-After` up to 10 seconds. Errors from fetch clients like Nuxt's `$fetch` become `ApiError`, and no error message contains the request URL or token. Slugs and ids are encoded per path segment, and `.` or `..` segments are rejected.

- [#30](https://github.com/b10cks/sdk/pull/30) [`76d9636`](https://github.com/b10cks/sdk/commit/76d963689bbc188f57f051ab3a8294164d1151ee) Thanks [@badmike](https://github.com/badmike)! - A click into an inline text field now selects its block like any other click, and keeps the caret. Blocks marked `interactive` (`attachEditable(el, { interactive: true })`, `v-editable.interactive` in Vue) select on click and let the click reach the page, so accordions, tabs and carousels work in the editor. Links and submit buttons inside still don't navigate.

- [#30](https://github.com/b10cks/sdk/pull/30) [`5720658`](https://github.com/b10cks/sdk/commit/572065879e001c1df8dacf7bea5bc605fff7d89c) Thanks [@badmike](https://github.com/badmike)! - Rich text fields edited in place use the latest render options: `RichTextFieldHandle` gains `setRender`, which `B10cksRichText` calls in Vue, React and Svelte. Vue's `B10cksRichText` takes `nodes` and `marks` props, and Svelte's now forwards them.

### Patch Changes

- [#30](https://github.com/b10cks/sdk/pull/30) [`9188600`](https://github.com/b10cks/sdk/commit/91886008f5f5627f847b3efe7a57acff04aadeb8) Thanks [@badmike](https://github.com/badmike)! - `resolveB10cksLink` applies the rich text URL policy, so `javascript:` and other disallowed schemes resolve to `#`; pass `{ allowedSchemes }` to change it. The preview ignores field paths with a `__proto__` key, more than 64 segments, or an index past the end of an array.
- Updated dependencies [[`bdf15db`](https://github.com/b10cks/sdk/commit/bdf15db2066c09497326cf24296f32de70978224), [`abda30c`](https://github.com/b10cks/sdk/commit/abda30c4b9207dc48d71c73adacf1a03ecf6c32d)]:
  - @b10cks/richtext@1.1.0

## 2.0.1

### Patch Changes

- [#28](https://github.com/b10cks/sdk/pull/28) [`76babaa`](https://github.com/b10cks/sdk/commit/76babaad644b32cf81d889b815ab11bf0902d6b8) Thanks [@badmike](https://github.com/badmike)! - Keep inline button labels editable inside selectable links without following the link. Select fields that wrap interactive children instead of replacing structured content with text. Hide block actions on the root, move the drag handle before the breadcrumb, and let insert actions run on the first click.

## 2.0.0

### Major Changes

- [#23](https://github.com/b10cks/sdk/pull/23) [`bc84cef`](https://github.com/b10cks/sdk/commit/bc84cef47c9bae996ddd296414458bc302a73782) Thanks [@badmike](https://github.com/badmike)! - **Breaking:** `@b10cks/richtext` now depends on Tiptap (`@tiptap/core`, `@tiptap/pm`, `@tiptap/starter-kit`, `@tiptap/extension-table`), and `@b10cks/client` on `@b10cks/richtext`, so installing any of these packages installs Tiptap. No bundle includes it unless the in-place editor loads. In-place editing needs an editor on bridge protocol 3; the preview now applies its own edits to its content store, and editors on protocol 3 no longer echo them back.
  
  Edit rich text in place in the visual editor. `B10cksRichText` in Vue, React, and Svelte takes an `editable` prop with the block id and field path, e.g. `{ id: block.id, path: ['body'] }`. A click turns the rendered text into an editor with the CMS editor's schema and the field's formatting options; edits stream to the CMS form live, changes made there merge in without moving the cursor, and Escape returns to block selection. For custom renderers, `attachRichTextField` from `@b10cks/client` does the same for any element.
  
  The editor lives in a new entry, `@b10cks/richtext/editor`, built on Tiptap. It is only ever loaded with a dynamic `import()` after a hover or click in preview mode, so production bundles, SSR, and the preview before editing still use the lightweight renderer. `@b10cks/richtext` now depends on `@tiptap/core`, `@tiptap/pm`, `@tiptap/starter-kit`, and `@tiptap/extension-table` for that entry, and `@b10cks/client` on `@b10cks/richtext`.
  
  The bridge protocol is now version 3: the editor answers FIELD_SELECT of a rich text field with FIELD_CONFIG when the user may edit it. Older editors and read-only users keep the select-only behavior. `previewBridge.patchLocal` applies an edit made in the preview to the preview's own content store.
  
  In React, `B10cksRichText` stays hook-free without `editable`, so it still renders in Server Components.

### Patch Changes

- Updated dependencies [[`bc84cef`](https://github.com/b10cks/sdk/commit/bc84cef47c9bae996ddd296414458bc302a73782)]:
  - @b10cks/richtext@1.0.0

## 1.12.0

### Minor Changes

- [#22](https://github.com/b10cks/sdk/pull/22) [`db643f7`](https://github.com/b10cks/sdk/commit/db643f7fa3f25057741c611f9604af6e586ba220) Thanks [@badmike](https://github.com/badmike)! - Preview bridge protocol 2. The ready announcement now carries the protocol version, so the editor only sends what a preview understands. New events: `CONTENT_PATCH` can address a field relative to a block with `itemId`, `BLOCK_LABELS` gives the space's block display names, and the preview can ask the editor to run block actions (`previewBridge.blockAction`) and drag-and-drop moves (`previewBridge.moveBlock`). Incoming payloads are shape-checked and malformed ones dropped. `previewBridge.latest(type)` returns the last payload the editor sent, for code that attaches after the editor replayed its state. `SelectUpdateEvent.selectedItem` is typed `string | null`, matching what the editor sends to clear a selection.

- [#22](https://github.com/b10cks/sdk/pull/22) [`b8b43e3`](https://github.com/b10cks/sdk/commit/b8b43e3a9774edac86f2b79f4151b6cd1992d894) Thanks [@badmike](https://github.com/badmike)! - Hide and show blocks from the visual editor's preview. The selection toolbar has an eye toggle that asks the editor to hide or show the block, and blocks the editor hides are dimmed and get the `b10cks-hidden` class. Both need an editor on bridge protocol 2, which sends the new HIDDEN_BLOCKS event; older editors keep the toolbar as it was. `BlockAction` gains `hide` and `show`.

- [#22](https://github.com/b10cks/sdk/pull/22) [`b8b43e3`](https://github.com/b10cks/sdk/commit/b8b43e3a9774edac86f2b79f4151b6cd1992d894) Thanks [@badmike](https://github.com/badmike)! - Improve visual editing in the preview: only the innermost editable is highlighted, selection and hover show a label with the block type or field name, and clicks on editables no longer trigger links, buttons, or router handlers inside them. `attachEditable`, `attachEditableField`, and `useEditable` take an optional `label`.
  
  The selection label now carries a breadcrumb of the surrounding blocks and quick actions for blocks: move up and down, add before and after, duplicate, delete, and a handle to drag the block before or after another one. With a block selected, Escape selects its parent and the arrow keys its siblings. Alt/Option-click reaches the page, to open tabs, accordions, or carousels while editing.

## 1.11.0

### Minor Changes

- Link to blocks on a page

  Internal links can carry an `anchor`: the id of a block on the target page.

  - `resolveB10cksLink` appends `params` as a query string and `anchor` as a fragment, `/about?ref=nav#01kh…`. `url` links get their `params` too. The anchor is URI-encoded and skipped when the href already has a `#`. `B10cksLink` `params` is now typed `Record<string, string> | string`, matching what the CMS stores.
  - New `blockAnchorAttrs(block)` returns `{ id: block.id }`, or `{}` without an id. Exported from client, vue, react, svelte and next, and auto-imported by nuxt along with `resolveB10cksLink`.
  - Rich text `internalLink` marks append the anchor to the `url` or the `internalLinkHandler` result, unless it already contains `#`. Unresolved links stay `href="#"`.
  - `v-editable` renders `id="<block.id>"` on its element, in production and during SSR. An `id` on the element wins; opt out with `v-editable.noanchor`.
  - React `B10cksComponent` renders `id={block.id}` on its wrapper. An `id` prop wins; opt out with `anchor={false}`.

  Block ids are ULIDs and can start with a digit, so look them up with `getElementById` or escape them with `CSS.escape` for `querySelector`.

## 1.10.0

### Minor Changes

- [#9](https://github.com/b10cks/sdk/pull/9) [`161b103`](https://github.com/b10cks/sdk/commit/161b1031f11a4329b2a903ec3ee9d3c1f0c78efb) Thanks [@badmike](https://github.com/badmike)! - Fix live preview losing the page on a scoped edit, and duplicate-instance injection failures

  - `PreviewStore` now merges `CONTENT_UPDATE` by block `id` (`applyContentUpdate` / `mergeContentUpdate`) instead of replacing the root. The editor sends updates scoped to the edited block, which previously collapsed the whole preview to that block. Unknown ids are ignored.
  - Vue injection keys use `Symbol.for(...)`, so a duplicated `@b10cks/vue` copy (Vite dep pre-bundling) can no longer break `useB10cksApi()` during hydration.
  - `@b10cks/nuxt` registers `@b10cks/vue`, `@b10cks/client` and `@b10cks/richtext` in `vite.resolve.dedupe` and `optimizeDeps.exclude`, and transpiles them by bare specifier (the previous `resolver.resolve('@b10cks/vue')` produced a nonexistent path).
  - New `toRootBlock(entry)` helper (`@b10cks/client`, re-exported from `@b10cks/vue`, auto-imported in Nuxt) returns `{ ...entry.content, id, block }` so the root block is selectable with `v-editable` and root-level editor updates match it. READMEs updated.
  - `getConfig()` now includes the config entry's `id` in its result, so `v-editable="config"` works for config-driven regions. Potentially breaking only for a config schema with its own `id` field, which the entry id now shadows.

- [#13](https://github.com/b10cks/sdk/pull/13) [`0a032af`](https://github.com/b10cks/sdk/commit/0a032afd66cec876271ff53b706e5c7912f2e14d) Thanks [@badmike](https://github.com/badmike)! - Close SDK gaps found auditing three production Nuxt sites

  - `@b10cks/client`: `rv` is now part of `IBBaseQueryParams`, so pinning a request to a revision (or passing `Date.now()` from a server route to sidestep a stale delivery cache) no longer needs an `as object` cast.
  - `@b10cks/client`: `getDataEntries` takes a typed `IBDataEntryParams` with `dimension`, the locale-style variant selector for data sources.
  - `@b10cks/client`: `GetConfigOptions.language` is deprecated in favour of `language_iso`, matching every other content param. Both still work.
  - `@b10cks/nuxt`: `useB10cksConfig` watches `language_iso` as well as `language`, so a config passed `language_iso` refetches on a locale change instead of going stale.
  - `@b10cks/nuxt`: new `useB10cksServerApi()`, auto-imported in the server bundle. Nitro routes and middleware get the full `B10cksDataApi` — `getRedirects`, `getSitemap`, `getNamedSitemap` with pagination and caching — instead of hand-rolling paginated fetches and TTL caches.
  - `@b10cks/nuxt`: new `useB10cksVersion()` composable, normalizing `?b10cks_vid` to a version string defaulting to `published`.
  - `@b10cks/richtext`: new `isRichTextEmpty(document)`, re-exported from `@b10cks/vue/rich-text` and `@b10cks/nuxt`. Reports whether a document renders anything, so a field an editor cleared (an empty paragraph) can skip its wrapper markup.
  - `@b10cks/client`: `renderSitemapXml` and `filterSitemapEntries` take a `localePrefix` strategy (`auto` | `always` | `never` | `except-default`). It defaults to `auto`, which prefixes only when the entries span more than one language. A mono-lingual space previously emitted `/en/about` for a page served at `/about`, making every sitemap URL a 404 or a redirect.
  - Docs: the client README documents the response-envelope normalization every collection method already does, and points at `filter` for `id` / `canonical_id` / `parent_id` queries. The Nuxt README surfaces `usePreviewContent` from the top of the usage section.

## 1.9.0

### Minor Changes

- Support the dedicated breadcrumb endpoint (`/breadcrumbs/{slug}`)

  The CMS now serves the ancestor trail of an entry in one request, resolved per level through its own i18n family — an untranslated ancestor falls back and is flagged rather than dropped, while unpublished ancestors are omitted entirely.

  - `@b10cks/client`: new `getBreadcrumb(slug, params)` and `getBreadcrumbResponse(slug, params)`, the `breadcrumbs/{slug}` endpoint, the `IBBreadcrumbLevel`/`IBBreadcrumbMeta`/`IBBreadcrumbResponse`/`IBBreadcrumbParams` types, and a `breadcrumbJsonLd` helper that renders a trail as a schema.org `BreadcrumbList`.
  - `@b10cks/vue`, `@b10cks/react`, `@b10cks/svelte`, `@b10cks/nuxt`: new `useBreadcrumb(slug, params, options)`.

## 1.8.0

### Minor Changes

- Support named per-type sitemaps (`/sitemaps/{name}`)

  - `@b10cks/client`: new `getNamedSitemap(name, params, options)` and `sitemaps/{name}` endpoint; `filterSitemapEntries` now also drops `robots: none`, matching the API's exclusion.
  - `@b10cks/vue`, `@b10cks/react`, `@b10cks/svelte`, `@b10cks/nuxt`: new `useNamedSitemap(name, params, options)`.
  - `@b10cks/mgmt-client`: `SpaceSettings.sitemaps` and the `SpaceNamedSitemap` type.
  - `@b10cks/mcp-server`: `spaces.update` now documents its payload fields, including both sitemap settings shapes.

## 1.7.2

### Patch Changes

- Framework SDK review fixes: latest-wins guard for overlapping async requests in the Vue/React/Svelte state helpers, no fire-and-forget immediate fetches during Vue SSR, preview bridge adopts a late `allowedOrigins` init (and drops an uncovered trust-on-first-use origin), shared module-scope async component cache in the Vue `B10cksComponent`, and the Nuxt module now merges `runtimeConfig.public.b10cks` instead of overwriting it.

## 1.7.1

### Patch Changes

- 4040149: Normalise package metadata across the workspace.

  - Add the missing `LICENSE` file to `cli`, `mcp-server`, `next`, `react`,
    `richtext` and `svelte`. `mcp-server` listed `LICENSE` in its `files` array
    but shipped without one.
  - Add `keywords`, `homepage` and `bugs` to every package; previously only
    `mcp-server` had them, so the rest were undiscoverable on npm.
  - Use the structured `author` object everywhere instead of a free-text string.
  - Declare `publishConfig.access` and `engines` consistently. `cli` now requires
    Node `>=20` (was `>=18`, which is past end-of-life) to match the others.

## 1.7.0

### Minor Changes

- Type asset metadata across clients and generated types

  - `@b10cks/client`: new exported content-model types `B10cksAssetMetadata`, `B10cksAssetValue`, `B10cksAssetA11y`, `B10cksAssetThumbnail`, `B10cksAssetExif` and `B10cksAssetMediaTags` describing the asset `metadata` shape delivered in content payloads, including the new `dominant_color`, `palette`, `animated` and `a11y` (WCAG scheme/luminance/contrast) fields.
  - `@b10cks/mgmt-client`: `Asset.metadata` is now typed as `AssetMetadata | null` (with `AssetA11y`, `AssetThumbnail`, `AssetExif`, `AssetMediaTags` companions) instead of `Record<string, unknown> | null`.
  - `@b10cks/cli`: `b10cks generate types` now emits the full `B10cksAssetMetadata` shape (image, video, audio and document fields plus color/a11y data) instead of the previous minimal inline `metadata` object; `width`/`height` are now correctly optional for non-image assets.

## 1.6.0

### Minor Changes

- 8f39226: Delivery client resilience and caching fixes:

  - Throw a typed `ApiError` (with `status`, `endpoint`, and best-effort parsed `body`) for non-2xx responses instead of a bare `Error`, so consumers can branch on status without string-matching the message.
  - Add optional `timeoutMs`, `retries` (exponential backoff for transient network/429/5xx failures on GET), and `maxConcurrency` client options.
  - `getAll` now fetches pages with a bounded concurrency (default 6) instead of firing every page at once.
  - Key `getRedirects` cache on the request params (and revision) so a filtered lookup no longer poisons unfiltered callers.
  - Bound `getConfig` cache with an LRU cap, dedupe concurrent misses (no stampede), and include the revision in the cache key so a published config change is not masked by a stale entry.
  - Guard against `rv: null`/`undefined` clobbering a valid stored revision, and against a malformed `between` filter throwing.

### Patch Changes

- 12f184b: Fix broken CJS entry points: the CommonJS bundle was emitted as `index.js` inside `"type": "module"` packages, so `require()` resolved it as ESM and returned an empty module. CJS bundles are now emitted as `.cjs` and `main`/`exports.require` updated accordingly. The `svelte` export condition now points at the ESM bundle.

## 1.5.0

### Minor Changes

- Improve two-way binding and visual editing without bloating the framework packages.

  - Consolidate the preview/editing glue into `@b10cks/client`: a shared `attachEditable`/`attachEditableField` DOM core, one-time style injection (`ensurePreviewStyles`), and a framework-agnostic reactive `PreviewStore` (`bindPreviewStore`, `setAtPath`/`getAtPath`). The Vue/React/Svelte packages now wrap this instead of duplicating it.
  - Add `usePreviewContent` (Vue/React, auto-imported in Nuxt) and `createPreviewContent` (Svelte) for whole-tree reactive live updates while editing — including nested and rich text fields.
  - Extend the preview bridge protocol: path-addressed fields (`FieldPath`), granular `CONTENT_PATCH`, and `FIELD_SELECT` so rich text and other complex fields deep-select into the editor instead of inline editing (`mode: 'select'`).
  - Fix selection overshoot under a fixed app header: selection now scrolls with `block: 'nearest'` and honors a `scrollOffset` option / `--b10cks-scroll-offset` CSS variable.
  - Harden the bridge with origin validation (trust-on-first-use plus an optional `allowedOrigins` allowlist) and targeted `postMessage`.

  The Vue `v-editable` directive remains backwards compatible — it still live-updates its block in place, now without poking Vue internals.
