# Edge Color
* From nodes - all edges are colored as a linear gradient from their node source color to destination color. In the case of pie charts, these colors will be that of the largest slice
* Uniform - all edges are colored using the color picker
# Edge Opacity
This value defines how much the edge should be mixed with the background, where 1.0 indicates no mixing. It is not true transparency since edges still occlude each other.
# Edge Thickness
This value defines the proportion of the edge width the source and destination node radii, where 1.0 ensures the edge fully encloses it's connected nodes.

# Label Source
* None - all edge labels are hidden
* Points in common - all edge labels specify number of points in the intersection of the source and destination node clusters

# Label Color
* From background - automatically selects white or black to maximise readability
* Uniform - all label colors are set using the color picker

# Label Size
This value coincides with the actual page font size of the labels.

# Technical Notes
Due to the customisability of the edge widths, they they are drawn using geometry rather than gl.LINES. This can result in more noticeable aliasing for thin edges, so it is suggested the opacity be lowered. Rendering at higher resolutions and downsampling can eliminate these artefacts.