The link system allows you to filter and visualize connections between notes based on their link types. Similar to the [[Tags]] and [[Properties]] systems, you can filter the graph to show only specific types of connections and visualize these types directly through colored links.

# Types

A link has a type if it is associated to a property. For example, with the following frontmatter for the note `Luo Ji.md`:

```
---
lover: "[[Zhuang Yan]]"
friends:
  - "[[Da Shi]]"
---
```

The link from `Luo Ji` to `Zhuang Yan` will have the type `lover`, and the link from `Luo Ji` to `Da Shi` will have the type `friend`.

Like the property system, link type filtering and visualization are compatible with **Dataview** plugin inline properties. For example, this would work too: `[lover:: [[Zhuang Yan]]]`, `[friend:: [[Da Shi]]]`.

# Settings

Several settings are identical to the tag system (see [[Tags]]):
- Global and Local Mode
- None Type ID
- Color Palette
- Specific Colors
- Link Type Selection

## Exclude source/target folders

<img width="496" alt="settings exclude source and target folders" src="https://github.com/user-attachments/assets/74a1702f-b7d4-43f7-b4aa-f486c93e3d5e" />

- Links outgoing from (written in) excluded source folders will be removed
- Links incoming in (targeting a file in) excluded target folders will be removed

For example, if the note `Subfolder A/Note Source.md` contains the link `[[Subfolder B/Note target.md]]`, excluding the `Subfolder A` from source folders **OR** excluding the `Subfolder B` from the target folders will remove the link between the two nodes in the graph view.


## Remove sources/targets

![links remove source and targets](https://github.com/user-attachments/assets/dd48f6f9-5164-4cae-9258-6f5bc309cef6)

- When disabling a link type, you can choose to also remove the source or target nodes
- Can be set independently for Global or Local view
- Useful for cleaning up the graph when focusing on specific connection types

## Color links

![color links](https://github.com/user-attachments/assets/7ebe4753-663a-4de7-8e46-ea24cc1ef4bc)

- Toggle to display links in colors corresponding to their types
- Colors are assigned based on the chosen color palette or specific color settings
- Helps visualize different types of relationships directly on the graph

## Display and color labels

![display and color labels setting](https://github.com/user-attachments/assets/d7c227df-635f-4769-af72-f44bac4528a4)

- Add the type directly on the link
- Use the default font color or the color associated to the type
- If you have multiple types on a link, labels are shown if there is room for them, avoiding clustering

<img width="363" height="540" alt="image" src="https://github.com/user-attachments/assets/63619388-90e1-4ca7-9d67-fae272bc5f54" />


## Draw multiple types

![draw multiple types setting](https://github.com/user-attachments/assets/d63d8e87-cdf6-4be7-abc0-7baf46df57b4)

- Toggle to allow the graph to draw lines or curves with multiple colors if a link has multiple types
- With straight lines, backward and forward link types are merged

![straight links with multiple types](https://github.com/user-attachments/assets/036a6218-dab7-40dd-95c2-3ea83ae06279)
![curved links with multiple types](https://github.com/user-attachments/assets/530d83f8-2d92-4f4a-a27a-5974f42fbe22)


## Curved links

![curved links settings](https://github.com/user-attachments/assets/c40a6b3f-1bcf-4383-81b4-1234a2bb241f)

- Toggle between straight and curved link representations
- Can be set independently for Global or Local view
- Curved links can help distinguish between multiple connections between the same nodes
- Choose the curvature factor to have more or less flat curves

![curved links](https://github.com/user-attachments/assets/72b7685f-3238-449d-a1c5-f56eeca49ac2)


## Outline links

![outlined links settings](https://github.com/user-attachments/assets/ba695a19-f1a3-44cd-99c1-ed3c11624035)

Add a thin outline around the links and the arrows. If the elements are not opaque, outlines might appear where line and arrow overlap, or be non visible.

![outlined links](https://github.com/user-attachments/assets/ee3d54b6-ce7b-4f52-876a-de7081f565d9)

