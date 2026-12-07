---
title: "Capped cone"
description: "Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Node library > SDF function > Primitive > Capped cone"
---

# Capped cone

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Capped cone icon](./3d-sdf-capped-cone.png "Capped cone")

**In:** SDF function > Primitive

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

An SDF function for a capped cone of adjustable base and top radiuses.

</td>
</tr>
</table>

>[!INFO]
> 
> To learn more about concepts and workflows involving SDF functions, go to the dedicated page: [Working with SDF functions](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Inputs

| Name | Description |
| :--- | :--- |
| **Radius base** *Float* | The radius of the capped cone's base.<br><br><i>Default: 0.5</i> |
| **Radius top** *Float* | The radius of the capped cone's top.<br><br><i>Default: 0.2</i> |
| **Height** *Float* | The Z-up height of the capped cone from its base.<br><br><i>Default: 1</i> |
| **Center position** *Float3* | The world space position of the pivot of the capped cone.<br><br><i>Default: (0, 0, 0)</i> |
| **P** *Float3* | The transformed world space position. Use this input to apply additional transformations using the <b>Offset P</b> and <b>Rotate P</b> nodes.<br><br><i>Default: The untransformed world space position.</i> |
