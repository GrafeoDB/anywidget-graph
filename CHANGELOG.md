# Changelog

All notable changes to anywidget-graph, an interactive graph widget for Python notebooks built on anywidget.

## [1.1.1] - 2027-01-02

Engine release: the Grafeo backend moves to grafeo 0.6.5 in Python and in the browser, which fixes many queries that returned wrong rows. Some queries that ran on 0.6.3 now fail or return other rows; to keep the older browser engine, stay on anywidget-graph 1.1.0.

### Changed

- **The demo draws 153 relationships** (was 149): grafeo's Silicon Valley dataset now has Raviga as owner of Fiona, what Son of Anton was trained on, and both periods in which Gavin Belson and Jack Barker worked at Hooli. The 64 nodes are the same.

### Dependencies

- **grafeo 0.6.5** (requires `>=0.6.5,<0.7`): the `grafeo` extra needs grafeo 0.6.5, and WASM mode loads `@grafeo-db/wasm` 0.6.5. In GQL, a repeated pattern without an upper limit (`-[:KNOWS]->+`) needs `TRAIL`, `ACYCLIC`, `SIMPLE` or `ANY SHORTEST`, and a misspelled name in a subquery is an error; [its changelog](https://github.com/GrafeoDB/grafeo/blob/main/CHANGELOG.md) lists the rest.
- **grafeo-datasets 0.6.5** (requires `>=0.6.5`): the `demo` extra needs it, and the WASM demo loads `@grafeo-db/datasets` 0.6.5 from jsDelivr.

## [1.1.0] - 2026-11-16

Python 3.13 release: anywidget-graph needs Python 3.13 or later and is marked stable, the 2D view draws with sigma 4, `demo_graph()` shows grafeo's Silicon Valley demo dataset, and the Grafeo backend moves to grafeo 0.6.3 in Python and in the browser. The 2D view needs a browser with WebGL 2, every extra needs the latest release of its packages, and the `demo` extra now installs `grafeo-datasets`. On Python 3.12, or to keep grafeo 0.6.2 or an older backend client, stay on anywidget-graph 1.0.0.

### Added

- **Edge labels can keep clear**: with `edge_label_overlap="avoid"`, each edge label moves along its edge to a spot clear of nodes, node labels and other edge labels, or is left out; thicker edges place their labels first. The default, `"allow"`, keeps every label in the middle of its edge.
- **The count badge can be hidden**: `show_count=False` leaves the node and edge count out of the toolbar, for a host that writes its own counts; the schema panel keeps its "shown / total".

### Changed

- **Python 3.13 or later is required**: `requires-python` is `>=3.13` (was `>=3.12`), and CI runs the suite on Python 3.13 to 3.15. On Python 3.12, pip and uv keep installing anywidget-graph 1.0.0.
- **The 2D view draws with sigma 4**: sigma 4.0.6 (was 3.0.3) draws nodes, edges and labels in WebGL 2, with the same rings, fills, colours, label face, label grid, hover card and lane label backing as 1.0.0. A browser without WebGL 2 shows no 2D graph, and node labels sit about 2 px further from their nodes.
- **Node labels never cover each other**: of the labels sigma's label grid would show, each takes the first position right of, left of, above or below its node that covers no other label and no other node, or is left out; the most linked nodes keep theirs, over a node where nothing else is free. On grafeo's Silicon Valley demo this shows about 13 labels where 1.0.0 drew 19, some of them over each other; hovered, selected and lane labels show as before.
- **The demo is the Silicon Valley dataset**: `demo_graph()` shows the 64 nodes and 149 relationships of grafeo's Silicon Valley demo dataset (`grafeo-datasets` 0.6.3), coloured by node label, and `demo_nodes()` and `demo_edges()` return them. Run sends the starting query, every node and relationship, to Grafeo WASM, which loads `@grafeo-db/datasets` 0.6.3 from jsDelivr.
- **Marked stable**: the package's classifier is `Development Status :: 5 - Production/Stable` (was `3 - Alpha`).

### Removed

- **`DEMO_NODES`, `DEMO_EDGES` and `DEMO_INSERT_STATEMENTS`**: the movie graph of the old demo is gone from `anywidget_graph.demo`; `demo_nodes()` and `demo_edges()` return the demo's data.

### Fixed

- **Numeric ids match their text**: node ids and edge ends may be numbers (an engine id, a pandas index), and node `1` and node `"1"` are one node in `append()`, `remove()`, node expansion, selections and `pulse_nodes`. Before, with numeric ids, `append()` and an update that only changed properties laid the whole graph out again, and `append()` with `"1"` added a second node.

### Dependencies

- **grafeo 0.6.3** (requires `>=0.6.3,<0.7`): the `grafeo` extra needs grafeo 0.6.3, and WASM mode loads `@grafeo-db/wasm` 0.6.3 (`GRAFEO_WASM_VERSION` in `ui/grafeo-embed.ts`). A MERGE that races another transaction now fails with grafeo's retryable `GRAFEO-T001`, which the widget shows as the query's error.
- **grafeo-datasets 0.6.3** (requires `>=0.6.3`): the `demo` extra needs it, and the WASM demo loads `@grafeo-db/datasets` 0.6.3 from jsDelivr (`GRAFEO_DATASETS_VERSION` in `ui/grafeo-embed.ts`).
- **sigma 4.0.6 and @sigma/node-border 4.0.0** (bundled): replace sigma 3.0.3 and @sigma/node-border 3.0.0.
- **Three.js 0.187.0**: the bundled Three.js moves from 0.186.1, with `@types/three` 0.187.0.
- **graphology 0.26.0 and d3-force 3.0.1** (bundled): from 0.25.4 and 3.0.0.
- **Extras need the latest releases**: `networkx>=3.7.0`, `pandas>=3.1.1`, `neo4j>=6.4.1` (was `>=5`), `python-arango>=8.3.7` and `gremlinpython>=3.8.2`.
- **Locked versions refreshed**: among them ruff 0.17.5, ty 0.0.104, prek 0.5.11 and numpy 2.5.5.

## [1.0.0] - 2026-11-14

Shared look release: the widget takes the look of the anywidgets family (graphite chrome, ink nodes, an eight-colour data palette) and, with no size given, fills its cell. No trait, method or CSS variable is removed; to keep a colour, set `type_colors`, a `color` on the item or the `--awg-*` variables, and pass `width=800, height=600` to keep the old frame.

### Added

- **Free lanes**: a force lane with `free: True` has no hard top or bottom edge; the graph's structure and the pull to the middle shape its outline, and its nodes stay in the lane's column. A lane with `rows` keeps its bands.
- **Grouped lanes**: a force lane with `group: "<field>"` pulls nodes with the same value of that field towards each other, so its clusters show in the layout.
- **Empty and running states**: an empty widget shows "Nothing to show yet. Run a query, or pass nodes and edges from Python.", and a running query shows "Running query…" over the canvas.
- **Keyboard focus**: buttons, menus and checkboxes show a focus ring, and the dark mode switch can be reached with the keyboard; toggles that are on say so to screen readers (`aria-pressed`).
- **Fixed views**: `show_layout_menu=False` leaves the layout menu out of the canvas controls and `show_view_toggle=False` the 2D/3D switch (toolbar and settings), for a host whose view is fixed.

### Changed

- **Default look**: the chrome is green-tinted graphite with hairline borders, a 3px frame and 5px controls, and labels and values use JetBrains Mono (falling back to `ui-monospace`). New variables join the existing ones: `--awg-border-strong`, `--awg-on-accent`, `--awg-other`, `--awg-ok`, `--awg-warn`, `--awg-error` and `--awg-shadow-float`; the dark canvas is `#161a19` (was `#181c1a`).
- **Data palette**: node types, `color_field` and `edge_color_field` values take eight colours in a fixed order, given to the eight largest categories by count; the rest are "Other". A category keeps its colour across appends and new results that still hold a coloured category; a result with none of them (another query) gets the eight colours afresh. The filter panel's swatches show the colours drawn.
- **Ink nodes**: a 2D node is a 2px ring in its colour over a fill of that colour at 38% (opaque, so edges never show through); in 3D a sphere's body takes the 38% fill and its silhouette the full colour.
- **Size**: `width` and `height` default to 0, which fills the cell's width at 16:10, at least 360px and at most 80% of the screen high (was 800 by 600). Pass both in pixels, or `fill=True`, for the size as before; a width alone takes a 16:10 height, a height alone fills the cell's width.
- **2D layout**: the default layout keeps loosely linked nodes next to the rest instead of in the far corners, so the view frames the graph rather than empty space; a hub's neighbours stay on their ring.
- **Canvas controls**: zoom, fit, the layout menu and the selection modes are one floating card at the bottom right, in the same order in 2D and 3D, and the view leaves room for it, in lanes too (about 50px narrower). Under 480px wide the card leaves out zoom in and out (pinch or the mouse wheel still zooms).
- **3D view**: the camera opens framed on the graph (about twice as close as before), the grid is a faint hairline and the axes grey with mono letters; switching the theme recolours the nodes and labels.
- **Labels**: node labels use the mono face in 2D, 3D and the export page; a lane label shows up to 18 characters before an ellipsis.
- **Toggles look pressed**: a selection mode, the 3D view or a level chip that is on looks pressed instead of filled, so only Run is a filled button.
- **Narrow widgets**: under 640px wide the filter box shrinks to its icon and opens when used.
- **Properties and results**: a node's label tags show its type's colour, data values use the mono face with tabular figures, and the results table shows a list such as labels as `Person, Admin` instead of JSON.

### Fixed

- **Browser controls follow the widget's theme**: scrollbars, checkboxes, sliders and menus are drawn in the widget's light or dark theme instead of the page's.
- **Run button**: shows its spinner also when the widget opens while a query runs.
- **Tab skips closed panels**: a closed filter, properties or settings panel no longer takes keyboard focus, so Tab goes from the toolbar straight to the canvas controls (it passed about 40 hidden controls).
- **Settings controls have names**: the backend, mode, language and view menus, the 3D bloom slider, the 3D spread field and the 3D axes and grid switches are named by their labels for screen readers.
- **Type names in the filter panel work from the keyboard**: a type's name is a button (titled "Query Person"), so Tab and Enter run its query as a click does.
- **Run without a database says so**: with no backend, Run shows "No database backend configured" instead of doing nothing.
- **3D HTML exports fit the page**: the frame no longer makes the page 2px too wide, so no horizontal scrollbar.

### Dependencies

- **@sigma/node-border 3.0.0** (bundled): draws the node rings.

## [0.5.3] - 2026-11-12

3D release: a graph can be drawn as a Three.js scene with a force layout in three dimensions, and the Grafeo backend moves to grafeo 0.6.2 in Python and in the browser. An environment with the `grafeo` extra upgrades grafeo to 0.6.2 or later, below 0.7; stay on 0.5.2 to keep an older 0.6.x.

### Added

- **3D view**: `Graph3D`, or `Graph(view="3d")`, draws the graph with the bundled Three.js 0.186.1 in a scene to orbit, pan and zoom, with hover tooltips, click and box or lasso selection; the toolbar's cube button and the settings panel switch views at runtime. The layout is a force layout in three dimensions, set with `force3d_repulsion` (the "bloom") and `force3d_link_distance` (the "spread", a positive number or `None` for automatic), with optional axes, grid and labels (`show_axes`, `show_grid`, `grid_divisions`, `axis_labels`, `camera_position`, `camera_target`).
- **The 3D view keeps its layout on change**: `Graph.append()`, `remove()` and a restyle leave the drawn nodes and the camera where they are, and a new node is placed next to the nodes it links to. Setting `nodes` or `edges` to other data lays the graph out again, as in the 2D view.
- **3D export**: `to_html()` and `save_html()` on a graph in the 3D view write a page that draws the Three.js scene with its layout, camera, axes and styling, to orbit, hover and select offline. A graph in the 2D view exports the Sigma page as before.
- **`3d` extra**: `anywidget-graph[3d]` is a marker extra; Three.js ships in the wheel (`ui/vendor/three.min.js`, licenses in `ui/vendor/three.LICENSES.txt`), so the 3D view needs no further Python packages and loads nothing from a CDN.
- **3D example**: `examples/demo_3d.py` shows a citation network in the 3D view.

### Changed

- **Schema properties from grafeo 0.6.2**: The schema panel lists each label's and edge type's property names; grafeo 0.6.2's `schema()` entries carry `properties` as `{name, types}`, which `GrafeoBackend.fetch_schema` reduces to the names.
- **Front end in TypeScript**: The modules in `ui/` are TypeScript, bundled by esbuild into `ui/dist/` (`npm run build`), and CI type-checks them with `tsc` and runs the JavaScript tests in a `frontend` job. Running the JavaScript checks locally needs Node 22.18 or later.

### Fixed

- **The HTML export draws what the widget draws**: a `to_html()` page draws parallel edges and numeric ids, applies the default `spring` layout, `type_colors` and degree-based sizes, and skips an edge to a node that is not in the data. Parallel edges or such an edge left the page blank.
- **An edge's own `color` wins**: an edge with a `color` keeps it when `edge_color_field` is set, as the per-item style rule says; the field mapping replaced it.
- **Large numeric styling fields render**: `color_field`, `size_field` and the edge fields compute their range over any number of values; a few hundred thousand values stopped the render with a `RangeError`.

### Dependencies

- **grafeo 0.6.2** (requires `>=0.6.2,<0.7`): The `grafeo` extra needs grafeo 0.6.2 (it was `>=0.6.0` with no upper bound), and the WASM mode loads `@grafeo-db/wasm` 0.6.2 (`GRAFEO_WASM_VERSION` in `ui/grafeo-embed.ts`).
- **Locked versions refreshed**: ty 0.0.100, pandas 3.1.1, ruff 0.17.4, prek 0.5.10, websockets 17.4 and python-dateutil 4.0.0, among others. Front-end build tools: esbuild 0.28.2, TypeScript 7.0.2, three 0.186.1 and `@types/three` 0.186.0.

## [0.5.2] - 2026-10-28

### Features

- **`max_query_nodes`**: a cap on what a query draws, off by default (`None`). Set, a query result with more nodes is cut to its best-connected nodes (the most edges within the result, ties in result order) with the edges between them, and `query_note` says how many the query returned. It applies in every mode: the Python-side backends and the browser-side grafeo-server, WASM and Neo4j clients. `max_nodes` stays what it was, the limit for node expansion

### Improvements

- CI pins astral-sh/setup-uv to the v10.3.3 release commit (was the v10.3.0 tag), as anywidget-vector does

### Tests

- Node and Python tests for the cut: off by default, the best-connected nodes kept with their edges, the note

## [0.5.1] - 2026-10-28

### Features

- **Per-item style**: a node can carry `opacity`, `ring`, `ring_width`, `badge`, `badge_color` and `dash` (a dashed outline), an edge `opacity`, `width`, `dash` and `color`; each is optional and wins over the field mappings. Changing them on the same items restyles in place, without a new layout. Opacity mixes the colour towards the canvas, as the selection's dimming does, so it reads the same on a light and a dark canvas; rings, badges and dashes are drawn over the canvas (a dashed edge still answers to hover and click)
- **Visibility levels**: `levels` (each level's id, label and the host's count), `level_field` (default `level`), `current_level` and `filtered_style` (`"dim"` or `"hide"` for the level just below). Nodes below the current level are hidden, edges to them too; nodes without a level always show, so levels can apply to one lane. Chips over the canvas show each level's count and switch the level; switching moves nothing
- **`query_note`**: what a finished query tells besides its result, shown under the toolbar in a quieter style than an error. A result without nodes or edges (a write, nothing matched, rows of plain values) now keeps the drawing, and the note says why, in every mode; the cut at `max_nodes` is a note too (it was in `query_error`)
- **Driver extras**: `anywidget-graph[neo4j]` and `anywidget-graph[arango]` install the drivers the Python-side Neo4j and ArangoDB backends need

### Bug Fixes

- **`dark_mode` is kept, and the page's theme is followed until then**: the widget set `dark_mode` to the page's theme when it rendered, so `Graph(dark_mode=False)` on a dark page showed dark; and its own first write counted as a manual switch, so it followed the page once and then stopped. Now `dark_mode` left out (the new default, `None`) follows every change of the page's light or dark theme and reports it in `dark_mode`; `dark_mode` given to the constructor or assigned from Python (before or after display, also to the value it has) or switched in the settings is a choice (`_theme_explicit`) the page no longer changes. One widget shown twice, or a cell run again, follows the page in every view. The nearest `data-theme="dark"` or `"light"` on an ancestor (a host's pane) decides first. The same contract as anywidget-archimate and anywidget-vector
- **Each widget keeps its own connection**: the grafeo-server URL and credentials, the Neo4j driver and the WASM database were one per page, so a second widget connecting elsewhere took over the first one's connection. They are now kept per widget (shared by every view of it); the WASM engine is still loaded once per page, under the key anywidget-vector uses, so both widgets on one page share it
- **The Python-side Neo4j, ArangoDB and Ladybug backends ran no query from the widget**: the widget passes the query language and their `execute` did not take it, so every query failed with a TypeError. They take it now (each runs its one language). The Neo4j backend's schema queries quote labels and types, so a name with a backtick cannot change the query
- **`connection_uri` in server mode**: server mode reads `grafeo_server_url`; an http(s) `connection_uri` given instead (and no `grafeo_server_url`) now names the server rather than being ignored
- **Nodes are no longer cut at the border or hidden under the controls**: without lanes the camera frames the nodes with room for the largest node at every edge (a node sized by `size_field` stuck out past the padding) and for the zoom and selection controls on the right
- **Pinned nodes show their ring**: the amber ring was set as a node border, which the renderer does not draw; it is drawn over the canvas now
- **The filter panel pages a large schema**: a section shows its first 50 types and a "Show N more" button for the rest
- **`max_nodes` keeps the neighbours that connect**: when an expansion passes `max_nodes`, the room left goes to the new nodes with the most links to the drawn graph, not to whichever came first
- **Clicks and hovers report the item's fields and how it is drawn** (`label`, `x`, `y`, `size`, `color`), not the widget's internal attributes

