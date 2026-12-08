---
title: "Offset"
description: "Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Node library > SDF function > Transform > Offset"
---

# Offset

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Offset icon](./3d-sdf-transform-offset.png "Offset")

**In:** SDF function > Transform

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Offset an SDF shape along a vector.

</td>
</tr>
</table>

| Name | Description |
| :--- | :--- |
| **SDF** *Float* | The input SDF shape. |
| **Offset** *Float3* | The distance the SDF shape will be offset in the X, Y, Z directions.<br><br><i>Default: (0, 0, 0)</i> |
| **P** *Float3* | The transformed world space position. Use this input to apply additional transformations using the <b>Offset P</b> and <b>Rotate P</b> nodes.<br><br><i>Default: The untransformed world space position.</i> |
