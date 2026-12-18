# RWS Viewer: checklist of what a user must be able to do

> Use this list on the **current (Vue 2) app** to record how it behaves, and again on the **migrated app** to confirm nothing was lost.
> It is written from the user's side. No technical knowledge is needed.
> Target: about **30 minutes per viewer**. Do sections A to C once per viewer, then only the extra items for that viewer (section D).
> Fixed examples with addresses and screenshots are in [`results/`](results/README.md).

## How to use

- Production address of a viewer: `https://viewer.openearth.nl/<viewer>/` (for example `.../ihm-viewer/`). Local address: `http://localhost:3000/<viewer>`.
- Test in **Dutch and English**, and in a normal browser window (Chrome or Edge). Repeat the quick part (A and B) in Firefox.
- Mark each item `[x]` when it works as described, or write what you saw. Note "differs" when the new app is different on purpose.
- The same items apply to every viewer. Section D lists what is different per viewer.

## A. Common to every viewer (about 10 minutes)

### A1. Opening a viewer
- [ ] Opening `/<viewer>` shows the map, the top bar and the left sidebar without errors (no empty white page, no red messages).
- [ ] The map starts at the right place and zoom for that viewer (see the table in D1).
- [ ] The top bar shows the viewer name and, where the viewer has one, its logo.
- [ ] The arrow button at the top left closes and opens the sidebar. For viewers that start closed, the sidebar is closed on first load.
- [ ] An unknown address (for example `/does-not-exist`) opens the first available viewer instead of an error.
- [ ] Opening `/<viewer>/download`, `/<viewer>/favourites` and `/<viewer>/filters` directly opens the right sidebar tab.
- [ ] Reloading the page keeps the same viewer and the chosen layers (the address contains `?layers=...`).

### A2. Menu and header
- [ ] The category buttons in the top bar are shown and clicking one shows the layers of that category (where the viewer has categories).
- [ ] The sidebar has the tabs **Layers**, **Download**, **Favourites** and **Time travel**. **Time travel** is greyed out until a layer with a clock icon is active.
- [ ] The burger menu (three lines, top right) opens and shows **Manual** (opens an external page in a new tab) and **Contact** (opens the feedback form). **Colophon**, **Disclaimer** (the user agreement) and **Privacy statement** are only shown when the viewer has them (see D1). Each opens the right dialog or page.

### A3. User agreement
- [ ] On first visit, viewers with a user agreement show it. "I agree" closes it and it does not come back on reload (it is remembered in the browser).
- [ ] Without agreeing, the viewer cannot be used (where the agreement is required).

### A4. Choosing layers, order, info and legend
- [ ] In **Layers**, the layer tree shows folders and layers. Folders open and close. "Expand all" and "Collapse all" work.
- [ ] Searching in "Search in available layer names" filters the tree. Filtering by tag works where tags exist.
- [ ] Ticking a layer draws it on the map. Unticking removes it. The layer appears in "Active layers".
- [ ] The opacity slider of an active layer changes how transparent it is on the map.
- [ ] **Layer order**: dragging an active layer up or down changes which layer is on top on the map.
- [ ] **Info**: the info button of a layer opens a dialog with description, source and links (and metadata where available). Switching language changes its texts.
- [ ] **Legend**: the legend panel shows the legend of every visible layer and updates when layers are added or removed.
- [ ] Clicking a feature on the map opens a popup with its properties. With several layers on top of each other, the popup lists them in stacking order. Clicking elsewhere closes it. ESRI layers show no popup today (known, keep as is).
- [ ] A highlighted (selected) feature looks different from the others until you click elsewhere (vector-tile layers).

### A5. Map controls
- [ ] Zoom in/out buttons (bottom right) work. Mouse wheel and drag also work.
- [ ] The scale bar is shown and updates when zooming.
- [ ] The coordinates under the mouse are shown and update while moving.
- [ ] The screenshot button saves a PNG of the current map view (layers visible, not a blank image).

### A6. Language
- [ ] The language switch changes between **NL** and **EN**: menus, buttons, tour, dialogs and layer names change.
- [ ] The chosen language is kept after reloading the page.

## B. Features that most viewers share (about 10 minutes)

### B1. Download
- [ ] The **Download** tab asks to choose one layer. Layers that cannot be downloaded show a clear message (`One or more layers cannot be downloaded`).
- [ ] For a layer that supports download, the available **formats** are listed, and one can be chosen.
- [ ] **GeoServer download** produces a file in the chosen format (open it: it contains data).
- [ ] Downloading **a selection** works: draw a rectangle, draw a polygon, or pick a predefined area. "No selection" disables it again. Only the data inside the area is downloaded.
- [ ] Downloading several parts or layers as one `.zip` works (where the viewer offers it).
- [ ] **API download** (only layers with an external API): the warning about the record limit is shown, filters narrow the result, the file downloads.
- [ ] While preparing, "Preparing download..." is shown, and errors are shown as readable messages.

