# RWS Viewer: project brief (current Vue 2 app)

> Input for the migration skill (Vue 3, Pinia, Vite, Vuetify 4). Describes the app **as it is today**.
> Facts come from reading the code at commit `3aa4f86` on `main`. Items marked **(verify)** were not confirmed by running the app.
> Never put secret values in this repository. Only variable **names** are listed.

## 0. Decisions already taken (owners)

| # | Decision |
|---|---|
| 1 | All viewers are public production viewers. All must work with the one codebase. |
| 2 | The map library is **OpenLayers** (`ol`). Not Mapbox GL, not MapLibre. Use a Vue integration package only if really needed. Keep it simple and lean, and keep every current map feature working. |
| 3 | **Node 22 or newer is allowed** on Netlify and CI. Use the latest stable (LTS) version, as the migration skill instructs. At the time of writing that is Node 26 LTS (`v26.15.1`). Pin it in `.nvmrc`, Netlify and GitHub Actions. |
| 4 | No TypeScript for application development. TypeScript stays only where it already exists (`migrations/`, `scripts/dato/`, `config/dato/instances.d.ts`), and is only touched when strictly necessary. |
| 5 | All three DatoCMS instances stay active and must work with the final codebase in this repository. |
| 6 | Do not migrate anything that is not used. |
| 7 | Where a Vue 2 package has no Vue 3 version, find an equivalent that does the same job. |
| 9 | Base map: open, tokenless, similar look (see section 11, A). Matomo stays (D). Vector-tile WMTS code is unused and dropped (B) |
| 8 | Follow the practices of `openearth/lare-viewer` (Vue 3 + Vite + Pinia + Vuetify 3, file-based routing, auto-imports, flat ESLint config, lint workflow), **except for the map**, which uses OpenLayers here. |

## 1. What the app is

An embeddable, multi-tenant marine data map viewer (Deltares/OpenEarth for Rijkswaterstaat). **One codebase serves many "viewers"**. A viewer is selected by the URL slug (`/:config`) and its content comes from DatoCMS. Production: `https://viewer.openearth.nl/<viewer>/` (`rws-viewer.netlify.app` redirects there).

Current stack: Vue 2.7 (Options API), Vuex 3, vue-router 3 (history mode), Vuetify 2, `vue2mapbox-gl` + Mapbox GL 2, vue-i18n 8, vue-cli 4 (webpack 4), Node 20 (`.nvmrc`), Netlify hosting and functions.

## 2. Main parts and how they connect

```
DatoCMS (GraphQL)
   |  npm run dato  (config/dato/dump-data.mjs, runs before dev and build)
   v
public/data/{en,nl}/<viewer>.json, available-configs-viewers.json, app.json, api.json   (generated, git-ignored)
   |  src/lib/viewer-configs.js, src/repo/configRepo.js, src/repo/metaRepo.js
   v
Vuex store (app / data / map)  ->  views + components  ->  Mapbox map and sidebar
   |
   +--> /api/* (Netlify function, proxy to an external OpenEarth API): search, feedback, record-register
```

| Part | Location | Role |
|---|---|---|
| Entry and shell | `src/main.js`, `src/App.vue` | Registers plugins; App holds the map, header, sidebar, dialogs, tour, time slider, locale logic |
| Routing | `src/router/index.js` | `/:config` (layers), `/:config/download` (`geoserver`, `api`), `/:config/favourites`, `/:config/filters`. A guard falls back to the first valid viewer if the slug is unknown, and syncs active layers to `?layers=` |
| Viewer config | `src/lib/viewer-configs.js` | Reads `available-configs-viewers.json` per locale. Uses a dynamic `require()` |
| Store | `src/store/modules/{app,data,map}` | `app`: viewer identity, logo, agreement, sidebar. `data`: layer tree from CMS, filters, time extent. `map`: active layers, draw mode, centre/zoom |
| Data access | `src/repo/configRepo.js`, `metaRepo.js` | Load viewer config and layer metadata (axios) |
| Map logic ("core") | `src/lib/*` (about 35 files) | Layer builders per service type (WMS, WMTS, WMTS vector, ESRI), GetCapabilities parsing, legend URLs, WFS filters, download URL building, tree helpers |
| UI | `src/components/*` (about 25 folders), `src/views/*` | See section 8 |
| Plugins | `src/plugins/*` | `vuetify`, `i18n`, `mapbox` (vue2mapbox-gl), `vue-tour` (and tour step definitions), `piwik-analytics`, `composition-api` |
| Styles | `src/components/AppCore/*.scss`, `src/css/tour.css` | SCSS is prepended to every component via `vue.config.js`. Stylelint with SMACSS property order |
| Build config | `vue.config.js`, `babel.config.js`, `.eslintrc.js` | Alias `~` to `src/`, raw-loader for `.md` |

