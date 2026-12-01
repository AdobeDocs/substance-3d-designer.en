---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/interface/the-library.html"
breadcrumb-title: ""
description: Use the Library in Substance 3D Designer to access and manage node presets, materials, and custom content.
helpx_creative_field: ""
helpx_description: Designer > Interface > Library
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Library
user-guide-description: ""
user-guide-title: ""
---

# The Library

This page presents the **Library** panel of Substance 3D Designer, its layout as well as the tools it offers for searching and filtering content.

![Library](the-library.resources/library-main.png "Library"){width="80%" zoomable="yes" align="center"}

## Overview

The **Library** panel is a split-view *resource manager*, where you can find and gather all your *assets* you need to work with in your graph.

It monitors *folders* on your hard drive or over a network which are added to the list of [Library watched paths](https://docs.substance3d.com/display/SDDOC/Project+Settings#ProjectSettings-proj-libraryLibrary) in the [Project Settings](../../interface/preferences-window/project-settings/project-settings.md). Any changes happening in those folders – addition, removal and update of content – are *carried over* to the **Library**.

>[!WARNING]
>
> **About custom content**
> 
> While your custom resources will be added to the **Library**, it might not be visible because of the filtering rules set for the existing categories. We recommend creating your own filters organised in folders, to ensure your content can be reliably found while working on your projects.  
> See the [Managing custom content and filters](./managing-custom-content/managing-custom-content-and-filters.md) section of the documentation for more information.

The **Library** can monitor all assets which are supported [Resources](../../resources/resources.md):

* Graphs from [Substance Packages](../../before-you-start/overview/overview.md) (SBS) and [Substance Archives](../../before-you-start/overview/overview.md) (SBSAR)
* [Bitmap images](../../resources/bitmap-resource/bitmap-resource.md)
* [Vector images](../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md)
* [Function graphs](../../function-graphs/function-graphs.md)
* [AxF files](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md)
* [Fonts](../../resources/font-resource/font-resource.md)
* [3D scenes](../../resources/3d-scene-resource/3d-scene-resource.md)

The panel is split in 2 main parts :

* The  **Categories** section on the left
* The  **Content**  section on the right

## Categories

Located on the left of the **Library** panel, the **Categories** section contains all the assets *categories* (i.e. folders) and *filters*, as a tree view.  
You may click on any item in this tree view to display its content, along with the content of *all its child items*.

### The categories

Default categories and filters contain all the assets shipped with Designer. They cannot be edited or removed.  
The default categories include:

* Favorites: gathers all the assets you have flagged as 'Favorite'
* [Graph items](../../interface/the-graph-view/graph-items/graph-items.md): lists special objects for organising graphs
* [Atomic nodes](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md): lists atomic nodes for [Substance graphs](../../compositing-graphs/substance-compositing-graphs.md)
* [FX-Map nodes](../../function-graphs/fxmaps/fxmaps.md): includes nodes specific to graphs computed by [FX-Map](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md) nodes
* [Function nodes](../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/atomic-function-nodes.md): lists atomic nodes for [function graphs](../../function-graphs/function-graphs.md)
* [Texture generators](../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/texture-generators.md): contains nodes representing [Substance graphs](../../compositing-graphs/substance-compositing-graphs.md) that generate content autonomously
* [Filters](../../compositing-graphs/nodes-reference-for-com/node-library/filters/filters.md): contains nodes representing [Substance graphs](../../compositing-graphs/substance-compositing-graphs.md) that modify an input
* [Spline & paths tools](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-paths-tools.md): The catalogue of [Spline](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-tools.md) and [Paths](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/path-tools.md) nodes
* [SDF functions](../../function-graphs/nodes-reference-for-fun/function-node-library/function-node-library.md#sdf-functions): includes nodes for authoring 3D SDF functions, to be used with the [Shape splatter v2](../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md) and [3D viewer](../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/3d-viewer/3d-viewer.md) nodes
* [Functions](../../function-graphs/nodes-reference-for-fun/function-node-library/function-node-library.md): includes nodes representing [function graphs](../../function-graphs/the-function-graph/the-function-graph.md)
* [3D view](../3d-view/3d-view.md): offers content related to maps used for image-based lighting in a 3D scene – such as in the [3D View](../../interface/3d-view/3d-view.md), such as environment maps and nodes for authoring environment maps
* PBR materials: Premade materials that may be used as placeholders to test other nodes, 'recipes', or a custom workspace setup. For learning about authoring materials, we recommend taking a look at our dedicated [material samples](../../compositing-graphs/creating-compositing-gra/material-samples/material-samples.md).
* [Values](../../compositing-graphs/nodes-reference-for-com/node-library/values/constant.md): Nodes for generating simple values in Substance graphs.

## Content

The content of the **Library** is displayed as *labeled thumbnails*. These thumbnails will have a different aspect depending on the following factors:

* [Substance graphs](../../compositing-graphs/substance-compositing-graphs.md) in [SBS](../../before-you-start/overview/overview.md) and [SBSAR](../../before-you-start/overview/overview.md) files are represented by their *first output*, or by their *custom icon* if one was set by the graph's author
* [Bitmaps](../../resources/bitmap-resource/bitmap-resource.md) and [vector graphics (SVG)](../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md) are represented by a *miniature render* of the bitmap itself
* [3D scenes](../../resources/3d-scene-resource/3d-scene-resource.md), [Function graphs](../../function-graphs/the-function-graph/the-function-graph.md), [fonts](../../resources/font-resource/font-resource.md) and [AxF](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md) files are represented by *generic icons* for each type

>[!WARNING]
>
> **In case of thumbnails issues**
> 
> Our recommended troubleshooting step for any issues related to Library thumbnails (incorrect image, rendering stuck on the refresh icon, etc.) is to manually trigger a *thumbnails refresh*.  
> To do this, use the **Rebuild thumbnails** button in the [Library](../../interface/preferences-window/preferences-window.md) section of the [Preferences window](../../interface/preferences-window/preferences-window.md).

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

### Using an asset from the Library

To use an asset from the library, *drag and drop* it to the desired location.  
You may select *multiple* items in the **Content** section by holding the **Ctrl** key while clicking on items. In this case, the drag and drop operation will place nodes in the graph for the *entire selection*.

</td>
<td width="50%" style="border: 0;" valign="top">

![Dropping a node from the Library](the-library.resources/library-create-node.gif "Dropping a node from the Library"){zoomable="yes"}

</td>
</tr>
</table>

### Searching an asset by name

The **Search** bar, located at the top left of the **Content** section, lets you search *any asset by name*. When searching for content in this manner, the current selection in the **Categories** section is ignored, and the *entire content* in the **Library** is searched.  
You can filter the search results by *graph type*, using the ![](the-library.resources/library-icon-search-filter.png) **Filter by...** icon next to the **Search** bar.

>[!NOTE]
>
> The search bar will take into account the name of the asset you are looking for, but also *tags* that the asset can contain, or the *category* it belongs to.  
> For example, typing '*Normal*' will list all the assets that can be used to generate or modify a normal map. This is a good way to discover new nodes, and thus new possibilities!

![Asset search in Library](the-library.resources/library-search-2.png "Asset search in Library"){width="80%" zoomable="yes" align="center"}

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

### Visualising Library assets

Using the ![](the-library.resources/library-icon-view-mode.png) **Display Mode** drop-down button, you can select the display size for content items.

</td>
<td width="25%" style="border: 0;" valign="top">

![Library asset view mode](the-library.resources/library-display-modes.png "Library asset view mode")

</td>
</tr>
</table>

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

The ![](the-library.resources/library-icon-toggle-label.png) **Toggle Labels** button lets you display or hide the labels of the nodes.

</td>
<td width="50%" style="border: 0;" valign="top">

![Label toggle](the-library.resources/library-toggle-label.png "Label toggle"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

When placing the cursor on a content item, a tooltip will appear after a short time displaying a *description* of the item if its author has provided one.  
*Right click* on the item to display additional information, including a path to the source file for that item.

</td>
<td width="40%" style="border: 0;" valign="top">

![Asset information tooltip](the-library.resources/library-item-tooltip.png "Asset information tooltip"){zoomable="yes"}

</td>
</tr>
</table>

>[!NOTE]
>
> For [instance nodes](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) – i.e. non-atomic nodes, this path is a *hyperlink* which will display the file in the system's file browser.  
> Atomic nodes use a special aliased path (e.g., `graphatomic://`, `structure://`, ...) which cannot be clicked as it points to an internal library.

<table style="border: 0">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### Favorites

You can add any item in the <b>Content</b> section to your **Favorites** list, using the ![](the-library.resources/library-icon-favoritepng.png) **Add to Favorites** button. The button also lets you *remove* content from this list if it is already added.  

When content is added to this list, it is available in the **Favorites** category of the **Library**, and will be displayed at the *top* of the **Node** menu list when searching for a node in the graph, provided the search terms match it.

</td>
<td width="30%" style="border: 0;" valign="top">

![Favorites in Library](the-library.resources/library-favourites.png "Favorites in Library"){zoomable="yes"}

</td>
</tr>
</table>
