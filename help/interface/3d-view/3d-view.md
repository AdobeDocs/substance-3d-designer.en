---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/interface/3d-view.html"
breadcrumb-title: ""
description: Use the 3D view in Substance 3D Designer to preview materials on 3D objects and test lighting conditions.
helpx_creative_field: ""
helpx_description: Designer > Interface > 3D view
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 3D view
user-guide-description: ""
user-guide-title: ""
---

# 3D view

The 3D View helps you view and understand your materials with custom meshes and rendered PBR materials.<br>Like with all Substance 3D Designer Windows, it works together with other windows through right-click menu options and drag-and-drop operations.

The 3D view also provides two main methods of rendering materials in 3D scenes: 
* Fast, realtime visualisation with the **Rasterizer** and **OpenGL** renderers
* High-quality raytraced renders with **GPU path tracer** renderer

Learn more here: [3D renderers](3d-renderers/3d-renderers.md)

+++ The 3D view dock

![3d-view.png](3d-view.resources/3d-view.png)

+++

## Viewport interactions

The section below explains you how to do common actions in short, along with an animated gif to illustrate the process.

![Viewport navigation](3d-view.resources/3d-navigate.gif "Viewport navigation")

### Navigation

The 3D View camera and environment may be manipulated in three ways:

* <b>Orbit:</b> LMB+Drag
* <b>Pan</b>: MMB+Drag / Ctrl+RMB+Drag
* <b>Zoom</b>: Scroll using MouseWheel / RMB+Drag
* <b>Rotate environment:</b> ⇧+RMB+Drag
* <b>Focus on a selected mesh:</b> F (focuses on entire scene if there is no selection)
* <b>Orbit point light 1:</b> Ctrl+⇧+LMB+Drag
* <b>Move point light 1 closer to/away from origin:</b> Ctrl+⇧+RMB+Drag
* <b>Reset camera orbit position:</b> R
* <b>Reset camera orbit position and properties:</b> ⇧+R

Using a trackpad (macOS only)

* <b>Orbit:</b> Two-finger swipe
* <b>Pan:</b> ⇧+Two-finger swipe
* <b>Zoom: </b>Two-finger pinch / ⌘+Two-finger swipe
* <b>Rotate environment:</b> ⇧+Two-finger swipe

>[!NOTE]
>
> Zoom direction
> 
> Each of the zooming methods is inverted with the other:
> 
> * Mouse wheel up *pulls* the scene closer
> * RMB and drag up *pushes* the scene away
> 
> The zoom direction can be inverted in the [Preferences](../../interface/preferences-window/preferences-window.md).

### Select and focus

You can interact with meshes directly in the viewport:

<b>Hold ⇧ and click LMB on a mesh to select a mesh.</b> Selected meshes have a blue outline.

<b>Press F to focus on a selected mesh</b>. Focusing a mesh moves the camera to frame it and orbit around it.

<b>Click RMB while a mesh is selected</b> to access its material actions in a contextual menu.

<b>Press Escape to unselect.</b> The cursor does not need to be on the mesh.

![3D View - Focus and unselect](3d-view.resources/sceneBrowser-focus.gif "3D View - Focus and unselect"){zoomable="yes"}

*Select, focus, unselect*

![3D View - Contextual menu](3d-view.resources/sceneBrowser-contextualMenu.gif "3D View - Contextual menu"){zoomable="yes"}

*Select, contextual menu*

>[!NOTE]
>
> These actions are not available for the deprecated [OpenGL](../../interface/3d-view/3d-renderers/3d-renderers.md) renderer.

### Changing the environment lighting (IBL)

Designer works with image-based lighting (IBL) by default. A high-dynamic range bitmap is used to render environment lighting.

You can rotate this environment around your 3D object, or you can load either preset, or custom HDR light environments. Please note that your HDR images shoud use an equirectangular projection and have a precision of 32-bit floating point.

⇧+RMB+Drag <b>rotates the environment</b> in the 3D view.

