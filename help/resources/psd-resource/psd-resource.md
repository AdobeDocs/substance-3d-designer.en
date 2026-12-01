---
hold: true
title: "Importing Photoshop files"
description: "Designer > Resources > Importing Photoshop files"
---

# Importing Photoshop files

<table style="border: 0;">
<tr style="border: 0;">
<td width="15%" style="border: 0;" valign="top">

<img src="psd-resource.resources/psd-filetype-icon.png" alt="Adobe Illustrator file icon">

</td>
<td width="85%" style="border: 0;" valign="top">

Designer supports extracting the canvas and layers of Adobe Photoshop files (`.psd`) into [bitmap resources](../../resources/bitmap-resource/bitmap-resource.md).

[Layers](https://helpx.adobe.com/photoshop/desktop/create-manage-layers/get-started-layers/layers-overview.html) are the individual component of an artwork in a Photoshop file. Each layer is extracted into a separate bitmap resource.

</td>
</tr>
</table>


## Importing layers

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

The layer extraction can be triggered by either:
* Dropping the `.psd` file into a package or folder in the Explorer
* Dropping the `.psd` file into a Substance graph
* Using the **Link > Bitmap** action in the contextual menu of a package or folder in the Explorer

The **Select images** dialog will open, allowing you to select which layers to extract into bitmap resources.  
The top item for the Photoshop file is the canvas, which is the flattened version of the artwork. The other items are the individual layers.

The **Full frame** option allows to extract the layers within the bounds of the full canvas, instead of their discrete bounding box.  
This is useful for preserving the relative positions of layers that do reach the bounds of the canvas.

>[!INFO]
> 
> The layer extraction is done by a dedicated tool called `psdparse`. It is called when loading a `.psd` file and will be listed in the running processes on the system.

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="psd-resource.resources/psd-layer-import-dialog.png" alt="Layer extraction in 'Select images' dialog">

</td>
</tr>
</table>

<table style="border: 0;">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### Layer to bitmap resource

The bitmap resources will be created in a folder named after the `.psd` file with a dedicated icon, and will be named after the layers in the Photoshop file.

Each bitmap resource is a [rasterization](../../learning-tutorials/essentials/glossary/glossary.md#r) of the corresponding layer, at that layer's resolution. I.e. vectors and text are rendered into pixels.  
This also applies to the flattened canvas, which is named after the `.psd` file.

When using the bitmaps resources in a Substance graph as [Bitmap nodes](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md), you may use the nodes' **Resize mode** parameter to control how the layers are mapped to textures in power-of-two resolutions.

The Bitmap node is automatically created at the smallest power-of-two resolution that can fit the layer, and its **Resize mode** parameter is set to `Stretch` by default.

</td>
<td width="30%" style="border: 0;" valign="top">

<img class="modal-image" src="psd-resource.resources/psd-layer-explorer.png" alt="layer extraction in 'Select images' dialog">

</td>
</tr>
</table>

>[!NOTE]
> 
> If the Photoshop file uses *fonts* that are not installed on your system, the layers will be rasterized with missing glyphs.  
> In that case you may need to install the fonts or rasterize the text into pixels in Photoshop before importing.

### Layer file as identifier

The bitmap resource points to the rasterized version of the layer by its filename. E.g. a layer `my_layer` is referenced by the bitmap resource with the path `<psd_file_path>/my_layer.png`.

This means these resources work the same as regular bitmap resources and reordering layers in the `.psd` file does not break the link with their corresponding bitmap resources.

See the [Auto-refresh](#auto-refresh) section below for more information on how Designer handles changes to the `.psd` file.


## Auto-refresh

When the source `.psd` file is edited and saved in Photoshop, its layers are automatically re-extracted and the corresponding bitmap resources are automatically updated.

However, changes to the amount or names of the layers are not taken into account. More specifically:
* The names of the bitmap resources are set during the initial import and are not updated when the layer names change.
* Deleted or renamed layers result in a `Linked file not found` warning being raised on the corresponding bitmap resources. The resource can still be deleted manually.
* Added layers are not automatically imported. You may re-import the `.psd` file to extract the new layers into bitmap resources.

## Photoshop files in the Library

Photoshop files can be listed in Designer's Library when present in a location that is [added to the Library](../../interface/preferences-window/project-settings/project-settings.md#library) and a Library filter is [set up to make them discoverable](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md). 

The layers of the Photoshop file are also listed if the **Show Layers in Photoshop Documents** setting above the list of added locations in the project settings.
