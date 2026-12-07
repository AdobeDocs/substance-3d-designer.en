---
title: "Shell"
description: "Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Node library > SDF function > Operator > Shell"
---

# Shell

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Shell icon](./3d-sdf-op-shell.png "Shell")

**In:** SDF function > Operator

</td>
<td width="70%" style="border: 0;" valign="top">

## Description

Makes an SDF shape hollow, with adjustable thickness for its resulting envelope.

</td>
</tr>
</table>

>[!INFO]
> 
> To learn more about concepts and workflows involving SDF functions, go to the dedicated page: [Working with SDF functions](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Inputs

| Name | Description |
| :-- | :-- |
| **SDF** *Float* | The input SDF shape. |
| **Thickness** *Float* | The thickness of the shell, applied both inwards and outwards.<br>The shell is rounded when thickness is increased.<br><br><i>Default: 0.02</i> |
