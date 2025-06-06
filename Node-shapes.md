The shapes feature allows you to assign different geometric shapes to nodes based on various criteria, helping you visualize different types of notes or content in your vault.

![shapes in graph](https://github.com/user-attachments/assets/45191518-78dc-4034-a888-7caf0362bcdd)

![shape settings](https://github.com/user-attachments/assets/a3b2ab3e-fc15-4216-819a-89cd072716b5)

# Node targeting

Shapes can be assigned to nodes based on multiple criteria.

**Target types**
- Tags
- Links
- Properties
- File names
- Folder paths

**Targeting logic**
- Supports regular expressions for pattern matching
- Combines multiple conditions using AND/OR operations
- Example: `Property:type is celestial` assigns a triangle to notes with the property "type" set to "celestial"
- Example: `File contains regex Ted` assigns a square to any note with "Ted" in its filename

![example triangle](https://github.com/user-attachments/assets/d0d66fe4-8347-43b0-846f-866e3dbf763b)
