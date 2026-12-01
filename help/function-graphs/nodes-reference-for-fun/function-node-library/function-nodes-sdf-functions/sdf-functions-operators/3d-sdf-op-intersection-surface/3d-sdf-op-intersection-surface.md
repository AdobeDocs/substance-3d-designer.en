---
title: "Intersection surface"
description: "Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Node library > SDF function > Operator > Intersection surface"
---

# Intersection surface

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Intersection surface icon](./3d-sdf-op-intersection-surface.png "Intersection surface")

**In:** SDF function > Operator

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Returns the surface of the portion of a base SDF shape that is intersected by another SDF shape, with adjustable thickness.

</td>
</tr>
</table>

>[!INFO]
> 
> To learn more about concepts and workflows involving SDF functions, go to the dedicated page: [Working with SDF functions](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Inputs

| Name | Description |
| :--- | :--- |
| **Base SDF** *Float* | The SDF shape that the resulting surface is based on. |
| **Intersecting SDF** *Float* | The SDF shape intersecting the base SDF shape. |
| **Thickness** *Float* | The thickness of the resulting surface.<br><br><i>Default: 0.02</i> |
