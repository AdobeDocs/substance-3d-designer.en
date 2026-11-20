---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/substance-compositing-graphs.html"
breadcrumb-title: ""
description: Learn about Substance compositing graphs in Substance 3D Designer for creating procedural textures and material workflows.
helpx_creative_field: ""
helpx_description: Designer > Substance graphs
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Substance graphs
user-guide-description: ""
user-guide-title: ""
---

# Substance graphs

<table>
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

[![](substance-compositing-graphs.resources/graph-5.png){width="120px"}](https://substance3d.adobe.com/)

</td>
<td width="80%" style="border: 0;" valign="top">

Substance graphs are the main type of graph created in Substance 3D Designer. Their purpose is to **generate and process 2D image data** that is not constrained to a set resolution, color or shape. They are meant as extremely versatile image-processing and generation tools, not just static, pre-set results.

The results can be in the form of a simple black-and-white pattern, a filter that only runs on other images and doesn't generate content by itself, or even a full-fledged procedural material with multiple channels.

Substance graphs are [the most widely supported type of graph](../before-you-start/overview/overview.md), and can be exported and used in a plethora of different workflows.

</td>
</tr>
</table>

## Examples

Below you can find some typical examples of common usecases.

+++ Simple shape

![Simple shape in Substance graph](substance-compositing-graphs.resources/simpleshape.png "Simple shape in Substance graph"){width="80%" zoomable="yes" align="center"}

A simple mask shape for a decal is created by generating [a piece of text](../compositing-graphs/nodes-reference-for-com/atomic-nodes/text/text.md) and a [disc shape](../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape/shape.md), [extracting the edge](../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/edge-detect/edge-detect.md) from the disc and the finally [blending them together](../compositing-graphs/nodes-reference-for-com/atomic-nodes/blend/blend.md) before setting them as final [output](../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md).

The Text with the number, or the thickness of the edge can be exposed externally to make this a more dynamic graph.

+++

+++ Adjustment filter

![Adjustment filter in Substance graph](substance-compositing-graphs.resources/simplefilter.png "Adjustment filter in Substance graph"){width="80%" zoomable="yes" align="center"}

A filter graph takes a normal map as [input](../compositing-graphs/nodes-reference-for-com/atomic-nodes/input-color/input-color.md) (with a custom preview), [converts it to curvature](../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/curvature-smooth/curvature-smooth.md) and then [adjusts the contrast](../compositing-graphs/nodes-reference-for-com/node-library/filters/adjustments/histogram-scan/histogram-scan.md) to create a mask of convex edges as final [output](../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md).

The contrast values set in the Histogram can be exposed, making this a simple but useful filter in combination with the dynamic Input slot.

+++

+++ Full material

![Full material in Substance graph](substance-compositing-graphs.resources/simplematerial.png "Full material in Substance graph"){width="80%" zoomable="yes" align="center"}

A more complicated graph [blends two Base materials](../compositing-graphs/nodes-reference-for-com/node-library/material-filters/blending-material/material-blend/material-blend.md). One [Base material](../compositing-graphs/nodes-reference-for-com/node-library/material-filters/pbr-utilities/base-material/base-material.md) is kept simple, the other uses some custom inputs to add interest. A mask is used to determine which of the two materials appear where before being set as final [outputs](../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md).

This example makes use of [Link creation modes](../interface/the-graph-view/link-creation-modes/link-creation-modes.md) to simplify using multiple links.

+++
