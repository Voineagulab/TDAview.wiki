
# Node Color
Nodes may be coloured by a uniform value or continuous/categorical variables. The gradient picker behaviour depends on which option is selected. Furthermore, legends are generated to highlight the relationship between these colors and the data.

### Uniform
Nodes are colored by a single value.

The gradient picker acts like a simple color picker. Hue can be chosen using the strip on the right, saturation and brightness are decided by the circle's position within the square.

There is no legend for this option

### Continuous
Nodes are colored by the mean of their contained points for the variable chosen. These means are then normalised into a [0, 1] range where 0 is the leftermost side of the gradient and 1 the rightermost.

The gradient picker may be used to describe a gradient with no limitations on color, number or position of stops. Color stops may be added by double clicking on an empty part of the bar, or removed by double clicking directly on a stop. There must always be a minimum of two stops. Dragging stops repositions them. The currently selected stop is lighter, and editing the color picker's values modifies the properties of this stop.

The legend is a simple titled bar that show's the gradient chosen by the user. Minimum and maximum values are labeled at the left and right sides of the legend respectively.

### Categorical
Nodes are colored by a pie chart describing the proportional representation of categories for the points they contain.

The gradient picker behaves as a restricted multi-color chooser, where each step can be used to color an individual category. Note steps cannot be moved, added or removed.

# Node Size
* Uniform - all nodes are scaled to the same size.
* Number of points - all nodes are scaled to the number of points in their cluster
* Degree - all nodes are scaled to their number of edges
* Variable - all nodes are scaled to the mean of each cluster for a given _continuous_ variable

All values are normalised internally between a set minimum and maximum node size.

# Label Source
* None - all node labels are hidden
* Number of points - all node labels specify number of points in their cluster
* Degree - all node labels specify their number of edges
* Variable - all nodes labels specify the mean of each cluster for a given _continuous_ variable

# Label Color
* From background - automatically selects white or black to maximise readability
* Uniform - all label colors are set using the color picker

# Label Size
This value coincides with the actual page font size of the labels.

# Technical Notes
The node renderer is implemented in WebGL using ThreeJS and designed for accurate, anti-aliased pie charts at any zoom level with low-overhead color modification. As a result, colors are stored in a single 256 bit 1D texture, with nodes storing UV coordinates to this texture. Hence, for time complexity, changing the color is O(1) but changing the variable is O(n). Since linear filtering is used for sub-pixel accuracy, increasing the size of the texture is only important for gradients with a lot of stops. 

The number of categories for any given node is hardware-limited by the maximum attributes or maximum varyings available to the shader. The current approach is heavily dependant on branching and hence may be inefficient on old hardware - a separate shader could be written for continuous coloring for this reason.

While the WebGL approach should support very large graphs on recent hardware, labels still utilise HTML and hence panning, zooming and dragging nodes typically requires a full style recalculation.

Node labels are positioned by finding the maximum angle or "gap" between any two of its adjacent edges. Adjustments are made to this based on the contents of the label to prevent letters from overlapping with the node they pertain to. Other node or label overlaps are not considered for fast computation, but the force layout should intrinsically limit these occurrences.