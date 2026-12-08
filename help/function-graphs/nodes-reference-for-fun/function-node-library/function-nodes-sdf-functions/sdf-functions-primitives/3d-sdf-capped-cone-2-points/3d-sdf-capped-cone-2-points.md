---
title: "Capped cone 2 points"
description: "Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Node library > SDF function > Primitive > Capped cone 2 points"
---

# Capped cone 2 points

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Capped cone 2 points icon](./3d-sdf-capped-cone-2-points.png "Capped cone 2 points")

**In:** SDF function > Primitive

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

An SDF function for a capped cone defined by the positions of its base and top.<br>The base and top have adjustable radiuses.

</td>
</tr>
</table>

>[!INFO]
> 
> To learn more about concepts and workflows involving SDF functions, go to the dedicated page: [Working with SDF functions](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Inputs

| Name | Description |
| :--- | :--- |
| **Position base** *Float3* | The position of the capped cone's base.<br><br><i>Default: (0, 0, 0)</i> |
| **Position top** *Float3* | The position of the capped cone's top.<br><br><i>Default: (0, 0, 1)</i> |
| **Radius base** *Float* | The radius of the capped cone's base.<br><br><i>Default: 0.5</i> |
| **Radius top** *Float* | The radius of the capped cone's top.<br><br><i>Default: 0.2</i> |
| **P** *Float3* | The transformed world space position. Use this input to apply additional transformations using the <b>Offset P</b> and <b>Rotate P</b> nodes.<br><br><i>Default: The untransformed world space position.</i> |
