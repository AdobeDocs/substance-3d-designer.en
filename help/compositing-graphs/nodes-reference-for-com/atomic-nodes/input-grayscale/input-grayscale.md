---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/input-grayscale.html"
breadcrumb-title: ""
description: Use the Input grayscale node to create grayscale input parameters for Substance graphs that can be exposed and adjusted by users.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Input grayscale
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Input grayscale
user-guide-description: ""
user-guide-title: ""
hold: true
---

# Input grayscale

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Atomic node: Input grayscale](../atomic-nodes.resources/comp_inputgrayscale.png "Atomic node: Input grayscale"){width="200px"}

<b>In:</b> Atomic Nodes

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

## Description

Input nodes are a special type of node that creates a dynamic slot in your graph, allowing for any input to be connected once your Graph is used in another context.

Unlike [Output nodes](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md), you have to explicitly place either a Color, Grayscale or Value input. It is not possible to create your own "agnostic" inputs that change type depending on what is connected to them.

Input nodes are not as crucial as [Output nodes](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md): you can have perfectly functioning, advanced Graphs that have no need for an Input. Inputs are only used when you want to base your Graph or node Instance's result on an external input, for example when creating an [Instance](../../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) or a [Filter](https://experienceleague.adobe.com/en/docs/substance-3d-painter/using/effects/filter) for Substance 3D Painter.

See also: [Input color](../input-color/input-color.md), [Input value](../input-value/input-value.md)

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="input-grayscale.resources/input-grayscale-tooltip.gif" alt="Input grayscale tooltip" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

## Parameters

By default an Input Color or Grayscale returns black if nothing is plugged in. You can either set a different default value, or drag an existing [Bitmap Resource](../../../../resources/importing-linking-and-new/importing-linking-and-new-resources.md) from the [Explorer](../../../../interface/the-explorer-window/the-explorer-window.md) onto the Input node in your graph, to preview this data in the slot. This only works for Color and Grayscale Inputs. The default value is persistent when used in other contexts, the preview bitmap is discarded everywhere else.

If you want to see it with the outputs of another Graph, you'll have to either export that Graph to Bitmap for the above method, or make use of "In-Context" editing.

|  |  |
| --- | --- |
| <b>PKG resource path</b> *String* | Points to a custom bitmap resource for previewing. |
| <b>Default value</b> *Color/Grayscale/Value* | Lets you use another value than black as default input, if nothing is connected to this slot. |

## Attributes

|  |  |
| --- | --- |
| <b>Identifier</b> *String* | The only mandatory, unique Attribute. Can not contains spaces. This one is used for labeling inputs if no Label is set up, and for telling different outputs apart. Don't just leave these at "input\_1"! |
| <b>Description</b> *String* | Optional Description used in Designer's library and Painter's shelf. |
| <b>Label</b> *String* | UI Label used for nice labeling in Designer and Painter UI. Can contain spaces. Recommended to set up with a name similar to the Identifier, just with spacebars instead of underscores. |
| <b>User data</b> *String* | Additional, optional User Data that can be used for specific filtering operations, Basically a wildcard, custom data field. |
| <b>Group</b> *String* | Group Attribute used to group inputs together for Designer's [Link Creation Modes](../../../../interface/the-graph-view/link-creation-modes/link-creation-modes.md). Inputs with an identical (case-sensitive) Group Attribute, will be presented as a single connection in Compact Material Mode. |

## Inheritance

<table>
<tr style="border: 0;">
<td style="border: 0; vertical-align: top">

When multiple inputs are present, you need to pay attention to the way the graph will [inherit its Base parameters](../../../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md) from these inputs.  
Base parameters include, among others, the <b>Output Size</b>, <b>Output Format</b> and <b>Tiling Mode</b>.

An input can be defined as the [Primary input](../../../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md). This input then drives the attributes of all inputs which inheritance method is set to *Relative to parent*. This is the inheritance method *set by default* on Input nodes.

</td>
<td width="25%" style="border: 0;" valign="top">

![Primary input in Substance graph](input-grayscale.resources/node-primary-input.png)

</td>
</tr>
</table>

You may set an input node as a graph's Primary input by clicking *RMB* on the node and selecting the <b>Set as Primary input</b> option in the contextual menu.  
The Primary input of a node is marked with a *small dark dot in the connector* (circled in red in the example next to this section).

Alternatively, any input set to the *Relative to input* inheritance method will inherit the attributes from the node it is connected to, *regardless* of the Primary input.

Finally, you may override any value for a given attribute by setting its inheritance method to *Absolute*.

>[!TIP]
>
> To learn more about inheritance, go to the [Inheritance in Substance graphs](../../../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md) page of this documentation.

>[!IMPORTANT]
>
> The *Relative to input* inheritance method for Input nodes is *not supported* in [Substance 3D assets (SBSAR)](../../../publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md). Set all Input nodes' inheritance methods to *Relative to parent* before publishing your package.

## Integration attributes

Inputs are not directly sent to the 3D View, but their Usage Attributes are used by [Substance 3D Painter](https://experienceleague.adobe.com/en/docs/substance-3d-painter/using/home) for automatically filling slots with certain maps (mostly used with [Filters](https://experienceleague.adobe.com/en/docs/substance-3d-painter/using/effects/filter)).

Additionally the Usage attributes are also used with [Link Creation Modes](../../../../interface/the-graph-view/link-creation-modes/link-creation-modes.md), to match the correct input and output slots.

<b>Usage</b>

|  |  |
| --- | --- |
| <b>Component</b> *String* | This determines what channels are actually in the resulting input. This is a legacy setting this is not used by integrations and graphs anymore. |
| <b>Usage</b> *String* | Define a type or usage for this input. It indicates how other nodes should connect to this input.. |
| <b>Color space</b> *String* | Sets the colorspace this input should be interpreted in. |
