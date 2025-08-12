# Unresolved nodes

Unresolved nodes are nodes created by unresolved links. By default, they are dislayed with some transparency. With the settings "Border of unresolved nodes", you can choose to display only a bordered circle. The thickness of the border will be defined by the selected value between 0 (excluded, but would correspond to zero border) and 1 (full disk).
You can leave the setting empty if you want to keep the default.

In the example below, a value of `0.1` is used.

![unresolved border node](https://github.com/user-attachments/assets/15a2ce91-8715-4994-b201-f76beed691d8)

# Invert arrows

The "invert arrows" feature allows you to invert the arrows on links between nodes, changing how relationships are visually represented in your graph.
When enabled, link arrows will point in the opposite direction from the default behavior.

> [!WARNING]
> If you use statistical visualization, this doesn't affect them. You have to enable the [corresponding option](https://github.com/ElsaTam/obsidian-extended-graph/wiki/Statistical-visualization#reverse-graph-to-compute-node-statistics) for the statistics computations.

# Color link based on source

The color of a link is updated to match the node source (or one of them, is the link is bidirectional).

<img width="282" alt="color link based on source" src="https://github.com/user-attachments/assets/58e51139-70db-4cab-9213-8e5f814965fd" />

# No line highlight

Remove the effect highlighting links of the node being targeted by the cursor

Default:
<img height="200" src="https://github.com/user-attachments/assets/61577e13-6e28-498f-8837-0ac0b3adca7a"/>

Enabled:
<img height="200" src="https://github.com/user-attachments/assets/4e0504fd-94f2-4684-a315-23116edb9c87"/>


# Spread arcs

If you have arcs on your graph (for tags or properties), this option will distribute colored arcs around nodes circumferences to utilize available space more effectively. It is particularly useful for nodes with multiple tags or properties, ensuring all arcs remain visible and distinguishable.

# Weight arc length

Adjusts arc lengths based on the frequency of their associated values. When enabled, more common tags/properties get longer arcs, while less common ones get shorter arcs.

**Requirement**: "Spread arcs" must be enabled for this feature to function


In the below screenshots, the note `Ruth Shaw` has 3 times the tag `#cultist` and only once the tags `#hero` and `#people`.

![spread and weight arcs](https://github.com/user-attachments/assets/cd021de1-6e06-4ea2-acb8-e9d50d8084af)

![spread and weight arcs after filtering](https://github.com/user-attachments/assets/3a31c77b-6f95-4db6-98b7-0501d776f0e4)

# Fade in new elements

Tries to slowly fade in elements that are added by the plugin instead of showing them suddenly.

![gif](https://github.com/user-attachments/assets/950bb909-1329-462f-a0d5-223dcb6688cc)

# Animate dots on links

Hovering over a node triggers animated dots that flow along all connected links, showing the direction of information flow.

![Animate dots on links](https://github.com/user-attachments/assets/9c8ad6c2-88c7-4d69-a12c-c00926117110)

# Horizontal legend

Enable this option to display the legend block horizontally at the bottom of the graph view instead of vertically on the side.