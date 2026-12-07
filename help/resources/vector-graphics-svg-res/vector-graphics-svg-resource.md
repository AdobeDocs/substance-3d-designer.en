---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/resources/vector-graphics-svg-resource.html"
breadcrumb-title: ""
description: Import and use SVG vector graphics as resources in Substance 3D Designer for procedural material creation.
helpx_creative_field: ""
helpx_description: Designer > Resources > Vector graphics (SVG) resource
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Vector graphics (SVG) resource
user-guide-description: ""
user-guide-title: ""
---

# Vector graphics (SVG) resource

Substance 3D Designer supports a limited type and feature set of vector graphics, through the SVG format (Scalable Vector Graphics). SVG files can be brought in as external resources or created directly in Designer.

When imported or created, their data is serialized directly into the package data so no external files are needed. They can then be edited in the 2D View using the [Vector editing tools](../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md).

Vector graphics can be used in Substance graphs as through the [SVG node](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/svg/svg.md) which [rasterizes](../../learning-tutorials/essentials/glossary/glossary.md#r) them into pixels.

>[!TIP]
>
> **Adobe Illustrator files** (`.ai`) can be imported into Designer, see [Bitmap resources from Illustrator files](#bitmap-resources-from-illustrator-files) below.


## Attributes

SVG Resources in a package have a number of attributes that you can customize. Most attributes don't have a major purpose and are for library filters, but a minority affects rendering quality.

| Attribute name | Purpose |
| :-- | :-- |
| **Identifier** | Used for referencing the SVG resource in a package, must be unique. |
| **File path** | The path on disk of the SVG file referenced by the resource. |
| **Description** | The description displayed in the [Explorer](../../interface/the-explorer-window/the-explorer-window.md) and [Library](../../interface/the-library/the-library.md) tooltips for this resource. |
| **Category** | Used for [sorting and curating the resource](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) in the [Library](../../interface/the-library/the-library.md). |
| **Label** | Used for [sorting and curating the resource](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) in the [Library](../../interface/the-library/the-library.md). |
| **Author** | Used for [sorting and curating the resource](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) in the [Library](../../interface/the-library/the-library.md). |
| **Author URL** | Used for [sorting and curating the resource](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) in the [Library](../../interface/the-library/the-library.md). |
| **Tags** | Used for [sorting and curating the resource](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) in the [Library](../../interface/the-library/the-library.md). |
| **User data** | Optional extra data, not used on vector graphics. |
| **Show in Library** | Determines if the SVG resource should be hidden in [the Library view.](../../interface/the-library/the-library.md) |
| **Vector graphics quality** | Affects rendering quality. The range is not linear and best quality is achieved at 0.5. |


## SVG authoring

Because only a limited set of functionality is supported in Designer, you need to be mindful about the visual features being used.

In general the following is true:

* Only simple primitive shapes and paths are guaranteed to draw correctly
* Strokes are supported but only results in a 1 pixel wide stroke and stroke styling is ignored
* Dashed line styles will definitely break
* Text needs to be converted to paths/outline to be rendered
* The following features are not supported:
  * [Compound paths](https://helpx.adobe.com/ie/illustrator/desktop/manage-objects/reshape-transform-objects/create-compound-paths.html)
  * Advanced features like gradients
  * Style elements for CSS properties


## Recommended export options

Export options are slightly different for each applications:

<table style="border: 0">
<tr style="border: 0">
<td width="70%" style="border: 0" valign="top">

### Adobe Illustrator

[Adobe Illustrator](https://www.adobe.com/products/illustrator.html) allows the most control over your SVG exports if you pay attention to the following options.

* **Save as**, *not* 'Export as'!
* **Strokes** are not well supported, use `Object > Path > Outline Stroke` to display them reliably.
* **SVG Profile** does not matter much, though the `Tiny` profile will (mostly) default to settings that are definitely correct
* **Fonts**: Convert to outline
* **CSS Properties:** Any option *other than* 'Style elements'
* **Preserve Illustrator Editing Capabilities**: Unchecked
* **Responsive**: Unchecked

The image on the right demonstrates the recommended export options.

>[!IMPORTANT]
>
> Artboards can affect the result of the SVG file generated. Some Illustrator file templates introduce multiple artboards.  
> Try to have only one, properly cropped artboard, and have it selected in the artboard window when saving as SVG.

</td>
<td width="30%" style="border: 0" valign="top">

![Illustrator SVG export options](vector-graphics-svg-resource.resources/svg-export-options-ai.jpg "Illustrator SVG export options"){zoomable="yes" align="center"}
*Click to enlarge*

</td>
</tr>
</table>

### Inkscape

Inkscape saves natively as SVG, but with less control over the file format. Inkscape files will mostly work natively in the application, but with some limitations:

* Strokes only show as 1px wide in Substance 3D Designer, use **Path > Stroke to Path** to get them to work,
* Text will not work, use **Path > Object to Path** to get text to work.

### Adobe Photoshop

Photoshop has a very limited SVG exporter (`File > Export > Export as..`) that is currently unable to produce correct results for Substance 3D Designer. You can get your shape and path information, but Style is always saved as Elements, which is incompatible.

It can be used for simple black and white shape masks, where a solution is to extract the Alpha from the SVG using [Alpha Split](../../compositing-graphs/nodes-reference-for-com/node-library/filters/channels/alpha-split/alpha-split.md).

Alternatively a Photoshop-exported SVG can be [Imported](../../resources/importing-linking-and-new/importing-linking-and-new-resources.md), which lets you then [edit the style information natively inside the application.](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/svg/svg.md)

>[!TIP]
>
> **Photoshop files** (`.psd`) can be imported in Designer and the layers therein are extracted and converted into [bitmap resources](../bitmap-resource/bitmap-resource.md).  
> Any vector graphics present in the layers are rasterized.
>
> Learn more in the dedicated page: [Importing Photoshop files](../psd-resource/psd-resource.md).



## Bitmap resources from Illustrator files

<table style="border: 0;">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![ai-filetype-icon.png](vector-graphics-svg-resource.resources/ai-filetype-icon.png){width="64"}

</td>
<td width="70%" style="border: 0;" valign="top">

Adobe Illustrator (`.ai`) files can be imported into Designer. The artboards included in these files are extracted, rasterized and converted into bitmap resources.

This method involves rasterizing the artboards with all the visual features intact (gradients, strokes, patterns, effect, ...) at the cost of discarding the vector information.

Learn more in the dedicated page: [Importing Illustrator files](../ai-artboard-resource/ai-artboard-resource.md)

</td>
</tr>
</table>
