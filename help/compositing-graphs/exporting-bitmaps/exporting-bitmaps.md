---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/substance-compositing-graphs/exporting-bitmaps.html"
breadcrumb-title: ""
description: Learn how to export textures and bitmaps from Substance compositing graphs for use in external applications and workflows.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Exporting Bitmaps
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Exporting Bitmaps
user-guide-description: ""
user-guide-title: ""
---

# Exporting Bitmaps

<table style="table-layout: fixed; border: 0;">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

This page explains how Substance 3D Designer can export to many different Bitmap file formats, and how to export multiple UV-Tiles in batches.If you want to [export to PSD files](../exporting-psd-files/exporting-psd-files.md), there is a separate dedicated page for this.

</td>
<td width="70%" style="border: 0;" valign="top">

![Exporting simplified](exporting-bitmaps.resources/exportflow.png "Exporting simplified")

</td>
</tr>
</table>


## Exporting concepts

It's good to keep the following in mind when exporting a bitmap:

* You **export from a graph**, not a package. A package does not generate image content by itself.
* The number (and resolution) of bitmaps exported is determined by the **Outputs** of a graph.
* Filetype is set for all Outputs/bitmaps.
* Exporting is different from [publishing](../publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md), make sure you understand well the difference!

## Displaying the 'Export outputs' dialog

Once you are ready to export, there are two ways to access the Export dialog:

<table style="table-layout: fixed; border: 0;">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

In the [Explorer](../../interface/the-explorer-window/the-explorer-window.md) window, Right-clicking on the graph to export and choosing **"Export Outputs as bitmaps"**

![](exporting-bitmaps.resources/export-explorer.gif){zoomable="yes"}

</td>
<td style="border: 0;" valign="top">

In the [Graph View](../../interface/the-graph-view/the-graph-view.md), by clicking the Tools button ![](exporting-bitmaps.resources/tools-button.png) and choosing **"Export Outputs..."**

![](exporting-bitmaps.resources/export-graph.gif){zoomable="yes"}

</td>
</tr>
</table>

## Export textures

The 'Export outputs' dialog opens to the 'Textures' tab by default, which lets you export the textures output by the graph. 
It presents you with options to customize your export.

1. **Destination:** Location for all files to be saved.
2. **Format:** Filetype used for all exported files.
3. **Pattern:** Generic method to generate filetypes based on metadata keywords. An example filename based on the first output is shown below, for verification.  
   Listed below are all available options:
   * `$(graph)` - name of current graph
   * `$(identifier)` - identifier of current output
   * `$(description)` - description of current output
   * `$(label)` - label of current output
   * `$(user\_data)` - custom user data of current output
   * `$(group)` - output group of current output
   * `$(colorspace)` - color space of current output (only available for *OCIO* and *Adobe ACE* [color management](../../color-management/color-management.md) modes)
4. **Outputs:** Toggle on or off specific Outputs and Output Groups from your graph. Buttons toggle all on or off. Useful when only one bitmap has changed.
5. **Automatic export:** Toggle button to enable automatic re-exporting of graph outputs as soon as a change is made. Only for current graph. Can be heavy and slow depending on settings.
6. **Export:** Exports with current settings, or closes dialog.

![Export outputs dialog](exporting-bitmaps.resources/fromgraph-1.png "Export outputs dialog"){align="center"}

>[!INFO]
> 
> Textures are exported at the resolution computed in the graph, which will often inherit from the graph's parent resolution. Go to the [Output size](../../compositing-graphs/output-size/output-size.md) page to learn more about how image resolution is computed in Substance graphs.

## Batch textures

When working with UV-Tile meshes in Designer, the Export dialog can be used in a slightly different way that allows batch-exporting of multiple UV-Tiles at once. Make sure you understand this workflow, and have properly assigned a [Substance graph](../../compositing-graphs/substance-compositing-graphs.md) to one or more UV-Tiles.  
The batch tab is also a faster way to export your graph at a different resolution than the working (parent) resolution.

Start the dialog with the same methods as detailed above, just making sure you right click *on the UV-Tile-assigned graph in the Explorer*, or that you have *opened the specific UV-Tile-assigned graph* in the graph view when using the Tools button.

1. **Batch textures:** Make sure to select this tab instead of the standard **Textures** tab, otherwise options 2-3 will not be available.
2. **UV Tiles:** Just as with Outputs, allow you to toggle on or off the exporting of specific UV Tiles.
3. **[Output size](../../compositing-graphs/output-size/output-size.md):** Override export resolution, allowing you to work smaller and more efficient, while exporting at maximum size.

![Batch export outputs dialog](exporting-bitmaps.resources/batch.png "Batch export outputs dialog"){align="center"}

## MaterialX

Go to the [dedicated page](../export-materialx/export-materialx.md) to learn about exporting graph outputs to [MaterialX](../../learning-tutorials/essentials/glossary/glossary.md#m).
