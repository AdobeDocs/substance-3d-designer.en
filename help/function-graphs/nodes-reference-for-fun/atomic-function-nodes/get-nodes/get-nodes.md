---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/get-nodes.html"
breadcrumb-title: ""
description: Access Get nodes in Substance 3D Designer function graphs to retrieve variable values and data.
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Variables
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Variables
user-guide-description: ""
user-guide-title: ""
---

# Variables

Variables are a way of **storing values** to fetch it later (**Get**) and/or modify it (**Set**).

![Substance function graph - Get float](get-nodes.resources/assign-getfloat.gif "Substance function graph - Get float"){width="80%" zoomable="yes" align="center"}

What a Get node essentially does, is grab a dynamic Variable, and return it from the Get Nodes' output for use in a function. These Get nodes form the link between the Input Parameters defined in the [graph parameters](../../../../compositing-graphs/graph-parameters/graph-parameters.md) and [parameter functions](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md).

Every time you use a Get node, you must pick an available value from the dropdown menu. Get nodes will **grab a value of the corresponding type**. That means you will only see valid options in the menu of a Get node, you can never pick an invalid option. If a variable is not available, it means there's a type mismatch

There are a number of **built-in variables**: pre-defined special variables that you can not declare yourself. These are quite important, and for the nodes below it is listed what System variables are available.

When a parameter is [exposed](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md), it consists of applying a parameter function on it which only includes a Get node of the correct type.


## Get

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Get float2 - Icon](get-nodes.resources/fn_variables_getfloat2.png "Get float2 - Icon"){width="200px"}

</td>
<td width="75%" style="border: 0;" valign="top">

These nodes let you fetch the value of a variable which exists *in the current scope*.

The name of the variable being fetched is set in the Properties dock.

</td>
</tr>
</table>

'Get' nodes some limitations you need to be mindful of:

* **They are typed**, therefore you need to make sure the variable holds a value of the same type as the node. Type mismatches are reported in the Console.
* **They do not check for the existence of the variable** in the current scope. Unfound variables are reported in the Console.
* In complex functions using control flow nodes such as Sequence, be mindful about the **order in which you set and get variables**. When Designer detects a case of 'Get before Set', it is reported in the Console.

>[!NOTE]
>
> Several 'Get' nodes will offer built-in variables to access existing values according to the current context – E.g.: the current pixel position in a Pixel processor, the current tiling mode of a node, ...
> 
> All built-in variables are listed in [this dedicated page](../../../../function-graphs/variables/system-variables/system-variables.md).

### Get nodes

+++ Floats

<table style="border: 0; table-layout: fixed">
<tr style="border: 0">
<td width="25%" style="border: 0;" valign="top">

![Get float - Icon](get-nodes.resources/fn_variables_getfloat.png "Get float - Icon"){width="200px"}  
**Get Float**

</td>
<td width="25%" style="border: 0;" valign="top">

![Get float2 - Icon](get-nodes.resources/fn_variables_getfloat2.png "Get float2 - Icon"){width="200px"}  
**Get Float2**

</td>
<td width="25%" style="border: 0;" valign="top">


![Get float3 - Icon](get-nodes.resources/fn_variables_getfloat3.png "Get float3 - Icon"){width="200px"}  
**Get Float3**

</td>
<td width="25%" style="border: 0;" valign="top">

![Get float4 - Icon](get-nodes.resources/fn_variables_getfloat4.png "Get float4 - Icon"){width="200px"}  
**Get Float4**

</td>
</tr>
</table>

+++

+++ Integers

<table style="border: 0; table-layout: fixed">
<tr style="border: 0">
<td width="25%" style="border: 0;" valign="top">

![Get integer - Icon](get-nodes.resources/fn_variables_getint.png "Get integer - Icon"){width="200px"}
**Get Integer**

</td>
<td width="25%" style="border: 0;" valign="top">

![Get integer2 - Icon](get-nodes.resources/fn_variables_getint2.png "Get integer2 - Icon"){width="200px"}  
**Get Integer2**

</td>
<td width="25%" style="border: 0;" valign="top">

![Get integer3 - Icon](get-nodes.resources/fn_variables_getint3.png "Get integer3 - Icon"){width="200px"}  
**Get Integer3**

</td>
<td width="25%" style="border: 0;" valign="top">

![Get integer4 - Icon](get-nodes.resources/fn_variables_getint4.png "Get integer4 - Icon"){width="200px"}  
**Get Integer4**

</td>
</tr>
</table>

+++

+++ Others

<table style="border: 0; table-layout: fixed">
<tr style="border: 0">
<td width="25%" style="border: 0;" valign="top">

![Get boolean - Icon](get-nodes.resources/fn_variables_getboolean.png "Get boolean - Icon"){width="200px"}  
**Get Boolean**

</td>
<td width="25%" style="border: 0;" valign="top">

![Get string - Icon](get-nodes.resources/fn_variables_getstring.png "Get string - Icon"){width="200px"}  
**Get String**

</td>

<td width="25%" style="border: 0;" valign="top">
</td>
<td width="25%" style="border: 0;" valign="top">
</td>
</tr>
</table>

+++

## Set

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Set: Node icon](get-nodes.resources/fn_variables_set.png "Set: Node icon"){width="200px"}

</td>
<td width="75%" style="border: 0;" valign="top">

Description not yet available.

</td>
</tr>
</table>

## Is defined

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Is defined: Node icon](get-nodes.resources/fn_variables_isdefined.png "Is defined: Node icon"){width="200px"}

</td>
<td width="75%" style="border: 0;" valign="top">

Description not yet available.

</td>
</tr>
</table>