How viewers differ: only the **config** (name, start centre/zoom, default layer, logo, privacy statement, user agreement, acknowledgments, `hideTour`, `sidebarClosed`, and the menu/layer tree). There is no per-viewer code.

Viewers found in generated data (`public/data/en`): `ihm-viewer`, `water-info-extra-viewer`, `wadden-viewer`, `concepts`, `aglagen`, `carib-fate`, `compendium-greater-north-sea`, `compendium-greater-north-sea-embedded`, `dem`, `wozep`. Also in the data: `tests`, `ihm-krm-test`, `test-wozep-geoserver`, and in `nl` `concepten` and `cors`.
**Decision (owners): every viewer is a public production viewer, including those with "test" in the name.** All must keep working from the same codebase.

## 3. DatoCMS

- **Comes from DatoCMS:** viewer list and menus, layer tree (folders and layers with WMS/WMTS/ESRI `url`, `layer`, download URL/layer, time and column filters), per-viewer texts, `app.json` (categories) and `api.json` (external API layers for the API download page). Translations of the *content* are fetched per locale (`en`, `nl`).
- **Dump script:** `npm run dato` runs `config/dato/dump-data.mjs`. It wipes `public/data`, then writes the JSON files using GraphQL queries (`config/dato/*.mjs`). It also runs automatically as `predev` and `prebuild`. Needs `DATO_INSTANCE_CURRENT` and the matching API key.
- **Three instances** (`config/dato/instances.js`): `openearth-rws-viewer` (primary), `openearth-data-viewer`, `nl2120`. Each has its own Dato key, API URL and Netlify site ID. Selected via `DATO_INSTANCE_CURRENT`.
- **Schema migrations:** `migrations/*.ts` (7 files, TypeScript) managed with `@datocms/cli`. Scripts: `npm run migrations:create | apply-staging | apply-main` (`scripts/dato/*.ts`). GitHub Actions (`.github/workflows/staging-migrations.yaml`, `main-migrations.yaml`) apply migrations, then build and deploy to each Netlify site (matrix over instances).
- **Keep as-is in the migration:** this layer is independent of Vue. Only the build tooling around it changes.

## 4. Netlify

- `netlify.toml`: build `npm run build`, publish `dist/`; `/api/*` is rewritten to `/.netlify/functions/api`; everything else to `/index.html` (SPA). Dev: `netlify dev` proxies to port 3000.
- **One function**, `netlify/functions/api.mjs`: a **generic proxy** to `<apiUrl of current instance>/api/...`. Forwards path, query string, selected headers (`authorization`, `content-type`, `accept`, `user-agent`, `x-requested-with`) and body. Normalises responses to JSON.
- Used by the front end for: `/api/search` (search bar), `/api/feedback` (feedback dialog), `/api/record-register` (layer info dialog).
- Build: `postbuild` bundles functions to `out/netlify/functions`. CI deploys with `nwtgck/actions-netlify` and `--functions-dir`.

## 5. Translations

- **UI texts:** `public/translations/{en,nl}.json` (about 99 keys), loaded by `src/plugins/i18n.js` (vue-i18n 8; default `nl`, available `nl` and `en`). Only `nl` is bundled; other locales are loaded lazily in `App.vue`. The chosen locale is stored in `localStorage` (`locale`).
- **Adding a text:** `npm run add-translation` (`scripts/add-translation/index.mjs`, interactive: asks for each language and a key, updates both files, copies usage snippet to clipboard with macOS-only `pbcopy`).
- **Content texts** (layer names, menus) come per locale from DatoCMS.
- **Tour labels** are copied from i18n into a reactive object and updated on locale change (`src/plugins/vue-tour.js`).

