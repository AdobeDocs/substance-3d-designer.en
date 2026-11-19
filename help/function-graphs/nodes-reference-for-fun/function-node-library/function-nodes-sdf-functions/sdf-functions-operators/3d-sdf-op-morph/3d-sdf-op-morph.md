---
title: "Morph"
description: "Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Node library > SDF function > Operator > Morph"
---

# Morph

<table>
<tr style="border: 0;">
<td width="33.33%" style="border: 0;" valign="top">

![Morph icon](./3d-sdf-op-morph.png "Morph")

<b>In:</b> SDF function &gt; Operator

</td>
<td width="100.00%" style="border: 0;" valign="top">

## Description

Returns the linear interpolation between a base SDF shape and a target SDF shape according to an adjustable mix factor.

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
| <b>Base SDF</b> *Float* | The base SDF shape. |
| <b>Target SDF</b> *Float* | The target SDF shape. |
| <b>Mix factor</b> *Float* | The mix factor used to morph the input shapes, where 0 is the base shape, and 1 the target shape. |
