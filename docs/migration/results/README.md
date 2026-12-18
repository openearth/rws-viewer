# Fixed examples: what you should see

Each example has an address, what to click, and what should be visible. Save a screenshot of the **current (Vue 2) app** for each one as `results/<viewer>/<number>-<short-name>.png` (the file name is given in every example). After the migration, the same steps are repeated and compared with these screenshots.

- Production base: `https://viewer.openearth.nl`. Local: `http://localhost:3000` (run `npm run dev`).
- `?layers=<id>` switches a layer on by its id. Several ids are separated by commas.
- Use a window of **1440 x 900**, language **English** (the `EN` switch), zoom of the browser 100%. Accept the user agreement first where one is shown. Skip the tour.
- Screenshots show the map result, not exact pixels: small differences (fonts, tile rendering) are fine. A missing layer, wrong position or error is not.
- Layer ids come from the generated viewer data and can change when the CMS content changes. If an id no longer works, open the layer by name in the sidebar and note the new id.

## Status of the screenshots

Taken (current Vue 2 app):

- `ihm-viewer`: 01, 02, 03, 04, 05, 06, 07, `language-nl`, `tour-step1`
- `wadden-viewer`: 02, 03
- `water-info-extra-viewer`: 01, 02, 04

Not taken on purpose: the other examples are very similar to the ones above and use the same shared code (same layer types, same components). They stay in the tables as **manual checks** to repeat after the migration, and a screenshot can be added later when a difference is found. Note that `wadden-viewer/02-layer-popup.png` is the reference for the popup (WMS layer, zoomed in far).

## 1. `ihm-viewer`

| # | Address | Steps | Expected | Screenshot |
|---|---|---|---|---|
| 1 | `/ihm-viewer/` | Open. Accept the agreement. | Map over the North Sea with the layer "Maritime boundaries" on. Header with logo. Sidebar open with the **Layers** tab. | `ihm-viewer/01-start.png` |
| 2 | `/ihm-viewer/?layers=85222953` | Open "Project data > Sand Motor (ZM)" if the layer is not on. Open the **Time travel** tab and move the slider. | "LIDAR 2011-05 (ZM)" is drawn near the Sand Motor. The slider is shown at the bottom. | `ihm-viewer/02-time-layer.png` |
| 3 | `/ihm-viewer/?layers=142972780` | Zoom to the Dutch coast. Click a feature. | ENC (ESRI) layer is drawn. **No popup appears for ESRI layers in the current app** (known current behaviour, not a bug to fix). | `ihm-viewer/03-esri-layer.png` |
| 4 | `/ihm-viewer/?layers=106313131` | Open the **Time travel** tab. Add a filter, choose a value. | "Demersal fish catches WZ DYFS" on the Wadden Sea. After the filter, only matching points remain. | `ihm-viewer/04-filter.png` |
| 5 | `/ihm-viewer/?layers=85222873,142972780` | Open the **Layers** tab, then "Active layers". Drag one layer above the other. Open the legend panel. | Two active layers. Order changes on the map. Legend shows both. | `ihm-viewer/05-order-legend.png` |
| 6 | `/ihm-viewer/download` | Choose "Natura 2000 protected areas (INSPIRE)". Choose a format. Draw a rectangle. Press download. | Format list shown. A rectangle on the map. A file downloads. (Screenshot the dialog **before** download.) | `ihm-viewer/06-download.png` |
| 7 | `/ihm-viewer/download/api` | Choose "Diatoms monitoring RWS API". | The warning about the record limit. A filter field. | `ihm-viewer/07-api-download.png` |

## 2. `water-info-extra-viewer`

| # | Address | Steps | Expected | Screenshot |
|---|---|---|---|---|
| 1 | `/water-info-extra-viewer/` | Open. Accept the agreement. | Map centred on the North Sea (zoom 5.5), Waterinfo Extra logo (yellow). | `water-info-extra-viewer/01-start.png` |
| 2 | `/water-info-extra-viewer/?folders=85223135%2C85223146%2C122264249%2C122264365&layers=122264364&layerNames=Bathymetrie+KIMA` | Open the link. | The folders are opened in the sidebar and "Bathymetrie KIMA" is on. | `water-info-extra-viewer/02-shared-link.png` |
| 3 | `/water-info-extra-viewer/?layers=113507260` | Open **Time travel**. | "Ecotopes 2010-2019 (ZM)" with time slider. | `water-info-extra-viewer/03-time-layer.png` |
| 4 | `/water-info-extra-viewer/` | Open the burger menu, then "Colophon". | Colophon with text and the RWS/Deltares logo. | `water-info-extra-viewer/04-colophon.png` |

