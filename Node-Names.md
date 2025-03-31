The node name customization features allow you to control how file names are displayed in your graph, making it easier to focus on relevant information.

# Characters limit

Set a maximum number of characters to display for node names. This helps maintain a clean graph appearance when working with files that have long names.
The character limit applies after other name transformations have been applied. When a name exceeds the limit, it will be truncated.

# Filename only

Removes folder paths from displayed names, showing only the filename portion.

# Hide extensions

Removes file extensions from displayed names. This is particularly useful for attachment nodes and canvas files.

# Use Property

Displays a property value instead of the filename when available. You can specify which property to use (for example, "title" or "name"), and the plugin will check each note for this property in the frontmatter or as an inline property if using Dataview.
If the specified property doesn't exist for a node, the plugin will fall back to the standard filename display.