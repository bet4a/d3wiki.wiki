> [Wiki](Home) ▸ **API Reference**

Everything in D3 is scoped under the `d3` namespace.

D3 uses [semantic versioning](http://semver.org). You can find the current version of D3 as `d3.version`.

See one of:

* [Core](#d3-core): selections, transitions, data, localization, colors, etc.
  * [Selections](#selections): manipulate elements in the current document
  * [Transitions](#transitions): interpolate attributes and styles smoothly over time
  * [Arrays](#arrays): manipulate arrays and objects with ease
  * [Requests](#requests): load external data
  * [Formatting](#formatting): convert numbers, dates and other objects to strings
  * [Localization](#localization): control locale-specific behavior, such as number formatting
  * [Colors](#colors): parse and manipulate colors; work with color spaces
  * [Namespaces](#namespaces): extend D3's support for XML namespaces
  * [Math](#math): miscellaneous mathematical functions
  * [Internals](#internals): sundry utilities for extending D3
* [Scales](#d3scale-scales): convert between data and visual encodings
  * [Quantitative Scales](#quantitative-scales): for continuous input domains, such as numbers
  * [Ordinal Scales](#ordinal-scales): for discrete input domains, such as names or categories
  * [Time Scales](#time-scales): for time domains
* [SVG](#d3svg-svg): utilities for creating Scalable Vector Graphics
  * [Shapes](#shapes): generate geometric shapes and primitives in SVG
  * [Axes](#axes): generate standard axes for visualizations in SVG
  * [Controls](#controls): generate standard interactive visualization controls in SVG
* [Time](#d3time-time) - parse or format times, compute calendar intervals, etc.
  * [Time Formatting](#time-formatting): convert between times and strings
  * [Time Scales](#time-scales): compute visual encodings of times
  * [Time Intervals](#time-intervals): perform simple time arithmetic
* [Behaviors](#d3behavior-behaviors) - reusable interaction behaviors
* [Geography](#d3geo-geography) - project spherical coordinates, latitude & longitude math
* [Geometry](#d3geom-geometry) - utilities for 2D geometry, such as Voronoi diagrams and quadtrees
* [Layouts](#d3layout-layouts) - derive secondary data for positioning elements

---
## [d3 (Core)](core)

### [Selections](Selections)

#### [Selecting elements](Selections#selecting-elements)
* <code>[d3.**select**](Selections#d3_select)(<var>selector</var>||<var>node</var>)</code>: subselect a descendant element for each selected element
* <code>[d3.**selectAll**](Selections#d3_selectAll)(<var>selector</var>||<var>nodes</var>)</code>: subselect multiple descendants for each selected element

#### [Operating on Selections](Selections#operating-on-selections)

##### [Content](Selections#content)
* <code>[<var>selection</var>.**attr**](Selections#attr)(<var>name</var>[, <var>value</var>])</code>: get or set attribute values
* <code>[<var>selection</var>.**classed**](Selections#classed)(<var>name</var>[, <var>value</var>])</code>: add or remove CSS classes
* <code>[<var>selection</var>.**style**](Selections#style)(<var>name</var>[, <var>value</var>[, <var>priority</var>]])</code>: get or set style properties
* <code>[<var>selection</var>.**property**](Selections#property)(<var>name</var>[, <var>value</var>])</code>: get or set raw properties
* <code>[<var>selection</var>.**text**](Selections#text)([<var>value</var>])</code>: get or set text content
* <code>[<var>selection</var>.**html**](Selections#html)([<var>value</var>])</code>: get or set inner HTML content
* <code>[<var>selection</var>.**append**](Selections#append)(<var>name</var>)</code>: create and append new elements
* <code>[<var>selection</var>.**insert**](Selections#insert)(<var>name</var>[, <var>before</var>])</code>: create and insert new elements before existing elements
* <code>[<var>selection</var>.**remove**](Selections#remove)()</code>: remove elements from the document

##### [Data](Selections#data)
* <code>[<var>selection</var>.**data**](Selections#data)([<var>values</var>[, <var>key</var>]])</code>: get or set data for a group of elements, while computing a relational join
* <code>[<var>selection</var>.**enter**](Selections#enter)()</code>: returns placeholders for missing elements
* <code>[<var>selection</var>.**exit**](Selections#exit)()</code>: returns elements that are no longer needed
* <code>[<var>selection</var>.**filter**](Selections#filter)(<var>selector</var>)</code>: filter a selection based on data
* <code>[<var>selection</var>.**datum**](Selections#datum)([<var>value</var>])</code>: get or set data for individual elements, without computing a join
* <code>[<var>selection</var>.**sort**](Selections#sort)([<var>comparator</var>])</code>: sort elements in the document based on data
* <code>[<var>selection</var>.**order**](Selections#order)()</code>: reorders elements in the document to match the selection

##### [Animation & Interactions](Selections#animation--interaction)
* <code>[<var>selection</var>.**on**](Selections#on)(<var>type</var>[, <var>listener</var>[, <var>capture</var>]])</code>: add or remove event listeners for interaction
* <code>[d3.**event**](Selections#event)</code>: access the current user event for interaction.
* <code>[d3.**mouse**](Selections#mouse)(<var>container</var>)</code>: gets the mouse position relative to a specified container
* <code>[d3.**touch**](Selections#touch)(<var>container</var>[, <var>touches</var>], <var>identifier</var>)</code>: gets a touch position relative to a specified container
* <code>[d3.**touches**](Selections#touches)(<var>container</var>[, <var>touches</var>])</code>: gets the touch positions relative to a specified container
* <code>[<var>selection</var>.**transition**](Selections#transition)([<var>name</var>])</code>: start a transition on the selected elements
* <code>[<var>selection</var>.**interrupt**](Selections#interrupt)([<var>name</var>])</code>: immediately interrupt the current transition, if any

##### [Subselections](Selections#subselections)
* <code>[<var>selection</var>.**select**](Selections#select)(<var>selector</var>)</code>: subselect a descendant element for each selected element
* <code>[<var>selection</var>.**selectAll**](Selections#select)(var>selector</var>)</code>: subselect multiple descendants for each selected element

##### [Control](Selections#control)
* <code>[<var>selection</var>.**each**](Selections#each)(<var>function</var>)</code>: call a function for each selected element
* <code>[<var>selection</var>.**call**](Selections#call)(<var>function</var>[, <var>arguments...</var>])</code>: call a function passing in the current selection
* <code>[<var>selection</var>.**empty**](Selections#empty)()</code>: returns true if the selection is empty
* <code>[<var>selection</var>.**node**](Selections#node)()</code>: returns the first node in the selection
* <code>[<var>selection</var>.**size**](Selections#size)()</code>: returns the number of elements in the selection

##### [Extension](Selections#extension)
* <code>[<var>d3</var>.**selection**](Selections#d3_selection)()</code>: augment the selection prototype, or test instance types

### [Transitions](Transitions)

#### [Starting Transitions](Transitions#starting-transitions)
* <code>[d3.**transition**](Transitions#d3_transition)([<var>selection</var>], [<var>name</var>])</code>: start an animated transition
* <code>[<var>transition</var>.**delay**](Transitions#delay)([<var>delay</var>])</code>: specify per-element delay in milliseconds
* <code>[<var>transition</var>.**duration**](Transitions#duration)([<var>duration</var>])</code>: specify per-element duration in milliseconds
* <code>[<var>transition</var>.**ease**](Transitions#d3_transition)([<var>value</var>[, <var>arguments</var>]])</code>: specify transition easing function

#### [Operating on Transitions](Transitions#operating-on-transitions)
##### [Content](Transitions#content)
* <code>[<var>transition</var>.**attr**](Transitions#attr)(<var>name</var>, <var>value</var>)</code>: smoothly transition to the new attribute value
* <code>[<var>transition</var>.**attrTween**](Transitions#attr)(<var>name</var>, <var>tween</var>)</code>: smoothly transition between two attribute values
* <code>[<var>transition</var>.**style**](Transitions#style)(<var>name</var>, <var>value</var>[, <var>priority</var>])</code>: smoothly transition to the new style property value
* <code>[<var>transition</var>.**styleTween**](Transitions#styleTween)(<var>name</var>, <var>value</var>[, <var>priority</var>])</code>: smoothly transition between two style property values
* <code>[<var>transition</var>.**text**](Transitions#text)(<var>value</var>)</code>: set the text content when the transition starts
* <code>[<var>transition</var>.**tween**](Transitions#tween)(<var>name</var>, <var>factory</var>)</code>: specify a custom tween operator to run as part of the transition
* <code>[<var>transition</var>.**remove**](Transitions#remove)()</code>: remove selected elements at the end of a transition

##### [Subtransitions](Transitions#subtransitions)
* <code>[<var>transition</var>.**select**](Transitions#select)(<var>selector</var>)</code>: start a transition on a descendant element for each selected element
* <code>[<var>transition</var>.**selectAll**](Transitions#selectAll)(<var>selector</var>)</code>: start a transition on multiple descendants for each selected element
* <code>[<var>transition</var>.**transition**](Transitions#transition)()</code>: when this transition ends, start another one on the same elements

##### [Control](Transitions#control)
* <code>[<var>transition</var>.**each**](Transitions#each)([<var>type</var>, ]<var>listener</var>)</code>: add a listener for transition end events
* <code>[<var>transition</var>.**call**](Transitions#call)(<var>function</var>[, <var>arguments...</var>])</code>: call a function passing in the current transition
* <code>[<var>transition</var>.**empty**](Transitions#empty)()</code>: returns true if the transition is empty
* <code>[<var>transition</var>.**node**](Transitions#node)()</code>: returns the first node in the transition
* <code>[<var>transition</var>.**size**](Transitions#size)()</code>: returns the number of elements in the selection

#### [Easing](Transitions#easing)
* <code>[d3.**ease**](Transitions#d3_ease)(<var>type</var>[, <var>arguments...</var>])</code>: customize transition timing
* <code>[**ease**](Transitions#_ease)(<var>t</var>)</code>: a parametric easing function

#### [Timers](Transitions#timers)
* <code>[d3.**timer**](Transitions#d3_timer)(<var>function</var>[, <var>delay</var>[, <var>time</var>]]])</code>: start a custom animation timer
* <code>[d3.timer.**flush**](Transitions#d3_timer_flush)()</code>: immediately execute any zero-delay timers

#### [Interpolation](Transitions#interpolation)
* <code>[d3.**interpolate**](Transitions#d3_interpolate)(<var>a</var>, <var>b</var>)</code>: interpolate two values
* <code>[**interpolate**](Transitions#_interpolate)(<var>t</var>)</code>: a parametric interpolation function
* <code>[d3.**interpolateNumber**](Transitions#d3_interpolateNumber)(<var>a</var>, <var>b</var>)</code>: interpolate two numbers
* <code>[d3.**interpolateRound**](Transitions#d3_interpolateRound)(<var>a</var>, <var>b</var>)</code>: interpolate two integers
* <code>[d3.**interpolateString**](Transitions#d3_interpolateString)(<var>a</var>, <var>b</var>)</code>: interpolate two strings
* <code>[d3.**interpolateRgb**](Transitions#d3_interpolateRgb)(<var>a</var>, <var>b</var>)</code>: interpolate two RGB colors
* <code>[d3.**interpolateHsl**](Transitions#d3_interpolateHsl)(<var>a</var>, <var>b</var>)</code>: interpolate two HSL colors
* <code>[d3.**interpolateLab**](Transitions#d3_interpolateLab)(<var>a</var>, <var>b</var>)</code>: interpolate two L*a*b* colors
* <code>[d3.**interpolateHcl**](Transitions#d3_interpolateHcl)(<var>a</var>, <var>b</var>)</code>: interpolate two HCL colors
* <code>[d3.**interpolateArray**](Transitions#d3_interpolateArray)(<var>a</var>, <var>b</var>)</code>: interpolate two arrays of values
* <code>[d3.**interpolateObject**](Transitions#d3_interpolateObject)(<var>a</var>, <var>b</var>)</code>: interpolate two arbitrary objects
* <code>[d3.**interpolateTransform**](Transitions#d3_interpolateTransform)(<var>a</var>, <var>b</var>)</code>: interpolate two 2D matrix transforms
* <code>[d3.**interpolateZoom**](Transitions#d3_interpolateZoom)(<var>a</var>, <var>b</var>)</code>: zoom and pan between two points smoothly
* <code>[d3.**interpolators**](Transitions#d3_interpolators)</code>: register a custom interpolator

### [Arrays](arrays)
#### [Ordering](Arrays#ordering)
* <code>[d3.**ascending**](Arrays#d3_ascending)(<var>a</var>, <var>b</var>)</code>: compare two values for sorting
* <code>[d3.**descending**](Arrays#d3_descending)(<var>a</var>, <var>b</var>)</code>: compare two values for sorting
* <code>[d3.**min**](Arrays#d3_min)(<var>array</var>[, <var>accessor</var>])</code>: find the minimum value in an array
* <code>[d3.**max**](Arrays#d3_max)(<var>array</var>[, <var>accessor</var>])</code>: find the maximum value in an array
* <code>[d3.**extent**](Arrays#d3_extent)(<var>array</var>[, <var>accessor</var>])</code>: find the minimum and maximum value in an array
* <code>[d3.**sum**](Arrays#d3_sum)(<var>array</var>[, <var>accessor</var>])</code>: compute the sum of an array of numbers
* <code>[d3.**mean**](Arrays#d3_mean)(<var>array</var>[, <var>accessor</var>])</code>: compute the arithmetic mean of an array of numbers
* <code>[d3.**median**](Arrays#d3_median)(<var>array</var>[, <var>accessor</var>])</code>: compute the median of an array of numbers (the 0.5-quantile)
* <code>[d3.**quantile**](Arrays#d3_quantile)(<var>numbers</var>, <var>p</var>)</code>: compute a quantile for a sorted array of numbers
* <code>[d3.**variance**](Arrays#d3_variance)(<var>array</var>[, <var>accessor</var>])</code>: compute the variance of an array of numbers
* <code>[d3.**deviation**](Arrays#d3_deviation)(<var>array</var>[, <var>accessor</var>])</code>: compute the standard deviation of an array of numbers
* <code>[d3.**bisect**](Arrays#d3_bisect)(<var>array</var>, <var>x</var>[, <var>lo</var>[, <var>hi</var>]])</code>: search for a value in a sorted array
* <code>[d3.**bisectRight**](Arrays#d3_bisectRight)(<var>array</var>, <var>x</var>[, <var>lo</var>[, <var>hi</var>]])</code>: search for a value in a sorted array
* <code>[d3.**bisector**](Arrays#d3_bisector)(<var>accessor</var>||<var>comparator</var>)</code>: bisect using an accessor or comparator
* <code>[d3.**shuffle**](Arrays#d3_shuffle)(<var>array</var>[, <var>lo</var>[, <var>hi</var>]])</code>: randomize the order of an array

#### [Associative Arrays](Arrays#associative-arrays)
* <code>[d3.**keys**](Arrays#d3_keys)(<var>object</var>)</code>: list the keys of an associative array
* <code>[d3.**values**](Arrays#d3_values)(<var>object</var>)</code>: list the values of an associated array
* <code>[d3.**entries**](Arrays#d3_entries)(<var>object</var>)</code>: list the key-value entries of an associative array

##### [Maps](Arrays#maps)
* <code>[d3.**map**](Arrays#d3_map)([<var>object</var>][, <var>key</var>])</code>: a shim for ES6 maps, since objects are not hashes!
* <code>[<var>map</var>.**has**](Arrays#map_has)(<var>key</var>)</code>: returns true if the map contains the specified key
* <code>[<var>map</var>.**get**](Arrays#map_get)(<var>key</var>)</code>: returns the value for the specified key
* <code>[<var>map</var>.**set**](Arrays#map_set)(<var>key</var>, <var>value</var>)</code>: sets the value for the specified key
* <code>[<var>map</var>.**remove**](Arrays#map_remove)(<var>key</var>)</code>: removes the entry for specified key
* <code>[<var>map</var>.**keys**](Arrays#map_keys)()</code>: returns the map’s array of keys
* <code>[<var>map</var>.**values**](Arrays#map_values)()</code>: returns the map’s array of values
* <code>[<var>map</var>.**entries**](Arrays#map_entries)()</code>: returns the map’s array of entries (key-values objects)
* <code>[<var>map</var>.**forEach**](Arrays#map_forEach)(<var>function</var>)</code>: calls the specified function for each entry in the map
* <code>[<var>map</var>.**empty**](Arrays#map_empty)()</code>: returns false if the map has at least one entry
* <code>[<var>map</var>.**size**](Arrays#map_size)()</code>: returns the number of entries in the map

##### [Sets](Arrays#sets)
* <code>[d3.**set**](Arrays#d3_set)([<var>array</var>])</code>: a shim for ES6 sets, since objects are not hashes!
* <code>[<var>set</var>.**has**](Arrays#set_has)(<var>value</var>)</code>: returns true if the set contains the specified value
* <code>[<var>set</var>.**add**](Arrays#set_add)(<var>value</var>)</code>: adds the specified value
* <code>[<var>set</var>.**remove**](Arrays#set_remove)(<var>value</var>)</code>: removes the specified value
* <code>[<var>set</var>.**values**](Arrays#set_values)()</code>: returns the set’s array of values
* <code>[<var>set</var>.**forEach**](Arrays#set_forEach)(<var>function</var>)</code>: calls the specified function for each value in the set
* <code>[<var>set</var>.**empty**](Arrays#set_empty)()</code>: returns true if the set has at least one value
* <code>[<var>set</var>.**size**](Arrays#set_size)()</code>: returns the number of values in the set

#### [Array Operators](Arrays#array-operators)
* <code>[d3.**merge**](Arrays#d3_merge)(<var>arrays</var>)</code>: merge multiple arrays into one array
* <code>[d3.**range**](Arrays#d3_range)([<var>start</var>, ]<var>stop</var>[, <var>step</var>])</code>: generate a range of numeric values
* <code>[d3.**permute**](Arrays#d3_permute)(<var>array</var>, <var>indexes</var>)</code>: reorder an array of elements according to an array of indexes
* <code>[d3.**zip**](Arrays#d3_zip)(<var>arrays</var>...)</code>: transpose a variable number of arrays
* <code>[d3.**transpose**](Arrays#d3_transpose)(<var>matrix</var>)</code>: transpose an array of arrays
* <code>[d3.**pairs**](Arrays#d3_pairs)(<var>array</var>)</code>: returns an array of adjacent pairs of elements

##### [Nest](Arrays#nest)

### [Requests](Requests)

#### [XHR](Requests#xhr)

#### [Convenience Methods](Requests#convenience-methods)

## [d3.scale (Scales)](Scales)

### [Quantitative Scales](Quantitative-Scales)

#### [Linear Scales](Quantitative-Scales#linear-scales)

##### [Identity Scales](Quantitative-Scales#identity-scales)

#### [Power Scales](Quantitative-Scales#power-scales)

#### [Log Scales](Quantitative-Scales#log-scales)

#### [Quantize Scales](Quantitative-Scales#quantize-scales)

#### [Quantile Scales](Quantitative-Scales#quantile-scales)

#### [Threshold Scales](Quantitative-Scales#threshold-scales)

### [Ordinal Scales](Ordinal-Scales)

#### [ColorBrewer](Ordinal-Scales#colorbrewer)

### [Time Scales](Time-Scales)

## [d3.svg (SVG)](SVG)

### [Shapes](SVG-Shapes)

#### [SVG Elements](SVG-Shapes#svg-elements)

#### [Path Data Generators](SVG-Shapes#path-data-generators)

### [Axes](SVG-Axes)

#### [Axis](SVG-Axis#axis)

### [Controls](SVG-Controls)

#### [Brush](SVG-Controls#brush)

## [d3.time (Time)](Time)

### [Time Formatting](Time-Formatting)

### [Time Scales](Time-Scales)

### [Time Intervals](Time-Intervals)