## 6. External services and keys (names only)

| Name | Used for |
|---|---|
| `DATO_INSTANCE_CURRENT`, `DATO_ENVIRONMENT` | Choose CMS instance/environment |
| `DATO_API_KEY_OPENEARTH_RWS_VIEWER`, `DATO_API_KEY_OPENEARTH_DATA_VIEWER`, `DATO_API_KEY_NL2120` | DatoCMS access per instance (build/CI only) |
| `API_URL_OPENEARTH_RWS_VIEWER`, `API_URL_OPENEARTH_DATA_VIEWER`, `API_URL_NL2120` | Target of the Netlify `/api` proxy per instance |
| `VUE_APP_MAPBOX_TOKEN` | Mapbox GL token (browser). **Goes away** with OpenLayers and the open base map (decision 9) |
| `VUE_APP_PIWIK_CONTAINER_ID` | Matomo/Piwik analytics (only on `https://viewer.openearth.nl`; script from `statistiek.rijksoverheid.nl`) |
| `VUE_APP_GEOSERVER_BASE_URL` | Default GeoServer base URL in layer builders. **Not in `.env.example`** |
| `VUE_APP_API_ENDPOINT`, `VUE_APP_AQUADESK_KEY`, `VUE_APP_WMR_KEY` | Listed in `.env.example`; **no usage found in `src` (verify)** |
| `NODE_OPTIONS` (`--openssl-legacy-provider`) | Needed only for webpack 4 on Node 17+; disappears with Vite |
| `NETLIFY_AUTH_TOKEN` (CI secret), Netlify site IDs | Deployment |

Other external services: the Mapbox base-map style (`mapbox://styles/siggyf/...`, hardcoded in `App.vue`; see open question A), OGC services configured in the CMS (WMS, WMTS, WFS, WCS, ESRI MapServer), Netlify. DeepL has a declared dependency but no use was found, so it is not migrated.
Renamed in Vite: `VUE_APP_*` becomes `VITE_*`, `process.env` becomes `import.meta.env`.

## 7. TypeScript

TypeScript is used **only for tooling**, never in the app: `migrations/*.ts`, `scripts/dato/*.ts` (run with `ts-node`) and `config/dato/instances.d.ts`. `tsconfig.json` includes only `migrations/`. `src/` is plain JavaScript and `.vue` files use `<script>` without `lang="ts"`. ESLint's TypeScript parser is configured for `.vue` files, but is not otherwise needed. **Decision:** no TypeScript for application code (`src/` stays JavaScript, like `lare-viewer`). The existing `.ts` files stay as they are and are only touched if strictly necessary (for example, if a tooling upgrade forces it).

## 8. Features and where they live

| Feature | Main files |
|---|---|
| Layer choosing, tree, categories | `LayerChooser`, `LayersDialog`, `CategorySwitcher`, `views/Layers.vue` |
| Layer order (drag and drop) | `LayerOrder` (vue-dndrop) |
| Layer info, legend | `LayerInfoDialog`, `MapboxLegend`, `lib/build-legend-url.js` |
| Filters | `views/Filters.vue`, `KeyValueFilter`, `lib/wfs-filter-helpers.js` |
| Time slider | `TimeSlider/*` (PlayHead uses `v-dragged`) |
| Downloads | `views/Download*.vue`, `DownloadFormatChooser`, `lib/download-helpers.js`, `external-api.js` (zip via jszip, save via file-saver) |
| Favourites | `views/Favourites.vue` (file-saver) |
| Drawing/selecting, coordinates | `MapboxDrawControl` (rectangle and static modes), `MapboxSelectPointControl`, `MapboxCoordinates`, `MapboxScaleControl` |
| Search | `SearchBar` (calls `/api/search`) |
| Tour, feedback, screenshot, agreement, acknowledgments | `plugins/vue-tour.js` + `v-tour` in `App.vue`, `FeedbackDialog`, `ScreenshotButton` (html2canvas), `UserAgreementDialog` (`localStorage`), `AcknowledgmentsDialog` |
| Language switch | `LocaleSwitcher` |
| Custom Mapbox wrappers | `MapComponents/MapLayer.js`, `MapLayerInfo.vue`, `MapMouseMove.js`, `MapZoom.js` (render functions, built on `vue2mapbox-gl` internals) |

