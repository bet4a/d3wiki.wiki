## [<samp>d3</samp> (Core)](core)
### [Selections](Selections)
#### [Selecting elements](Selections#selecting-elements)
* <code>d3.[select](Selections#d3_select)(<var>selector</var>||<var>node</var>)</code>: subselect a descendant element for each selected element
* <code>d3.[selectAll](Selections#d3_selectAll)(<var>selector</var>||<var>nodes</var>)</code>: subselect multiple descendants for each selected element

#### [Operating on Selections](Selections#operating-on-selections)
##### [Content](Selections#content)
* <code><var>selection</var>.[attr](Selections#attr)(<var>name</var>[, <var>value</var>])</code>: get or set attribute values
* <code><var>selection</var>.[classed](Selections#classed)(<var>name</var>[, <var>value</var>])</code>: add or remove CSS classes
* <code><var>selection</var>.[style](Selections#style)(<var>name</var>[, <var>value</var>[, <var>priority</var>]])</code>: get or set style properties
* <code><var>selection</var>.[property](Selections#property)(<var>name</var>[, <var>value</var>])</code>: get or set raw properties
* <code><var>selection</var>.[text](Selections#text)([<var>value</var>])</code>: get or set text content
* <code><var>selection</var>.[html](Selections#html)([<var>value</var>])</code>: get or set inner HTML content
* <code><var>selection</var>.[append](Selections#append)(<var>name</var>)</code>: create and append new elements
* <code><var>selection</var>.[insert](Selections#insert)(<var>name</var>[, <var>before</var>])</code>: create and insert new elements before existing elements
* <code><var>selection</var>.[remove](Selections#remove)()</code>: remove elements from the document

##### [Data](Selections#data)
* <code><var>selection</var>.[data](Selections#data)([<var>values</var>[, <var>key</var>]])</code>: get or set data for a group of elements, while computing a relational join
* <code><var>selection</var>.[enter](Selections#enter)()</code>: returns placeholders for missing elements
* <code><var>selection</var>.[exit](Selections#exit)()</code>: returns elements that are no longer needed
* <code><var>selection</var>.[filter](Selections#filter)(<var>selector</var>)</code>: filter a selection based on data
* <code><var>selection</var>.[datum](Selections#datum)([<var>value</var>])</code>: get or set data for individual elements, without computing a join
* <code><var>selection</var>.[sort](Selections#sort)([<var>comparator</var>])</code>: sort elements in the document based on data
* <code><var>selection</var>.[order](Selections#order)()</code>: reorders elements in the document to match the selection

##### [Animation & Interactions](Selections#animation--interaction)
* <code><var>selection</var>.[on](Selections#on)(<var>type</var>[, <var>listener</var>[, <var>capture</var>]])</code>: add or remove event listeners for interaction
* <code>d3.[event](Selections#event)</code>: access the current user event for interaction.
* <code>d3.[mouse](Selections#mouse)(<var>container</var>)</code>: gets the mouse position relative to a specified container