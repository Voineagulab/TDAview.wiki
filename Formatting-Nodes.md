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
# Label Source
# Label Color
# Label Size