---
hold: true
title: Version 16.1
description: Review release notes for Substance 3D Designer version 16.1 to learn about new features, improvements, and bug fixes.
---

# Version 16.1

This 16.1 version brings a brand-new graph design for better readability, a native MaterialX export to use your materials in any compatible pipeline, and the import of Illustrator files to reuse your vector artwork directly in your graphs. It also introduces new resizing options for bitmaps.

*Release date: December 8, 2026*

<img src="./version-16-1.resources/version-16-1-banner.png" alt="Substance 3D Designer version 16.1 banner" style="margin-top: 32px; margin-bottom: 32px">


## New graph design

The graph is at the heart of every Designer workflow, and it just got a fresh new look!

Nodes, connectors and colors have been redesigned to make graphs **easier to read**, whether you are a seasoned user navigating large graphs or just getting started with Designer. Building materials has never felt this good.

<img class="modal-image" style="display: block; margin: auto; margin-top: 32px; margin-bottom: 32px" src="./version-16-1.resources/version-16-1-graph-before-after.png" alt="Graph design in Designer 16.0 and 16.1" />

### A modernized look

* **Nodes** now feature rounded corners, thinner borders and clearer titles.
* **Connectors** have been redesigned, including collapsed, grouped and 'add input' connectors.
* **Selection and hover states** have been reworked so you always know what you are interacting with.
* **Disabled, docked and empty nodes** have a dedicated look to be identified at a glance.
* A **refreshed color palette** helps you tell node types apart quickly, and item state colors remain fully visible when zoomed out.

The new design applies to all graph types: Substance graphs, function graphs and FX-Map graphs.

<table style="margin-top: 32px; margin-bottom: 32px; table-layout: fixed">
    <tr style="border: 0">
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-graph-substance.png" alt="New design for Substance graphs" /><br><i>Substance graph</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-graph-function.png" alt="New design for function graphs" /><br><i>Function graph</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-graph-fxmap.png" alt="New design for FX-Map graphs" /><br><i>FX-Map graph</i>
        </td>
    </tr>
</table>

### Smoother interactions

Search has been reworked too: the [search bar](../../interface/the-graph-view/node-finder/node-finder.md) is now **always at hand** in the top right corner of the graph, and fuzzy search returns more relevant results.
A few quality of life improvements also make day-to-day graph editing faster:

* Nodes added with shortcuts are now created **at the cursor location**.
* Items are highlighted on hover, and hovered nodes are displayed on top of overlapping nodes.
* Framing with the `F` key ignores selected connections and focuses on selected nodes.
* New frames can be created with a **random color**.
* Hold `Alt` when drawing a selection box to leave frames out of the selection.
* The **Display connector names** option is now available in FX-Map graphs.


## MaterialX export

