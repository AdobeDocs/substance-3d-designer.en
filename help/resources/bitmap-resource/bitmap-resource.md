---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/resources/bitmap-resource.html"
breadcrumb-title: ""
description: Learn how to import, create, and use bitmap resources in Substance 3D Designer for texture-based material creation.
helpx_creative_field: ""
helpx_description: Designer > Resources > Bitmap resource
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Bitmap resource
user-guide-description: ""
user-guide-title: ""
---

# Bitmap resource

A bitmap resource is a resource in a [package](../../learning-tutorials/essentials/glossary/glossary.md#p).

It can used in Substance graphs through the [Bitmap node](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md), fed as an input in the [bakers](../../bakers/bakers.md), directly applied as a texture in the [3D View](../../interface/3d-view/3d-view.md), ...


## Storage

Bitmaps are usually the largest resource that Designer deals with. That's why it's good you understand how Designer handles these files with its two main filetypes.

### In Substance 3D files (SBS)

How bitmaps are stored in SBS depends on if you [link or import them](../../resources/importing-linking-and-new/importing-linking-and-new-resources.md), make sure you are familiar with the concept first.  
Created or Imported bitmaps can be edited using the [Bitmap painting tools](../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md).

Unlike SVG (Vector graphics) resources, bitmaps are always stored externally:
* **Linked** bitmaps are referenced in-place at their current location on disk, and Designer keeps a reference to that location in the package data.
* **Created or imported** bitmaps in new packages are kept in a temporary location until the package file is saved to disk. Once saved to disk, bitmaps are stored in a `<package_name>.resources` folder next to the package.

### In Substance 3D assets (SBSAR)

In [SBSAR files](../../compositing-graphs/publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md), bitmaps actively involved in the result of graphs are *embedded* in the file. This means they have a large impact on the final SBSAR filesize.

>[!TIP]
>
> You can read more about this impact in the [Filesize reduction guidelines](../../learning-tutorials/essentials/best-practices/filesize-reduction-gui/filesize-reduction-guidelines.md) page in the [Best practices](../../learning-tutorials/essentials/best-practices/best-practices.md) section.  
> The page offers recommendations for minimizing the filesize of bitmaps embedded into SBSAR files.


## File type, color mode and resolution

While many image file types are supported, choose one that is best for your use case.  
Relevant criteria include:
* **Compression:** Lossless vs lossy, and the effect on filesize.
* **Bit depth:** Support for smooth gradients, floating point precision and HDR images.
* **Color mode:** RGB, RGBA, grayscale.


## Attributes

Bitmap resources in a package have a number of attributes that you can customize.  
Most attributes don't have a major purpose and are for library filters, though a minority affects filesize.

| Name | Description |
| :-- | :-- |
| **Identifier** | Used for referencing the bitmap resource in a package, must be unique. |
| **File path** | The path on disk of the bitmap referenced by the resource. |
| **Description** | The description displayed in the [Explorer](../../interface/the-explorer-window/the-explorer-window.md) and [Library](../../interface/the-library/the-library.md) tooltips for this resource. |
| **Category** | Used for [sorting and curating the resource](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) in the [Library](../../interface/the-library/the-library.md). |
| **Label** | Used for [sorting and curating the resource](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) in the [Library](../../interface/the-library/the-library.md). |
| **Author** | Used for [sorting and curating the resource](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) in the [Library](../../interface/the-library/the-library.md). |
| **Author URL** | Used for [sorting and curating the resource](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) in the [Library](../../interface/the-library/the-library.md). |
| **Tags** | Used for [sorting and curating the resource](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) in the [Library](../../interface/the-library/the-library.md). |
| **User data** | Optional extra data, not used on bitmaps. |
| **Show in Library** | Determines if bitmap should be hidden in [the Library view.](../../interface/the-library/the-library.md) |
| **Bitmap format** | Either Raw or Jpeg, has great effect on SBSAR filesize. See our [filesize reduction guidelines](../../learning-tutorials/essentials/best-practices/filesize-reduction-gui/filesize-reduction-guidelines.md) to learn more. |
| **Bitmap compression quality** | Only has an affect with Jpeg compression, determines quality/filesize balance. |


## Bitmap resources from Photoshop and Illustrator files

<table style="border: 0;">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![psd-filetype-icon.png](bitmap-resource.resources/psd-filetype-icon.png){width="64"}
![ai-filetype-icon.png](bitmap-resource.resources/ai-filetype-icon.png){width="64"}

</td>
<td width="70%" style="border: 0;" valign="top">

Adobe Photoshop (`.psd`) and Adobe Illustrator (`.ai`) files can be imported into Designer. The layers and artboards included in these files are extracted and converted into bitmap resources.

Learn more in the dedicated pages:
* [Importing Photoshop files](../psd-resource/psd-resource.md)
* [Importing Illustrator files](../ai-artboard-resource/ai-artboard-resource.md)

</td>
</tr>
</table>
