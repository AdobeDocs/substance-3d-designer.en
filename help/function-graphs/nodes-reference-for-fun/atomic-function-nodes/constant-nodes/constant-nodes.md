---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/constant-nodes.html"
breadcrumb-title: ""
description: Access constant nodes in Substance 3D Designer function graphs to define constant values and parameters.
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Constant
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Constant
user-guide-description: ""
user-guide-title: ""
---

# Constant

Constant nodes are a way to create a static value for use inside Substance function graphs. Unlike [variables](../../../../function-graphs/variables/variables.md), they cannot be modified externally.

Additionally, this page provides some extra information for each data type and common use cases.

## Integers

Constant integers generate whole numbers, and have a step of  1.

[They can be converted to Float,](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/cast-nodes/cast-nodes.md) which is recommended to do when performing any operation more complex than additions, subtractions and simple comparisons.

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Integer type icon](constant-nodes.resources/fn-constant-integer.png "Integer type icon")

</td>
<td width="80%" style="border: 0;" valign="top">

**Integer**

An integer has a single component. It is useful as an index for making selections, such as:

* Selecting an option presented to the user as a drop down menu. (See 'Drop down list' in [this page](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md))
* Selecting the input of a [Multi switch](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blending/multi-switch/multi-switch.md) node.

>[!IMPORTANT]
>
> **Negative integers** in parameter functions are *not supported*. See [this page](../../../../technical-issues/parameters-not-working/parameters-not-working-as-expected.md) in the 'Technical issues' section for a workaround.

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Integer2 type icon](constant-nodes.resources/fn-constant-integer2.png "Integer2 type icon")

</td>
<td width="80%" style="border: 0;" valign="top">

**Integer2**

An Integer2 node generates a static 2-component integer vector with `(X, Y)` components.  
It is used for example to set X and Y 2D tiling in a [Tile generator](../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/tile-generator/tile-generator.md).

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Integer3 type icon](constant-nodes.resources/fn-constant-integer3.png "Integer3 type icon")

</td>
<td width="80%" style="border: 0;" valign="top">

**Integer3**

An Integer3 node generates a static 3-component integer vector with `(X, Y, Z)` components.

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Integer4 type icon](constant-nodes.resources/fn-constant-integer4.png "Integer4 type icon")

</td>
<td width="80%" style="border: 0;" valign="top">

**Integer4**

An Integer4 node generates a static 4-component integer vector with `(X, Y, Z, W)` components.

</td>
</tr>
</table>

## Floats

Constant Floats generate fractional numbers, not whole numbers, which means they will always have values after the decimal sign, and can in- or decrease by steps smaller than 1. (Default: 0.01)

[Floats can be converted to Integers](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/cast-nodes/cast-nodes.md) but they will be rounded up or down to the nearest Integer, meaning data and accuracy is lost.

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Float type icon](constant-nodes.resources/fn-constant-float.png "Float type icon")

</td>
<td width="80%" style="border: 0;" valign="top">

**Float**

A Float, has a single component, the (1) is omitted from the name for brevity. Float is very common and used for any value that requires precise control in the form of a slider or angle.  
You can find it in almost every Node's parameters. It is also the preferred data type for a grayscale value!

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Float2 type icon](constant-nodes.resources/fn-constant-float2.png "Float2 type icon")

</td>
<td width="80%" style="border: 0;" valign="top">

**Float2**

A Float2 node generates a static 2-component Float Vector. Components are named `X, Y`.  
It is used for [sampling coordinates](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md), and for [transformation offsets](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/transforms/transforms.md)

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Float3 type icon](constant-nodes.resources/fn-constant-float3.png "Float3 type icon")

</td>
<td width="80%" style="border: 0;" valign="top">

**Float3**

A Float3 node generates a static 3-component Float Vector. Components are named `X,Y,Z`.  
It is mainly used to represent [3D scale coordinates](../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/cube-3d/cube-3d.md), and as a simpler way to store color without Alpha data.

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Float4 type icon](constant-nodes.resources/fn-constant-float4.png "Float4 type icon")

</td>
<td width="80%" style="border: 0;" valign="top">

**Float4**

A Float4 generates a static 4-component Float Vector.Components are named `X,Y,Z,W`.  
It is the preferred way to store and set [Color information, where XYZW data represents RGBA values.](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/uniform-color/uniform-color.md)

</td>
</tr>
</table>

## Others

Two additional data types exist inside Substance function graphs: booleans and strings. Strings were introduced alongside the [Text](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/text/text.md) node in Designer version 6.

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Boolean type icon](constant-nodes.resources/fn-constant-boolean.png "Boolean type icon")

</td>
<td width="80%" style="border: 0;" valign="top">

**Boolean**

A Boolean is the simplest data type there is, knowing only two states: `True` or `False`, `1` or `0`.  
It is represented by the color white. It is not possible to interchange between Boolean and Integer without [Casting](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/cast-nodes/cast-nodes.md), or by using [Logical nodes](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/logical-nodes/logical-nodes.md).

It is an excellent way to control the flow of a function or graph, using an [If/Else node](../control-nodes/control-nodes.md#ifelse).

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![String type icon](constant-nodes.resources/fn-constant-string.png "String type icon")

</td>
<td width="80%" style="border: 0;" valign="top">

**String**

A String node generates a static String, i.e. a piece of text.  
It generally can not be used much in conjunction with other function nodes. Its main goal is to function as a final output for the [Text node](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/text/text.md).

</td>
</tr>
</table>
