---
title: "Rounding"
description: "Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Node library > SDF function > Operator > Rounding"
---

# Rounding

<table>
<tr style="border: 0;">
<td width="33.33%" style="border: 0;" valign="top">

![Rounding icon](./3d-sdf-op-rounding.png "Rounding")

<b>In:</b> SDF function &gt; Operator

</td>
<td width="100.00%" style="border: 0;" valign="top">

## Description

Expands an SDF shape, inflating it and smoothing its hard edges.

</td>
</tr>
</table>

<a name='inputs'></a>

>[!INFO]
> 
> To learn more about concepts and workflows involving SDF functions, go to the dedicated page: [Working with SDF functions](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Inputs

|  |  |
| :--- | :--- |
| <b>SDF</b> *Float* | The input SDF shape. |
| <b>Radius</b> *Float* | The radius of the rounded arcs applied to the shape's edges.<br><br><i>Note:</i> hard edges may appear where the rounding radiuses intersect.<br><br><i>Default: 0.05</i> |
