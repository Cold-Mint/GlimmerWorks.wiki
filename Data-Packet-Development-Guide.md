## 1\. Overview

A Data Pack defines game content using the TOML format.  
All data packs must follow the structural and naming conventions described in this document to ensure compatibility with the engine.

* * *

## 2\. File Format

All data files within a data pack:

+   **Must** be written in TOML.
    
+   **Must** use UTF-8 encoding.
    
+   **Must** follow the required file naming convention.
    

* * *

## 3\. File Naming Convention

All data files must follow the format:

```
<file_name>.<data_type>.toml
```

Where:

+   `<file_name>` is a descriptive file name used for organization purposes only.
    
+   `<data_type>` specifies the type of data defined in the file.
    
+   `.toml` is the required file extension.
    

### Example

```
starter_room.prefab.toml
iron_ore.tile.toml
forest.biome.toml
```

Important:
The file name is not used as the resource identifier inside the engine.

* * *



## 4\. Required Root File

Each data pack **must** contain a `manifest.toml` file located in the root directory.

The `manifest.toml` file defines metadata such as:


```
id = "glimmerworks"
resPack = false
author = "Cold-Mint"
versionName = "1.0"
versionNumber = 1
minGameVersion = 1

[name]
packId = "@self"
resourceType = 1
resourceKey = "dataPacksName"

[description]
packId = "@self"
resourceType = 1
resourceKey = "dataPacksDescription"

```

A data pack without a valid `manifest.toml` will not be loaded.

* * *

## 5\. Data Type Mapping

The following table defines the mapping between data file types and the engine’s built-in data categories.


Data Type | Engine Built-in Type
-- | --
strings | Strings
tile | Tile
biome | Biome
composable | Composable Item
ability | Ability Item
loot | Loot Table
structure | Dynamic Structure
prefab | Static Structure