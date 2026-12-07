---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/interface/the-graph-view/graph-items/frame.html"
breadcrumb-title: ""
description: Use frames in Substance 3D Designer graph view to organize and group nodes for better visual clarity.
helpx_creative_field: ""
helpx_description: Designer > Interface > Graph view > Graph items > Frame
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Frame
user-guide-description: ""
user-guide-title: ""
---

# Frame

<table>
<tr style="border: 0;">
<td width="25.00%" style="border: 0;" valign="top">

![Graph item: Frame](../graph-items.resources/graphatomic_frame.png "Graph item: Frame"){width="200px"}

</td>
<td width="75.00%" style="border: 0;" valign="top">

A frame eases the readability and layout of graphs, by visually grouping objects in that graph and letting you easily move all those objects together.

For instance, frames can be named and colored so that the graph's structure comes out clearly when taking an overview, which is a great help as the complexity of a graph increases.

They can also be annotated and thus function as a documentation tool for explaining why some nodes were set up in a specific way.

</td>
</tr>
</table>

## Appearance

Depending on the position of the mouse cursor or whether it is part of a selection, a frame presents itself in different visual styles to let you know if and how you can interact with it.

+++ Default

By default, the frame is a rectangle with rounded corners filled with the color selected in its **Frame Color** property. A darker shade of that color is applied on the frame's outline.

The title set in the **Title** property rests in grey on the frame's top left corner.

![Frame (default state)](frame.resources/graph-frames-default.png "Frame (default state)"){width="512px" align="center"}

+++

+++ Header hover

When hovering the top of the frame, a header bar is displayed.

The frame may be moved by dragging that header bar or its title.

![Frame (hover state)](frame.resources/graph-frames-hover.png "Frame (hover state)"){width="512px" align="center"}

+++

+++ Selected

When selected, the outline of the frame is highlighted in blue. The outline gets thicker.

![Frame (selected state)](frame.resources/graph-frames-selected.png "Frame (selected state)"){width="512px" align="center"}

+++

## Creating frames

Frames may be added in any graph type, in any of the following ways:

+++ Node menu

Press **Spacebar** in the Graph view to open the **Node menu**, and select the 'Frame' item in the list.

Type `frame` in the search field to surface the item and find it more quickly.

+++

+++ Shortcut

If a keyboard shortcut is mapped to the 'Frame' item in the [Preferences](../../../../interface/preferences-window/preferences-window.md), press that shortcut when the Graph View has focus.

+++

+++ Contextual menu

In the Graph View, press <b>RMB</b> on any object or in empty space and select the <b>Add Frame</b> option.

+++

+++ Graph toolbar

In the Graph View toolbar, click the 'Frame' button in the <b>Node Palette</b>.

+++

+++ Library

In the Library, select the **Graph Items** category then drag and drop the 'Frame' item into the Graph View.

+++

### Framing selections

If a selection is active in a graph when a frame is created, that frame will be automatically adjusted to fully include the selected objects.

With that in mind, creating frames using a keyboard shortcut makes it even faster to frame content in a graph.

![Frames: Framing selections](frame.resources/graph-frames_creation.gif "Frames: Framing selections"){zoomable="yes" align="center"}

>[!TIP]
>
> When a frame is created, its 'Title' property automatically gains focus so you can immediately edit the frame's title.

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### Random coloring

When a frame is created, its color is set to a random hue by default.

