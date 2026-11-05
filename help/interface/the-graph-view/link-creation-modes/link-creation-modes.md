---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/interface/the-graph-view/link-creation-modes.html"
breadcrumb-title: ""
description: Learn about link creation modes in Substance 3D Designer graph view for connecting nodes efficiently.
helpx_creative_field: ""
helpx_description: Designer > Interface > The graph view > Link creation modes
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Link creation modes
user-guide-description: ""
user-guide-title: ""
---

# Link creation modes

In Substance graphs, you may connect nodes using one of three modes:

<table style="table-layout:fixed">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![Link creation mode: standard](link-creation-modes.resources/link-creation-mode-standard.gif "Link creation mode: standard"){zoomable="yes"}  
*Click to enlarge*

</td>
<td style="border: 0;" valign="top">

![Link creation mode: material](link-creation-modes.resources/link-creation-mode-material.gif "Link creation mode: material"){zoomable="yes"}  
*Click to enlarge*

</td>
<td style="border: 0;" valign="top">

![Link creation mode: compact material](link-creation-modes.resources/link-creation-mode-compact-material.gif "Link creation mode: compact material"){zoomable="yes"}  
*Click to enlarge*

</td>
</tr>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![](link-creation-modes.resources/link-creation-mode-icon-standard.png) **Standard** (1)

No conditions are enforced.

</td>
<td style="border: 0;" valign="top">

![](link-creation-modes.resources/link-creation-mode-icon-material.png) **Material** (2)

Inputs and outputs are matched based on their usages.

If only one of the two has a usage, the connection is performed as in Standard mode.

</td>
<td style="border: 0;" valign="top">

![](link-creation-modes.resources/link-creation-mode-icon-compact.png) **Compact material** (3)

Same as Material.

Inputs and outputs belonging to a same *group* are collapsed.

</td>
</tr>
</table>

You can switch between modes at any moment in the graph toolbar by clicking on the ![](link-creation-modes.resources/link-creation-mode.png) **Link creation mode** button or with the keyboard shortcuts listed above.

In **Material** and **Compact material** modes, connections between inputs and outputs with *non-matching usages* are prohibited.

## The modes

|                 | ![link-creation-mode-icon-standard.png](link-creation-modes.resources/link-creation-mode-icon-standard.png)<br>Standard | ![link-creation-mode-icon-material.png](link-creation-modes.resources/link-creation-mode-icon-material.png)<br>Material                                      | ![link-creation-mode-icon-compact.png](link-creation-modes.resources/link-creation-mode-icon-compact.png)<br>Compact material |
|-----------------|-------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| **Inputs**      | All inputs are visible.                                                                                                 | All inputs are visible                                                                                                                                       | Only 1 input per group                                                                                                        |
| **Outputs**     | All outputs are visible.                                                                                                | All outputs are visible                                                                                                                                      | Only 1 output per group                                                                                                       |
| **Links**       | All links are visible.                                                                                                  | All links are visible                                                                                                                                        | Only 1 link per group (green)                                                                                                 |
| **Connections** | You connect links one by one.                                                                                           | You connect links together as a multi-link material group based on matching usages.<br>When a usage is present on one end, the connection is a Standard one. | You connect links together as a single-link material group.                                                                   |

{style="table-layout:fixed"}

## Assigning groups

<table>
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

You should assign groups to the graph's **Input** and **Output** nodes in order to use the **Material** and **Compact material** modes.

You assign a group in the **Attributes** parameters of the node, by filling the group name in the **Group** property. A group can be any string value, and links will be grouped if they share the *exact same*, case-sensitive group name.

Grouped inputs and outputs of a graph are denoted visually by being *enclosed in a dark capsule* on node instances referencing that graph.

</td>
<td width="25%" style="border: 0;" valign="top">

![Group capsule on node](link-creation-modes.resources/link-creation-mode-group-node.png "Group capsule on node"){zoomable="yes"}

</td>
</tr>
</table>

![Group attribute](link-creation-modes.resources/link-creation-mode-group.png "Group attribute"){zoomable="yes" align="center"}  
*Click to enlarge*

## Link matching with usage

Once links are grouped, individual inputs need to be matched with outputs. This is done through the **Usage** attribute of **Input** and **Output** nodes. If the usage between both input and output *matches*, a link will be created. If no matching usage is found, no link is made.

![Usage attribute](link-creation-modes.resources/link-creation-mode-usage.png "Usage attribute"){zoomable="yes" align="center"}  
*Click to enlarge*
