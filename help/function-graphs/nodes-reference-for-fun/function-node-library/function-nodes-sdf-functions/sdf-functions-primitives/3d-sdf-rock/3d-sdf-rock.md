---
title: "Rock"
description: "Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Node library > SDF function > Primitive > Rock"
---

# Rock

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Rock icon](./3d-sdf-rock.png "Rock")

**In:** SDF function > Primitive

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

An SDF function for a parametric and randomizable rock shape, built with SDF functions.

</td>
</tr>
</table>

>[!INFO]
> 
> To learn more about concepts and workflows involving SDF functions, go to the dedicated page: [Working with SDF functions](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Inputs

| Name | Description |
| :--- | :--- |
| <b>Max. facets</b> *Integer* | The maximum number of facets of the rock (up to 32).<br><br><i>Default: 8</i> |
| **Smoothness** *Float* | The radius of the rounded arcs applied to the rock's edges.<br><br><i>Default: 0</i> |
| **Randomness** *Float* | Jitters the faces orientation and distance to the center.<br>As a result, greater values result in a smaller rock.<br><br><i>Default: 0</i> |
| **Seed** *Float* | Seed for the <b>Randomness</b> parameter.<br><br><i>Default: 0</i> |
| **Scale** *Float* | Global scale of the rock shape.<br>Applied after <b>Randomness</b>, and before <b>Smoothness</b>.<br><br><i>Default: 0.5</i> |
| **Center position** *Float3* | The world space position of the pivot of the rock.<br><br><i>Default: (0, 0, 0.5)</i> |
| **P** *Float3* | The transformed world space position. Use this input to apply additional transformations using the <b>Offset P</b> and <b>Rotate P</b> nodes.<br><i>Default: The untransformed world space position.</i> |