[MaterialX](https://materialx.org/) is an open standard for representing rich material and look-development content, widely supported across DCCs, game engines and renderers, and portable through USD.

Following the [OpenPBR support introduced in Designer 16.0](../version-16-0/version-16-0.md#openpbr-support), you can now **export your Substance graphs as MaterialX materials**. Author your material once in Designer, then bring it into any MaterialX pipeline in just a few clicks.

<img style="display: block; margin: auto; margin-top: 32px; margin-bottom: 32px" src="./version-16-1.resources/version-16-1-materialx-render.png" alt="Materials exported from Designer as MaterialX and rendered in other applications" />

### Exporting a graph as MaterialX

<table style="border: 0">
    <tr style="vertical-align: top; border: 0">
        <td width="50%" style="border: 0">
            <p>Right-click a Substance graph in the Explorer and select <b>Export as MaterialX</b>, or open the new <a href="../../compositing-graphs/export-materialx/export-materialx.md">MaterialX tab</a> in the 'Export outputs' window.</p>
            <p>Designer generates a <code>.mtlx</code> file along with all the textures of the graph:</p>
            <ul>
                <li>Choose a <b>dedicated folder</b> for the texture maps.</li>
                <li>Outputs are <b>checked against the material model</b> of the graph so the exported material is valid.</li>
                <li><b>Displacement</b> is supported.</li>
            </ul>
        </td>
        <td width="50%" style="text-align: right; margin-left: 32px; border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-materialx-export-tab.png" alt="Export as MaterialX in the Explorer contextual menu" />
        </td>
    </tr>
</table>

>[!NOTE]
>
>To make room for the new tab, the existing tabs of the Export outputs window have been renamed: **From graph** is now **Textures**, and **Batch** is now **Batch textures**.

<img class="modal-image" src="./version-16-1.resources/version-16-1-materialx-comp.png" alt="Materials exported from Designer as MaterialX and rendered in other applications" />
<i>OpenPBR material rendered in Designer, exported as a .matx file and then rendered in Autodesk Maya with Arnold.</i>


## Illustrator files import

Bring your vector artwork straight into Designer! Adobe Illustrator files (`.ai`) can now be [used as bitmap resources](../../resources/ai-artboard-resource/ai-artboard-resource.md), just like [Photoshop documents](../../resources/psd-resource/psd-resource.md).

Logos, decals, labels, patterns... Keep designing in Illustrator, and reuse your artwork as the starting point for endless material variations.

### Linking Illustrator files

<table style="border: 0">
    <tr style="vertical-align: top; border: 0">
        <td width="60%" style="border: 0">
            <p><a href="../../resources/importing-linking-and-new/importing-linking-and-new-resources.md#linked-resources">Link</a> an <code>.ai</code> file through <b>Link > Illustrator file</b> in the Explorer, or simply drag and drop it in the Explorer or in the graph.</p>
            <p>If the file contains several artboards, the <b>Select images</b> dialog lets you pick the ones you need. Each artboard becomes a resource of its own, nested under its <code>.ai</code> file in the Explorer, the same way layers of Photoshop documents now are.</p>
            <p>The <b>Show layers in Photoshop Documents</b> option in the 'Library' section of the <a href="../../interface/preferences-window/project-settings/project-settings.md"> Project settings</a> now also applies to Illustrator artboards.</p>
        </td>
        <td width="40%" style="text-align: right; margin-left: 32px; border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-illustrator-explorer.png" alt="Illustrator artboards in the Explorer" />
        </td>
    </tr>
</table>

<img class="modal-image" style="display: block; margin: auto; margin-top: 32px; margin-bottom: 32px" src="./version-16-1.resources/version-16-1-illustrator-select-artboards.png" alt="Select images dialog listing the artboards of an Illustrator file" />

### Using artboards in graphs

Artboards are rasterized in Bitmap nodes, which are created with the **native resolution** of the artboard and render it using the **format of the node**. Combined with the new [bitmap resizing options](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md#parameters), your artwork is placed exactly the way you want.

As the `.ai` file is linked, changes saved in Illustrator are **reloaded automatically** in Designer, so you can keep iterating on your artwork without re-importing it. The same goes for layers of Photoshop documents.

>[!NOTE]
>
>Illustrator files import is available on Windows and macOS only.


## Bitmap resizing options

Bitmaps rarely match the size of your graph. The [Bitmap](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md) node now gives you full control over how a bitmap is fitted into its output, so logos, decals and other non-square images keep their proportions.

<table style="margin-top: 32px; margin-bottom: 32px; table-layout: fixed">
    <tr style="border: 0">
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-bitmap-stretch.png" alt="Bitmap node: Stretch resize mode" /><br><i>Stretch</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-bitmap-keep-aspect-ratio.png" alt="Bitmap node: Keep aspect ratio resize mode" /><br><i>Keep aspect ratio</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-bitmap-no-resize.png" alt="Bitmap node: No resize mode" /><br><i>No resize</i>
        </td>
    </tr>
</table>
<table style="border: 0">
    <tr style="vertical-align: top; border: 0">
        <td width="60%" style="border: 0">
            <p>New parameters are available on the Bitmap node:</p>
            <ul>
                <li><b>Resize mode</b> controls how the bitmap is sized inside the output: <i>Stretch</i> fills the output entirely (previous behavior and default), <i>Keep aspect ratio</i> scales the bitmap to fit while preserving its proportions, and <i>No resize</i> keeps the bitmap at its original size.</li>
                <li><b>Alignment</b> positions the bitmap at the <i>center</i> or in the <i>top left</i> corner of the output when it does not fill it.</li>
                <li><b>Padding color</b> fills the empty space around the bitmap.</li>
            </ul>
            <p>The <b>Resize method</b> parameter still lets you choose between <i>Smooth</i> and <i>Nearest</i> filtering, and is disabled when no resizing occurs.</p>
        </td>
        <td width="40%" style="text-align: right; margin-left: 32px; border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-fabric.png" alt="Fabrics" />
        </td>
    </tr>
</table>

>[!NOTE]
>
>Bitmap nodes created from Photoshop layers and Illustrator artboards now use the power of two resolution that matches the native resolution of the layer or artboard, as it is already the case for other bitmaps.


## Other changes

### Vector graphics editing

The [vector editing tools](../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md) of SVG resources have been enhanced with improved shape and path generators, new construction pen behaviors, refined shape and path modifiers, and full support for locking the aspect ratio of shapes.

### Graph icons

Graph icons are now generated with our new in-house [3D renderers](../../interface/3d-view/3d-renderers/3d-renderers.md) for more accurate previews, and hovering the icon in the Properties shows a larger preview.


## Release notes

### 16.1.0

*(Released December 8, 2026)*

### Added

* &#91;3D View&#93; Keep the scene under the mouse cursor when panning the camera
* &#91;3D View&#93; Load scene files with OpenPBR materials instead of ASM
* &#91;3D View&#93; Rename 'GPU Pathtracer' to 'GPU path tracer'
* &#91;Bitmap&#93; Add resizing options to the Bitmap node (resize mode, alignment, padding color)
* &#91;Bitmap&#93; Update Bitmap node parameters descriptions
* &#91;Engine&#93; Update to version 9.7.0
* &#91;Export&#93; Export Substance graphs as MaterialX
* &#91;Export&#93; Hide the color space combobox
* &#91;Export&#93; Rename 'Batch' tab to 'Batch textures'
* &#91;Export&#93; Rename 'From graph' tab to 'Textures'
* &#91;Graph&#93; Modernize the look and interactions of graphs
* &#91;Graph&#93; Update Substance graph look
* &#91;Graph&#93; Update function graph look
* &#91;Graph&#93; Update FX-Map graph look
* &#91;Graph&#93; Add nodes at cursor location when using shortcuts
* &#91;Graph&#93; Allow to use a random color (hue) when creating frames
* &#91;Graph&#93; Display full item state color when zoomed out
* &#91;Graph&#93; Display hovered nodes on top of others
* &#91;Graph&#93; Do not include frames in selection boxes when holding Alt
* &#91;Graph&#93; Highlight items on hover
* &#91;Graph&#93; Ignore selected connections when framing objects with the 'F' key
* &#91;Graph&#93; Search bar always visible on the top right
* &#91;Graph&#93; Enable the 'Display connector names' graph information option for FX-Map graphs
* &#91;Import&#93; Import Illustrator .ai files and rasterize artboards in Bitmap nodes
* &#91;Import&#93; Use the node format when rendering an Illustrator artboard
* &#91;Import&#93; Make linking bitmap resources consistent in the UI
* &#91;Import&#93; Extend the 'Show Layers in Photoshop Documents' setting to Illustrator artboards
* &#91;Import&#93; Improve the Explorer layout for parent/child resources (Photoshop layers, Illustrator artboards)
* &#91;Import&#93; Auto-reload Illustrator artboard and Photoshop layer resources when the source file changes
* &#91;Parameters&#93; Allow side-by-side buttons for enum parameters
* &#91;Player&#93; Support Illustrator resources
* &#91;Properties&#93; Add tooltip to graph icon for larger preview
* &#91;Properties&#93; Generate graph icons with the new 3D View renderer
* &#91;Properties&#93; Rename 'NormalXYZ' Color Space attribute to 'DirectX/OpenGL'
* &#91;Search&#93; Make the search tools always visible in the graph
* &#91;SVG&#93; Cursor feedback for the transformation gizmo
* &#91;SVG&#93; Enhanced path generator
* &#91;SVG&#93; Enhanced shape generator
* &#91;SVG&#93; Full support of locking the shapes' aspect ratio
* &#91;ThirdParty&#93; Update to Qt 6.8.9
* &#91;USD Export&#93; Use the origin of textures to name exported textures instead of a generic name

### Fixes

* &#91;2D View&#93; 'Maintain zoom' option is not properly restored
* &#91;2D View&#93; Crash when switching UDIMs for unavailable bitmap set
* &#91;3D View&#93; 'Refine level' values of 0 and 1 produce identical results
* &#91;3D View&#93; Crash when closing Designer
* &#91;3D View&#93; Exported GLB/GLTF scenes are broken
* &#91;3D View&#93; Resources created from 'Create 3D resource from current scene' are not placed in '&lt;pkg&gt;/Resources'
* &#91;3D View&#93; Viewport is drawn with memory garbage during initialization in a specific case
* &#91;Accessibility&#93; Status message not automatically announced in Export outputs dialog (Windows only)
* &#91;Accessibility&#93; Menu button beside 'Pattern' is missing a label in Export outputs dialog (Windows only)
* &#91;Content&#93; Height extrude: 'Normal format' parameter has wrong editor type
* &#91;Crash&#93; Startup crash while importing Python builtin modules (Windows only)
* &#91;Engine&#93; Blend node: HDR mask is clamped on GPU engines with edited cropping area
* &#91;Explorer&#93; 'New &lt;resource&gt;' creates the resource in 'Resources' regardless of the clicked folder
* &#91;Export&#93; 'Export outputs' dialog displays 'Load failed' message when opened
* &#91;Graph&#93; Incorrect result on Bitmap node with power of two resources when resize method is 'Nearest'
* &#91;Graph&#93; Undoing rename might trigger update path dialog on ghost instance
* &#91;I/O&#93; No thumbnails for .webp and .surface files in 'Select images' dialog
* &#91;Import&#93; Thumbnails are not centered in the 'Select images' dialog (macOS only)
* &#91;Library&#93; Random crash when graph thumbnails are computed
* &#91;PSD&#93; Files with .PSD extension (uppercase) are not imported as .psd
* &#91;Resources&#93; Linking a package as a resource also links its content
* &#91;Search&#93; Fix fuzzy search issues
* &#91;SVG&#93; Shape and path drawing preview ignores current fill and stroke colors
* &#91;UI&#93; 'Plugin manager' dialog has no title bar and cannot be moved (macOS only)
* &#91;UI&#93; Curve keys are stuck when editing in context
