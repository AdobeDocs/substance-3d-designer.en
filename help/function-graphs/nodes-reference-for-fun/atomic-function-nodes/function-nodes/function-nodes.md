---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/function-nodes.html"
breadcrumb-title: ""
description: Access function nodes in Substance 3D Designer function graphs to call and execute custom function graphs.
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Function
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Function
user-guide-description: ""
user-guide-title: ""
---

# Function nodes

Function nodes transform the input value according to the mathematical function they represent.

Although their input connectors are generally not typed, they do not support all value types.

## Node list

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Pow node icon](function-nodes.resources/Pow_Node.jpg "Pow node icon")

</td>
<td width="75%" style="border: 0;" valign="top">

**Pow**

Returns the first input raised to the power of the second input: `X^Y`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![2Pow node icon](function-nodes.resources/2Pow_Node.jpg "2Pow node icon")

</td>
<td width="75%" style="border: 0;" valign="top">

**2Pow**

Returns 2 to the power of its input value: `2^X`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Square Root node icon](function-nodes.resources/SquareRoot_Node.jpg "Square Root node icon")

</td>
<td width="75%" style="border: 0;" valign="top">

**Square root**

Returns the square root of its input value: `√X`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Exponential node icon](function-nodes.resources/Exponential_Node.jpg "Exponential node icon")

</td>
<td width="75%" style="border: 0;" valign="top">

**Exponential**

Returns the exponential value of its input value: `e^X`  
`e` is approximately equal to 2.7182818.

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Logarithm node icon](function-nodes.resources/Logarithm_Node.jpg "Logarithm node icon")

</td>
<td width="75%" style="border: 0;" valign="top">

**Logarithm**

Returns the natural logarithm of its input value: `ln(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Logarithm Base 2 node icon](function-nodes.resources/LogarithmBase2_Node.jpg "Logarithm Base 2 node icon")

</td>
<td width="75%" style="border: 0;" valign="top">

**Logarithm base 2**

Returns the base 2 logarithm of its input value: `log2(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Absolute node icon](function-nodes.resources/Absolute_Node.jpg "Absolute node icon")

</td>
<td width="75%" style="border: 0;" valign="top">

**Absolute**

Returns the absolute value of its input: `abs(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Ceil node icon](function-nodes.resources/Ceil_Node.jpg "Ceil node icon")

</td>
<td width="75%" style="border: 0;" valign="top">

**Ceil**

Rounds its input value up. It returns the smallest integer value not less than X: `ceil(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Floor node icon](function-nodes.resources/Floor_Node.jpg "Floor node icon")

</td>
<td width="75%" style="border: 0;" valign="top">

**Floor**

Rounds its input value down. It returns the largest integer value not greater than X: `floor(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Linear Interpolation node icon](function-nodes.resources/LinearInterpolation_Node.jpg "Linear Interpolation node icon")

</td>
<td width="75%" style="border: 0;" valign="top">

**Linear interpolation**

Returns the linear interpolation between two values in function of a floating value: `(1 - X) * A + X * B`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Minimum node icon](function-nodes.resources/Minimum_Node.jpg "Minimum node icon")

</td>
<td width="75%" style="border: 0;" valign="top">

**Minimum**

Returns the lowest of the two input values: `min(A, B)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Maximum node icon](function-nodes.resources/Maximum_Node.jpg "Maximum node icon")

</td>
<td width="75%" style="border: 0;" valign="top">

**Maximum**

Returns the highest of the two input values: `max(A, B)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Cosine node icon](function-nodes.resources/Cosine_Node.jpg "Cosine node icon")

</td>
<td width="75%" style="border: 0;" valign="top">

**Cosine**

Returns the cosine of its input value in radians: `cos(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Sine node icon](function-nodes.resources/Sine_Node.jpg "Sine node icon")

</td>
<td width="75%" style="border: 0;" valign="top">

**Sine**

Returns the sine of its input value in radians: `sin(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Tangent node icon](function-nodes.resources/Tangent_Node.jpg "Tangent node icon")

</td>
<td width="75%" style="border: 0;" valign="top">

**Tangent**

Returns the tangent of its input value in radians: `tan(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Arc Tangent 2 node icon](function-nodes.resources/ArcTangent2_Node.jpg "Arc Tangent 2 node icon")

</td>
<td width="75%" style="border: 0;" valign="top">

**Arc tangent 2**

Returns the angle between the input 2D vector and the horizontal.

It is the reciprocal of the **Cartesian** function.  
It is not necessary to switch the X and Y component of the input vector as in the usual `atan2` function.

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Absolute node icon](function-nodes.resources/Absolute_Node.jpg "Absolute node icon")

</td>
<td width="75%" style="border: 0;" valign="top">

**Cartesian**

Converts polar coordinates to cartesian coordinates.

It is the reciprocal of the **Arc tangent 2** function:  `Length * Float2(cos(Angle), sin(Angle))`  
Polar coordinates are a distance from the origin and an angle in radians from the horizontal.

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Random node icon](function-nodes.resources/Random_Node.jpg "Random node icon")

</td>
<td width="75%" style="border: 0;" valign="top">

**Random**

Returns a random value between 0 and the input value `X`

</td>
</tr>
</table>
