Graph states allow you to save and restore specific configurations of your graph view. This is essential for maintaining consistent visualizations across sessions.

# What gets saved

A graph state includes:
- Disabled tags
- Disabled properties
- Disabled link types
- Enabled folders
- Pinned node positions
- Core graph settings (search filter is not saved)

> [!IMPORTANT]
> Manual saving required!
>
> **Changes to your graph configuration are not automatically saved.** You must explicitly save your changes by clicking the save icon to preserve your current state.

# Managing states

First, you must display the state management bar.

![open state settings](https://github.com/user-attachments/assets/4f82f3d0-38fe-4e42-9205-f87ff2ecf15b)


## Saving a new state

![add state](https://github.com/user-attachments/assets/1826efb9-f4dc-4166-9292-8882370d5971)

1. Configure your graph as desired
2. Click the "add" icon
3. Provide a name for your state
4. Confirm to save

## Loading states

- Select a previously saved state from the state menu
- The graph will update to match the saved configuration

## Updating states

![update state](https://github.com/user-attachments/assets/d4d66459-bdb6-49b7-a98b-3661b09b8663)

1. Load an existing state
2. Make your modifications
3. Click the save icon to update the state
4. Changes will overwrite the previous configuration

## Starting state

By default, when enabling the extended graph view, no state is applied. You can change that in the plugin settings, with the "Starting state" dropdown.

## Changing the default state

The default state is protected and cannot be modified through regular saving or deletion. However, you can update its core settings using the "Save for default state" button found in the graph controls.

![Save for default state](https://github.com/user-attachments/assets/73182d1b-24c4-4650-9a0e-84eb56bc2d0e)

# Notes

## When plugin is disabled

When you disable the plugin, the graph view reverts to its original settings - the ones that were in place before the plugin was enabled. If you want to preserve your current graph settings for use without the plugin, use the "Save for native state" button in the graph controls. These settings will then become your new baseline when using the graph view without the plugin.

## Automation

Some of this process can be automated. Please check the [[Automation]] page.
