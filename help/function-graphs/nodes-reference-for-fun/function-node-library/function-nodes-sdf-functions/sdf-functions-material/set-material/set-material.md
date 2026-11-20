---
title: "Set material"
description: "Set the base color, roughness and metalness of the material of an SDF scene."
---

# Set material

<table style="border: 0">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Set material icon](set-material.png "Set material")

<b>In:</b> 3D Function &gt; Material

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Set the base color, roughness and metalness of the material of an SDF scene.

These values can then be retrieved for all splattered SDF shapes in the outputs of the [Shape splatter v2](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md).

</td>
</tr>
</table>

>[!INFO]
> 
> To learn more about concepts and workflows involving SDF functions, go to the dedicated page: [Working with SDF functions](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Inputs

| Name | Description |
|----------------------------|----------------------------------|
| **SDF scene** *Float* | The input SDF scene. |
| **Base color** *Float3* | The RGB base color value to set. |
| **Metalness** *Float* | The metalness value to set. |
| **Roughness** *Float* | The roughness value to set. |