To set a precise rotation, use <b>Environment &gt; Edit</b> in the top 3D View toolbar and change the <b>Rotation angle</b> slider in the properties window.

To use a preset HDR light environment, click the<b> HDRI environments</b> section of the <b>3D View category </b>in the [Library](../../interface/the-library/the-library.md), and then drag and drop any of the icons to the 3D view.

To use your own, custom HDR light environment, import an HDR image by dragging and dropping the file into a package in the Explorer Window (<b>Link</b> the file when prompted). Then drag and drop the resource, choose <b>Latitude/Longtitude Panorama</b> as the target.

### Point lights

Go to <b>Lights &gt; Edit properties</b> to toggle point lights in your scene.

Point light 1 can be moved around the scene's origin by holding LMB or RMB and dragging in the viewport in Lighting mode. <img src="3d-view.resources/image2020-9-17-10-30-37.png" width=24 />

While in Camera mode <img src="3d-view.resources/image2020-9-17-10-31-32.png" width=24 /> , you can also temporarily switch to Lighting mode by hold the Ctrl+⇧ keys in combination with the mouse buttons.

## View data in 3D View

![View Substance graph outputs](3d-view.resources/3d-material.gif "View Substance graph outputs")

### Substance graphs

You can view entire materials as a complete material in the 3D View. This is the most common way to work, and will match the [usage attributes on output nodes](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) , to the relevant texture slots of the 3D view material. That means your outputs need to be set correctly (using Templates ensures this is the case), and that you selected material/viewport shader supports

You view all of a graph's outputs by clicking *RMB* an emtpy area in the [Graph view](../../interface/the-graph-view/the-graph-view.md), and choosing the **View Outputs in 3D View** option in the contextual menu.

You can also view a graph's outputs without having to open it, by clicking RMB on a graph resource in the [Explorer](../the-explorer-window/the-explorer-window.md) dock and choosing the **View Outputs in 3D View** option in the contextual menu.

As an alternative to the graph's contextual menu, you can achieve the same result by dragging the graph from the [Explorer](../the-explorer-window/the-explorer-window.md) dock to the 3D View.

When *loading a graph*, its outputs are automatically applied in the 3D View by default. You can disable this behaviour in the [Preferences](../../interface/preferences-window/preferences-window.md). Go to **Edit &gt; Preferences &gt; Graph &gt; Common** and uncheck the **View outputs in 3D view when opening a graph** option.

>[!NOTE]
>
> **Multiple Material Slots**
> 
> If you use custom meshes with more than one single material, you'll be asked to choose what material slot to assign the material to. With any of the above methods, click a slot to confirm your choice. For more information on Materials an their assignment, read the detailed section below.

![Viewing node vs graph outputs in 3D View](3d-view.resources/3d-channel.gif "Viewing node vs graph outputs in 3D View")

### Individual node/graph output

