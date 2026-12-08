---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/function-graphs/fxmaps/using-functions-in-fxmaps/using-the-set-sequence-nodes.html"
breadcrumb-title: ""
description: Learn how to use SetSequence nodes in FXMaps to create sequential patterns and procedural variations.
helpx_creative_field: ""
helpx_description: Designer > Function graphs > FXMaps > Using Functions in FXMaps > Using the SetSequence nodes
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Using the SetSequence nodes
user-guide-description: ""
user-guide-title: ""
---

# Using the Set/Sequence nodes

This page describes the **Set** and **Sequence** nodes, and provides an example use case in the context of **FX-Maps**.

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

## Overview

While working with functions in **FX-Maps**, you will occasionally be in situations where you want to output a value from a parameter's [Substance function graph](../../../../function-graphs/the-function-graph/the-function-graph.md), so you can *use it into another.* But by default a Substance function graph only outputs *one* value: the one which drives the related parameter.

</td>
<td width="40%" style="border: 0;" valign="top">

![Set and Sequence nodes](using-the-set-sequence-nodes.resources/image2017-3-17-15-5-5.png "Set and Sequence nodes")

</td>
</tr>
</table>

In this case, you may use the combination of **Set** and **Sequence** nodes, which will allow you to control variables across a single or multiple functions.

This process involves two steps:

1. The **Set** node will let you create a new variable so you can call it somewhere else and assign a value to it.
1. The **Sequence** node is used to execute the logic in step 1 in its entirety, *before executing another branch* of the graph – e.g. the logic actually involved in outputting the expected value for the current graph

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

## The Set node

The **Set** node lets you set a new variable and assign it the type and value connected to the node's *input*.

The *name* of the variable is input by the user in the node's properties.

By default, the variable set by this node is *only* accessible within the scope of the *parent* of this Substance function graph – e.g. the node which hosts the parameter defined by the function.

</td>
<td width="25%" style="border: 0;" valign="top">

![Set node](using-the-set-sequence-nodes.resources/image2017-3-17-15-12-52.png "Set node")

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

In this example, the variable name has been set to `myVariable` and its value is **1**.

</td>
<td width="40%" style="border: 0;" valign="top">

![Set node example](using-the-set-sequence-nodes.resources/image2018-8-30-17-45-35.png "Set node example"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

## The Sequence node

The **Sequence** node gives you control over the *execution flow* of Substance function graphs, by making sure the *first branch is fully executed before the second branch*.

The output of the *second branch* is then passed to the node's output.

</td>
<td width="25%" style="border: 0;" valign="top">

![Sequence node](using-the-set-sequence-nodes.resources/image2017-3-17-15-17-38.png "Sequence node")

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

In this example, the **Sequence** node is set as the output of the graph. The output of the function is thus the **0.5** value output by the **Float** node.

However, before that happens the **myVariable** variable is set with a float value of **1.0**. This variable may then be used *elsewhere* in the context of the node.

</td>
<td width="40%" style="border: 0;" valign="top">

![Sequence node example](using-the-set-sequence-nodes.resources/image2018-8-30-17-49-41.png "Sequence node example"){zoomable="yes"}

</td>
</tr>
</table>

**Sequence** nodes can be *chained* to control the graph's execution flow.

For instance, you may *set* a variable first, *update* its value at a later point then *read* its final value, while making sure these actions occur *in a specific order*.

![Sequence node chained](using-the-set-sequence-nodes.resources/image2018-8-30-17-52-27.png "Sequence node chained"){width="80%" zoomable="yes" align="center"}

## Variable visibility

Be aware that a declared variable is *not* accessible from anywhere!  
While a variable declared at a parent level can be accessible at child levels, the contrary is *not true*.

Thus, variables set in the node are *not* accessible at the graph level, while variables set at the graph's level *can* be accessed in its node's parameter functions.

For instance, this rule is at the core of *exposing a parameter*, for exposing actually involves these steps:

1. Creating a graph input parameter
1. Accessing it in the parameter's Substance function graph
1. Setting its value as the function's output

### Example

Let us build a small example: imagine that we want a <b>Quadrant</b> node's <b>Rotation</b> value to be influenced by the **Color/Luminosity** value: the brighter the luminosity, the more rotation.

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

What we will do is to make all the computation in the **Color/Luminosity** parameter function. This parameter will be computed *first* thus any variable set in it will be available to the other node parameters.

</td>
<td width="50%" style="border: 0;" valign="top">

![Quadrant properties](using-the-set-sequence-nodes.resources/image2018-8-30-18-1-6.png "Quadrant properties"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

Our function is going to be simple: the luminosity will be a random value between **0** and **1**, this value will be stored into the `myRotation` variable, then we set the value as the function's output.

This means the **Color/Luminosity** parameter's value will be random *and* be stored in the `myRotation` variable.

Note that the **Position** property is already defined by a random value, and an **Iterate** node is used to get multiple randomly placed patterns.

</td>
<td width="50%" style="border: 0;" valign="top">

![Quadrant's Color/Luminosity function](using-the-set-sequence-nodes.resources/image2018-8-30-18-4-46.png "Quadrant's Color/Luminosity function"){zoomable="yes"}

</td>
</tr>
</table>

![Patterns scattered](using-the-set-sequence-nodes.resources/image2018-8-30-18-5-30.png "Patterns scattered"){align="center"}

<table style="border: 0; table-layout: fixed;">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

Now that the `myRotation` variable exists and has a value, let us access the Substance function graph of the **Pattern Rotation** property.

</td>
<td width="50%" style="border: 0;" valign="top">

![Pattern rotation 's parameter function menu](using-the-set-sequence-nodes.resources/image2018-8-30-18-7-57.png "Pattern rotation 's parameter function menu")

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

In the function, we read the value of the `myRotation` parameter using a **Get Float** node – we know the variable contains a float value – and set it as the function's output.

The luminosity now also controls the rotation.

</td>
<td width="25%" style="border: 0;" valign="top">

![Pattern rotation's Get float output](using-the-set-sequence-nodes.resources/image2018-8-30-18-10-58.png "Pattern rotation's Get float output")

</td>
</tr>
</table>


![Patterns rotated](using-the-set-sequence-nodes.resources/image2018-8-30-18-12-25.png "Patterns rotated"){align="center"}
