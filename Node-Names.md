The node name customization features allow you to control how file names are displayed in your graph, making it easier to focus on relevant information.

# CSS Bridge

The [bridge provided by the core graph view](https://publish.obsidian.md/hub/04+-+Guides%2C+Workflows%2C+%26+Courses/Guides/Graph+view+customization) only covers color. I provide a new class to custom the text with CSS, with the class `.graph-view.node-text`.

The following CSS rules are supported, with the following default values:
```css
.graph-view.node-text {
    font-family: var(--font-text);
    font-style: normal;   /* normal | italic | oblique */
    font-variant: normal; /* normal | small-caps */
    font-weight: normal;  /* normal | bold | bolder | lighter | 100 | 200 | 300 | 400 | 500 | 600 | 700 | 800 | 900 */
    letter-spacing: 0px;  /* needs to have the "px" unit */
}
```

For example, if you want to use the interface font instead of the editor font, you can use the folowwing snippet:
```css
.graph-view.node-text {
    font-family: var(--font-interface);
}
```

![using interface font for nodes names](https://github.com/user-attachments/assets/9e1348e2-d948-476f-afcb-756c1a75649d)


# Characters limit

Set a maximum number of characters to display for node names. This helps maintain a clean graph appearance when working with files that have long names.
The character limit applies after other name transformations have been applied. When a name exceeds the limit, it will be truncated.

# Filename only

Removes folder paths from displayed names, showing only the filename portion.

# Hide extensions

Removes file extensions from displayed names. This is particularly useful for attachment nodes and canvas files.

# Use Properties

Displays a property value instead of the filename when available. You can specify which properties to use (for example, "title" or "name"), and the plugin will check each note for these properties in the frontmatter or as an inline propertis if using Dataview. The first valid property found will be used.
If none of the specified property exist for a node, the plugin will fall back to the standard filename display.

# Add a background

Add a background to the node, of the same color as the graph view background, in order to make it more visible when it overlaps with other elements.

# Dynamic vertical offset

Displace the nodes names vertically relatively to the arrows sizes.

https://github.com/user-attachments/assets/fa8d9940-3e6d-4fc6-a5f9-4b831c7a6b03


# Vertical offset

Displace the nodes names vertically, by an offset. A positive offset will push the text further down from the node, which is useful to avoid overlapping with the arrow. A negative offset will move the text upward.
Reference values (interpolation is not linear):
- `5`: gap two times wider between node and text
- `0`: no change
- `-5`: no gap, the top of the text matches the bottom of the circle
- `-55`: text in the middle of the node
- `-105`: text above the node, with no gap
- `-110`: text above the node, with a gap (same as the default when text is below)

![Reference values for vertical offset](https://raw.githubusercontent.com/ElsaTam/obsidian-extended-graph/refs/heads/master/doc/images/vertical-offset-schema.webp)

Default (`0`): 
![default vertical offset](https://github.com/user-attachments/assets/909818ca-8ef1-4dad-ab65-d65fa7a7c901)

Positive offset (`10`):
![positive vertical offset](https://github.com/user-attachments/assets/0373b001-a636-4538-aa5d-a1bc8d68356d)

Negative offset (`-55`):
![negative vertical offset](https://github.com/user-attachments/assets/2163e602-3e1d-4ef1-9c82-73f168a6d4ff)
