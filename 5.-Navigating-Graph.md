# Navigation
Dragging in empty space pans the view, while dragging the zoom slider changes the size of the graph where 0.0 corresponds to the graph filling the view with a small margin.

# Selection
Clicking a node renders it selected, and a small pane appears at the bottom of the sidebar to view and download the data of this cluster. Similar functionality is available when clicking on edges.

# Technical Notes
Since the node renderer uses gl.POINTS to display nodes, nodes may disappear on some hardware when zoomed in very far. Saving to PDF should still display these nodes since it does not use WebGL.