### B2. Filters
- [ ] **Key/value filters** (layers that have them): choose a field, add a filter with the "+" button, choose a value, and the map shows only the matching features.
- [ ] Removing the filter brings back all features.
- [ ] The filters in the **Download** tab (filter on a field, then download) change the downloaded data.

### B3. Time slider and "Time travel"
- [ ] Activating a layer with a clock icon enables the **Time travel** tab and shows the time slider at the bottom of the map.
- [ ] Dragging the playhead, or pressing play, changes the date and the map layer.
- [ ] Choosing the layer for the time component works when several time layers are active.

### B4. Favourites
- [ ] **Save favourites** downloads a file with the active layers. It needs at least one active layer.
- [ ] **Load favourites**: choosing that file restores the same layers (and order).
- [ ] The shareable link (address with `?layers=`) opens the same selection in a new tab.

### B5. Drawing, selecting and coordinates
- [ ] "Draw rectangle" and "Draw polygon" draw a shape on the map. The cursor changes while drawing.
- [ ] A drawn shape can be removed or replaced.
- [ ] "Select Points" or "Select features" (where shown) lets you click features and shows what was selected.

### B6. Search
- [ ] The search field finds places or data. Choosing a result moves the map to it. (This calls the `/api/search` service. If it returns nothing, note whether it also returned nothing on the old app.)

## C. Extras (about 5 minutes)

- [ ] **Guided tour**: starts on first visit (unless disabled for the viewer), has 7 steps, "Next", "Previous", "Skip tour" and "Finish" work and are translated. It does not start again after being skipped or finished.
- [ ] **Feedback / Contact form**: opens, shows errors for an empty form and an invalid email, and sends (check that the success message appears).
- [ ] **Colophon** (acknowledgments) opens with text and logos in the current language.
- [ ] **Privacy statement** opens the correct external page.
- [ ] The viewer works when embedded in another web page (`compendium-greater-north-sea-embedded`).
- [ ] No red errors in the browser console during A and B (developer tools, F12). Note any that appear.
- [ ] The page is usable at a laptop width (1366 px) and on a tablet.

## D. What differs per viewer

### D1. Start values and texts

Values come from the generated viewer configuration (`public/data/en/available-configs-viewers.json`). "Default (Netherlands)" means the viewer sets no centre, so the app default is used (`NETHERLANDS_MAP_CENTER` in `src/lib/constants.js`).

| Viewer | Start zoom | Start centre (lng, lat) | Default layer | User agreement | Colophon | Privacy statement | Logo | Sidebar starts closed | Tour |
|---|---|---|---|---|---|---|---|---|---|
| `ihm-viewer` | 5.8 | 2.3536, 53.1 | Maritime boundaries (id 85222873) | Yes | Yes | Yes | Yes | No | Yes |
| `water-info-extra-viewer` | 5.5 | 2.3536, 52.8898 | None | Yes | Yes | Yes | Yes | No | Yes |
| `wadden-viewer` | 8.25 | 5.35, 53.175 | None | Yes | Yes | Yes | Yes | No | Yes |
| `concepts` (`concepten` in NL) | 6 | 8.1, 54.62 | None | No | No | No | No | No | Yes |
| `tests` | 5.8 | 2.3536, 53.1 | None | No | No | No | Yes | No | Yes |
| `ihm-krm-test` | 5.8 | 2.3536, 53.1 | None | No | No | No | No | No | Yes |
| `compendium-greater-north-sea` | 4.3 | -8, 55.5 | None | No | No | No | Yes | No | Yes |
| `compendium-greater-north-sea-embedded` | 5.1 | 3, 54.5 | None | No | No | No | Yes | **Yes** | **Hidden** |
| `carib-fate` | 6 | -66.19, 15.11 | None | No | No | No | No | No | Yes |
| `dem` | 5.8 | 2.3536, 53.1 | Layer id `Lj4VLAXfQiCMI2gz8ZIEcw` | No | No | No | No | No | Yes |
| `aglagen` | 5.8 | 2.3536, 53.1 | None | No | No | No | No | No | Yes |
| `wozep` | 7 | Default (Netherlands) | None | No | No | No | No | No | Yes |
| `test-wozep-geoserver` | 7 | Default (Netherlands) | None | No | No | No | No | No | Yes |

(`cors` exists only in the Dutch data. Check whether it is still reachable and note the result.)

### D2. Layer types and special features present

Counts are layers in the configuration for that viewer (approximate, from the generated data). They show **which extra checks matter** for each viewer.

