# Node Selection

The node selection feature allows you to select multiple nodes simultaneously and perform bulk operations on them, making it easier to organize and manipulate large groups of nodes in your graph.

![node selection](https://github.com/user-attachments/assets/77c7152e-c71f-46ed-82bc-8907b8dcc37a)

# Selection Methods

## Rectangle Selection

- Hold **Shift** (configurable in settings) and click-drag with the left mouse button to draw a selection rectangle
- All nodes within the rectangle area will be selected
- The selection rectangle is visually indicated during the drag operation

## Command-Based Selection

Use the available commands to quickly select nodes:

- **Select All Nodes**: Selects every visible node in the current graph view
- **Invert Selection**: Reverses the current selection (selected nodes become unselected, unselected nodes become selected)

# Operations on Selected Nodes

Once you have nodes selected, you can perform the following bulk operations:

## Drag Multiple Nodes
- Click and drag any selected node to move all selected nodes together
- Maintains relative positioning between selected nodes during movement
- Useful for repositioning groups of related notes

## Pin Multiple Nodes
- Pin all selected nodes to their current positions simultaneously
- Prevents the selected nodes from moving when the graph is rearranged
- Particularly useful when combined with "Select All" to fix the entire graph layout (don't forget to save your state)

# Clearing Selection

You can clear the current selection in several ways:

- **Click**: Click anywhere in the graph
- **Press Escape**: Use the Escape key to quickly deselect all nodes
- **New selection**: Creating a new rectangle selection automatically clears the previous selection