## 3. `wadden-viewer`

| # | Address | Steps | Expected | Screenshot |
|---|---|---|---|---|
| 1 | `/wadden-viewer/` | Open. Accept the agreement. | Map zoomed on the Wadden Sea. Wadden logo. | `wadden-viewer/01-start.png` |
| 2 | `/wadden-viewer/?layers=85222925` | Click a feature. | "Seal counts WZ Trilateral WMR" is drawn. A popup with the counts. | `wadden-viewer/02-layer-popup.png` |
| 3 | `/wadden-viewer/favourites` | Press "Save favourites" with a layer on. | Tab **Favourites** with the save and load sections. | `wadden-viewer/03-favourites.png` |

## 4. `tests` (many layer types in one viewer)

| # | Address | Steps | Expected | Screenshot |
|---|---|---|---|---|
| 1 | `/tests/?layers=187969371` | Open. | "WMTS Test layer" drawn. | `tests/01-wmts.png` |
| 2 | `/tests/` | Switch on "Esri World Imagery". | Satellite imagery on the map (ESRI service). | `tests/02-esri.png` |
| 3 | `/tests/` | Open "Tests > test layers > North Sea use > North Sea use". Add a time and a key/value filter. | The layer responds to both. | `tests/03-time-and-filter.png` |
| 4 | `/tests/` | Open "Tests > beacon layers > Beacon Water Temperature". | Layer from an external API. | `tests/04-external-api.png` |

## 5. Other viewers (one example each)

| Viewer | Address | Steps | Expected | Screenshot |
|---|---|---|---|---|
| `concepts` | `/concepts/` | Open. Switch on "WMTS Test layer". | No agreement, no colophon. WMTS layer drawn. | `concepts/01-start-wmts.png` |
| `ihm-krm-test` | `/ihm-krm-test/` | Open. Switch on the first layer in the first folder. | Layer drawn, no errors. | `ihm-krm-test/01-start.png` |
| `compendium-greater-north-sea` | `/compendium-greater-north-sea/` | Open. | Map over the North Sea at zoom 4.3. | `compendium-greater-north-sea/01-start.png` |
| `compendium-greater-north-sea-embedded` | `/compendium-greater-north-sea-embedded/` | Open (also inside an `iframe`). | Sidebar closed. No tour. | `compendium-greater-north-sea-embedded/01-start.png` |
| `carib-fate` | `/carib-fate/?layers=142972780` | Open. | Map over the Caribbean. ENC (ESRI) layer drawn. | `carib-fate/01-esri.png` |
| `dem` | `/dem/` | Open. | Default layer on. ESRI layers available. | `dem/01-start.png` |
| `aglagen` | `/aglagen/?layers=RztL0BWIQQGpYJnPvn3JyA` | Open. Zoom to the Netherlands. | "Airspaces (LVNL)" ESRI layer drawn. | `aglagen/01-esri.png` |
| `wozep` | `/wozep/` | Open. Switch on the first layer. | Map at zoom 7. Layer drawn. | `wozep/01-start.png` |
| `test-wozep-geoserver` | `/test-wozep-geoserver/` | Open. Switch on a layer. | Layer drawn from GeoServer. | `test-wozep-geoserver/01-start.png` |

## 6. Every viewer: two quick screenshots

| # | Steps | Expected | Screenshot |
|---|---|---|---|
| a | Click the language switch. | Everything is in Dutch. | `<viewer>/language-nl.png` |
| b | Start the guided tour (clear the `skipTour` cookie, reload). | Step 1 "Welcome to the <viewer name> platform!" | `<viewer>/tour-step1.png` |

(Do these for `ihm-viewer` at least. For the others they are optional because the code is shared.)

## Notes for whoever takes the screenshots

- Wait until the map has stopped loading before you take a screenshot.
- Do not include personal data (email in the feedback form, for example).
- Save the screenshots as PNG, and keep each below about 500 KB (crop to the browser window).
- Any example that does not work **in the old app** should be written down in the table of the checklist ("Differences found"), not hidden.
