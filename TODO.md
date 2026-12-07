# TODO


## General

### Tools

* [ ] Templates for directory pages + script to update pages based on current hierarchy
* [ ] Update existing node pages to a provided template

### Additions

* [ ] Graph legend
* [ ] Tutorial links (While loop, ...)
* [ ] Shortcuts: Add touchpad shortcuts for macOS
* [ ] Entry points for Python API documentation on AdobeDocs
* [ ] Examples in 'Documentation pop-up' page
* [ ] Technical issues > Application does not start: Manually install VC Redist on Windows
* [ ] Glossary:
  * [ ] HDR
  * [ ] Metalness / Metallic
  * [ ] HDR
  * [ ] Specular
  * [ ] Height map
  * [ ] Opacity
  * [ ] Frustum
  * [ ] Tangent space
  * [ ] Seed / Random seed
  * [ ] FX-Map
  * [ ] Pixel processor
  * [ ] Preset
  * [ ] Rasterization
* [ ] Update AGENTS.md and skills to manage:
  * [ ] Images: centering, zooming
  * [ ] Tables: auto/fixed layout, text alignment
* [ ] DESIGNER-12465: `Refine level` parameter is inert when Height map is absent or flat
* [ ] DESIGNER-12652: Point users to performance troubleshooting guide for OpenGL renderer
* [ ] DESIGNER-11866: Tonemapping functions
* [ ] DESIGNER-10655: Add examples + references to sample projects for Pixel processor and FX-Maps

### Changes

* [ ] Restructure [Working with splines](help/learning-tutorials/workflows/working-with-path-and-splines/working-with-path-and-spline-tools.md) to prioritize splines
* [ ] Update `values-in-compositing-graphs` page to account for new constant value nodes (and remove mention of the yellow outline)
* [X] Update node connectors visuals in [inheritance-in-substance-compositing-graphs.md](/help/compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)
* [ ] Decide whether to repeat the navigation pin gif on both [navigation-pin.md](help/interface/the-graph-view/graph-items/navigation-pin/navigation-pin.md) and [the-graph-view.md](help/interface/the-graph-view/the-graph-view.md) pages or display it on only one of them.
  * [ ] Once this is done, remove the [old gif](help/interface/the-graph-view/graph-items/navigation-pin/navigation-pin.resources/graph-pin_jumping.gif) from the Pin page.
* [ ] Update the [3d-scene-resource.md ](help\resources\3d-scene-resource\3d-scene-resource.md) page (old gifs, scenes called meshes, obsolete info on the UDIM state of the scene)
* [ ] Update the [working-with-sdf-functions.md](help\learning-tutorials\workflows\working-with-sdf-functions.md) page at the 'The 'P' input' section, where the GIF has changed and the description needs to be updated accordingly
* [ ] In the node reference pages, refresh panel visuals (not nodes), they are not mechanically obsolete but look very outdated (especially Gradient and Levels for example)

### Fixes

* [ ] Fix size of icons in [overview.md](help/getting-started/overview/overview.md)
* [ ] Fix broken image in `BnW spots 2` page
* [ ] Fix link for 1st example image in node pages (E.g. new noises)
* [X] Confirm if empty column is supposed to be there at the end of [manage-parameters.md](help/compositing-graphs/manage-parameters/manage-parameters.md)

### Investigate

* [ ] Before/after component


## Version 16.1

### Graph redesign

* [X] Compositing graphs
  * [X] Atomic nodes
  * [ ] Related pages
* [ ] Function graphs:
  * [ ] Atomic nodes
  * [ ] Category colors
* [ ] FX-Maps
* [X] Graph view visuals
* [X] Graph items
* [X] Node finder

### Learning hub (`learning` branch)

- [X] Understand what blocks downloading SBS files (Asked [here](https://adobe-3di.slack.com/archives/CMF1JGMLY/p1790005804708379))
- [X] Understand how we can live-test pages without being public-facing or included in ToC:
  - Page: Add `hold: true` to the front matter
  - ToC: Add `{hide-from-toc}` tag on ToC items
- [X] Explore filtering options for list of samples: Microsite? ([Example](https://experienceleague.adobe.com/en/tools/campaign-error-codes))
  - Evaluate having an in-app Library 
- [ ] Automate building sample item
  - [ ] Ingest metadata from file (JSON, YAML, ...) --> Use SBS info (use graph attributes + metadata if present)
  - [ ] Populate min version from SBS version
    - [ ] Set up and query reference for SBS version per Designer version
  - [X] Inline thumbnail (click to enlarge)
  - [X] `Beginner-friendly` marker
- [ ] Provide sample authors with SBS validation tool
- [X] Mention downloadable SBS files from 3D assets (with active subscription)

#### Additions

* [X] Landing page

Microsite for glossary?

### Import `.ai` files

* [X] Add `.ai` resource page
* [X] Add `.psd` resource page
* [X] Update `bitmap-resource` page
* [X] Update `vector-graphics` page
* [X] Update `resources` page

### MaterialX export

* [X] Add `export-materialx` page
* [X] Update `exporting-bitmaps` page
* [X] Update `glossary` page
* [X] Detail the handling of color spaces

### Others

* [X] Update `bitmap` atomic node page to include new parameters
* [X] Update `frame` page with new modifier to ignore frames in marquee selection
* [X] Add links to new content in `version-16-1` page
* [X] New option in Preferences for random frame color
* [ ] Update `vector-editing-tools` page visuals with new interaction visualizations
* [X] Rename 'GPU Pathtracer' to 'GPU path tracer'