| Viewer | Layers | ESRI map services | WMTS | Time layers | Key/value filter layers | External API layers | Layers with download |
|---|---|---|---|---|---|---|---|
| `ihm-viewer` | ~800 | 18 | 2 | 8 | 2 | 16 | many (174) |
| `water-info-extra-viewer` | ~470 | 0 | 2 | 8 | 0 | 2 | many (124) |
| `wadden-viewer` | ~400 | 0 | 0 | 2 | 2 | 2 | 28 |
| `tests` | ~250 | 14 | 22 | 10 | 4 | 8 | 26 |
| `compendium-greater-north-sea` and `-embedded` | ~180 | 0 | 0 | 0 | 0 | 0 | 2 |
| `dem` | ~100 | 18 | 0 | 0 | 0 | 0 | 2 |
| `wozep` | ~136 | 0 | 0 | 0 | 0 | 0 | 0 |
| `carib-fate` | ~58 | 18 | 0 | 2 | 0 | 0 | 0 |
| `ihm-krm-test` | ~66 | 0 | 0 | 0 | 0 | 0 | 0 |
| `concepts` | ~26 | 0 | 2 | 0 | 2 | 0 | 6 |
| `aglagen` | 8 | 2 | 2 | 0 | 0 | 0 | 2 |
| `test-wozep-geoserver` | 4 | 0 | 0 | 0 | 0 | 0 | 0 |

(The counts of ESRI, WMTS and time layers can include the same layer more than once when it appears in several folders.)

### D3. Extra items per viewer

Do these **in addition to** sections A to C. Specific layers and addresses are in [`results/README.md`](results/README.md).

- **`ihm-viewer`** (the largest, do this one most carefully)
  - [ ] Opens with the default layer "Maritime boundaries" already on.
  - [ ] User agreement, colophon, privacy statement and logo all work.
  - [ ] An ESRI layer ("ENC: Depths, currents, etc.") draws and can be clicked for info.
  - [ ] A time layer ("LIDAR 2011-05 (ZM)") works with the time slider.
  - [ ] A layer with key/value filter and time ("Demersal fish catches WZ DYFS") filters correctly.
  - [ ] A WMTS layer with time ("Chlorophyll daily measurement NW Atlantic Copernicus") draws and animates.
  - [ ] API download works for "Diatoms monitoring RWS API", and GeoServer download for "Natura 2000 protected areas (INSPIRE)".
  - [ ] The link with `?layers=...&folders=...&layerNames=...` (from the Dutch/English texts in the data) opens the layer and the opened folders.
- **`water-info-extra-viewer`**
  - [ ] Same shared checks as IHM, with its own logo and texts.
  - [ ] The link with `?layers=122264364&folders=...&layerNames=Bathymetrie+KIMA` opens that layer.
  - [ ] "Fish data bottom planer RWS (AquaDesk API)": API download works.
- **`wadden-viewer`**
  - [ ] Starts zoomed on the Wadden Sea (zoom 8.25).
  - [ ] "Seal counts WZ Trilateral WMR" can be downloaded. "Q2: redshank" can be downloaded via the API.
  - [ ] "Demersal fish catches WZ DYFS" works with time and filters.
- **`concepts`** (`concepten`)
  - [ ] Opens without agreement or colophon, and the missing ones do not show empty buttons or errors.
  - [ ] "WMTS Test layer" draws.
- **`tests`**
  - [ ] "Esri World Imagery" and "Esri GDR test layer" (ESRI) draw.
  - [ ] "Test WMTS terpen 1" and "WMTS Test layer" (WMTS, including vector tiles) draw and respond to clicks.
  - [ ] "North Sea use" works with time and key/value filter. "Beacon Water Temperature" works with its API.
- **`ihm-krm-test`**
  - [ ] Opens and shows its layers. No special features.
- **`compendium-greater-north-sea`**
  - [ ] Opens centred on the North Sea (-8, 55.5, zoom 4.3). "Common Database of Designated Areas - CDDA (INSPIRE)" downloads.
- **`compendium-greater-north-sea-embedded`**
  - [ ] Opens with the sidebar closed and **without** the tour. Works inside an `iframe` on another page.
- **`carib-fate`**
  - [ ] Starts over the Caribbean. ESRI layers ("ENC: Depths, currents, etc.") draw. "Monthly hotspot map" works with time.
- **`dem`**
  - [ ] Opens with its default layer on. ESRI layers draw. "Natura 2000 protected areas (INSPIRE)." downloads.
- **`aglagen`**
  - [ ] "Airspaces (LVNL)" (ESRI) draws. "Test WMTS Tile Layer" draws. "North Sea oil fields (NLOG)." downloads.
- **`wozep`** and **`test-wozep-geoserver`**
  - [ ] Open and show layers. Check the start position and a layer from the geoserver in each.

### D4. Same codebase, three CMS instances

The same app is also deployed for two more DatoCMS instances (`openearth-data-viewer`, `nl2120`). Their viewers are not in this list.
- [ ] After the migration, build and start the app **once per instance** (`DATO_INSTANCE_CURRENT`) and open its first viewer. Do A1 to A4 only.

## Result

| Date | App version (old / new) | Tester | Viewers fully checked | Differences found |
|---|---|---|---|---|
| | | | | |
