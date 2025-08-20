After installing the plugin, you might need to reload Obsidian, if the plugin doesn't seem to load in your graph views.

# Configure features

Access the plugin settings to select the features you want to use:
- Show [[tags]] and use them to filter nodes.
- Show [[properties]] and use them to filter nodes.
- Assign [[links types]] types using properties and use them to filter links.
- Add [[images]] to nodes, or [[icons and emojis]]
- Change [[node shapes]] to use triangles, squares, stars, etc.
- Show [[folders]] area around nodes.
- Use [[statistical visualization]] options.
- Customize [[arrows]], [[node names]], and [[other display options]]
- and others

If you now you have a good computer, you can increase the number of maximum nodes in the [[Performances]] settings section. The default is 20, for security reasons, but it should be safe to increase it at least to 100 on most of computers. Still, I recommend to first try the plugin on a sub-portion of your graph, or in a local graph, where number of nodes is limited.

# Save your graph settings

Open the graph view.
When you will enable the plugin, you will be switched to the default state. By default, this state doesn't contain any saved settings and will be like a fresh new graph. If you want to keep your current graph settings:
1. Open the graph control panel ![image](https://github.com/user-attachments/assets/c4fe2fdd-6317-48b8-856e-ff1a5ed9cd97)
2. Expends the Extended Graph "Options" section
3. Click "Save for default state" ![image](https://github.com/user-attachments/assets/849d64c0-7389-4f44-9084-5a6e134d3f68)

Learn more here: [[Graph States]]


# Toggle plugin

By default, the plugin is disabled for new graphs to prevent performance issues. To activate it:
1. Click the ![plugin icon](https://github.com/user-attachments/assets/196ef14c-8777-4546-8220-eda1d6720ccc) button in the graph view.
2. If the graph contains too many nodes, the plugin will not enable itself. Adjust the node limit in settings (see [[Performances]]).

# Filter your graph

Display the legend by clicking the ![legend icon](https://github.com/user-attachments/assets/739276ee-0733-449f-ae37-cdc5bcf4a85e) icon. From there, you can toggle various links, tags, and properties according to your configured settings.

![](https://raw.githubusercontent.com/ElsaTam/obsidian-extended-graph/refs/heads/master/doc/images/interactives.webp)

# Save your state

Adjust the graph settings and filters using the interactive legend. Once you've configured a state you want to preserve, open the state panel (![state icon](https://github.com/user-attachments/assets/20b65000-c0f1-44a8-b7df-dd6d701cc7bd) icon) and save it as a new state by clicking the `+` button. Enter a name, confirm, and your current state will be saved so that you can quickly revisit anytime.

⚠️ Switching to a new state without saving changes will discard any unsaved settings.

Learn more here: [[Graph States]]