State kept in the browser: `localStorage` (`userAgreement`, `locale`), cookie `skipTour`, URL query `?layers=`, `?folders=`, `?layerNames=`.

## 9. Fragile, unused or not worth keeping

**Fragile (needs care in migration)**
- **The whole map layer must be rebuilt on OpenLayers.** `vue2mapbox-gl` and the custom `MapComponents/*` (`MapLayer.js`, `MapLayerInfo.vue`, `MapMouseMove.js`, `MapZoom.js`) use Mapbox GL concepts (style layers, `queryRenderedFeatures`, feature state, `Popup`) that do not exist in OpenLayers. This is the biggest single risk.
- (Unused, not migrated) Vector tile (MVT) layers (`build-wmts-vector-layer.js`) rely on Mapbox feature-state for highlighting selected features and on click/hover handlers per layer.
- `mapbox-gl-esri-sources` is imported in `MapLayer.js` but **is not in `package.json`** (it arrives only via `package-lock.json`). OpenLayers has built-in ArcGIS REST sources, so it is not needed.
- `MapboxDrawControl` uses `@mapbox/mapbox-gl-draw` (pinned `1.3.0`, internal path import) with custom `rectangle` and `static` modes. OpenLayers has its own `Draw` and `Modify` interactions.
- `patch-package` runs on `postinstall`, but **there is no `patches/` folder** in the repo, so it currently does nothing. `.cursor/rules` still says to check `patches/` **(verify nothing relied on it)**.
- Data is imported at build time from generated, git-ignored files (`public/data/*.json`, imported in `store/modules/data`, `lib/constants.js` and `lib/viewer-configs.js` with `require`). A fresh clone cannot run without a successful `npm run dato`.
- `npm install --legacy-peer-deps` / `--force` is needed today (README, CI) because of peer conflicts.
- `netlify/functions/api.mjs` uses `require`/`exports.handler` in a `.mjs` file, and `config/dato/instances.js` mixes CommonJS with `.mjs`. Do not copy this pattern.
- Hardcoded Mapbox style URL, hardcoded allowed analytics origin, and the `pbcopy` (macOS-only) call in `add-translation`.
- Tests: none exist. Lint is the only automatic check. That is why the checklist and examples matter.
- Node 20 and the CI `--openssl-legacy-provider` flag. Target is the latest LTS (see section 0).

**Unused or probably dead (decision: do not migrate)**
- Packages with no import found in `src`, `config`, `scripts`, `migrations`, `netlify`: `date-fns`, `sortablejs`, `wkt`, `xml-js`, `datocms-client`, `deepl-node`, `exponential-backoff`, `html-loader`.
- `@vue/composition-api` is registered in `main.js` but no component uses `setup()`.
- `.env.example` entries without usage (see section 6). `public/test-data/app.json`. A commented-out `acknowledgments.md` import.
- Misplaced in `dependencies`: `typescript`, `@typescript-eslint/*`, `@types/prompt`, `inquirer`, `prompt`, `rimraf`, `mkdirp`. Also, `ts-node` is used by the migration scripts but is not declared at all.

## 10. Package list

Versions are the latest stable on npm when this was written (2026-12-17). **Vue 3 version?** answers whether the package works with Vue 3; "n/a" means framework-independent. "Drop" means: do not migrate (the item is unused, replaced or built into the new tools).

Runtime note: Vite 8, ESLint 10, Stylelint 18, netlify-cli 27 and vue-i18n 11 require Node 22 or newer. Decision: latest LTS everywhere (`.nvmrc`, Netlify, GitHub Actions).

Reference setup (`lare-viewer`): `vue`, `vue-router` (file-based via `unplugin-vue-router`), `pinia`, `vuetify` with `vite-plugin-vuetify`, `unplugin-auto-import`, `unplugin-vue-components`, `sass-embedded`, `axios`, `marked`, ESLint flat config with `eslint-plugin-vue`, a lint GitHub workflow, `.editorconfig`, `jsconfig.json` with `@` alias. Copy this where it applies. Its map package (`@studiometa/vue-mapbox-gl`) does **not** apply here.

