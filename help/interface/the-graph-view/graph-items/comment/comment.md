---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/interface/the-graph-view/graph-items/comment.html"
breadcrumb-title: ""
description: Add comments to Substance 3D Designer graphs to document your workflow and explain node connections.
helpx_creative_field: ""
helpx_description: Designer > Interface > Graph view > Graph items > Comment
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Comment
user-guide-description: ""
user-guide-title: ""
---

# Comment

<table>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Graph item: Comment](../graph-items.resources/graphatomic_comment.png "Graph item: Comment"){width="200px"}

</td>
<td width="100%" style="border: 0;" valign="top">

A comment is simply a piece of free-floating text that can be placed anywhere in a graph.

It is intended for annotating and explaining parts of a graph. Its <b>Description</b> property holds the text being displayed.

</td>
</tr>
</table>

>[!NOTE]
>
> Comments have automatic line breaking which aims to minimize their footprint in a graph.

## Creating comments

The default type of comment is placed independently of nodes in the graph.

It may be created in the following ways:

+++ Node menu

Press **Spacebar** in the Graph view to open the **Node menu**, and select the 'Comment' item in the list.

Type `comment` in the search field to surface the item and find it more quickly.

+++

+++ Shortcut

If a keyboard shortcut is mapped to the 'Comment' item in the [Preferences](../../../../interface/preferences-window/preferences-window.md), press that shortcut when the Graph View has focus.

+++

+++ Contextual menu

In the Graph View, press **RMB** on any object or in empty space and select the **Add Comment** option.

+++

+++ Graph toolbar

In the Graph View toolbar, click the 'Comment' button in the **Node Palette**.

+++

+++ Library

In the Library, select the **Graph Items** category then drag and drop the 'Comment' item into the Graph View.

+++

>[!TIP]
>
> When a comment is created, its 'Description' property automatically gains focus so you can immediately edit the comment's text.

## Parented comments

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

A parented comment is a comment that is *attached to a specific node* in the graph so that when the node is moved, the comment follows and when the node is deleted, the comment is deleted along with it.

Comments that are created when a *single* node is currently selected, or through a single node's contextual menu, are parented to that node.

Hovering a parented comment will highlight the node it is attached to.

</td>
<td width="30%" style="border: 0;" valign="top">

![Comments: Parented comments](comment.resources/graph-comment_parented.gif "Comments: Parented comments"){zoomable="yes"}

</td>
</tr>
</table>

## HTML formatting

Text can be formatted using HTML tags. This formatting is toggled using the ![](comment.resources/graph-frames_html-markup-button.png) <b>HTML markup</b> button in the comment's <b>Description</b> property.

>[!TIP]
>
> Learn more about this feature in the <b>Description</b> section of the [Frames](../../../../interface/the-graph-view/graph-items/frame/frame.md) documentation.

![Comments: HTML markup](comment.resources/graph-comment_html-markup.gif "Comments: HTML markup"){zoomable="yes" align="center"}
