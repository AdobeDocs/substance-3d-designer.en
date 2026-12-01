---
hold: true
title: "Importing Illustrator files"
description: "Designer > Resources > Importing Illustrator files"
---

# Importing Illustrator files

<table style="border: 0;">
<tr style="border: 0;">
<td width="15%" style="border: 0;" valign="top">

<img src="ai-artboard-resource.resources/ai-filetype-icon.png" alt="Adobe Illustrator file icon">

</td>
<td width="85%" style="border: 0;" valign="top">

Designer supports extracting the artboards of Adobe Illustrator files (`.ai`) into [bitmap resources](../../resources/bitmap-resource/bitmap-resource.md).

[Artboards](https://helpx.adobe.com/illustrator/desktop/create-manage-artboards/add-edit-artboards/introduction-to-artboards.html) are the individual canvases in an Illustrator file. Each artboard is extracted into a separate bitmap resource.

</td>
</tr>
</table>

>[!NOTE]
>
> This feature is not available on Linux.  
> On that platform, `.ai` files are imported as generic resources and existing packages referencing artboards will load with bitmap resources raising `Linked file not found` warnings. 

## Importing artboards

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

The artboard extraction can be triggered by either:
* Dropping the `.ai` file into a package or folder in the Explorer
* Dropping the `.ai` file into a Substance graph
* Using the **Link > Illustrator file** action in the contextual menu of a package or folder in the Explorer

The **Select images** dialog will open, allowing you to select which artboards to extract into bitmap resources.

>[!INFO]
> 
> The artboard extraction is done by a dedicated tool called `aiserver`. It is called when loading an `.ai` file for the first time in a session and will be listed in the running processes on the system.

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="ai-artboard-resource.resources/ai-artboard-import-dialog.png" alt="Artboard extraction in 'Select images' dialog">

</td>
</tr>
</table>

<table style="border: 0;">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### Artboard to bitmap resource

The bitmap resources will be created in a folder named after the `.ai` file with a dedicated icon, and will be named after the artboards in the Illustrator file.

Each bitmap resource is a [rasterization](../../learning-tutorials/essentials/glossary/glossary.md#r) of the corresponding artboard, at that artboard's resolution. I.e. vectors are rendered into pixels.

When using the resource in a Substance graph as a [Bitmap node](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md), you may use the node's **Resize mode** parameter to control how the artboard is mapped to a texture in a power-of-two resolution.

The Bitmap node is automatically created at the smallest power-of-two resolution that can fit the artboard, and its **Resize mode** parameter is set to `Stretch` by default.

</td>
<td width="30%" style="border: 0;" valign="top">

<img class="modal-image" src="ai-artboard-resource.resources/ai-artboard-explorer.png" alt="Artboard extraction in 'Select images' dialog">

</td>
</tr>
</table>

>[!NOTE]
> 
> If the Illustrator file uses *fonts* that are not installed on your system, the artboards will be rasterized with missing glyphs.  
> In that case you may need to install the fonts or convert the text to outlines in Illustrator before importing.

### Index as identifier

The bitmap resource points to the artboard in the `.ai` file by its index.  
This means two things:
* Renaming the artboard in the Illustrator file does not change the name of the bitmap resource in Designer.
* Reordering or deleting artboards in the `.ai` file will result in the bitmap resources pointing to different artboards, which can make things confusing as the bitmap resource names will not change.

See the [Auto-refresh](#auto-refresh) section below for more information on how Designer handles changes to the `.ai` file.

## Auto-refresh

When the source `.ai` file is edited and saved in Illustrator, its artboards are automatically re-extracted and the corresponding bitmap resources are automatically updated.

However, changes to the amount or names of the artboards are not taken into account. More specifically:
* The names of the bitmap resources are set during the initial import and are not updated when the artboard names change.
* Deleted artboards result in a `Linked file not found` warning being raised on the corresponding bitmap resources. The resource can still be deleted manually.
* Added artboards are not automatically imported. You may re-import the `.ai` file to extract the new artboards into bitmap resources.

## Illustrator files in the Library

Illustrator files can be listed in Designer's Library when present in a location that is [added to the Library](../../interface/preferences-window/project-settings/project-settings.md#library) and a Library filter is [set up to make them discoverable](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md). 

The artboards of the Illustrator file are also listed if the **Show Layers in Photoshop Documents** setting above the list of added locations in the project settings.
