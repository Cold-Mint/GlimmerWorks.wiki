### 1.Overview
A Data Pack defines game content using the TOML format.  
All data packs must follow the structural and naming conventions described in this document to ensure compatibility with the engine.
### 2.File Format
All data files within a data pack:
* **Must** be written in TOML.
* **Must** use UTF-8 encoding.
* **Must** follow the required file naming convention.
### 3. File Naming Convention
All data files must follow the format:
```
<file_name>.<data_type>.toml
```
Where:
* `<file_name>` is a descriptive file name used for organization purposes only.
* `<data_type>` specifies the type of data defined in the file.
* `.toml` is the required file extension.
### Example
```
starter_room.prefab.toml
iron_ore.tile.toml
forest.biome.toml
```
Important: The file name is not used as the resource identifier inside the engine.
### 4. Required Root File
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

***

### 1.概述

一个数据包使用 TOML 格式来定义游戏内容。
所有数据包都必须遵循本文件中描述的结构和命名规范，以确保与引擎的兼容性。

### 2.文件格式
一个数据包内的所有数据文件:
* **必须** 以 TOML 格式书写。
* **必须** 使用 UTF-8 编码。
* **必须** 遵循规定的文件命名规范。
### 3. 文件命名规范
所有数据文件都必须遵循以下格式：
```
<file_name>.<data_type>.toml
```
格式说明:
* `<file_name>`这是一个用于组织目的的描述性文件名。
* `<data_type>`指明了文件中所定义的数据类型。
* `.toml`这是所需的文件扩展名。
### 示例
```
starter_room.prefab.toml
iron_ore.tile.toml
forest.biome.toml
```
重要提示：文件名在引擎内部并不用作资源标识符。
### 4.必需的根文件
每个数据包**都必须**包含位于根目录下的一个名为`manifest.toml`的文件。
该`manifest.toml`文件会定义一些元数据，例如：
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
如果没有有效的`manifest.toml`文件，数据包将无法被加载。