### Core framework

| Package | Used for | Vue 3 version? | Proposal |
|---|---|---|---|
| `vue` ^2.7 | Framework | Yes, `vue` 3.5.x | Upgrade |
| `vue-router` ^3.2 | Routing (history mode, guards) | Yes, `vue-router` 5.x (lare-viewer uses 4.x) | Upgrade. Rewrite `router/index.js` (guards use `next`; keep behaviour: invalid slug falls back, `?layers=` sync). File-based routing (`unplugin-vue-router`) is optional |
| `vuex` ^3.4 | State (`app`, `data`, `map`) | Vuex 4 exists; target is Pinia | Replace with `pinia` 4.x (3 stores) |
| `@vue/composition-api` | Composition API plugin for Vue 2 | Not needed (built into Vue 3) | Drop |
| `vuetify` ^2.2 | UI components | Yes, Vuetify 4.x | Upgrade. Large template rewrite, new theme and grid API |
| `vue-cli-plugin-vuetify`, `vuetify-loader` | Vuetify with webpack | Replaced | Drop. Use `vite-plugin-vuetify` |
| `@deltares/vuetify-theme` ^0.5 | Deltares colour theme for Vuetify 2 | To check. Latest is 0.5.0 (depends on `@deltares/design-tokens`) | Check for a Vuetify 3/4 theme. Otherwise build the theme from `@deltares/design-tokens` |
| `vue-i18n` ^8 | Translations (`$t`, tour labels) | Yes, `vue-i18n` 11.x (needs Node 22 to build) | Upgrade. Legacy API (`i18n.t` outside components) needs care |
| `vue-template-compiler` | SFC compiler for Vue 2 | Replaced by `@vue/compiler-sfc` (in Vue 3) | Drop |
| `core-js` | Polyfills | n/a | Drop unless old browsers must be supported (check `.browserslistrc`) |

### Map

| Package | Used for | Vue 3 version? | Proposal |
|---|---|---|---|
| `ol` (new) | The map: view, WMS/WMTS/ArcGIS REST layers, vector tiles, draw, popups, controls | n/a (framework-independent) | **Add `ol` 10.x**, used directly from a Vue 3 composable/component (`useMap`, one `MapView` component). Replaces everything below |
| `mapbox-gl` ^2.15 | The map | n/a | Drop |
| `vue2mapbox-gl` ^0.15 | Vue components for the map (`v-mapbox`, controls, markers) | **No** (peer `vue >=2.6.10`) | Drop. Not replaced by a package: a thin own wrapper is leaner. Consider `vue3-openlayers` (12.x, needs Node 22, peers `ol-ext`, `ol-contextmenu`) only if the wrapper proves too costly |
| `@mapbox/mapbox-gl-draw` 1.3.0 | Draw polygons/rectangles, selection | n/a | Drop. Use `ol/interaction/Draw` (`createBox` for rectangles) and `Modify`/`Select` |
| `@mapbox/mapbox-gl-draw-static-mode` | View-only draw mode | n/a | Drop. Remove or disable the interactions |
| `mapbox-gl-draw-rectangle-mode` | Rectangle draw mode | n/a | Drop. `ol/interaction/Draw` with `createBox()` |
| `mapbox-gl-esri-sources` (undeclared) | ESRI MapServer layers | n/a | Drop. Use `ol/source/TileArcGISRest` or `ImageArcGISRest` |
| `ol-mapbox-style` (candidate) | Apply a Mapbox style (base map) in OpenLayers | n/a | Not needed: the base map is open and tokenless (decision 9) |
| Built-in OpenLayers modules | `ol/control` (`Zoom`, `ScaleLine`, `MousePosition`), `ol/source` (`TileWMS`, `ImageWMS`, `WMTS`, `VectorTile`), `ol/format` (`MVT`, `WMTSCapabilities`, `WMSCapabilities`), `ol/Overlay` (popups) | n/a | Replace the Mapbox controls, scale, coordinates, layer sources and popups. `proj4` only if non-standard projections are needed (verify) |

### UI helpers

