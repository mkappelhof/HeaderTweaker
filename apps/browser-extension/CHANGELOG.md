# HeaderTweaker

## 1.6.15

### Patch Changes

- Bump @fontsource-variable/inter from 5.3.0 to 5.3.1 (#177)
- Bump the dev-dependencies group with 11 updates (#187)
- Bump the dev-dependencies group across 1 directory with 14 updates (#178)
- Bump tldts from 7.6.2 to 7.6.9 (#188)
- Bump jsdom from 30.1.3 to 31.0.1 (#154)
- Bump @fontsource-variable/inter from 5.3.1 to 5.3.2 in /apps/browser-extension in the dev-dependencies group across 1 directory (#192)
- Bump i18next from 27.2.10 to 27.2.13 (#189)
- 7c95cf9: Pin biome
- 9b50c56: Update dependency

## 1.6.14

### Patch Changes

- Bump i18next from 27.1.5 to 27.2.10 (#164)

## 1.6.13

### Patch Changes

- Bump tldts from 7.5.4 to 7.6.2 (#156)

## 1.6.12

### Patch Changes

- Bump react-i18next from 18.0.2 to 18.0.3 (#157)

## 1.6.11

### Patch Changes

- Bump vitest from 5.1.0 to 5.1.1 in /apps/browser-extension in the dev-dependencies group across 1 directory (#147)

## 1.6.10

### Patch Changes

- Bump tldts from 7.4.19 to 7.5.4 (#138)

## 1.6.9

### Patch Changes

- Bump react-i18next from 17.1.12 to 18.0.2 (#139)

## 1.6.8

### Patch Changes

- Bump the dev-dependencies group across 1 directory with 10 updates (#146)
- bdd2495: Update dependencies

## 1.6.7

### Patch Changes

- Bump react-i18next from 17.1.0 to 17.1.9 (#112)
- Bump i18next from 26.5.4 to 26.5.11 (#110)
- Bump @biomejs/biome from 2.6.2 to 2.6.3 in the dev-dependencies group (#117)
- Bump the dev-dependencies group across 1 directory with 7 updates (#122)
- Bump i18next from 26.5.2 to 26.5.4 (#100)
- Bump i18next from 26.5.11 to 26.7.1 (#123)
- Bump react-dom from 19.3.0 to 19.3.1 (#103)
- Bump tldts from 7.4.18 to 7.4.19 (#113)
- Bump the dev-dependencies group across 1 directory with 12 updates (#114)
- Bump astro from 7.3.8 to 7.4.1 (#101)
- Bump react-i18next from 17.1.9 to 17.1.12 (#125)
- Bump react from 19.3.0 to 19.3.1 (#102)
- 621e853: Update deploy settings and bump dependencies

## 1.6.6

### Patch Changes

- 8bd5fac: Bump the dev-dependencies group across 1 directory with 10 updates

## 1.6.5

### Patch Changes

- f921de7: Bump the production-dependencies group in /apps/browser-extension with 4 updates

## 1.6.4

### Patch Changes

- 319a8d9: Add chrome icon & update FF manifest

## 1.6.3

### Patch Changes

- a91e422: Changes:
  - Use shared configs
  - Enable labels when an import contains a header with label
  - Don't show header menu on import window

## 1.6.2

### Patch Changes

- 396d5ca: Fix Chrome Web Store install failure ("Unable to decode image icon.svg") by using PNG icons in the Chrome manifest

## 1.6.1

### Patch Changes

- eaa225e: - Only show host & tld in current tab
  - Auto-apply current url when creating a header on the current url tab

## 1.6.0

### Minor Changes

- 74d89f8: changes:

  ## New features
  - Restructure to monorepo
  - Add website for headertweaker.com

  ## Improvements
  - Update logo
  - Redesign the bulk URL target change flow with a new stepper, a selectable header list and a summary of the selected headers

## 1.5.0

### Minor Changes

- 64a4956: Always apply headers to localhost requests, overriding any configured scopes.

## 1.4.0

### Minor Changes

- 390cab7: ## New Features
  - **URL filter bar** — Filter the header list by URL scope to quickly find scoped headers
  - **Global tab wizard** — Batch-target multiple headers to a specific URL via a guided flow
  - **Drag & drop URL targeting** — Reassign a header's URL target by dragging it to a new scope
  - **i18n groundwork** — All UI copy is now externalized to `src/i18n` (English only for now, contributions welcome!)

  ## Improvements
  - Consistently match scoped headers against domains, subdomains, paths, and wildcards
  - Group headers on the URL-specific tab by their exact scoped URL
  - Reuse previously used URLs via the new `Select` component when targeting a header
  - Focus the header key input automatically after creating a new header
  - Clearer empty states for the header list
  - Prominent alert on the Global tab clarifying that those headers apply everywhere
  - New `Toast` component — saving header info now gives instant feedback
  - Bundle the Inter font locally instead of loading it from Google Fonts

## 1.3.1

### Patch Changes

- 981e530: - Add a scope indicator to the header overview.
  - Fix an issue where the header settings panel was not scrollable, making the Save button inaccessible when adding multiple headers.
  - Allow headers to be created by pressing Enter.
  - Prevent duplicate URLs from being stored when adding a scope.
  - Automatically enable label functionality when adding a label to a header if it is not already enabled.

## 1.3.0

### Minor Changes

- 4d1ab8c: Add option to use labels for headers

## 1.2.2

### Patch Changes

- f7faa37: Add option to resize header keys/values width

## 1.2.1

### Patch Changes

- f16f080: Fix headers not being applied

## 1.2.0

### Minor Changes

- 383bd4f: Make headers orderable and fix switch style

## 1.1.1

### Patch Changes

- ad2f619: Fix release versions

## 1.1.0

### Minor Changes

- 39d4b3a: Add support for Chromium based browsers

## 1.0.3

### Patch Changes

- 38b86cf: Make sure existing headers also have a unique ID

## 1.0.2

### Patch Changes

- e39c435: Bugfixes

## 1.0.1

### Patch Changes

- 00634f1: Add check to husky pre-commit hook

## 1.0.0

### Major Changes

- 59caeba: Major release

## 0.1.8

### Patch Changes

- 4a2a603: Swap changeset publish for changeset tag

## 0.1.7

### Patch Changes

- f892c13: Sync manifest version with package.json

## 0.1.6

### Patch Changes

- 95f6360: Fix release action

## 0.1.5

### Patch Changes

- 7657ed4: Fix release

## 0.1.4

### Patch Changes

- 76fd2c9: Update versions automatically
- 3141289: Add tooltip and truncate text
- 34c5971: Combine release & deploy step, move fonts and update vite config
- 1730f25: Update workflows

## 0.1.3

### Patch Changes

- 569c9e7: Fix deploy script

## 0.1.2

### Patch Changes

- 414cc78: Fix actions

## 0.1.1

### Patch Changes

- ae68915: Cleanup

## 0.1.0

### Minor Changes

- cd17b06: Move to React

## 0.0.2

### Patch Changes

- 2b8105f: Add import & export functionality

## 0.0.1

### Patch Changes

- b96a373: Add changeset
