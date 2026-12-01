---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/pixel-processor.html"
breadcrumb-title: ""
description: Use the Pixel Processor node to process individual pixels using custom expressions for advanced texture manipulation.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Pixel processor
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Pixel processor
user-guide-description: ""
user-guide-title: ""
hold: true
---

# Pixel processor

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Atomic node: Pixel processor](../atomic-nodes.resources/comp_pixelprocessor.png "Atomic node: Pixel processor"){width="200px"}

<b>In:</b> Atomic Nodes

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Generates an image where the value of each pixel is the result of the specified [Substance function graph](../../../../function-graphs/the-function-graph/the-function-graph.md).

The Pixel Processor allows you to execute a custom function for every pixel that is returned as output, on an optional input.

It is by far the most versatile node, as it allows any mathematical operation to be run and return results inside your graph.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="pixel-processor.resources/pixel-processor-tooltip.gif" alt="pixel-processor tooltip" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

Similar to [FX-Map](../../../../function-graphs/fxmaps/fxmaps.md), it requires to set up the internal functionality to perform anything. Where the Pixel processor differs from FX-Map is that it is not focused on placing patterns, with multiple functions controlling pattern shape and placement. Instead, a single function is run in parallel for every pixel, where each pixel is unaware of the calculation results of its neighbors.

The Pixel Processor is similar to the [Value processor](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/value-processor/value-processor.md), which runs on only single values and can provide a nice optimization compared to the Pixel processor.

For anybody used to creating [shader](../../../../learning-tutorials/essentials/glossary/glossary.md#s) functions in node-based editors, the Pixel processor should offer a familiar environment.

>[!TIP]
>
> See the [Sample projects](#sample-projects) section below for getting started with Pixel processors and [Substance function graphs](../../../../function-graphs/the-function-graph/the-function-graph.md).
> Working with this type of graph and performing mathematical operations is mandatory for getting anything out of this node.
>
> The [Value processor](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/value-processor/value-processor.md) node is also a good starting point for learning about .
> 
> We also recommend being familiar with the concept of [UVs](../../../../learning-tutorials/essentials/glossary/glossary.md#u), [texture sampling](../../../../learning-tutorials/essentials/glossary/glossary.md#t) and vectors.


## Parameters

|  |  |
| --- | --- |
| <b>Color mode</b> *Boolean* | Toggles between a grayscale and a color output image. |
| <b>Per pixel function</b> *Float/Float4* | [Substance function graph](../../../../function-graphs/the-function-graph/the-function-graph.md) evaluated per pixel in the output image.   Use the [Get Float2](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/get-nodes/get-nodes.md) node set to the <b>$pos</b> variable to access the [normalized](../../../../learning-tutorials/essentials/glossary/glossary.md#n) position of the current pixel. |

## Input connectors

|  |  |
| --- | --- |
| <b>Input image &#35;</b> *Grayscale/Color* | Use a [Sample color](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md) or [Sample grayscale](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md) node to access the values in the input of the specified index. |


## Examples

*Coming soon.*


## Sample projects

<table style="border: 0">
{{sample-pixel-processor}}
{{sample-pixel-processor-convolution}}
{{sample-pixel-processor-loop}}
{{sample-functions-in-sbs-graphs}}
</table>