This behavior can be toggled using a dedicated option in the **Graph** section of the [Preferences](../../../../interface/preferences-window/preferences-window.md#graph): 'Use random colors when creating new frames'.

</td>
<td width="40%" style="border: 0;" valign="top">

![graph-frames-random-colors.gif](frame.resources/graph-frames-random-colors.gif){zoomable="yes"}

</td>
</tr>
</table>


## Manipulating frames

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Frames may be <b>panned</b> by dragging its title or header bar, and <b>resized</b> by dragging any of its borders or corners.

The illustration highlights the interaction zones for panning (blue) and resizing (yellow).

</td>
<td width="40%" style="border: 0;" valign="top">

![Frames: Interaction zones](frame.resources/graph-frames_interaction-zones.png "Frames: Interaction zones")

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### Grid snapping

By default, a frame snaps to the medium grid when moved or resized.

Hold the <b>Ctrl</b> (Windows) / <b>Cmd</b> (macOS) key to shift this snapping to the small grid for finer adjustments.

</td>
<td width="40%" style="border: 0;" valign="top">

![Frames: Grid snapping](frame.resources/graph-frames_grid-snapping.gif "Frames: Grid snapping"){zoomable="yes"}

</td>
</tr>
</table>

## Properties

When a frame is selected, the following properties are available in the [Properties](../../../../interface/properties/properties.md) dock:

+++ Title

The **Title** resting on the top left of the frame. Its visibility of the title can be toggled on or off by using the **Title Visible** property.

The size of the title can be locked at a minimum screen size so its stays readable when zooming out of the graph. You may do this by checking the 'Frame titles' option in the **Information** drop down of the [Graph view](../../../../interface/the-graph-view/the-graph-view.md) toolbar.

![Frames: Title](frame.resources/graph_frames_title.gif "Frames: Title"){zoomable="yes"}

+++

+++ Description

The **Description** is an optional, additional piece of text that may be used to annotate the frame's content.

The text can be formatted using HTML tags. This formatting is toggled by clicking the ![](frame.resources/graph-frames_html-markup-button.png) **HTML markup** button.

Learn more in the Description section below.

![Frames: Description](frame.resources/graph-frames_description.gif "Frames: Description"){zoomable="yes"}

+++

+++ Color

The **Frame Color** is used to fill the frame in the Graph view. When the frame is created, the color is [set randomly](#random-coloring) by default. 

Use the color picker to edit the color. The color's alpha channel control the *opacity* of the frame, where a value of 0 means the frame is fully transparent.

![Frames: Color](frame.resources/graph-frames_colour.gif "Frames: Color"){zoomable="yes"}

+++

## Description

A frame can be annotated with a text that will be placed inside the frame. The text is aligned to the left and starts in the frame's top left corner. Use the frame's [Description](#properties) property to edit that text.

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### Standard

The <b>Title</b> is shown in a bold font resting on the top left of the frame. The visibility of the title can be toggled on or off.

Its size can be locked at a minimum screen size so its stays readable when zooming out of the graph. You may do this by checking the 'Frame titles' option in the <b>Information</b> drop down of the [Graph view](../../../../interface/the-graph-view/the-graph-view.md) toolbar.

</td>
<td width="40%" style="border: 0;" valign="top">

![Frame (default description)](frame.resources/graph-frames-descr.png "Frame (default description)"){zoomable="yes"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### HTML formatting

Text can be formatted using HTML tags in the frame's **Description** property. Formatting must be enabled by using the ![](frame.resources/graph-frames_html-markup-button.png) **HTML markup** button in that same property.

</td>
<td width="40%" style="border: 0;" valign="top">

![Frame (HTML formatted description)](frame.resources/graph-frames-descr-html.png "Frame (HTML formatted description)"){zoomable="yes"}

</td>
</tr>
</table>

You may copy and paste this sample in the frame's Description property to test this feature for yourself:

```
<h2>HTML formatting</h2>

<p>This is a description formatted using <b>HTML markup</b>.</p>

<p>Formattig text makes it more <i>pleasant</i>, <font color="#CC8822">impactful</font> and <code>clearly structured</code> for users.</p>

<p><img src="image_filepath">  Images are also supported! <sup>How nice!</sup></p>
```

Here is a list of useful tags for formatting text:

+++ HTML formatting tags

|                          |                                             |
|--------------------------|---------------------------------------------|
| Bold                     | `<b>...</b>`                                |
| Italic                   | `<i>...</i>`                                |
| Color                    | `<font color="#4A567C">...</font>`          |
| Paragraph                | `<p>...</p>`                                |
| Line break               | `<br>`                                      |
| Headings                 | `<h1>...</h1>`, `<h2>...</h2>`, etc.        |
| Image                    | `<img src="{path_to_image}">`               |
| Superscript              | `<sub>...</sub>`                            |
| Unordered list (bullets) | `<ul>   <li>...</li>   <li>...</li>  </ul>` |
| Ordered list (numbers)   | `<ol>   <li>...</li>   <li>...</li>  </ol>` |
| Code                     | `<code>...</code>`                          |


+++

## Inclusion rules

An object is considered included in a frame if it meets its inclusion rule. These rules vary according to the object and special case. They are listed below.

The yellow symbol in each illustration represents the point or area that needs to be entirely within a frame's bounds for an object to be included in that frame.

+++ Nodes

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

The **center point** is used.

Badges, connectors and information displayed below the node are all ignored.

</td>
<td width="25%" style="border: 0;" valign="top">

![Frame inclusion: nodes](frame.resources/frame_inclusion_node.png "Frame inclusion: nodes")

</td>
</tr>
</table>

+++

+++ Docked nodes

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

The **center point** of the *host* node is used.

The host node is the node that a node is docked into.

If multiple nodes are docked into a chain, the host node of the last docked node is used for the entire chain.

</td>
<td width="40%" style="border: 0;" valign="top">

![Frame inclusion: docked nodes](frame.resources/frame_inclusion_node_docked.png "Frame inclusion: docked nodes")

</td>
</tr>
</table>

+++

+++ Tall nodes

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

Nodes may be of different heights, depending on their number of input or output connectors.

As connectors are displayed or hidden, added or removed, the node's height adjusts from its *center*.

</td>
<td width="25%" style="border: 0;" valign="top">

![Frame inclusion: tall nodes](frame.resources/frame_inclusion_node_tall.png "Frame inclusion: tall nodes")

</td>
</tr>
</table>

+++

+++ Dot nodes

The **center point** of the Dot is used.  
Connectors, portal icons and names are all ignored.

![Frame inclusion: Dot nodes](frame.resources/frame_inclusion_dot.png "Frame inclusion: Dot nodes")

+++

+++ Comments


<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

The **center point** of the comment's *bounding box* (yellow outline) is used.

Parented comments do not follow the inclusion rules for comments.  
Instead, the <b>center point</b> of the *parent* node is used.

Badges, connectors and information displayed below the node are all ignored.

</td>
<td width="50%" style="border: 0;" valign="top">

![Frame inclusion: comments](frame.resources/frame_inclusion_comment.png "Frame inclusion: comments")

</td>
</tr>
</table>

![Frame inclusion: parented comments](frame.resources/frame_inclusion_comment_parented.png "Frame inclusion: parented comments"){width="256px"}

+++

+++ Pins

The **tip** of the pin icon is used.

![Frame inclusion: navigation pins](frame.resources/frame_inclusion_pin.png "Frame inclusion: navigation pins")

+++

+++ Frames

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

The **bounding box** of the nested frame is used.

This means a nested frame must be entirely within another frame's bounds to be included in the latter.

The title is ignored.

</td>
<td width="40%" style="border: 0;" valign="top">

![Frame inclusion: nested frames](frame.resources/frame_inclusion_frame.png "Frame inclusion: nested frames")

</td>
</tr>
</table>

+++

## Fit size to content

![Frames: Fit size to content](frame.resources/graph-frames_fit-size-to-content.png "Frames: Fit size to content")

As you make adjustments in your graph, a frame may not be gracefully adjusted to its content anymore. In this case, it is possible to automatically adjust the position and size of the frame so it adjusts to the span of its content, with a padding of one medium grid cell.

To do this, click **RMB** on the frame's title or header bar – see [Appearance](#appearance) – and select the <b>Fit Size to Content</b> option in the contextual menu.

>[!NOTE]
>
> The option is available if at least *one* graph object meets the frame's [inclusion rules](../../../../interface/the-graph-view/graph-items/frame/frame.md).

<table style="border: 0">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

### Fitting the description text

If the frame has a description, its is adjusted to make use of any empty space next to the description, if possible.

If no included object can be fit into that space, the frame's height is adjusted further to accommodate the description.

</td>
<td style="border: 0;" valign="top">

![Frames: Fit size to content (with description)](frame.resources/graph-frames_fit-description.png "Frames: Fit size to content (with description)")

</td>
</tr>
</table>

+++ Example

![Frames: Fit size to content (GIF)](frame.resources/graph-frames_fit-size-to-content.gif "Frames: Fit size to content (GIF)"){width="80%" align="left" zoomable="yes"}

+++

## Auto-expand

![Frames: Auto-expand](frame.resources/graph-frames_auto-expand.png "Frames: Auto-expand")

As the graph grows, the frames' content may need to be rearranged. Nodes may shift to make room for additions or content may need to be spaced out more to promote readability.

To facilitate these adjustments, it is possible to automatically expand a frame when moving [included objects](#inclusion-rules): hold <b>Shift</b> at any point while moving an object to have the frame borders automatically adjust to keep that object within their bounds.

This also applies to selections that may include multiple objects. In that case, each object's host frame will be adjusted simultaneously.

If an object is not fully enclosed by the frame's bounds but still satisfies its [inclusion rule](#inclusion-rules), the frame is adjusted to fully enclose it with an additional padding of one medium grid cell as soon as the <b>Shift</b> key is pressed.

>[!NOTE]
>
> While the <b>Shift</b> key may be pressed or released at any point during the move to trigger or cancel the automatic adjustment of the frame, it *must* be held when completing the move to effectively apply the adjustment.

+++ Example

![Frames: Auto-expand (GIF)](frame.resources/graph-frames_auto-expand.gif "Frames: Auto-expand (GIF)"){width="80%" align="left" zoomable="yes"}

+++

## Interacting with frames and content independently

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Hold `Alt` (Windows, Linux) / `⌥` (macOS) before moving a frame to move it independently of its content. 
The frame's content will stay in place while the frame is moved.

</td>
<td width="40%" style="border: 0;" valign="top">

![Frames: Move frame only](frame.resources/graph-frames-move-frame-only.gif "Frames: Move frame only"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Hold `Alt` (Windows, Linux) / `⌥` (macOS) before drawing a marquee selection to ignore the frame in the selection.  
Only the frame's content will be added to the selection.

</td>
<td width="40%" style="border: 0;" valign="top">

![Frames: Marquee select content only](frame.resources/graph-frames-marquee-select-content-only.gif "Frames: Marquee select content only"){zoomable="yes"}

</td>
</tr>
</table>