### Improvements

- **The front end is bundled by esbuild**: the widget loads `ui/dist/widget.js`, built from the modules in `ui/` by `scripts/vendor/build-esm.mjs` (`npm run build:esm`), instead of the modules joined as text with their imports stripped and their functions renamed. Module imports resolve as in any bundle, the output is readable for stack traces, and CI fails when the bundle is stale
- The HTML export template lives in `ui/export.html` instead of a string in `widget.py`
- `ty check` is clean and runs in CI with the optional drivers installed
- **Dependencies**: anywidget 0.11 or newer (was 0.9.21), dev tools raised to their current releases (pytest 9.2, ruff 0.17.3, ty 0.0.94, prek 0.5.7, marimo 0.25.2) and the lockfile refreshed (`uv lock --upgrade`)

### Tests

- Node tests for the theme follower (a chosen theme stays through page flips; the page is followed on every change; a later `dark_mode` becomes a choice; two views with their own model proxies and a second copy of the module do not take the first view's update for a choice) and for theme detection from an ancestor's `data-theme`; Python tests for `_theme_explicit` from the constructor, from an assignment (also of the value it has) and not from `set_state`
- The grafeo-server client against a fake `fetch` answering grafeo-server's endpoints with pinned responses (health, schema, query, paths, tagged values, an error, two widgets with two servers); per-widget WASM databases; the notes; level, colour and dash rules; the frame with room for the controls; filter paging; the cut at `max_nodes`; every backend taking the language; the Neo4j schema quoting
- Browser tests (`tests/e2e`, Playwright and Chromium, their own CI job): the widget mounted through a plain model with no network, hostile values as text in the tooltip and the properties panel, no listener left after destroy and redraw, the theme following the page in two views and kept when chosen, level chips, the server-mode query box (connect on the first query, a note for a write, an error), a narrow pane's toolbar, per-item marks, and an HTML export that runs no markup from the data

## [0.5.0] - 2026-10-28

Grafeo 0.6 release: the Grafeo backends move to grafeo 0.6 (embedded, grafeo-server and WASM). Stay on 0.4.x for grafeo 0.5.

### Breaking

- **grafeo 0.6**: the `grafeo` extra requires `grafeo~=0.6.0` (was `>=0.5.44,<0.7`), and WASM mode loads `@grafeo-db/wasm@0.6.0` (was 0.5.44) from jsDelivr. grafeo 0.6 changes behavior you see in the query box: a GQL number with a point (`1.50`) is an exact decimal, integer overflow and division by zero fail the query, a `WHERE` right after `INSERT`, `CREATE`, `MERGE` or `DELETE` is an error, and GQL sorts nulls last in both directions (see grafeo's [Upgrading to 0.6](https://grafeo.dev/upgrading/0.6/))
- **Embedded databases migrate on first open**: grafeo 0.6 stores every database as one file in a new format. The first read-write open of a 0.5.x database (`grafeo.GrafeoDB(path)`) migrates it and keeps the old file as `<path>.pre-0.6`; 0.5.x cannot open the migrated file, so stop every 0.5.x process that uses it first and keep the copy as the way back. Opening a directory that is not a 0.5.x database (an empty one included) fails: pass a file path. See "Upgrading embedded databases from grafeo 0.5" in the README

### Bug Fixes

- **Security: data shows as text, never as markup**: the properties panel, the hover tooltip and the filter panel's property names put node and edge values (ids, labels, types, endpoints, property keys and values) into `innerHTML`, so a value such as `<img src=x onerror=...>` ran script in the page when the element was selected or hovered. They now build their rows from elements and text, so such a value shows literally. The Python-side backend name in the settings status is set as text too
- **Security: the HTML export keeps data inside its script**: `to_html()` / `save_html()` wrote the graph JSON into a `<script>` element as is, so a value containing `</script>` ended it and the markup after it ran when the page was opened; its tooltips also put keys and values into `innerHTML`, and `title` went into `<title>` unescaped. `<`, `>` and `&` in the embedded JSON are now escaped (the data reads back the same), tooltips are built from text, and the title is HTML-escaped
- **Re-rendering a widget no longer stacks listeners**: a view registered its model listeners, the page theme observer and the colour scheme listener and never removed them, so every re-render of the same widget (re-running a cell, a host remounting the front end) left one more set behind, each redrawing on every change. Destroying a view now removes all of them and stops its frame loop and queued redraws
- **A slower earlier query no longer replaces a newer one**: in the browser-side modes (Neo4j, grafeo-server, WASM) a query started with Enter or from the filter panel while another ran could finish first and then be overwritten by the older query's result; only the newest query's result is drawn now
- **Clicks and hovers carry the item's data**: `selected_node`, `hovered_node`, `selected_edge` and `hovered_edge` held only how the item is drawn (its display label, position, size and colour), so the properties panel showed an id and nothing else, `tooltip_fields` other than `label` and `id` never showed, and `on_node_click` / `on_edge_click` got no properties. They now hold the node's or edge's own fields (labels, properties) as well; the drawing fields keep their values
- **WASM mode survives a second copy of the widget on the page**: a notebook that reconnects to a restarted kernel (or a cell run again) can load the widget's module twice; each copy instantiated the engine again under the one glue module the browser shares, so the first copy's database read from the wrong memory and every statement failed (`TextDecoder: The encoded data was not valid`). The engine is now loaded once per page
- **The WASM demo loads its data once**: a demo widget drawn again (a second view, a reconnect) loaded the movie graph into the same database a second time, doubling every node and edge
- **Query errors show next to the query box**: a failed query's message only appeared inside the settings panel, so with the panel closed a bad query looked like nothing happened. It now also shows under the toolbar, across the widget's width (with the engine's column marker lined up), until the next query or until dismissed. A query whose rows hold no node, edge or path (`RETURN n.name`) says there is nothing to draw instead of silently emptying the view
- **The query box works without pressing Connect**: in the browser-side modes (grafeo-server, WASM, Neo4j) every query failed with "Not connected" until Connect was pressed in the settings panel. The first query now connects with the configured settings (`grafeo_server_url`, the Neo4j URI and credentials, or the WASM engine); a failed connection says why under the toolbar
- **The toolbar fits a narrow widget**: in a host's narrow pane the query box kept its natural width and pushed the filter box and the settings and properties buttons out of sight. The toolbar now follows the widget's own width rather than the window's: below 600 px the query box shrinks, the filter box narrows (and widens while in use), and the node count and timing move to the results bar only
- **Readable hover labels on a dark canvas**: a hovered node's label sat on sigma's white card in the light label colour of the dark theme; the card now takes the canvas colour with a faint outline. The tooltip stays inside the canvas (it was clipped at the bottom and right edges) by moving to the other side of the pointer
- **HTML export reads like the widget**: the page used the `background` default (`#fafafa`) with the dark mode's light labels, so a default export showed pale grey labels on near white. It now uses the widget's canvas colour for the mode (or the host `theme`, or a `background` set on the graph) with labels that contrast with it, draws hover labels on a card of that colour, and shows the tooltip next to the hovered node rather than where the pointer last crossed empty canvas. Colours and sizes written into the page's CSS must be plain CSS values
- **Decimal properties reach the widget**: grafeo 0.6 returns GQL numbers with a point as exact decimals (`decimal.Decimal` in Python, `{"$decimal": "1.50"}` from WASM and grafeo-server). The widget model syncs as JSON, so a node or edge with such a property broke the embedded backend's sync and `to_json()`, and showed as an object in WASM mode. Decimals now become numbers in all three modes, so `size_field`, `color_field`, `edge_size_field` and `edge_color_field` use them
- **Dates and times in embedded mode**: `datetime.date`, `datetime.time` and `datetime.datetime` property values (which Python's JSON cannot write) become their ISO text; grafeo-server's tagged values (`{"$date": ...}`, `$time`, `$datetime`, `$duration`) become their text too, and in WASM mode integers past 2^53 become their text and vectors plain lists

### Improvements

- **Paths and literals carry their entities**: grafeo 0.6 returns paths with their nodes and edges, and nodes and edges inside list and map literals (`[n, 1]`, `{k: n}`) and from `startNode(r)` / `endNode(r)`; all of these draw without extra lookups. Paths with bare ids (grafeo 0.5) are still resolved
- **Dependencies**: sigma 3.0.3 in the bundled graph libraries (was 3.0.0), neo4j-driver 5.28.3 (was 5.28.0), the lockfile refreshed (`uv lock --upgrade`), and CI on actions/checkout v7, astral-sh/setup-uv v10.3.0, actions/setup-node v7, actions/upload-artifact v7 and actions/download-artifact v8
- **SQL/PGQ in the language list**: the settings panel offers SQL/PGQ for Grafeo (embedded, server and WASM all run it)
- **Packaging**: a locally built sdist holds only the project's own files
- **Docs**: the Neo4j (browser-side) section says where the credentials end up (the browser, and a notebook saved with widget state) and how to keep them in the kernel

### Tests

- The engine contract tests follow grafeo 0.6: paths with entities (GQL and Cypher), entities in list and map literals, `startNode` / `endNode`, numbers with a point, null properties, null ordering in GQL and Cypher, and a `WHERE` after a write as an error; widget tests for decimals, dates and nulls end to end, and the Node tests for 0.6 paths, `$decimal` values in node properties and edge weights, and the other tagged values
- Node tests (`tests/js/panels.test.mjs`, a small fake DOM) that render a node, an edge and a filter item with markup in every value and check that no value reaches `innerHTML` and each shows literally
- `test_number_with_a_point` requires grafeo 0.6.0's exact decimal (`Decimal("1.50")`); the beta returned a float
- Python tests that export a graph with markup in its values and check the page has one script element, no injected tags, an escaped title and the data intact; Node tests for the model view (defaults for settings a host leaves out, and `offAll()` leaving no listener behind)
- Node tests for the WASM client with a fake engine: two copies of the module share one loaded engine, the same statements load into a database once, and rows with nothing to draw say so; Python tests that the export's background and label colours follow the mode, an explicit `background` and the host `theme`, and that a colour or size that is not a plain CSS value is dropped
- pytest runs every `tests/js/*.test.mjs` file, so a new Node test file cannot be left out

## [0.4.6] - 2026-10-20

### Bug Fixes

- **Dimmed items read the same on a light and a dark canvas**: a selection dims the other nodes and edges by mixing their colour towards the canvas colour (opaque) instead of making it translucent. Sigma's blending does not treat a colour's alpha as transparency, so the old translucent dimming barely dimmed on a dark canvas and all but vanished on a light one

## [0.4.5] - 2026-10-20

### Features

- **Arrows**: `edge_arrows=True` draws every edge as an arrow from source to target (also in `to_html()`)
- **Self-loops**: an edge from a node to itself is drawn as a loop over the node's edge, nested when a node has several, with its label (`show_edge_labels`) and an arrowhead (`edge_arrows`); sigma drew such edges as nothing
- **Neighbour highlight**: with `highlight_neighbors=True` a selected node keeps its neighbours and their edges lit; everything else dims and loses its labels
- **`preset` layout**: `layout="preset"` keeps the positions the nodes bring (`x`, `y`), also after trying another layout from the toolbar, which then offers Preset to go back

### Bug Fixes

- **Settings follow the model**: `show_edge_labels` and the new `edge_arrows` and `highlight_neighbors` apply when they change after the widget is drawn
- **`to_html()` and `save_html()` need no CDN**: the exported page carries the bundled graph libraries itself instead of loading graphology and sigma from esm.sh, so it opens offline and behind a network filter

## [0.4.4] - 2026-10-19

### Bug Fixes

- **The widget loads without a CDN**: graphology, sigma, graphology-layout, graphology-layout-forceatlas2 and d3-force are bundled with the widget (`ui/vendor/graph-libs.min.js`, built from pinned npm versions by `scripts/vendor`, licenses in `ui/vendor/graph-libs.LICENSES.txt`) instead of loaded from esm.sh on every render. A page that could not reach esm.sh or cdn.jsdelivr.net (offline, a network filter, a blocker, a CDN outage) showed "Failed to fetch dynamically imported module" instead of the graph
- **neo4j-driver loads when a Neo4j connection is made**: it was imported from cdn.jsdelivr.net with the widget, so every host needed the CDN even without Neo4j. The Neo4j backend and the Grafeo WASM backend are now the only parts that load code from the network, and only when they connect

## [0.4.3] - 2026-10-12

### Improvements

- **Python 3.15**: supported, and tested in CI on 3.12 to 3.15. marimo, which the widget does not import, installs on 3.12 to 3.14 only for now: its dependency loro has no 3.15 wheels yet (the widget works in marimo as soon as marimo installs on 3.15)
- **marimo moved to the `examples` extra**: the widget does not import marimo, so it is no longer a dependency; `pip install anywidget-graph[examples]` adds marimo to run the apps in `examples/`

## [0.4.2] - 2026-10-09

### Features

All opt-in per lane: a lane without these options is laid out exactly as in 0.4.1.

- **Force layout for a lane**: `layout: "force"` lays the lane out with forces inside its band (repulsion, collision, edges as springs, a pull towards the height of its partners in the lanes to its left), so a dense graph spreads over its lane instead of shrinking into a core; nodes never leave their lane, a crowded lane draws its nodes smaller, and the layout is deterministic. Appended nodes settle from where they land while older nodes stay put
- **Rows in a lane**: `rows: {"field": ..., "order": [...]}` splits a lane into rows top to bottom by a node field (sized by node count, with a minimum; other values go to an extra row at the bottom), with each row's name (with room of its own, no node under it) and a faint separator
- **Lay a lane out again on a big batch**: `relayout: <share>` lays the lane out again when one batch removes or adds more than that share of its nodes (a re-sample); its nodes glide to their new places
- **Colours per type**: `type_colors` (`{"nodes": {"<type>": "#hex"}, "edges": {"<type>": "#hex"}}`) colours the items of a type and their legend swatches, so the legend matches the drawing; an item's own `color` still wins
- **Labels for a lane's largest nodes**: `labels: {"count": n}` shows the labels of a lane's n largest nodes at the default zoom, and no others in that lane (hover or select a node to see its label). A label may cover smaller nodes on a soft backing, never a node as large, a labelled node or another label; it goes on the left of its node at the lane's right edge (never over a row's name), and a long name is shortened with an ellipsis
- **Defaults for hosts without Python**: a setting an app's own model leaves out reads as the widget's default (as a fresh Python `Graph()` has it), so for example labels show without the host sending `show_labels`
- `_features` adds `force_layout`, `lane_rows`, `relayout`, `type_colors` and `lane_labels`

### Documentation

- README: "Embedding in an app": the widget stays generic and the host decides looks, samples and lane layouts (all opt-in); the model contract for an app that mounts the front end without Python

### Bug Fixes

- Fixed the zoom controls covering the caption of an action lane at the right edge on a narrow canvas: when the rightmost lane is an action lane, the framing leaves room for the controls
- Fixed the empty canvas mapping lanes with the y axis pointing down while sigma points it up (nothing visible depended on it before rows)

## [0.4.1] - 2026-10-09

### Features

- **Remove in a batch**: `Graph.remove(nodes, edges)` (or `remove` in the `append_batch` a host sets) takes nodes (with every edge touching them) and edges out of the drawing; they fade out and nothing is laid out again. One batch can remove and add (a re-sample): an item removed and sent again stays where it is, with its new properties
- **Totals from the host**: `totals` (`{"nodes": {"<type>": n}, "edges": {"<type>": n}}`) shows "shown / total" in the count badge and the schema panel, for a host that sends a sample of a larger graph; a type the sample lacks shows as 0
- **Edges into an action lane**: an edge whose end is an action lane's id draws as a curve into its button, like the cross-lane curves (draws in, can be removed, lights up with its node, hides with it)
- **Lane icons**: an action lane shows the host's `icon` (SVG markup, where `currentColor` takes the accent, or an image URL); `glyph` colours still draw stacked bars, and without either a neutral "open" icon shows (it used to be stacked bars, a model icon)
- `_features` adds `lane_icons`, `action_edges`, `remove` and `totals`

### Improvements

- **Appended items stay**: `append()` also merges its items into `nodes` and `edges`, so `to_json()`, `to_html()` and a widget shown again include them; the widget sees the lists match what it draws and does not lay out again. Changing `lanes` or a style keeps appended items (it used to drop them); setting `nodes` or `edges` to other data still replaces everything drawn
- **The model holds what is drawn**: a host that sets `append_batch` itself (without `Graph.append`) gets the merged lists written back into `nodes` and `edges`, so the node count, the results table, the schema panel and the host see appended items too
- **Search across lanes**: a search also shows a match's partners in the other lanes, with the curves between them
- **Lane margins**: nodes keep a margin (6% per side) from their lane's edges, so none sits right under the lane title or on the border; laid-out, column and appended nodes alike
- **Lane colours from the widget**: the lane overlay (titles, buttons, curves) takes the widget's light or dark colours for a key the host theme leaves out (it fell back to fixed colours)
- **One redraw per change**: lanes, nodes, edges and style changes that arrive together are drawn once (a host that sets `lanes`, `nodes` and `edges` one after another got three layouts)
- **Dependencies**: the `dev` extra and group require `pytest>=9.1`, `ruff>=0.16` and `prek>=0.5`; the `pandas` extra requires `pandas>=3`, `cosmosdb` requires `gremlinpython>=3.8`

### Bug Fixes

- Fixed `append()` without lanes moving the drawn graph: new nodes now go next to their neighbours inside the area already drawn, so the camera keeps its scale (they were placed on a fixed 1000-unit square, which could make sigma rescale)
- Fixed cross-lane curves still drawn to a node hidden by a filter or a search
- Fixed `theme` keeping old colours when a key is left out or the theme is cleared, and a `dark_mode` change resetting the label colour the theme sets
- Fixed a click on an action lane's glyph going unreported in a widget shown twice (or shown again): `lane_action.seq` now counts on from the model's value instead of from 1 in every view
- Fixed the Delete key dropping appended items it did not delete
- Fixed `pulse_nodes` set before the widget renders being ignored
- Fixed nodes appended (or redrawn) during an active search staying hidden even when they match it
- Fixed appended nodes and their labels landing on top of each other: ids that differ only at the end (`n1`, `n2`, ...) got nearly the same spot, and nodes next to the same neighbour could share one. Nodes of the same neighbours now stack as rows at its height, one label line apart (then in the next column), clear of the labels already drawn, and their labels show at the default zoom (sigma's label grid dropped all but two of a stack)
- Fixed lane titles sitting at the top edge of an empty canvas, and the lanes jumping when the first node arrived (for example at the start of a live append): an empty canvas is now framed with sigma's stage padding, like a canvas with nodes

## [0.4.0] - 2026-10-09

### Features

- **Linked lanes**: `lanes` shows several graphs side by side in one canvas, each with its own layout and title; edges between lanes (or marked `cross`) are drawn as soft curves on an overlay and light up with hover or selection
- **Live append**: `append()` (or the `append_batch` state a host sets) adds nodes and edges without a re-layout; existing nodes keep their positions, new ones fade in and edges draw in, staggered by `append_stagger_ms` and kept under 1.5 s per batch (`append_animation="none"` turns it off)
- **Lane widths, column lanes and action lanes**: a lane can be narrower or wider (`width`), stack its nodes in a column (`arrange: "column"`), or hold a clickable glyph instead of nodes (`action`, `glyph`, `caption`) that reports clicks in `lane_action`; the camera frames every lane and the lanes stretch to the canvas's shape
- **Pulse**: `pulse_nodes` gives the listed nodes a soft pulse
- **Host theme**: `theme` sets the background, panels, text, borders and accent from the host page
- **Feature detection**: the widget sets `_features` when it renders
- **Fill the host**: `fill=True` makes the widget take its host element's size (100% wide and high) and follow its resizes; `width` and `height` are then ignored

### Improvements

- **Grafeo 0.5.44**: the `grafeo` extra now requires `grafeo>=0.5.44,<0.7`, ready for the 0.6.0 release
- **Browser engine 0.5.44**: WASM mode loads `@grafeo-db/wasm@0.5.44` (was 0.5.0) from jsDelivr; the version is set in one place (`GRAFEO_WASM_VERSION` in `ui/grafeo-embed.js`)
- **Paths and lists render**: results with `RETURN p`, `collect(n)`, variable-length relationships or `nodes(p)` / `relationships(p)` now show their nodes and edges in all three Grafeo modes; nodes that are only referenced by a path or an edge are looked up
- **Shared Grafeo result conversion** for the server and WASM modes (`ui/grafeo-result.js`)
- Schema panel shows counts in Grafeo server and WASM modes
- Grafeo server errors show the server's `detail` message instead of raw JSON
- Unknown query languages in embedded mode (for example AQL) report Grafeo's error instead of a GQL syntax error
- The ESM bundler renames every backend function automatically and no longer touches method calls with the same name
- Weekly CI job runs the suite against the newest grafeo on PyPI, pre-releases included; the CI Python matrix now really runs 3.13 and 3.14

### Bug Fixes

- Fixed WASM mode: `@grafeo-db/wasm` is built for bundlers since 0.5.x and has no init function, so the esm.sh import failed; the binary is now instantiated directly (0.5.0 also panicked on every query in the browser)
- Fixed Grafeo server and WASM results rendering nothing: nodes and edges were matched on `labels` / `type` / `start` instead of Grafeo's `_labels` / `_type` / `_source` / `_target`
- Fixed Grafeo server schema request (`/databases/{name}/schema` does not exist, now `GET /db/{name}/schema`)
- Fixed Grafeo schema parsing in WASM mode and in `GrafeoBackend.fetch_schema()` (labels are `{name, count}` objects)
- Fixed a node property called `id` (or an edge property called `source` / `target`) replacing the engine identity, which left edges pointing at missing nodes and blanked the widget (the demo data has such properties)
- Fixed duplicate edges from undirected matches in embedded mode
- Fixed neighbor expansion on Grafeo: integer ids were compared as strings (`id(n) = "42"`) and never matched; node ids are now escaped in generated queries, and SPARQL / GraphQL sessions expand with Cypher
- Fixed the widget going blank when an edge's endpoint is missing or a node id repeats (Graphology throws), for example when new results replace the demo data
- Demo mode loads its statements one at a time and refreshes the schema panel afterwards
- Fixed `Sigma: Container has no width` when the widget is mounted in a hidden or not yet sized container (a closed panel, a tab); it now renders once the container has a size

## [0.3.1] - 2026-03-16

### New Features

- **Lasso selection**: Freeform lasso tool for selecting nodes by drawing around them

### Bug Fixes

- Fixed missing ICONS import causing zoom and lasso buttons to fail
- Fixed `lassoSvg` referenced before declaration, crashing widget on load

## [0.3.0] - 2026-03-16

### New Features

- **Automatic dark mode**: Detects host theme (marimo `class="dark"`, `data-theme`, `prefers-color-scheme`) and syncs automatically via MutationObserver

### Improvements

- Increased node spread in spring layout: stronger charge repulsion, larger link distance and collision radius for clearer hub-spoke separation
- Spring layout renamed to "Default" in the layout dropdown
- Updated color palette: blue accent and slate-based neutrals, replacing the previous indigo tint
- Theme toggle auto-hidden when running inside a themed host (e.g. marimo)
- Dark mode label colors update dynamically with theme changes

## [0.2.10] - 2026-03-15

### New Features

- **d3-force spring layout**: New default layout using d3-force with charge, link-distance and collision forces; produces clean hub-spoke rings for hierarchical data
- **Degree-based node sizing**: Nodes auto-sized by connection count when no explicit `size_field` is set; hub nodes appear larger, pushing neighbors into natural rings
- **Filter-aware layouts**: Switching layout or clicking refresh re-runs the layout using only visible nodes, respecting type filters and search state

### Improvements

- Spring layout is the new default
- Force layout uses `linLogMode` for better community separation
- Cluster layout filters out hidden node types before packing
- Filter panel refresh button triggers a layout refresh

## [0.2.9] - 2026-03-15

### New Features

- **Filter panel**: Schema sidebar transformed into a filter panel with per-type checkboxes, counts, color pickers and "all / none" toggle links for both node and edge types
- **Type-based node coloring**: Nodes automatically colored by their type (first label), matching the filter panel swatches
- **Color pickers**: Click any type's color swatch in the filter panel to change it; graph updates in real-time
- **Level-of-detail labels**: Labels auto-hide on small or zoomed-out nodes; thresholds scale with graph size
- **Circle-packing cluster layout**: Deterministic circle packing with radius proportional to `sqrt(nodeCount)` and mini-force within each cluster for organic internal structure
- **Edge interaction**: Edges are now clickable with type shown in the properties panel

### Bug Fixes

- Fixed widget height growing on scroll; wrapper now locked to fixed height
- Fixed search filtering: now shows matching nodes plus first-degree neighbors and connecting edges, hides everything else
- Fixed parallel edge crash by using Graphology multi-graph mode
- Fixed graph disappearing when side panels open by refreshing renderer on resize
- Fixed dark mode label color: adapts to current theme

### Improvements

- Zoom controls reordered: fit, zoom-in, zoom-out at top; layout and mode at bottom
- Edge type shown in properties panel on click
- Internal attributes (`nodeType`, `edgeType`) hidden from properties panel

## [0.2.8] - 2026-03-14

### New Features

- **Language-aware query dispatch**: GrafeoBackend routes queries to language-specific methods (`execute_cypher`, `execute_gremlin`, etc.) with fallback to generic `execute()`
- **Results drawer**: Bottom drawer with tabbed nodes/edges tables, pagination and query timing
- **Grafeo native dict support**: Detection and conversion of Grafeo's internal `_id`/`_labels`/`_source`/`_target`/`_type` dict format so native query results render correctly

### Improvements

- Added playground link at grafeo.ai to README

## [0.2.7] - 2026-03-04

### Bug Fixes

- Fixed lasso/box selection behavior

### Improvements

- Quality-of-life improvements to search and toolbar

## [0.2.6] - 2026-03-02

### New Features

- **Browser-side backends**: Added Grafeo server (HTTP), Grafeo WASM (browser-embedded) and Neo4j browser-side driver support
- **Settings panel**: Full connection UI with backend selector, connection mode, language picker and connect/disconnect
- **CosmosDB backend**: Added Azure CosmosDB Gremlin backend
- **Demo mode**: WASM-based demo with pre-populated dataset
- **Schema browser**: Sidebar with node labels and relationship types; click to query
- **Properties panel**: Right sidebar showing selected node/edge details
- **Zoom and pan controls**: Zoom in/out/fit buttons, box select mode, click select mode

### Improvements

- Updated docs, tests and dependencies
- HTML export template fix
- Zoom controls added to graph container

## [0.2.5] - 2026-02-12

### New Features

- **Major UI overhaul**: Modular component architecture with toolbar, schema panel, settings, properties and results drawer
- **Multiple backends**: Grafeo, Neo4j, LadybugDB, ArangoDB and CosmosDB support
- **Test suite**: Comprehensive test coverage with 55+ tests
- **Node interaction**: Click, drag, pin, double-click expand, delete and multi-select
- **Force layout**: ForceAtlas2 with dynamic parameters scaling by graph size
- **Keyboard shortcuts**: F to fit, Escape to deselect, Delete to remove selected

### Improvements

- Consistent code formatting with ruff

## [0.2.4] - 2026-02-09

### Bug Fixes

- Fixed ESM bundling issue in UI init

## [0.2.3] - 2026-02-07

### Bug Fixes

- Fixed rendering issue in graph container
- Updated dependencies

## [0.2.2] - 2026-02-07

### Improvements

- Added Apache 2.0 license
- ESM bundle aggregation for widget JS

## [0.2.1] - 2026-02-03

### Improvements

- Updated README with usage examples
- Code formatting pass

## [0.1.0] - 2026-02-02

- Initial release of anywidget-graph

---

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
