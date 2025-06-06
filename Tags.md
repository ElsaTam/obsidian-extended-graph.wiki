The tag system allows you to filter and visualize nodes based on their tags, providing a powerful way to focus on specific aspects of your vault's structure. You can both filter the graph to show only notes with specific tags and visualize these tags directly on the graph using colored arcs around the nodes.

# Settings

The tag settings panel includes several key options.

## Global and local modes

![tags global and local](https://github.com/user-attachments/assets/6eddd217-8e31-4985-829c-378c8cd957f0)

- Toggle between global and local settings for tag visualization
- Local settings apply only to the local graph, while global settings will affect the whole graph

## None type ID

![tags none type](https://github.com/user-attachments/assets/5c79f235-e0f2-4d5f-b2fe-af11d51a2b60)

- Specify an ID that will be used when no tags are found for a node
- Default value: `none`

## Color configuration

- **Color palette**: Choose a predefined color scheme for your tags. The colormaps come from matplotlib. You can see more about them here: https://matplotlib.org/stable/users/explain/colors/colormaps.html
- **Specific colors**: Override the default palette by assigning custom colors to specific tags.

![tags palette](https://github.com/user-attachments/assets/81389ade-955e-4656-aaa1-7c4febf1e739)
![tags specific colors](https://github.com/user-attachments/assets/99c8ea84-cb5f-4083-aa24-3fb566fef2f0)

## Tags selection

- Choose which tags should be considered by the plugin
- Non selected tags will be ignored and not included in the graph

![tags selection](https://github.com/user-attachments/assets/213114e3-3d2b-48c2-9ce7-91c8033a1d4f)

## Arc visualization

![tags add arcs](https://github.com/user-attachments/assets/4ab3d195-7f59-4bd5-8498-6721c276db80)

- Toggle the "**Add arcs**" option to display colored arcs around nodes
- Each arc represents a different tag
- Multiple arcs indicate multiple tags on a single note

# Using the tag system

![tags in graph](https://github.com/user-attachments/assets/e9da4ac0-8ee7-4c60-8664-4c343d9a1a6c)

- Use the legend at the left side of the graph to toggle specific tags (the legend layout can be [changed to horizontal](https://github.com/ElsaTam/obsidian-extended-graph/wiki/Other-Display-Options#horizontal-legend))
- Clicking a tag in the legend toggles visibility of nodes with that tag
- Notes without any enabled tags are automatically hidden from the graph

If the legend is hidden, you can show it with the tags button:

![legend button](https://github.com/user-attachments/assets/8b44afaa-b5aa-4f2c-88f1-9b3aabdf6306)

By default, arcs length are computed to a fixed size relatively to the number of tags _in total_ (not just in the note), which allows the arc of a certain tag to always be placed at the same angle. You can change that in the [Other display options](https://github.com/ElsaTam/obsidian-extended-graph/wiki/Other-Display-Options#spread-arcs) section.