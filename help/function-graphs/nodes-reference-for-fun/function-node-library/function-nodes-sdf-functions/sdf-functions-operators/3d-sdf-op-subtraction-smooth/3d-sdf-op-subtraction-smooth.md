---
title: "Subtraction smooth "
description: "Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Node library > SDF function > Operator > Subtraction smooth "
---

# Subtraction smooth 

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Subtraction smooth  icon](./3d-sdf-op-subtraction-smooth.png "Subtraction smooth ")

**In:** SDF function > Operator

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Subtracts the volume of the SDF 1 shape from the SDF 2 shape, with adjustable smoothing applied at the intersection of the two.

</td>
</tr>
</table>

>[!INFO]
> 
> To learn more about concepts and workflows involving SDF functions, go to the dedicated page: [Working with SDF functions](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Inputs

| Name | Description |
| :--- | :--- |
| <b>SDF 1</b> *Float* | The SDF shape being subtracted from. |
| <b>SDF 2</b> *Float* | The SDF shape being subtracted from the SDF 1 shape. |
| **Smoothness** *Float* | The smoothing applied at the intersection of the two shapes.<br><br><i>Note:</i> hard edges may appear where the smoothing radiuses intersect. |
