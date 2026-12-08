---
title: "Export to MaterialX"
description: "Designer > Substance compositing graphs > Export to MaterialX"
---

# Export to MaterialX


<table style="border: 0;">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

Designer can export the outputs of Substance graphs to MaterialX files.

MaterialX is a standard for describing the appearance of a surface or volume in an portable, exchangeable format, to be consumed by 3D renderers for shading.  
The appearance is define by a graph with a standard library of nodes that can be expanded.

It uses the [XML](../../learning-tutorials/essentials/glossary/glossary.md#x) format and is supported across many applications and renderers, including Autodesk Maya, Pixar RenderMan, and NVIDIA Omniverse.

Learn more: [Official website](https://materialx.org/)

</td>
<td width="25%" style="border: 0;" valign="top">

<img src="export-materialx.resources/materialx-logo.png" alt="MaterialX Logo" />

</td>
</tr>
</table>


## How to export to MaterialX

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Exporting to MaterialX is done from the [Export outputs](../exporting-bitmaps/exporting-bitmaps.md#displaying-the-export-outputs-dialog) dialog.  
The `MaterialX` tab can be directly accessed from a dedicated action in the Explorer.

The selected graph outputs will be included in the exported MaterialX file, provided they meet *all* of these requirements:

1. The output is enabled
2. The output is connected to a node in the graph
3. The output has at least one defined usage that is included in the target material definition
4. The output provides a value which type is supported by its usage in the target material definition

Warnings are raised for enabled outputs that do not meet these requirements. Hover a warning to learn more about the issue.

Requirements 3 and 4 are explained in more detail in the following section.

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-export-explorer.png" alt="MaterialX export option in the Explorer" />

</td>
</tr>
</table>

### Export dialog

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

The `MaterialX` tab of the **Export outputs** dialog lets you set up the export of the selected graph outputs to a MaterialX file.

The export options are listed below.

The `Outputs` section lists the graph outputs, nested under their group.  
Each output is listed by its identifier, and any output that does not meet the requirements listed above will have a warning icon next to it. Hover the icon to learn more about the issue.

If no output is checked, or no output meets the requirements, the `Export MaterialX` button will be disabled.

Similarly to the `Textures` and `Batch textures` tabs, the settings are saved in the SBS file hosting the graph, so export options are preserved across sessions and systems.

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-export-dialog.png" alt="MaterialX export dialog" />

</td>
</tr>
</table>

| Option | Description |
|:--|:--|
| **MaterialX file** | The path to the MaterialX file to be exported.<br><br>The field can be manually edited and raises an error if the path is invalid and disables the `Export MaterialX` button.<br>The `.mtlx` extension is automatically added to the filename. |
| **Maps folder** | The name of the folder where texture maps will be exported.<br>If left empty, it is named after the MaterialX file by default.<br><br>This path is *relative* and supports the following operators:<br>`/` to go down the folder hierarchy,<br>`../` to go up the folder hierarchy,<br>`.` to specify the current location.<br><br>If the specified location does not currently exist, it is automatically created.<br>An invalid path raises an error and disables the `Export MaterialX` button.|
| **Format** | The file format of the exported texture maps. Make sure to select a format that supports the precision required for the texture. |
| **Pattern** | The pattern used to name the exported texture maps.<br><br>The macros are available by clicking the field's arrow button.<br><br>The `{usages}` macro set by default appends all the output usages, separated by an underscore `_`.<br><br>The **Pattern** field below provides a preview of the exported texture name without extension. Select an output to display its filename preview. |

## Adherence to target material definition

In order to ensure compatibility with the target renderer, the exported MaterialX file must define material properties that adhere to a specified material definition.

This is enforced by checking the following for each output:

>[!INFO]
>
>Currently, Designer *only* supports [OpenPBR](../../learning-tutorials/essentials/glossary/glossary.md#o) as a material definition for MaterialX export.

### Usages

<table style="border: 0;">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

[Output nodes](../nodes-reference-for-com/atomic-nodes/output/output.md) have a `Usages` attribute that defines which material properties that output should be connected to.

For OpenPBR, the usage identifiers of these properties are listed [here](../../interface/3d-view/material-properties/material-properties.md#openpbr).

For instance, for an output to be connected to the 'Specular roughness anisotropy' property of an OpenPBR material, it must have the `specularRoughnessAnisotropy` usage.

</td>
<td width="50%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-output-usages.png" alt="Output usages in MaterialX export dialog" />

</td>
</tr>
</table>

If an output has *multiple* supported usages, it will be connected to all the corresponding properties in the exported MaterialX file, provided the type of its value is compatible. (See below)  
If an output has *no* supported usages, the output will be entirely absent in the exported MaterialX file.

If multiple outputs have the *same* usage, only the *first* one will be connected to the corresponding property in the exported MaterialX file.  
The order of outputs is defined in the [graph properties](../graph-parameters/graph-parameters.md#outputs).

### Value types

<table style="border: 0;">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

The value of an output is defined by the node it is connected to.

The type of this value must be *compatible* with the type of the material properties the output is connected to.  
For OpenPBR, these types are listed [here](../../interface/3d-view/material-properties/material-properties.md#openpbr).

For images, values are mappable to these types:
* Color: `float3`, `vector3`
* Grayscale: `float`

For raw values (e.g. from a [Constant](../nodes-reference-for-com/node-library/values/constant.md) node), the type is strictly applied as-is.

</td>
<td width="50%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-output-value-type.png" alt="Output value types in MaterialX export" />
<i>Output value types in MaterialX export: <code>Color</code> is mappable to the type of Base color, <code>float</code> matches the type of Metalness, <code>Color</code> cannot be mapped to the type of Specular roughness and raises a warning.</i>

</td>
</tr>
</table>


## Technical specifications

Designer uses MaterialX **version 1.38**.

The material is defined using a 'Material' `surfacematerial` with a 'Surface' `surfaceshader` as input.  
That shader has a dedicated `SurfaceGraph` as input, which contains the exported outputs.

### Textures and values

For each graph output, an `input` is added to the `surfaceshader` and typed according to the material property.

If the graph output is provided with a *texture*, that input is connected to a `UsdUVTexture` node in a `SurfaceShader_ND_open_pbr_surface_surfaceshader` subgraph that references that texture.

+++ Texture input example

```
<open_pbr_surface name="Surface" type="surfaceshader">
    <input name="base_color" type="color3" output="base_color_rgb" nodegraph="SurfaceShader_ND_open_pbr_surface_surfaceshader" />
</open_pbr_surface>
<nodegraph name="SurfaceShader_ND_open_pbr_surface_surfaceshader">
<UsdUVTexture name="base_color_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
    <input name="file" type="filename" value="openpbr_coat/baseColor.png" />
    <input name="st" type="vector2" nodename="base_color_PrimvarReader" />
</UsdUVTexture>
<geompropvalue name="base_color_PrimvarReader" type="vector2" nodedef="ND_geompropvalue_vector2">
    <input name="geomprop" type="string" value="st" />
</geompropvalue>
<output name="base_color_rgb" type="color3" output="rgb" nodename="base_color_ImageTexture" />
```

+++

If the graph output is provided with a *raw value*, that input directly provided with a constant.

+++ Value input example

```
<open_pbr_surface name="Surface" type="surfaceshader">
    <input name="base_metalness" type="float" value="0.65" />
</open_pbr_surface>
```

+++

### Displacement

If a graph has an output with the `height` usage and its value is a *texture*, the 'Material' `surfacematerial` will have an additional 'Geometry' `displacementshader` input.  
That shader has a dedicated `DisplacementGraph` as input, which contains the exported outputs with the `height` usage.

+++ DisplacementGraph example

```
  <displacement name="Geometry" type="displacementshader" nodedef="ND_displacement_float">
    <input name="displacement" type="float" output="displacement_out" nodegraph="DisplacementGraph" />
  </displacement>
  <nodegraph name="DisplacementGraph">
    <subtract name="geometry_height_subtract" type="float" nodedef="ND_subtract_float">
      <input name="in2" type="float" value="0.5" />
      <input name="in1" type="float" output="r" nodename="geometry_height_ImageTexture" />
    </subtract>
    <UsdUVTexture name="geometry_height_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
      <input name="file" type="filename" value="openpbr_coat/height.png" />
      <input name="st" type="vector2" nodename="geometry_height_Place2d" />
    </UsdUVTexture>
    <place2d name="geometry_height_Place2d" type="vector2" nodedef="ND_place2d_vector2">
      <input name="offset" type="vector2" value="0, 0" />
      <input name="pivot" type="vector2" value="0, 0" />
      <input name="rotate" type="float" value="0" />
      <input name="scale" type="vector2" value="1, 1" />
      <input name="texcoord" type="vector2" nodename="geometry_height_PrimvarReader" />
    </place2d>
    <texcoord name="geometry_height_PrimvarReader" type="vector2" nodedef="ND_texcoord_vector2" />
    <output name="displacement_out" type="float" nodename="geometry_height_subtract" />
  </nodegraph>
```

+++

>[!NOTE]
>
>The material's `Height scale` property, used to control the strength of the displacement effect, is currently not exported to MaterialX, see [Limitations](#limitations) below.

### Color management

To ensure visual consistency across renderers, MaterialX files exported by Designer define color spaces for textures and values.

#### Working color space

It is defined in the header and is used for all inputs that do not specify an explicit color space.

```
<materialx version="1.38" colorspace="lin_rec709_scene">
```

#### Color spaces for textures and values

In most cases, inputs will define a `colorspace` attribute to specify the color space of the value or texture.  
This attribute overrides the working color space defined in the header.

For **textures**, it is defined at the `UsdUVTexture` input level next to the file path.

```
# Base color
<UsdUVTexture name="base_color_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
  <input name="file" type="filename" value="openPBRCoat/baseColor.tif" colorspace="srgb_rec709_scene" />
  <input name="st" type="vector2" nodename="base_color_PrimvarReader" />
(...)
# Metalness
<UsdUVTexture name="base_metalness_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
      <input name="file" type="filename" value="openPBRCoat/metalness_metallic.tif" colorspace="raw" />
      <input name="st" type="vector2" nodename="base_metalness_PrimvarReader" />
    </UsdUVTexture>
```

For **values**, it is defined at the `surfaceshader` input level next to the constant value, and for *rendered colors only*. (I.e. the `raw` color space is omitted.)

```
<open_pbr_surface name="Surface" type="surfaceshader">
  <input name="base_color" type="color3" value="0.2, 0.35, 0.6" colorspace="srgb_rec709_scene" />
  <input name="base_metalness" type="float" value="0.65" />
```

#### Color spaces and color management systems

There are two main color spaces used for textures and values, depending on whether they represent *raw data* (e.g. normal, roughness, metalness) or *rendered colors* (e.g. base color, emission color).  
While `raw` is always used for raw data, the color space for rendered colors depends on the color management system (CMS) used in Designer.

Summary of color spaces used in exported MaterialX files:

| CMS | Working color space | Data inputs | Color inputs |
|:--|:--|:--|:--|
| **Legacy** | `lin_rec709_scene` | `raw` | `srgb_rec709_scene` |
| **OCIO** | From config file | `raw` | From config file|


### Limitations

**Height scale**

If a graph defines an output with the `heightScale` usage, Designer currently cannot export this value to the `scale` input of the 'Geometry' `displacementshader`.  
Therefore, for the time being this value should be set manually in the file or in the MaterialX graph editor consuming the file.