| Package | Used for | Vue 3 version? | Proposal |
|---|---|---|---|
| `vue-tour` ^2 | Guided tour (7 steps, `data-v-step` targets) | **No** (depends on `vue ^2.6`, last release 2022) | Replace with `driver.js` 1.14 (framework-independent, maintained, targets CSS selectors, so the existing `data-v-step` attributes can stay). Alternative with minimal API change: `vue3-tour` 1.0.x |
| `vue-dndrop` ^1.1 | Drag-and-drop layer ordering (`Container`, `Draggable`) | To check. Latest 1.3.4 declares no `vue` peer; no clear Vue 3 support | Replace with `vue-draggable-plus` 0.6.x (Vue 3, wraps `sortablejs`, which it needs as a peer), or `vuedraggable@next` (4.1.0; note the npm `latest` tag is still the Vue 2 build 2.24.3). Recommend `vue-draggable-plus` |
| `v-dragged` ^0.0.5 | Drag directive for the time-slider playhead | **No** (Vue 2 directive, last release 2022) | Replace with pointer events or `@vueuse/core` `useDraggable`. Small change |
| `sortablejs` | Sortable lists | n/a | No direct usage found. Added back only as the peer of `vue-draggable-plus` |
| `vue-markdown-render` ^1.1 | Render markdown in the acknowledgments dialog | Yes, 3.0.0 (peer `vue ^3.3.4`) | Upgrade. Alternative used in lare-viewer: `marked`. Check output against the acknowledgments markdown |
| `html2canvas` ^1.4 | Screenshot button | n/a | Keep (1.4.1 is the latest), or test `html-to-image`. OpenLayers canvas capture needs `map.once('rendercomplete')` first. Check CORS on WMS tiles |
| `file-saver` | Save downloads and favourites files | n/a | Keep |
| `jszip`, `jszip-utils` | Zip multi-layer downloads | n/a | Keep `jszip`. Replace `jszip-utils` (unmaintained since 2016) with `fetch` |
| `email-validator` | Validate feedback email | n/a | Keep |
| `@sindresorhus/slugify` ^2 | Slugs for menu/category ids | n/a (v4 is ESM, Node 22+) | Keep. Upgrade carefully (ESM only, used in browser and Node scripts) |
| `ramda` ^0.27 | Immutable helpers in lib and store | n/a | Upgrade to 0.32 and check API changes, or replace gradually with native JS |
| `axios` ^0.24 | HTTP (`repo`, `lib`, search, feedback) | n/a | Upgrade to 1.x (old 0.24 has known vulnerabilities), or replace with `fetch` |
| `date-fns` ^2 | None found | n/a | Drop (unused) |
| `wkt` | None found | n/a | Drop (unused) |
| `xml-js` | None found (GetCapabilities is parsed with the browser's native `DOMParser`) | n/a | Drop (unused) |

### Data, CMS and Netlify

| Package | Used for | Vue 3 version? | Proposal |
|---|---|---|---|
| `datocms-client` ^3 | Not found in use (legacy DatoCMS client) | n/a | Drop (unused). The dump script uses plain GraphQL |
| `@datocms/cli` ^2 | Run Dato migrations (`scripts/dato/utils.ts`) | n/a | Upgrade (5.x needs Node 22). Move to devDependencies |
| `deepl-node` | None found | n/a | Drop (unused) |
| `exponential-backoff` | None found | n/a | Drop (unused) |
| `dotenv-safe` | Load `.env` in dump scripts | n/a | Keep (move to dev). Vite handles env for the app |
| `@netlify/functions` ^3 | Types/helpers for functions (function uses plain `exports.handler`) | n/a | Upgrade or drop. Rewrite the function in ESM with the current Netlify Functions API |
| `netlify-cli` ^19 | `netlify dev` and function build | n/a | Upgrade (27.x needs Node 22). Alternative: Vite plugin plus `netlify dev` |
| `patch-package`, `postinstall-postinstall` | Patch dependencies | n/a | `patches/` is empty: drop both, unless a Vue 3 spike needs a patch |
| `html-loader`, `raw-loader` | Webpack loaders (markdown as raw) | Replaced | Drop. Use Vite `?raw` imports |

### CLI and scripts

| Package | Used for | Vue 3 version? | Proposal |
|---|---|---|---|
| `inquirer` ^8, `prompt`, `@types/prompt` | Interactive scripts (`add-translation`, `migrations:create`) | n/a | Keep one prompt library (suggest `@inquirer/prompts` or `inquirer`). Drop the other. Move to devDependencies |
| `mkdirp`, `rimraf` | `dump-data.mjs` | n/a | Drop. Use `fs.mkdir({ recursive: true })` and `fs.rm({ recursive: true, force: true })` |
| `ts-node` (missing from package.json) | Run `scripts/dato/*.ts` | n/a | Add, or replace with `tsx` |
| `typescript` ^5.5, `@typescript-eslint/*` ^7, `@tsconfig/recommended` | Only for Dato scripts and migrations | n/a | Keep only for the existing `.ts` files, in devDependencies. Drop `@typescript-eslint/*` if ESLint no longer lints `.ts`. Do not add TS to `src/`. Check that `@datocms/cli` and the script runner work before upgrading to TypeScript 7 |

### Build, lint, style

| Package | Used for | Vue 3 version? | Proposal |
|---|---|---|---|
| `@vue/cli-service` 4.5, `@vue/cli-plugin-babel`, `-router`, `-vuex`, `-eslint` | webpack 4 build/dev server/lint | Replaced | Drop. Use `vite` 8 and `@vitejs/plugin-vue` 6 |
| `@babel/core`, `@babel/preset-env`, `@babel/eslint-parser` | Transpile | Replaced | Drop (Vite uses esbuild/oxc). Keep only if lint needs it |
| `eslint` ^8, `eslint-plugin-vue` 9.27 | Lint | Yes (`eslint-plugin-vue` 10) | Upgrade with a flat `eslint.config.js`, following lare-viewer's. Port the rules from `.eslintrc.js` |
| `stylelint` ^16 and its two configs | SCSS lint | n/a | Upgrade (18.x). Check the SMACSS property-order config still supports it. lare-viewer has no Stylelint: keep ours |
| `sass` 1.26, `sass-loader` 8 | SCSS | n/a | Use `sass-embedded` (as lare-viewer). Drop `sass-loader`. Vuetify 4 has its own SASS settings file (`styles/settings.scss`): `prependData` of `variables.scss` has to be redone |
| `npm-run-all` | Parallel scripts | n/a | Switch to `npm-run-all2` (maintained fork) |
| New (from lare-viewer) | Dev tooling | n/a | `unplugin-auto-import`, `unplugin-vue-components`, `unplugin-fonts`, `@fontsource/roboto`, `@mdi/font`, `globals`, `@eslint/js`. Add only the ones the app really uses |
| Not present today | Tests | n/a | Not part of the decision list. Out of scope unless the owners ask for it |

## 11. Answered questions

| | Question | Answer |
|---|---|---|
| A | Base map | Use an **open base map** (no Mapbox token) that looks similar to the current style: light grey and pale blue, English labels. Candidates to compare in a spike: PDOK BRT "grijs" (WMTS, open, Dutch coverage) or an OpenStreetMap-based light style. Licence, attribution and worldwide coverage must be checked (some viewers show the North Sea, the Caribbean and Africa, so a Netherlands-only map is not enough). `ol-mapbox-style` and `VUE_APP_MAPBOX_TOKEN` are not needed |
| B | Special layer types per viewer | Checked in the generated data (all viewers, English): only **WMS (2586 layers), WMTS (30) and ESRI MapServer (70)** occur, plus 366 download URLs. The vector-tile WMTS builder (`build-wmts-vector-layer.js`) is imported nowhere, so it is unused and is **not migrated**. Time layers, filters and external API layers are covered by the checklist |
| C | Unused items | Confirmed: none of the items marked unused is used elsewhere. They are not migrated |
| D | Matomo | Keep as is (only on `https://viewer.openearth.nl`) |

Known current behaviour: clicking a feature of an **ESRI** layer shows no popup in the current app (seen on the ihm-viewer ENC layer). The popup works for WMS layers (see `results/wadden-viewer/02-layer-popup.png`). The migration keeps this behaviour; adding ESRI popups is a separate improvement.
