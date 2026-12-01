---
title: "Scale"
description: "Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Node library > SDF function > Transform > Scale"
---

# Scale

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Scale icon](./3d-sdf-transform-scale.png "Scale")

**In:** SDF function > Transform

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Uniformly scale an SDF shape.

</td>
</tr>
</table>

>[!INFO]
> 
> To learn more about concepts and workflows involving SDF functions, go to the dedicated page: [Working with SDF functions](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Inputs

| Name | Description |
| :--- | :--- |
| **SDF** *Float* | The input SDF shape. |
| **Scale** *Float* | The uniform scale factor.<br><br><i>Default: 1</i> |
| **Pivot position** *Float3* | The world space position of the local pivot of the SDF shape, where (0, 0, 0) places the pivot at the center of the SDF shape. <br>Defines the origin of the scaling.<br><br><i>Default: (0, 0, 0)</i> |
| **P** *Float3* | The transformed world space position. Use this input to apply additional transformations using the <b>Offset P</b> and <b>Rotate P</b> nodes.<br><br><i>Default: The untransformed world space position.</i> |
