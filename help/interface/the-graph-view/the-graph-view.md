---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/interface/the-graph-view.html"
breadcrumb-title: ""
description: Learn how to use the graph view in Substance 3D Designer to create and edit node-based material graphs.
helpx_creative_field: ""
helpx_description: Designer > Interface > Graph view
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Graph view
user-guide-description: ""
user-guide-title: ""
---

# Graph view

This page presents the Graph view dock of Substance 3D Designer.

The graph view is the main window of [Substance 3D Designer](https://www.adobe.com/products/substance3d-designer.html), where you author and edit your graphs. The graph view has two main areas: a toolbar at the top, providing quick access to certain functions, and the actual graph area where nodes are placed.

The graph view is used for all graph types, but differs slightly between [Substance graphs](../../compositing-graphs/substance-compositing-graphs.md), [function graphs](../../function-graphs/function-graphs.md) and [FX-Map graphs](../../function-graphs/fxmaps/fxmaps.md), mainly in the toolbar area.

## Viewport navigation

The graph may be navigated using the following actions:

+++ Pan

Use <b>MMB / Ctrl+RMB</b> to pan the graph view. On a trackpad (macOS only), use <b>Two-finger swipe</b>.

![Panning in the graph view](the-graph-view.resources/navigating-pan.gif "Panning in the graph view"){width="512px"}

+++

+++ Zoom

Use <b>MouseWheel / Alt + RMB</b> to zoom at the position of cursor in the graph view. On a trackpad (macOS only), use <b>Two-finger pinch / Two-finger swipe while holding Cmd</b>.

![Zooming in the graph view](the-graph-view.resources/navigating-zoom.gif "Zooming in the graph view"){width="512px"}

>[!NOTE]
>
> Zoom direction
> 
> Each of the zooming methods is inverted with the other:
> 
> * Mouse wheel up *pulls* the graph view closer
> * Alt+RMB and drag up *pushes* the graph view away
> 
> The zoom direction can be inverted in the [Preferences](../../interface/preferences-window/preferences-window.md).

+++

+++ Focus

Focus on the selected node(s), or the whole graph if nothing is selected, with the <b>F key</b>.
Links are ignored: only nodes are considered in the framing.

![Focusing in the graph view](the-graph-view.resources/navigating-focus.gif "Focusing in the graph view"){width="512px"}

+++

+++ Navigation pins

You can jump to key parts of the graph using <b>Navigation pins </b> with the <b>F2 key</b>. See [graph items](#graph-items) below[.](../../interface/the-graph-view/graph-items/graph-items.md)

![Using navigation pins in the graph view](the-graph-view.resources/navigating-pins.gif "Using navigating pins in the graph view"){width="512px" zoomable="yes"}

+++

## Moving objects

Click LMB on a object (I.e., a node or graph item) then hold and drag the cursor to <b>move a node</b> around the graph. If more than one object is selected, all selected objects are moved along with the one under the cursor.

If the cursor <b>reaches a border</b> of the Graph View while moving objects, the view is panned in the direction of the cursor. Note that the pan is faster as the cursor moves further away from the border.  
This also applies to drawing selection boxes across Graph View borders.

By default, objects are <b>snapped to the grid</b> as they are moved. Hold Ctrl (Windows) / ⌘ (macOS) while moving objects to disable that snapping.

## Graph items

Several helper objects are available to help organize and navigate the graph, especially when as it grows into a complex network of nodes which can be challenging to read:

* <b>Dot nodes</b> let you reroute and merge connections, and can be used as <b>portals</b> to hide long or unwieldy connections;
* <b>Frames</b> helps you group nodes with a visible title and color-coding;
* <b>Comments</b> let you keep track of the purpose of a node or group of nodes, and make any other helpful annotations;
* <b>Navigation pins</b> enable the ability to quickly jump to points of interest in the graph.

>[!NOTE]
>
> Learn more in the [Graph items](../../interface/the-graph-view/graph-items/graph-items.md) section of this documentation.

## Graph contextual menu

When clicking RMB in empty space in the graph, a contextual menu appears and can include the following options:

| Option | Description |
|---|---|
| **Add node** | Open the Node menu to add a node in the graph. |
| **Add comment** | Add an unparented [Comment](../../interface/the-graph-view/graph-items/graph-items.md) graph object. |
| **Add frame** | Add a [Frame](../../interface/the-graph-view/graph-items/graph-items.md) graph object. |
| **Add pin** | Add a [Pin](../../interface/the-graph-view/graph-items/graph-items.md) graph object. |
| **Add Dot node** | Add a [Dot](../../interface/the-graph-view/graph-items/graph-items.md) node. |
| **View outputs in 3D view** | Assign all the graph's outputs to a material in the [3D view](../../interface/3d-view/3d-view.md) by matching usages. See [Interacting with the 3D view](#interacting-with-the-3d-view) below. |
| **Reset and view outputs in 3D view** | Reset a material in the [3D view](../../interface/3d-view/3d-view.md) and assign all the graph's outputs to that material by matching usages. See [Interacting with the 3D view](#interacting-with-the-3d-view) below. |
| **View output in 2D view** | Display one of the graph's outputs in the [2D view](../../interface/2d-view/2d-view.md). See [Interacting with the 2D view](#interacting-with-the-2d-view) below. |
| **Compute node thumbnails** | Trigger the computation of the result of all nodes in the graph – which will be stored in the [image cache](../../interface/preferences-window/preferences-window.md) – and use their first output as their thumbnail. |
| **Clear nodes thumbnails** | Clear the [image cache](../../interface/preferences-window/preferences-window.md) containing the result of all nodes in the graph, which in turn clears the node's thumbnails. |
| **Save package** | Save the package which contains this graph. |
| **Paste** | Paste the nodes currently copied in the clipboard, including their upstream connections, at the cursor's location. If the cursor is not in the Graph View viewport, the nodes are placed at the center of the viewport. |
| **Paste without link** | Paste the nodes currently copied in the clipboard, excluding their upstream connections, at the cursor's location. If the cursor is not in the Graph View viewport, the nodes are placed at the center of the viewport. |
| **Select all** | Select all nodes in the graph. |
| **Previous pin** | Navigate to the previous [Pin](../../interface/the-graph-view/graph-items/graph-items.md) object in the graph. |
| **Next pin** | Navigate to the next [Pin](../../interface/the-graph-view/graph-items/graph-items.md) object in the graph. |
| **Copy selection** | Copy the selected node(s), connection(s), and parameter value(s) to the clipboard. |
| **Delete selection** | Delete the selected node(s). |
| **Delete and relink** | Delete the selected node(s) and replace them by direct connections from their upstream nodes to their downstream nodes, if possible. |
| **Duplicate selection** | Duplicate the selected node(s) in the same graph, including their upstream connections, at the cursor's location. If the cursor is not in the Graph View viewport, the nodes are placed at the center of the viewport. |
| **Duplicate selection without link** | Duplicate the selected node(s) in the same graph, excluding their upstream connections, at the cursor's location. If the cursor is not in the Graph View viewport, the nodes are placed at the center of the viewport. |
| **Select upstream nodes** | Select all nodes upstream of the selected node(s). |
| **Select downstream nodes** | Select all nodes downstream of the selected node(s). |
| **Swap links** | Swap the connections between the selected pair of input and output connectors.<br><br>Only available when the selection includes two links, or three nodes where two of the nodes are connected to inputs of the same third node. |
| **Disable node/selection** | Disable the selected node(s) so they have no impact on the result of the stream. See **Disabling nodes** below. |

## Working with nodes

Graphs are primarily vessels for nodes which can ingest, generate and modifiy data then output it as the graph's result. Using nodes involve the following concepts and actions.

### Creating and managing nodes

Nodes can be placed in graphs in 5 ways, regardless of the graph type:

+++ From the node toolbar

Click or drag from an icon on the <b>node toolbar</b>. Only [Atomic nodes](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md) can be placed this way.

![Creating Atomic nodes from the toolbar](the-graph-view.resources/node-creation-toolbar.gif "Creating Atomic nodes from the toolbar"){width="512px" zoomable="yes"}

+++

+++ Add node action

Right-click on an empty area of the graph, and choose <b>Add node</b>. Only [Atomic nodes](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md) can be placed this way.

![Creating Atomic nodes by right clicking the graph](the-graph-view.resources/node-creation-rightclick.gif "Creating Atomic nodes by right clicking the graph"){width="512px" zoomable="yes"}

+++

+++ From the Library

Drag a thumbnail from the <b>Library view</b> into the graph view. This method works for[ all types of nodes, including node Instances](../../compositing-graphs/nodes-reference-for-com/node-library/node-library.md).

![Creating nodes from the Library](the-graph-view.resources/node-creation-library.gif "Creating nodes from the library"){width="512px" zoomable="yes"}

+++

+++ Node menu

Press <b>Spacebar</b> to access the <b>Node menu</b>.

![Creating nodes with the spacebar menu](the-graph-view.resources/node-creation-spacebar.gif "Creating nodes with the spacebar menu"){width="512px" zoomable="yes"}

+++

+++ Keyboard shortcuts

Use the <b>keyboard shortcut</b> mapped to a node. Mapping is performed in the [Preferences window](../../interface/preferences-window/preferences-window.md).

The node is created at the cursor's location in the Graph view.  
If the cursor is out of the viewport, the node is created at the center of the viewport.

![Creating nodes with keyboard shortcuts](the-graph-view.resources/node-creation-shortcuts.gif "Creating nodes with keyboard shortcuts"){width="512px"}

+++

If a node is placed when another node is selected, Designer will attempt to automatically connect the new node to the old node.  
This automatic connection always places the new node *after* the old one in the flow.

Removing nodes can be done in two ways, depending on how you want a lost link to be treated:

+++ Delete

Select a node and press <b>Delete</b>, or right-click and choose <b>Delete selection</b>. This breaks all existing connections, potentially leading to broken functionality.

![Deleting a node](the-graph-view.resources/node-deletion-delete.gif "Deleting a node"){width="512px"}

+++

+++ Delete and relink

Select a node and press <b>Backspace</b>, or right-click and choose <b>Delete and relink</b>. This attempts to keep links when possible, preventing broken functionality.

![Deleting and relinking a node](the-graph-view.resources/node-deletion-backspace.gif "Deleting and relinking a node"){width="512px" zoomable="yes"}

+++

<table>
<tr style="border: 0;">
<td width="100.00%" style="border: 0;" valign="top">

### Node menu

Pressing <b>Spacebar</b> in the Graph View displays the Node menu.

This menu provides access to all nodes in the [Library](../../interface/the-library/the-library.md) through a search interface and lets your favorite nodes so they appear on top of the list.

You may use the arrow keys to go through the search results. The lists *loops*, so that using the 'Up' arrow key on the first item goes to the last item.

Search is *fuzzy*, which means it is forgiving of small differences in the search term. E.g., 'Colour' vs 'Color', 'Normalize' vs 'Normalise', etc.

If a *single* node is selected in the graph, or the Node menu is spawned by dragging a node connector, the search results are automatically *filtered* based on the output type.  
For instance, only nodes with a [Primary Input](../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md) of type Grayscale are listed for an output of type Grayscale.

</td>
<td width="33.33%" style="border: 0;" valign="top">

![Graph view: Node menu](the-graph-view.resources/graph-node-menu_fuzzy-search.png "Graph view: Node menu")

</td>
</tr>
</table>

### SELECTING NODES

You may select one or more nodes to copy them, delete them, move them around the graph, etc.

To select a *single* node, place the cursor on the node and click LMB.

To select *multiple* nodes, the several methods are available:

+++ One-by-one

![Selecting nodes one by one](the-graph-view.resources/node-selection-onebyone.gif "Selecting nodes one by one"){width="512px"}

Hold <b>Ctrl</b> then click <b>LMB</b> on nodes. Unselected nodes are *added* to the selection, while selected nodes are *removed* from the selection.

+++

+++ Selection box

Click <b>LMB</b> on empty space in the graph, *hold then drag* the cursor to draw a selection box. Nodes *at least partially included* in the box are selected when releasing LMB.

![Selecting nodes with a selection box](the-graph-view.resources/node-selection-box.gif "Selecting nodes with a selection box"){width="512px" zoomable="yes"}

+++

+++ Upstream 

Click <b>RMB</b> on a node and select the <b>Select upstream nodes</b> option: the node and all nodes which are part of streams connected to the node's *inputs* are selected;

![Selecting upstream nodes](the-graph-view.resources/node-selection-upstream.gif "Selecting upstream nodes"){width="512px" zoomable="yes"}

+++

+++ Downstream

Click <b>RMB</b> on a node and select the <b>Select downstream nodes</b> option: the node and all nodes which are part of streams connected to the node's *outputs* are selected.

![Selecting downstream nodes](the-graph-view.resources/node-selection-downstream.gif "Selecting downstream nodes"){width="512px" zoomable="yes"}

+++

### Node contextual menu

When clicking RMB on a node, a contextual menu appears and can include the following options:

| Option | Description |
|---|---|
| **View output in 2D view** | Display one of the node's outputs in the [2D view](../../interface/2d-view/2d-view.md). See [Interacting with the 2D view](#interacting-with-the-2d-view) below. |
| **View in 3D view** | Assign all the node's outputs to a material in the [3D View](../../interface/3d-view/3d-view.md) by matching usages. See [Interacting with the 3D view](#interacting-with-the-3d-view) below. |
| **Reset and view in 3D view** | Reset a material in the [3D view](../../interface/3d-view/3d-view.md) and assign all the node's outputs to that material by matching usages. See [Interacting with the 3D view](#interacting-with-the-3d-view) below. |
| **View output in 3D view** | Assign a specific node output to a material in the [3D view](../../interface/3d-view/3d-view.md) by matching usages.<br><br>Available for [graph instance](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) nodes. |
| **Add comment** | Create a [Comment](../../interface/the-graph-view/graph-items/graph-items.md) graph object and parent it to this node. |
| **Add frame** | Create a [Frame](../../interface/the-graph-view/graph-items/graph-items.md) graph object and fit it to the selected node(s). |
| **Copy info to clipboard** | Copy the node's unique identifier (UID) to the clipboard. |
| **Expose parameters** | Display the [Expose node parameters](../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md) dialog for this node. |
| **Create** | Create input and/or output nodes for each of this node's inputs and/or outputs.<br><br>Available for [graph instance](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) nodes. |
| **Open reference** | Load the graph [referenced by this node](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) as a separate Graph view tab.<br><br>Available for [graph instance](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) nodes. |
| **Open reference in context** | Load the graph [referenced by this node](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) in the context of the current graph, as a breadcrumb in the existing Graph View tab.<br><br>Available for [graph instance](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) nodes when **Enable in-context editing** is checked in [Preferences](../../interface/preferences-window/preferences-window.md). |
| **Create graph from selection** | Copy the selected node(s) into a new graph. |
| **Copy selection** | Copy the selected node(s), connection(s), and parameter value(s) to the clipboard. |
| **Delete selection** | Delete the selected node(s). |
| **Delete and relink** | Delete the selected node(s) and replace them by direct connections from their upstream nodes to their downstream nodes, if possible. |
| **Duplicate selection** | Duplicate the selected node(s) in the same graph, including their upstream connections. |
| **Duplicate selection without link** | Duplicate the selected node(s) in the same graph, excluding their upstream connections. |
| **Select upstream nodes** | Select all nodes upstream of the selected node(s). |
| **Select downstream nodes** | Select all nodes downstream of the selected node(s). |
| **Swap link** | Swap the connections between the selected pair of input and output connectors.<br><br>Available when the selection includes two links. |
| **Disable node/selection** | Disable the node or selected node(s) so they have no impact on the result of the stream. See **Disabling nodes** below. |

>[!IMPORTANT]
>
> If *RMB* was clicked when the cursor is placed *over a node*, several of these contextual menu options will target *that* node, regardless of whether other nodes are currently *selected* in the graph.
> 
> Therefore, for a consistently predictable outcome it is recommended to always place the cursor over the node which is part of the selection you actually want to target with a contextual menu action.

### Connecting nodes

A node A's *output connector* can be connected to another node B's *input connector*, which will result in node B using the data output by A for performing its computations.

>[!NOTE]
>
> All of a node's connectors do *not* have to necessarily be connected. Leaving connectors bare results in the following:
> 
> * for a *input* connector: the node falls back to a default value set for that input;
> * for an *output* connector: the data is ignored and discarded when the graph is computed.

You may <b>create</b> a new link by clicking LMB on each of those connectors, in *any order*.  

![Connecting nodes](the-graph-view.resources/links-create.gif "Connecting nodes"){width="512px" zoomable="yes"}

Also, if a node B is created while a node A is selected, then the *first output* of node A will be automatically connected to the *primary input* of node B.

![Automatic connection to primary input](the-graph-view.resources/links-primaryinput.gif "Automatic connection to primary input"){width="512px" zoomable="yes"}

The following operations may be performed on *existing* links:

+++ Delete

Delete links by either clicking <b>LMB</b> on the link and pressing *Delete*<b>, </b>or by Alt-clicking on any connection that has links. Alt-clicking deletes all links on that connection.

![Deleting links](the-graph-view.resources/links-delete.gif "Deleting links"){width="512px"}

+++

+++ Duplicate

Duplicate links by holding <b>Ctrl</b>, clicking <b>LMB</b> on a connector and dragging the cursor. Click LMB on another connector to connect the link.

![Duplicating links](the-graph-view.resources/links-duplicate.gif "Duplicating links"){width="512px"}

+++

+++ Move

Links can be picked up and moved from a connector to another by holding <b>Shift</b>, clicking <b>LMB</b> on a connector and dragging the cursor. Click <b>LMB</b> on another connector to connect the link.

![Moving links](the-graph-view.resources/links-move.gif "Moving links"){width="512px"}

+++

### Disabling nodes

>[!NOTE]
>
> This only applies to [Substance graphs](../../compositing-graphs/substance-compositing-graphs.md).

Nodes can be disabled so they have *no effect* in the graph but do not need to be disconnected or deleted.

Disabled nodes have the following behaviour:

* They are displayed with the ![](the-graph-view.resources/graph-badge-disabled.png)&nbsp;&nbsp;<b>Disabled</b> badge, a *dashed outline*, and an interior *rerouting* link instead of a thumbnail;
* The nodes will output the data received in their *main input*;
* Disabled nodes can be *chained* together;
* Their properties and connections are *not modified*;
* Their disabled state is *saved* and persists across sessions;
* When publishing to SBSAR, the resulting file takes *into account* the disabled state of nodes – i.e. what you see is what you get.

You can disable a node or a group of selected nodes by using the <b>Shift+D</b> keystroke, or by right-clicking in the graph and selecting the <b>Disable node/Disable selection</b> item in the contextual menu.

![Disabling nodes](the-graph-view.resources/node-disabling.gif "Disabling nodes"){width="512px"}

>[!IMPORTANT]
>
> Only nodes which match the following criteria may be disabled:
> 
> * The node has at least *one input*
> * The node has only *one output*
> * The *types* of the main input and of the output must *match* – i.e. grayscale to grayscale, color to color
> * All selected nodes must have the *same state* – i.e. all must be enabled, the same rule applies for enabling them

## Interacting with the 2D view

>[!NOTE]
>
> This only applies to [Substance graphs](../../compositing-graphs/substance-compositing-graphs.md).

To display a node output in the [2D view](../../interface/2d-view/2d-view.md), double-click LMB on a node, or click RMB on the node and select the [View output in 2D view](#interacting-with-the-2d-view) option in the contextual menu. If the node has more than one output, select the desired output in the submenu.

You may display any of the graph outputs in the 2D view by clicking RMB on an empty area in the [Graph view](https://substance3d.adobe.com/), and selecting the [View output in 2D view](#interacting-with-the-2d-view) option in the contextual menu. If the graph has more than one output, select the desired output in the submenu.

## Interacting with the 3D view

>[!NOTE]
>
> This only applies to [Substance graphs](../../compositing-graphs/substance-compositing-graphs.md).

To apply an node output in the [3D view](../../interface/3d-view/3d-view.md), click RMB on a node and select the <b>View in 3D view</b> option in the contextual menu. If the node has more than one output, select the desired output in the submenu. Then choose a target channel of the shader currently used in the 3D view.

(*[Substance graph](../../compositing-graphs/substance-compositing-graphs.md) only*) You may apply all the graph outputs in the 3D view by clicking RMB on an empty area in the Graph view, and selecting the <b>View Outputs in 3D view</b> option in the contextual menu. Make sure one or more [Output](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) nodes are present in the graph and that it is [set up correctly](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md).

## Toolbars

>[!NOTE]
>
> The full list only applies to [Substance graphs](../../compositing-graphs/substance-compositing-graphs.md). Other graph types have a *limited set* of these options.

### Graph tools

The main toolbar can be found in every graph type, and provides general functions, as well as toggles for the visibility of the other toolbars. You can find these functions:

![](the-graph-view.resources/graphtools-focusselection.png) **Focus selection** (F)  
Focus view on selection, or whole scene if selection is empty.

![](the-graph-view.resources/graphtools-resetzoom.png) **Reset zoom** (Z)  
Bring back the current zoom level to it's default state, and centers the view on the middle of the graph. Can mean zooming in or out.

![](the-graph-view.resources/graphtools-exportview.png)&nbsp;&nbsp; **Export Graph view**  
</b>Exports the full graph at a 1:1 resolution as an image. Useful for sharing a screenshot of your entire graph.

![](the-graph-view.resources/graphtools-nodeinfo.png) **Node information**  
*- Display connector name:* Toggles the name display of each individual connector on a node.  
*- Display node badges:* Toggles node Badges on all nodes.  
*- Display node size:* Toggles node resolution display ([Substance graph](../../compositing-graphs/substance-compositing-graphs.md) only).  
*- Display timings:* Toggles display of millisecond timings for each node ([Substance graph](../../compositing-graphs/substance-compositing-graphs.md) only).  
*- Limit text scaling when zooming out:* Keeps the text of [graph items](../../interface/the-graph-view/graph-items/graph-items.md) at a constant screen size past a zoom threshold, which keeps the text clearly visible when zooming out.

![](the-graph-view.resources/image2020-6-26-16-26-52.png) **Node finder** (Ctrl+F)  
Enables a tool to find nodes, exposed parameters and other variables in the graph. Learn more in the [dedicated page](../../interface/the-graph-view/node-finder/node-finder.md).

![](the-graph-view.resources/graphtools-highlightflow.png) **Highlight flow**  
Highlight any nodes connected before, or after the currently selected node. Good for tracing a complex path of nodes.

![](the-graph-view.resources/graphtools-nodepalette.png) **Node palette**  
Shows or hide the node toolbar, see below.

![](the-graph-view.resources/graphtools-rectanglelinks.png) **Rectangle links**  
Switch between rounded or rectangular-shaped links between nodes. Not available for [FX-Maps.](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md)

![](the-graph-view.resources/graphtools-nodealignment.png) **Node alignment tools**  
Enables tools to arrange selected nodes in the graph. Learn more in the [dedicated page](../../interface/the-graph-view/node-alignment-tools/node-alignment-tools.md).

#### Substance graphs only

![](the-graph-view.resources/graphtools-parentsize.png) **Parent size**  
Toggles display of the Parent Resolution control settings, see below.

![](the-graph-view.resources/graphtools-linkmodes.png) **Link Creation Modes** (1, 2, 3)  
Choose between Standard (1), Material (2) and Compact Material (3) link creation modes to link node connectors individually or in batch. Learn more in the [dedicated page](../../interface/the-graph-view/link-creation-modes/link-creation-modes.md).

![](the-graph-view.resources/graphtools-timing.png) **Timings control**  
Lets you reset all nodes and reset all timings.

![](the-graph-view.resources/graph-cleaner.jpg) **Tools**  
*- Clean:* Removes all nodes which are part of a stream not connected to an [Output](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) node.  
*- Export outputs:* Opens the [Bitmap Export interface](../../compositing-graphs/exporting-bitmaps/exporting-bitmaps.md).  
*- Reexport outputs:* Performs the previous export operation again.  
*- PSD Exporter:* Opens the [PSD Exporter](../../compositing-graphs/exporting-psd-files/exporting-psd-files.md) interface.

![](the-graph-view.resources/graphtools-cache.png) **Node image cache**  
</b>Toggles display of the node image cache toggle, see below.

![](the-graph-view.resources/graph-cleaner.jpg) **Remove unused nodes**  
</b>Displays options for removing unused nodes in graphs, see below.

### Node palette

The node toolbar differs depending on the graph type:

[![Node palette](the-graph-view.resources/graphtools-nodepalette-substance.png)](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md)<br>
<b>[Substance graphs](../../compositing-graphs/substance-compositing-graphs.md):</b> see [atomic nodes](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md) and [graph items](../../interface/the-graph-view/graph-items/graph-items.md).


![Graph items palette](the-graph-view.resources/graphtools-nodepalette-function.png "Graph items palette")<br>
<b>[Substance function graphs](../../function-graphs/function-graphs.md):</b> see [graph items](../../interface/the-graph-view/graph-items/graph-items.md).


![FX-Map palette](the-graph-view.resources/graphtools-nodepalette-fxmap.png "FX-Map palette")<br>
<b>[FX-Map graphs](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md):</b> see [graph items.](../../interface/the-graph-view/graph-items/graph-items.md)

### Parent size

![Parent size toolbar](the-graph-view.resources/graphtools-parentsize.png "Parent size toolbar")

This toolbar is only available in [Substance graphs](../../compositing-graphs/substance-compositing-graphs.md), and sets the [Output size](../../compositing-graphs/output-size/output-size.md) of the graph's *parent*, which impacts the graph's Output size if it uses the *Relative to parent* [inheritance method](../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md).

Horizontal and vertical size are linked by default, but can be *unlinked* for non-square textures. Values can also be reset to the default value of 256 x 256.

### Node image cache

![Node image cache setting](the-graph-view.resources/graph-toolbar-node-cache.png "Node image cache setting")

This toggle the use of cache when computing nodes in [Substance graphs](../../compositing-graphs/substance-compositing-graphs.md).

When a node is computed, its output images are stored in memory – i.e., cache – so they can be *reused* when recomputing the graph if this node is not impacted by a change. This means only the part of the graph which actually changes gets recomputed.

The memory storage limit of this cache can be changed in the <b>General</b> section of the [Preferences](../../interface/preferences-window/preferences-window.md), under the <b>Memory</b> section.

Enabling this option results in a large boost to the overall responsiveness of graph computations, at the cost of a significant increase of Designer's memory usage.

### Remove unused nodes

![Remove unused nodes drop down menu](the-graph-view.resources/graph-cleaner-menu.jpg "Remove unused nodes drop down menu")

As you iterate in graphs and try things, some nodes which have no effect on the final result can get left behind. This adds clutter as well as wasteful computation since all nodes are evaluated in the first stages of graph rendering.

The ![](the-graph-view.resources/graph-cleaner.jpg) Remove unused nodes</b> tool deletes all nodes that are *not* part of a stream which *ends in an output* node. The only exception is *input* nodes since deleting these would change the interface of [instance nodes](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) referencing this graph.

![Remove unused nodes](the-graph-view.resources/graph-cleaner.gif "Remove unused nodes")

The first option applies the cleaning to the *current* graph exclusively.

If the current graph is a [Substance graph](../../compositing-graphs/substance-compositing-graphs.md), a second option is enabled which lets you *include all node parameter functions* in the cleaning process. This means if a [function graph](../../function-graphs/function-graphs.md) controlling a node parameter value has unused nodes, then that graph will be cleaned as well following the same rules.

After the cleaning has completed, a report dialog is displayed. You will find more details in the <b>Console</b>, as logs tagged `GraphCleaner`. These logs will include the number of removed nodes per graph and parameter functions.

Cleaning can be undone across all impacted graphs as a *single* action.
