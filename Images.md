The image feature allows you to show images directly on graph nodes, enhancing visual recognition of your notes. Images can be sourced in multiple ways and support various formats.

![images in graph](https://github.com/user-attachments/assets/6367f738-1fa8-418c-a756-e374fd956155)

# Settings

## From Properties

![images from properties](https://github.com/user-attachments/assets/a865c289-e242-4c86-bafb-a98368aee399)

![images properties](https://github.com/user-attachments/assets/d9d00e5e-ae39-4143-affd-fd4a87c02a71)


- Display images specified in the frontmatter properties of notes
- Configure the property name used to find the image (default: `image`)
- You can set up multiple properties in order to have fallbacks

## From Embeds

![images from embeds](https://github.com/user-attachments/assets/2954a649-70dd-42dc-9589-a82a49602e40)

- Automatically displays the first image found in the note's embeds
- Falls back to property-specified image if available
- Property-specified images take precedence if the "From properties" setting is enabled

## For Attachments

![images for attachments](https://github.com/user-attachments/assets/36d90d58-aa34-4782-97f6-02e7c20ffa61)

- Displays images for attachment nodes
- Useful for nodes that represent media files in your vault

## Border Width

![image border width](https://github.com/user-attachments/assets/c36bc18b-4930-4af5-becc-794cee6f9694)

- Adjust the visible border around images using the percentage slider
- Border helps maintain node visibility and see the color of the underlying node

## External Images

![external images](https://github.com/user-attachments/assets/ee992e3f-85e6-46c9-9ae0-5e775b74e3d1)

- Toggle support for external images via HTTP/HTTPS URLs
- Warning: Invalid URLs will produce console errors but won't affect functionality

# Supported Formats

- **Images**: PNG, JPEG, WebP, SVG, AVIF
- **Videos** (a static frame from the middle of the video is automatically extracted and displayed): MP4, WebM, OGG, MOV, MKV
- **Animated GIFs** (displays the first frame only)

# Performance Warning

The display of images on nodes can significantly impact graph performance, especially in large graphs. Each image requires additional processing and memory, which can lead to:
- Slower graph loading times
- Reduced fluidity when moving the graph
- Potential crash
- Memory usage increases

It is recommended to primarily use image display in local graphs only, which typically contain fewer nodes. For global graphs or graphs with many nodes, consider disabling image display to maintain optimal performance. See the [Performance](https://github.com/ElsaTam/obsidian-extended-graph/wiki/performance-and-settings) section for more detailed guidance on graph performance.