You can view just a single output in any available material channel in the [3D View](https://substance3d.adobe.com/). This is less commonly used, but good for previewing quick tests or individual nodes with no output.

You can view any node, not just output nodes, by right clicking it in the [Graph view](../../interface/the-graph-view/the-graph-view.md), and choosing <b>View in 3D View</b>. You'll be shown a list with available channels to assign the node to. Click any to confirm.

You can also use *RMB* to drag and drop any node from the Graph view to the 3D View. You'll be shown a list with available channels to assign the node to. Click any to confirm.

You can view any individual graph output by expanding the graph resource in the [Explorer](../the-explorer-window/the-explorer-window.md) dock, and using *LMB* to drag that output to the 3D View. You will be shown a list with available channels to assign the node to. Click any to confirm.

![Viewing custom 3D meshes](3d-view.resources/3d-mesh.gif "Viewing custom 3D meshes")

## View (custom) 3D scenes

Designer offers a dozen preset meshes. These meshes have uniform, useable UV coordinates and serve most scenarios for tiling textures. Importing and viewing your own 3D meshes is also possible.  
Pick any of the default meshes through the <b>Scene</b> dropdown menu in the top bar.

For custom 3D scenes, go to the [Working with 3D scenes](../../learning-tutorials/workflows/working-with-3d-scenes/working-with-3d-scenes.md) section.

![Changing material properties](3d-view.resources/3d-materials.gif "Changing material properties")

## Change shader properties

There are a few different [shaders](../../learning-tutorials/essentials/glossary/glossary.md#s) available by default in Designer, and each shader has options beyond just texture channels. They can be configured individually.

Keep in mind shaders are different across Designer's [3D renderers](../../interface/3d-view/3d-renderers/3d-renderers.md) and only settings marked with a 'Common' label will carry over when switching renderers.

To change the current shader, go to **Materials** menu then open the submenu for the material you wish to edit.

For example, to adjust the a material property for the '`Default`' material in the 'Plane (hi-res)' scene, go to **Materials > Default > Edit properties**. Then find the material property in the Properties dock.

Shaders can be reset using the 'Reset material' or 'Reset to scene state' actions in the submenu. If you were viewing Substance graph outputs in the 3D view, you will need to reapply them again.

>[!NOTE]
>
> **About tessellation**
> 
> The tessellation of a mesh can be adjusted using the **Tessellation factor** parameter in the [Displacement pop-up](displacement/displacement.md#tessellation).
> The specific property being controlled by that parameter varies according to the current 3D renderer:
> 
> * **Rasterizer/GPU path tracer:** Per-object property named **Refine level**. Select a `Mesh` object in the [Scene browser](scene-browser/scene-browser.md) to display its properties and edit directly.
> * **OpenGL:** Per-material property named **Tessellation factor**. Go to the [material properties](#change-shader-properties) to edit it directly.

![Exporting the scene](3d-view.resources/3d-view-export-scene.gif "Exporting the scene")

## Export scene

Learn about exporting 3D scenes in [this page](../../learning-tutorials/workflows/working-with-3d-scenes/exporting-scenes/exporting-scenes.md).

### Export tessellated mesh (OpenGL renderer only)

You can export the mesh from the <b>3D View</b> to a file in the <b>OBJ</b>, <b>FBX</b> or <b>PLY</b> formats. If *tessellation* displacement is enabled, the subdivision of the geometry is baked into the exported mesh.

However, the vertex normals of the original mesh may not match its new displaced shape, which means the displaced mesh may not render correctly. You can manage this in two ways:

* Use the mesh *normal map* which will provide the correct normals
* *Recompute the mesh normals* on export using the mesh normal map, which means these normals are baked into the exported mesh and the normal map is no longer necessary

To export the 3D View mesh, go to <b>Scene &gt; Export tessellated mesh...</b>, set your choice regarding normals recomputation, then select a location, name and file format for the exported mesh.

>[!NOTE]
>
> This feature is *not available* on **macOS**.

>[!IMPORTANT]
>
> A few caveats
> 
> If the original mesh has multiple materials and/or UV sets, these will be *merged into one*.
> 
> The duration of the export process and resulting file size depend on the mesh triangle count and *tessellation factor*. High tessellation factor values can result in instability depending on the GPU's onboard memory pool.
> 
> That being said, the vertex count of the tessellated mesh should be in the *same range* as the pixel count of the *height* map.
> 
> Having a mesh more dense than the height map can make for a slightly smoother mesh when using <b>Phong</b> tessellation, yet you should aim for reliably getting the mesh exported with the required height map detail first, and then refining the exported mesh in other software if needed.

>[!WARNING]
>
> **TDR (Windows only)**
> 
> This feature requires that the <b>Timeout Detection and Recovery (TDR)</b> match the recommended values in [this page](https://experienceleague.adobe.com/en/docs/substance-3d-painter/using/technical-support/technical-issues/gpu-issues/gpu-drivers-crash-with-long-computations-tdr-crash) of our documentation, as stated in Designer's [Technical requirements](../../before-you-start/system-requirements/system-requirements.md).

## Menu bar

The menu bar provides 7 menus with options related to the 3D View. below is an overview of all options available.

+++Scene
The <b>Scene</b> menu deals with the geometry (3D Resource) shown and with 3D view states. 3D Resource sare just the mesh, Scene states are lights, camera, and related settings, and can also contain the mesh alongside.

![Scene menu meshes](3d-view.resources/3d-view-meshes.png "Scene menu meshes")



<b>Edit: </b>Loads scene options in the [Properties](../../interface/properties/properties.md) panel. Lets you toggle visibility of the 3D Mesh.

<b>Standard primitives:</b> Shows any of the below simple 3D meshes in the 3D View.

* Cube

* Cylinder

* Hollow Box

* Inner Box

* Plane

* Plane (hi-res)

* Sphere

<b>Extended primitives:</b> Shows any of the below 3D meshes in the 3D View.

* Cloth

* Mat Ball

* Rounded Cube

* Rounded Cylinder

* Sphere 2 tiles

* Torus

<b>Display UV&#39;s in 2D View:</b> Enables the display of the UVs for the currently selected mesh as an overlay in the [2D View](../2d-view/2d-view.md).

<b>Create 3D resource from current scene...:</b> Creates a new [3D scene resource](../../resources/3d-scene-resource/3d-scene-resource.md) in a package out of the current scene.

<b>Load state file...: </b>Loads an externally saved [scene state file](../../learning-tutorials/workflows/working-with-3d-scenes/working-with-3d-scenes.md) (\*.sbsscn). Does not replace the 3D mesh, only loads settings for 3D renderer, camera and lights.

<b>Load state file with mesh...:</b> Loads an externally saved [scene state file](../../learning-tutorials/workflows/working-with-3d-scenes/working-with-3d-scenes.md) (\*.sbsscn). Loads settings for 3D renderer, camera, lights, along with its references 3D scene. .

<b>Save state file...: </b>Save the current state of the 3D view to a [scene state file](../../learning-tutorials/workflows/working-with-3d-scenes/working-with-3d-scenes.md) (\*.sbsscn).

<b>Save current state as default: </b>Set the current state of the 3D view as as a [scene state file](../../learning-tutorials/workflows/working-with-3d-scenes/working-with-3d-scenes.md) to be used by default when creating new 3D Views. This file is loaded every time the 3D view is reset or intialised, and can be set in the [Project settings](../../interface/preferences-window/project-settings/project-settings.md).

<b>Export scene:</b> *(Rasterizer/GPU path tracer renderers only)* Exports the current scene as a [flattened scene](../../learning-tutorials/workflows/working-with-3d-scenes/exporting-scenes/exporting-scenes.md), where only the result scene is written and any references to the original scene are lost. The contents of the exported scene depend on the features supported by the selected export format.  
Available formats: STL, FBX, GLB, GLTF, PLY, USDC, USD, USDA, USDZ, OBJ.

<b>Export scene with layers:</b> *(Rasterizer/GPU path tracer renderers only)*Exports the current scene as a [layered scene](../../learning-tutorials/workflows/working-with-3d-scenes/exporting-scenes/exporting-scenes.md), where all edits to the original scene are saved to separate files in a non-destructive workflow. This is only available for USD file formats.  
Available formats are: USDC, USD, USDA.

<b>Export tessellated geometry:</b> *(OpenGL renderer only)* Exports the current scene with tessellation as raw geometry, see Export scene section.

<b>Reset scene: </b>Resets the 3D view to default.

Some software updates can change the way Scene state files are saved/loaded.

If the scene is *not restored correctly* from the file, it is recommended to manually set the desired state of the scene, and *reexport* the Scene state file.

+++

+++Materials
The <b>Materials</b> menu changes based on the 3D mesh loaded and the renderer used.

The 'Materials' menu features a list of all materials assigned to a mesh in the scene. Each material listed in the 'Materials' menu has a submenu of material actions:

<b>Edit</b> - Edit settings of the current material in the Properties window.

<b>Shaders list</b> - All [shaders](../../learning-tutorials/essentials/glossary/glossary.md#s) available for the current [3D renderer](../../interface/3d-view/3d-renderers/3d-renderers.md).

<b>Load Definition...: </b>(OpenGL renderer only) Lets you load your own custom [GLSLFX shader.](../../interface/3d-view/glslfx-shaders/glslfx-shaders.md) The shader is added into the list above.

<b>Reset common parameters:</b> Resets all parameters that are common across shaders. For instance, when switching between the Rasterizer/GPU path tracer and OpenGL renderers, several parameter values in the [Adobe Standard Material](https://experienceleague.adobe.com/en/docs/substance-3d/general-knowledge/asm/adobe-standard-material) are carried across.

<b>Rename:</b> Change the label for this material.

<b>Reset material:</b> Resets all shader parameters to their default values. If textures are connected to any of the shader's samplers, they are disconnected.

<b>Reset material to scene state: </b>*(Rasterizer/GPU path tracer renderers only)* Resets all properties for [overridden materials](../../learning-tutorials/workflows/working-with-3d-scenes/overriding-scene-materials/overriding-scene-materials.md) to their original values from the scene, including original textures if any.

<b>Add: </b>Adds a new material to the list. It is unused by default and may be [connected to a scene material](../../learning-tutorials/workflows/working-with-3d-scenes/overriding-scene-materials/overriding-scene-materials.md) using the [Scene browser](../../interface/3d-view/scene-browser/scene-browser.md).

+++

+++Lights
The <b>Lights</b> menu only deals with older, legacy ambient and point lights. These lights are not PBR-compliant and do not give the same high-quality results as HDR image based rendering.

<b>Edit:</b> edit individual settings for the ambient light and the two point lights.

<b>Reset Lights:</b> resets light properties to default state.

+++

+++Camera
The <b>Camera</b> menu lets you change camera settings, go to predefined angles, and load Camera angles stored inside a custom 3D mesh file.

<b>Edit properties:</b> opens the default camera's settings in the Properties dock.

<b>Focus: </b>(F) Focuses the default camera on the currently selected mesh. I.e., frames the mesh and aligns the camera pivot to it. If there is no active selection, the scene's global bounding box is used.

<b>Scene cameras:</b> If the scenes includes one or more cameras, they are listed here and their settings are used as presets to be applied to the scene's default camera.

<b>Viewpoints:</b> Preconfigured point of views for the default camera. These only impact the camera's transformation (position and rotation).

* Default: A high-angle shot from the objects' front left.

* Back

* Bottom

* Front

* Left

* Right

* Top

<b>Save render...:</b> (Alt+S) Saves the currently rendered image to disk, at the resolution specified in the renderer properties, or default camera's properties if an overriding resolution was set up.

<b>Copy render to clipboard:</b> (Alt+C) Copies the currently rendered image to the clipboard, for pasting in an external image editor.

<b>Reset position:</b> (R) Resets the position of the camera.

<b>Reset selected:</b> (Shift+R) Resets the position and properties of the camera.

+++

+++Environment
The <b>Environment</b> menu lets you modify the settings related to the HDRI environment used to light PBR correct materials.

<b>Edit properties:</b> Gives access to the HDR environment settings, used for lighting in PBR. Specifically you can toggle visiblity, change exposure with a preview, and set rotation with a precise slider..

<b>Reset environment:</b> Resets all environment properties to default.

+++

+++Display
The display menu lets you toggle view modes, helpers and information for the rendered scene:

<b>Axis:</b> Toggles display of the 3D axis in the viewport.

<b>Grid:</b> Toggles display of the world frid.

<b>Resolution:</b> Toggles the display of a small resolution counter.

<b>Scene stats:</b> Toggles the display of scene statistics, such as polycount, materials count, static meshes count, etc.

<b>Render time:</b> The time to compute one sample for the full image.

<b>Samples:</b> The amount of pixel samples computed for accumulation antialiasing (Rasterizer) or pathtracing (GPU path tracer).

<b>Backface culling:</b> disabling this option lets you see a mesh face from *both sides*. The option works in combination with Wireframe

<b>Bounding box:</b> toggles display of the mesh' bounding box.

<b>Wireframe:</b> toggles display of the mesh wireframe.

<b>Light:</b> toggles display of helper lines for the point lights.

<b>Vertex tangent space:</b> displays the tangent, binormal and normal vectors for all vertices as colored gizmos

Some of these options are available as button toggles in the Scene toolbar.

+++

+++Renderer
The <b>Renderer</b> menu lets you switch 3D renderers and access the properties of the current 3D renderer through the <b>Edit properties</b> action.

The available renderers and their settings are documented in [this dedicated page](../../interface/3d-view/3d-renderers/3d-renderers.md).

+++

## Scene toolbar

The **Scene** toolbar, which is located on the left border of the 3D View by default, offers controls for viewing and interacting with the scene.

It also lets you access the [Displacement pop-up](displacement/displacement.md) and the [Scene browser](scene-browser/scene-browser.md) dock.

>[!NOTE]
>
> The toolbar can be *repositioned* around the **3D View** dock using the leftmost *handle* represented by three parallel lines.




### Display options

#### Top

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-scene-browser.png" width=24 />&nbsp;&nbsp;<b>Scene browser</b>

Displays a hierarchy of all elements in a 3D scene.

>[!INFO]
>
>The Scene browser and its features are covered extensively in [the dedicated page](../../interface/3d-view/scene-browser/scene-browser.md).


<img src="3d-view.resources/3d-view-scene-toolbar-select.png" width=24 />&nbsp;&nbsp;<b>Select</b>

Enables direct selection of meshes in the scene.

<code>LMB</code> Select a mesh in the scene.

Selects individual meshes in the scene. Selected meshes have a blue outline in the viewport and are highlighted in the [Scene browser](../../interface/3d-view/scene-browser/scene-browser.md).

A contextual menu is available for selected meshes and may be displayed by clicking <code>RMB</code>.

Meshes can also be selected in Camera or Light modes, by pressing <code>Shift+LMB</code>.

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-camera.png" width=22 />&nbsp;&nbsp;&nbsp;&nbsp;<b>Camera</b>

Enables direct control of the Camera in the scene.

<code>LMB</code> Orbit the camera around its target.<br><code>RMB</code> Move the camera closer or farther from its target.

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-environment.png" width=24 />&nbsp;&nbsp;<b>Show environment</b>

This button toggles the display of the scene's environment. The same setting can be found in the Properties dock after going to <b>Environment &gt; Edit</b> in the 3D View's menu bar.

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-light.png" width=24 />&nbsp;&nbsp;<b>Light</b>

Enables direct control of the Point light 1 in the scene.

<code>LMB</code> Orbit the camera around the scene's origin.<br><code>RMB</code> Move the light closer or farther from the scene's origin.

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-render-settings.png" width=24 />&nbsp;&nbsp;<b>Renderer settings</b>

Displays the settings of the current renderer in the [Properties](../properties/properties.md) dock.

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-pathtracer.png" width=24 />&nbsp;&nbsp;<b>Enable Pathtracer</b>

Toggles the selection of the [GPU path tracer](3d-renderers/3d-renderers.md#gpu-path-tracer) renderer.

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-shadows.png" width=24 />&nbsp;&nbsp;<b>Enable shadows</b>

Toggles the rendering of real-time shadows in the [Rasterizer](3d-renderers/3d-renderers.md#rasterizer) renderer.

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-ground-plane.png" width=24 />&nbsp;&nbsp;<b>Enable ground plane</b>

Toggles the rendering of the ground plane in the [Rasterizer](3d-renderers/3d-renderers.md#rasterizer) and [GPU path tracer](3d-renderers/3d-renderers.md#gpu-path-tracer) renderers.

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-displacement.png" width=24 />&nbsp;&nbsp;<b>Displacement</b>

Displays the [Displacement pop-up](displacement/displacement.md).

<br>

#### Bottom

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-grid.png" width=24 />&nbsp;&nbsp;<b>Grid</b>

Toggles the display of the world grid.

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-stats.png" width=24 />&nbsp;&nbsp;<b>Scene stats</b>

Toggles display of scene statistics, such as polycount, materials count, static meshes count, etc.

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-pivot.png" width=24 />&nbsp;&nbsp;<b>Axis</b>

Toggles display of the 3D axis in the viewport.

<br>

#### OpenGL renderer only

<br>

![](3d-view.resources/3d-view-display-backface-culling.jpg) <b>Backface culling</b>

Disabling this option lets you see a mesh face from *both sides*. The option works in combination with Wireframe.

<br>

![](3d-view.resources/3d-view-display-bounding-box.jpg) <b>Bounding Box</b>

Toggles display of the mesh' bounding box.

<br>

![](3d-view.resources/3d-view-display-vertex-tangent-space.jpg) <b>Vertex tangent space</b>

Displays the tangent, binormal and normal vectors for all vertices as colored gizmos.

<br>

![](3d-view.resources/3d-view-display-wireframe.jpg) <b>Wireframe</b>

Toggles display of the mesh as a wireframe.

## Display toolbar

The <b>Display</b> toolbar, which is located at the *bottom* of the <b>3D View</b> panel by default, lets you control how the rendered image is displayed in the viewport.

>[!NOTE]
>
> The toolbar can be *repositioned* around the **3D View** dock using the leftmost *handle* represented by three parallel lines.

### 3D render AOVs

<table style="margin-top: 32px; margin-bottom: 32px">
    <tr style="border: 0; vertical-align: top">
        <td style="border: 0">
            <p>You can display different <a href="../../learning-tutorials/essentials/glossary/glossary.md#a">AOVs</a> using the <img src="./3d-view.resources/aov/aov-icon.png" alt="3D render AOVs icon" style="padding-left: 5px; padding-right: 5px" /> <b>3D render AOVs</b> button.</p>
            <p>AOVs let you inspect mesh and material information in isolation for focused work and debugging.</p>
            <p>Some AOVs include <i>HDR values</i> that are clamped to 1 (pure white) or 0 (pure black) in the viewport.<br>To inspect the full range of values, you can export a 3D render of the AOV to an image file format that supports HDR values, such as <code>.exr</code>.<br>Use the <code>Camera > Save render...</code> menu option to export the current AOV.</p>
            <p><i>Note:</i> AOVs are only available when using the Rasterizer and GPU path tracer <a href="./3d-renderers/3d-renderers.md">3D renderers</a>.</p>
        </td>
        <td style="width: 33%; border: 0">
            <img src="3d-view.resources/aov/aov-composited.jpg" alt="3D render AOVs composited" />
        </td>
    </tr>
</table>

### Color channels

You can display a single channel of the image using the ![](3d-view.resources/2d-view-icon-channels.png) <b>Color channels</b> button. This opens a combo box letting you select which of the <b>Red</b>, <b>Green</b> and <b>Blue</b> channels should be displayed. The normal aspect of the image with all channels is restored by selecting the <b>RGB</b> option.

The *icon* of the <b>Color channels</b> button *changes* depending on the currently display channel(s).

### Color space

For the most accurate representation of color, images are displayed by default in a *color space* which matches the one used by the *monitor*.

The available controls will depend on the color management mode set in the [Project settings](../../interface/preferences-window/project-settings/project-settings.md). Learn more about these controls in the [Color management](../../color-management/color-management.md) section in this page.
