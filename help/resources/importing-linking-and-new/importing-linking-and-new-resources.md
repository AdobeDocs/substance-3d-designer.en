---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/resources/importing-linking-and-new-resources.html"
breadcrumb-title: ""
description: Learn how to import, link, and create new resources in Substance 3D Designer for your material projects.
helpx_creative_field: ""
helpx_description: Designer > Resources > Importing, linking and new resources
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Importing, linking and new resources
user-guide-description: ""
user-guide-title: ""
---

# Importing, linking and new resources

Designer supports 3 modes of bringing in or creating resources for use in your projects.

All methods can be accessed from the contextual menu of a package or folder item in the Explorer.

[Supported resources](../resources.md#resource-types) can also be dropped into a package to trigger the import process. 
If the resource can be imported, you will be prompted to select the import mode. If not, the resource will be linked.

Files that are not supported resources or do not support [extraction](#extracted-resources) are linked as [generic resources](../resources.md#resource-types).


## New resources

Creating a new resource means a resource in your package will be created from scratch.

These include bitmaps, vector graphics and 3D scene resources. The new resource is created in your package and can be edited in Designer.

Created bitmaps and vector graphics work identically to imported resources. For bitmaps, Designer creates a file in a `<package_name>.resources` next to the package.

3D scene resources can be created from the 3D View using the `Scene > Create 3D resource from current scene` action.  
That resource lives only in the package data as a scene description, which may reference external files such as 3D scenes and textures.


## Imported resources

Importing a resource means the source file is copied next to your SBS file in a `<package_name>.resources` folder (bitmaps) or serialized directly into the package data (vector graphics).
The copy is then used as the resource in your package.

An imported bitmap can be edited in Designer using the [bitmap painting tools](../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md) in the 2D View. The same goes for imported SVG file using the [vector editing tools](../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md).

Imported resources are **no longer linked** to their original source files: changes to the source file are not carried over to the imported copy.

In the case of [AxF files](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md) the process is a bit more complicated; Substance graph(s) and bitmap resources are created from the AxF package. All of these can however still be edited in their respective editors: Graph view or 2D view.

>[!WARNING]
>
> For new packages, imported and new resources are not saved to disk until you save the package. Until then, everything lives in a temporary location and is lost when Designer is closed.


## Linked resources

Linking a resource means Designer will reference the source file at its original location on disk. That source file is **read-only**, which is denoted by a padlock icon on the resource.

Linked resources are **kept in sync** with their source files: If the source file is modified, Designer will automatically reload and update the resource in your package.

Therefore, a bitmap being edited in Photoshop, vector graphics being edited in Illustrator, or a 3D scene being edited in a 3D application can be linked to your package and will automatically update in Designer as the source file is saved.


## Extracted resources

Some files can be imported into Designer and their contents extracted into resources that can be used in your package.

These include:

* [Photoshop files (PSD)](../../resources/psd-resource/psd-resource.md): Bitmap resources from layers.
* [Illustrator files (AI)](../../resources/ai-artboard-resource/ai-artboard-resource.md): Bitmap resources from artboards.
* [AxF files](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md): Substance graph(s) and bitmap resources from material data and textures.


## Deleting resources

When deleting a resource from a package, the **Confirm item removal** dialog is displayed. If any items in the process of being removed are *referenced by other resources* – such as [graph instances](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) and [bitmap resources](../../resources/bitmap-resource/bitmap-resource.md) used in [Substance graphs](../../compositing-graphs/substance-compositing-graphs.md) – then the dialog will include a *warning and list* of these items.

>[!WARNING]
>
> Designer cannot track references to resources in other packages that are *not currently loaded*.
>
> We therefore recommend being mindful about deleting resources and taking action to prevent breaking dependencies in other packages.
> These actions include *removing all uses* of these resources before deletion.

!['Deleted resource being used' warning](importing-linking-and-new-resources.resources/confirm-item-removal.png "'Deleted resource being used' warning"){width="512px" align="center" zoomable="yes"}
