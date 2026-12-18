# Vendored Lily Design System

These files are copied verbatim from the Lily Design System (MIT licence) by
`bin/sync-lily.mjs`. Do not edit them here — change them upstream and re-run
`pnpm run sync:lily`.

- Source: <https://github.com/LilyDesignSystem>
- Commit: `68a9b6220b8993ec9458acf1af247f05724d45d0`
- Components: SkipLink, Header, Footer, ArticleLayout, ContentsNav, ContentsList, ContentsListItem, BreadcrumbNav, BreadcrumbList, BreadcrumbListItem, PaginationNav, PaginationList, PaginationListItem, IconButton, Listbox
- Modules those components import: `dev-warning.ts`, `components/listbox-machine.ts`, `components/typeahead.ts`, `components/search-text.ts`
- Helper packages (each in its own `helpers/<name>/`, verbatim including its
  real `index.ts` barrel): theme-picker, locale-picker, text-size-picker, search-picker, share-picker, link-picker, time-zone-picker, picker-bar
- `picker-bar`'s own source imports its wrapped pickers, and each of
  those imports `IconButton`/`Listbox` from `@lilydesignsystem/svelte-headless`,
  as real package specifiers, unmodified — see the matching aliases in
  `vite.config.js`, which point those specifiers at the vendored barrels
  above (including the generated `headless-for-helpers.js`) instead of a
  real npm install.
- Themes: `static/themes/` (11 files)
