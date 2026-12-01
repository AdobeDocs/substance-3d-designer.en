---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/bitmap.html"
breadcrumb-title: ""
description: Use the Bitmap node to import and use bitmap images as textures in Substance compositing graphs.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Bitmap
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Bitmap
user-guide-description: ""
user-guide-title: ""
hold: true
---

# Bitmap

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Atomic node: Bitmap](../atomic-nodes.resources/comp_bitmap.png "Atomic node: Bitmap"){width="200px"}

<b>In:</b> Atomic Nodes

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Loads a [bitmap resource](../../../../resources/bitmap-resource/bitmap-resource.md) into the graph.

This node is used to either import a [bitmap](../../../../learning-tutorials/essentials/glossary/glossary.md#b) into your graph or to create a new bitmap for use with the [bitmap painting tools](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md).

There are a few ways to create this node, and all of them require you to understand[ the difference between linking and importing resources.](../../../../resources/importing-linking-and-new/importing-linking-and-new-resources.md)

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="bitmap.resources/bitmap-tooltip.gif" alt="bitmap tooltip" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

You can either create the node from scratch, or by dropping a [bitmap](../../../../learning-tutorials/essentials/glossary/glossary.md#b) in a supported format into the Graph view.

>[!TIP]
>
> Generated or imported 8-bit bitmaps can be painted using the [bitmap painting tools](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md) in the [2D view](../../../../interface/2d-view/2d-view.md) dock.

>[!IMPORTANT]
>
> This node is dependent on an external resource, hence there are a few points to keep in mind when working with them:
> 
> * Bitmap nodes can return either color or grayscale, but defaults to color even if the resource is a grayscale bitmap. This can affect graph performance and complexity, so always make sure to switch to the 'Grayscale' [color mode](#parameters) if needed.
> * Deleting a bitmap node does not delete the [Bitmap resource](../../../../resources/bitmap-resource/bitmap-resource.md) in your [package](../../../../learning-tutorials/essentials/glossary/glossary.md#p), you have to manually do that in the [Explorer](../../../../interface/the-explorer-window/the-explorer-window.md).
> * On the other hand, be careful when deleting a [Bitmap resource](../../../../resources/bitmap-resource/bitmap-resource.md) in the Explorer: it will still work in the graph for that session as it is kept in cache, but the resource will be marked as missing the next time you load the [package](../../../../learning-tutorials/essentials/glossary/glossary.md#p).
> * When a Substance graph is [cooked](../../../../learning-tutorials/essentials/glossary/glossary.md#c), the bitmap resolution will be fixed at its resolution inside the graph and not based on its original size. It is recommended to make sure the 'Output size' [base parameter](../../../../learning-tutorials/essentials/glossary/glossary.md#b) of a Bitmap node uses the 'Absolute' [inheritance method](../../../../learning-tutorials/essentials/glossary/glossary.md#i), and the node is followed by a [Transform 2D](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/transformation-2d/transformation-2d.md) node set to 'Relative to parent' (I.e., the host graph's resolution).


## Parameters

|  |  |
| --- | --- |
|  <b>Color mode</b><br>Boolean | Determines the output type of the node, to either return in color or grayscale. |
|  <b>PKG resource path</b><br>String | Path to the [Bitmap resource](../../../../resources/bitmap-resource/bitmap-resource.md) being referenced by the node.   It is recommended not to type manually but either copy a resource from the explorer and paste it in the parameter text field, or drag-and-drop a bitmap resource directly from the [Explorer](../../../../interface/the-explorer-window/the-explorer-window.md) onto the Bitmap node in the graph.. |
|  <b>Resize mode</b><br>Integer | Controls how the bitmap is sized inside the output canvas:<ul><li><b>Stretch:</b> Stretch the bitmap to fill the canvas entirely.</li><li><b>Keep aspect ratio:</b> Scale the image to fit the canvas while preserving the original aspect ratio.</li><li><b>No resize:</b> Do not scale the bitmap. This crops the bitmap if it is larger than the canvas.</li></ul> |
|  <b>Resize method</b><br>Integer | The method of filtering the bitmap when resized:<ul><li><b>Smooth:</b> Applies bilinear filtering to interpolate pixels with their neighbors, for a smoother yet blurrier look.</li><li><b>Nearest:</b> Applies the value from the closest pixel as-is, resulting in a crisper yet aliased look.</li></ul> |
|  <b>Alignment</b><br>Integer | The method of positioning the bitmap in the output canvas when it does not fill it:<ul><li><b>Centered:</b> Align the bitmap to the center of the output canvas</li><li><b>Top left:</b> Align the bitmap to the upper left corner of the output canvas</li></ul><i>Note:</i> This parameter is ignored when <b>Resize mode</b> is set to <code>Stretch</code>. |
|  <b>Padding color</b><br>Float4 | The color used to fill empty space when the bitmap does not cover the entire output.<br><br><i>Note:</i> This parameter is ignored when <b>Resize mode</b> is set to <code>Stretch</code>. |


## Additional features

### Bitmap painting tools

Bitmaps can be edited in Designer. Learn more about the editing tools in [this section](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md).

### UDIM context

When working in a Substance graph in a UDIM context, Bitmap nodes referencing bitmap resources set up as UDIM templates will automatically select the correct image for the current UDIM tile.


## Examples

<table style="table-layout:fixed">
    <tr style="border: 0;">
        <td style="border: 0;">
            <img src="bitmap.resources/bitmap-stretch.png" class="modal-image" alt="Resize mode: Stretch" />
            <i>Resize mode: Stretch</i>
        </td>
        <td style="border: 0;">
            <img src="bitmap.resources/bitmap-keep-aspect-ratio.png" class="modal-image" alt="Resize mode: Keep aspect ratio" />
            <i>Resize mode: Keep aspect ratio</i>
        </td>
        <td style="border: 0;">
            <img src="bitmap.resources/bitmap-no-resize.png" class="modal-image" alt="Resize mode: No resize" />
            <i>Resize mode: No resize</i>
        </td>
    </tr>
</table>
