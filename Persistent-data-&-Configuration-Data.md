## 了解持久化数据和配置数据

游戏中的组件包含两种数据成员。
1. 持久化数据（需要序列化到存档内。）
2. 配置数据（来自数据包。）

举例来说：

玩家拥有健康值组件。

健康的最大值（MaxHp），通常是固定的，来自数据包配置。

而当前健康值（HP），则是运行时数据。当前健康值是需要序列化到存档内部的。

## 配置数据

声明方式：

请见[GlimmerWorksCli](https://github.com/Cold-Mint/GlimmerWorksCli)的ReadMe，genConfig相关注解。

通过cli可生成toml的反系列化方法。这些方法可在数据包加载时被调用。用于从数据包读取配置数据。


## 持久化数据

声明方式：

请见[GlimmerWorksCli](https://github.com/Cold-Mint/GlimmerWorksCli)的ReadMe，genPersistence相关注解。

通过cli可生成对应的Protocol Buffers(pb)定义文件。这些定义可以帮助游戏在加载和保存存档时，使用。

***

## Understanding Persistent data and Configuration Data

In-game components contain two types of data members:

1. Persistent data (needs to be serialized into save files).
2. Configuration Data (loaded from data packs).

Example
The player has a Health Component.

MaxHp (Maximum Health):Usually fixed, loaded from data pack configurations.
HP (Current Health):Runtime data that must be serialized into save files.

## Configuration Data

Declaration Method:

Refer to the genConfig-related annotations in the ReadMe of [GlimmerWorksCli](https://github.com/Cold-Mint/GlimmerWorksCli).

The CLI can generate TOML deserialization methods, which are invoked during data pack loading to read configuration data from the data packs.

## Persistent data

Declaration Method:

Refer to the genPersistence-related annotations in the ReadMe of [GlimmerWorksCli](https://github.com/Cold-Mint/GlimmerWorksCli).

The CLI can generate corresponding Protocol Buffers (PB) definition files, which are used by the game for loading and saving save files.
