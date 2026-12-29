# @b10cks/cli

## 2.2.1

### Patch Changes

- Updated dependencies [[`08faee5`](https://github.com/b10cks/sdk/commit/08faee5805b017d7919f7423ef3c34946c9b887d)]:
  - @b10cks/mgmt-client@2.2.0

## 2.2.0

### Minor Changes

- [#22](https://github.com/b10cks/sdk/pull/22) [`8a48979`](https://github.com/b10cks/sdk/commit/8a48979204d0d2816edb4d9f07138ec7a1cb35b9) Thanks [@badmike](https://github.com/badmike)! - `b10cks generate types` also emits `B10cksBlockMap` and the `B10cksBlock` union. `B10cksComponents<B10cksBlock>` from `@b10cks/react` and `@b10cks/svelte` types a components map so each component gets its own block's props. Vue's `B10cksComponent` accepts generated block types for `block`.

### Patch Changes

- [#21](https://github.com/b10cks/sdk/pull/21) [`820f7ef`](https://github.com/b10cks/sdk/commit/820f7effaca8e0615f0f9e100bb215f687e3dd24) Thanks [@badmike](https://github.com/badmike)! - Update dependencies (`@modelcontextprotocol/sdk`, `@nuxt/kit`, bundled `chalk`, `inquirer` and `magicast`)

## 2.1.0

### Minor Changes

- [#13](https://github.com/b10cks/sdk/pull/13) [`674abc2`](https://github.com/b10cks/sdk/commit/674abc208232ee1bc2b8e323acf2141eb0f212b8) Thanks [@badmike](https://github.com/badmike)! - Fix `generate types -o` path resolution and discriminate generated blocks

  - An explicit `-o` is now resolved against the working directory. Only the default output path is placed under a Nuxt 4 `app/` rootDir, so `-o ./app/b10cks/types` no longer lands in `app/app/…`.
  - Each generated block interface carries a literal `block: 'slug'`, narrowing `B10cksItem`'s `block: string`. A heterogeneous body array can be discriminated on `block` without a cast. A schema field named `block` is skipped, since it would redeclare the discriminant.

  The literal `block` is a type-level narrowing. Code that assigns a hand-built object with a widened `block: string` to a generated interface (test fixtures, mocks) needs `as const` or an explicit literal after regenerating.

### Patch Changes

- Updated dependencies [[`122bcd4`](https://github.com/b10cks/sdk/commit/122bcd4f8f5c2a894cbcda50dde720a873b5c476)]:
  - @b10cks/mgmt-client@2.1.1

## 2.0.2

### Patch Changes

- [#3](https://github.com/b10cks/sdk/pull/3) [`cea9c1e`](https://github.com/b10cks/sdk/commit/cea9c1ef37db17c6eb82d3e2ec1de95b9305d053) Thanks [@badmike](https://github.com/badmike)! - Update dependencies (`@modelcontextprotocol/sdk`, `@nuxt/kit`, bundled `chalk`)

## 2.0.1

### Patch Changes

- Updated dependencies []:
  - @b10cks/mgmt-client@2.1.0

## 2.0.0

### Major Changes

- 577aae8: Fix a batch of commands that were sending fields the Management API does not
  accept, and remove the `any` annotations that hid them from the compiler.

  Fixed:

  - `--page` / `--per-page` were silently ignored by every list command. They were
    passed into the `RequestOptions` slot, which only reads `query` and `headers`.
  - `redirects create` / `redirects update` sent `{ from, to }`; the API field
    names are `source` and `destination`. `redirects list` printed empty values for
    the same reason.
  - `contents create` sent `block` (a slug); the API expects `block_id`. `slug` is
    required by the API but was treated as optional.
  - `provider notes create` / `update` sent `body`; the field is `content`.
  - `users me update` sent `name`; the API accepts `firstname` and `lastname`.
  - `data-sources entries update` sent `{ name, value }` at the top level instead
    of nesting them under `data`, unlike `entries create`.
  - `assets update` sent `alt` / `title` as top-level fields; they belong in
    `metadata`.
  - `releases assign-version` sent a `content_id` the API ignores;
    `releases remove-version` sent `content_id` where `version_id` was required,
    so it could never succeed.
  - `automations list` read `enabled` (never present) instead of `is_active`, so
    every automation rendered as `[off]`.
  - `spaces audit-logs` read `action` / `user_id`; the fields are `operation` and
    `owner_name` / `owner_id`.
  - `releases list` read a `status` field that does not exist; status is now
    derived from `published_at` / `committed_at`.
  - `comments reactions list` read `user_id`; reactions carry an `author`.
  - `users tokens list` displayed a non-existent `last_used_at`; it now shows
    `expires_at`.
  - `users invites list` read `space_name` / `team_name`, which are not returned.

  **Breaking** — flags on commands that could not previously succeed:

  - `contents create`: `--block <blockSlug>` is now `--block-id <blockId>`, and
    `--slug` is required.
  - `users me update`: `--name` is now `--firstname` and `--lastname`.
  - `releases assign-version`: `--content-id` removed (it was never sent).
  - `releases remove-version`: `--content-id` is now `--version-id`.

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

- Updated dependencies [577aae8]
- Updated dependencies [4040149]
  - @b10cks/mgmt-client@2.0.0

## 1.6.0

### Minor Changes

- Add local block schema as source of truth: `b10cks schema pull|diff|push` sync a `b10cks/schema/*.block.json` directory against a space (three-way diff via `b10cks/schema.lock.json`, upsert keyed by external_id, `--prune`, `--dry-run`, `--force`), backed by the new `blocks.sync()` bulk endpoint in the management client and a TypeScript port of the CMS schema normalization pipeline. `b10cks generate types` now generates from the local schema directory when the space ID is omitted.

### Patch Changes

- Updated dependencies []:
  - @b10cks/mgmt-client@1.4.0

## 1.5.0

### Minor Changes

- Bring the management client and MCP server up to date with the current management API.

  **mgmt-client**

  - Add DAM resources: `assetCollections`, `assetShares`, `assetPackages`, and public `shares` (including binary image-preview support and share-access-token auth).
  - Add asset versions and `replaceFile`, user notifications, space usage/history/invoices, onboarding, contents & icons import/export, `authorization`, space blueprints catalogue, and public invite lookup.
  - Fix endpoints that no longer existed on the server: `ai.translate`, `ai.generateMetaTags`, and `dataSources.translateMissingDimensions` now target their `/stream` routes.
  - Type space and content settings: new `SpaceSettings` and `ContentSettings` interfaces (with `site_locales`, `content_sorting`, `onboarding_dismissed_at`, `sitemap`, `cache_ttl`, `cache_tags`, `child_sort_by`/`child_sort_direction`, …) replace the untyped `settings` records.
  - Correct the `Content` response type to match `ContentResource` (it previously declared `data`/`metadata`/`space_id`, which the API never returned); add the `badge`, `plan`, `user_count`, and `content_updated_at` fields to `Space`.
  - Remove `spaces.listSpaceRoles` (it called a route that returned 404; use `teams.listSpaceRoles`) and the space/content presence methods (realtime collaboration, not a management concern).

  **mcp-server**

  - Add operations covering the new client surface plus previously unmapped methods (teams, users, notifications, usage, DAM, public shares, authorization, blueprints).

  **cli**

  - Remove the broken `spaces roles list` command (roles are team-scoped).
  - Fix `spaces`/`teams` member list commands so `--page`/`--per-page` are actually sent.

### Patch Changes

- Updated dependencies []:
  - @b10cks/mgmt-client@1.3.0

## 1.4.0

### Minor Changes

- Add `b10cks init` to set up a b10cks integration or scaffold a new project.

  `init` detects the framework in the target directory (Nuxt, Next.js, React, Vue, or Svelte) and wires it up: it installs the required packages, edits the framework config, writes the access token to `.env`, and gitignores it. When the directory is empty — or holds nothing but a `.git`, so `git init` then `b10cks init .` works — it first scaffolds a project, delegating to the framework's own official scaffolder or cloning any [giget](https://github.com/unjs/giget) ref passed via `--template`.

  ```sh
  b10cks init                                            # integrate into this project
  b10cks init my-app --framework nuxt                    # scaffold, then integrate
  b10cks init my-app --template gh:b10cks/nuxt-boilerplate
  b10cks init --dry-run                                  # preview, write nothing
  ```

  The token is minted through the Management API when you are logged in, and prompted for otherwise. It is written to `.env` before dependencies are installed, so a failed install never strands a token that is only shown once. Re-running is safe: an existing assignment anywhere in the dotenv cascade (`.env`, `.env.local`, …) is reused rather than re-minted, and already-wired files are left untouched.

  Configs whose shape is not recognized are reported with a snippet to apply by hand rather than rewritten — including CommonJS `next.config.js`, which gets a `require()`-based snippet instead of an ESM edit.

  Env var names follow each framework's own convention (`NUXT_PUBLIC_B10CKS_ACCESS_TOKEN`, `NEXT_PUBLIC_B10CKS_TOKEN`, `VITE_B10CKS_TOKEN`, `PUBLIC_B10CKS_TOKEN`). The framework READMEs previously showed the access token hardcoded in source; they now document the matching env var instead. The CLI README has also been brought back in line with the actual command surface, which has been namespaced (`b10cks spaces list`) rather than hyphenated (`b10cks spaces-list`) for some time.

### Patch Changes

- Fix every command crashing with `ENOENT: no such file or directory, open '.../fonts/small.flf'`.

  The help banner was rendered at startup with figlet, which loads its fonts from disk at runtime. The published package ships only `dist/**`, and bundling inlines figlet's code but not its `.flf` data — so the font was never present and the CLI threw before it could parse argv. That made the published package unusable for every command, including `npx @b10cks/cli --version`.

  The banner is a constant, so it is now a literal string and figlet is no longer a dependency. Output is unchanged.

## 1.3.0

### Minor Changes

- Type asset metadata across clients and generated types

  - `@b10cks/client`: new exported content-model types `B10cksAssetMetadata`, `B10cksAssetValue`, `B10cksAssetA11y`, `B10cksAssetThumbnail`, `B10cksAssetExif` and `B10cksAssetMediaTags` describing the asset `metadata` shape delivered in content payloads, including the new `dominant_color`, `palette`, `animated` and `a11y` (WCAG scheme/luminance/contrast) fields.
  - `@b10cks/mgmt-client`: `Asset.metadata` is now typed as `AssetMetadata | null` (with `AssetA11y`, `AssetThumbnail`, `AssetExif`, `AssetMediaTags` companions) instead of `Record<string, unknown> | null`.
  - `@b10cks/cli`: `b10cks generate types` now emits the full `B10cksAssetMetadata` shape (image, video, audio and document fields plus color/a11y data) instead of the previous minimal inline `metadata` object; `width`/`height` are now correctly optional for non-image assets.

### Patch Changes

- Updated dependencies []:
  - @b10cks/mgmt-client@1.2.0

## 1.2.1

### Patch Changes

- b87c0b8: Safer `~/.netrc` handling: refuse to rewrite the file when an existing one cannot be parsed (previously this silently wiped all other hosts' credentials), write it with `0600` permissions so the stored token is not world-readable, and fall back to `os.homedir()` when `HOME`/`USERPROFILE` is unset. `b10cks login` now also distinguishes invalid-token errors from network/server failures.
- 6b49062: Read `B10CKS_API_DOMAIN` at runtime instead of baking it in at build time, so self-hosted/staging instances can be targeted via the env var as documented. Also fix the mangled settings URL printed by `b10cks login` (`https:/.b10cks.com` → `https://b10cks.com`) by deriving the account URL with proper URL parsing.
- 76d661e: Publishing hygiene:

  - Exclude embedded source content from published sourcemaps (`sourcemapExcludeSources`) across all packages — keeps line-level maps for debugging without shipping full TypeScript source or bloating the tarball.
  - `@b10cks/nuxt`: move `@nuxt/kit` from `devDependencies` to `dependencies` (the built module imports it at runtime, per Nuxt module convention).
  - `@b10cks/cli`: move the inlined runtime dependencies (chalk, commander, figlet, inquirer, ora, netrc) to `devDependencies` since `inlineDependencies` already bundles them, avoiding a double install. `update-notifier` stays a runtime dependency because its bundle keeps `ky` external.
  - Bump the workspace-resolved `next` to a patched version (≥16.2.6) to clear the high-severity advisories in the lockfile.

- Updated dependencies [12f184b]
- Updated dependencies [b20fd24]
- Updated dependencies [e28024e]
- Updated dependencies [2253eea]
  - @b10cks/mgmt-client@1.1.0
