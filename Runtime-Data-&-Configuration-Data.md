## 了解运行时数据和配置数据

游戏中的组件包含两种数据成员。
1. 运行时数据（需要序列化到存档内。）
2. 配置数据（来自数据包。）

举例来说：

玩家拥有健康值组件。

健康的最大值（MaxHp），通常是固定的，来自数据包配置。

而当前健康值（HP），则是运行时数据。当前健康值是需要序列化到存档内部的。

声明配置数据

请见[GlimmerWorksCli](https://github.com/Cold-Mint/GlimmerWorksCli)的ReadMe，genConfig相关注解。


声明运行时数据

请见[GlimmerWorksCli](https://github.com/Cold-Mint/GlimmerWorksCli)的ReadMe，genRunTime相关注解。

***

## Understanding Runtime Data and Configuration Data

In-game components contain two types of data members:

1. Runtime Data (needs to be serialized into save files).
2. Configuration Data (loaded from data packs).

Example
The player has a Health Component.

MaxHp (Maximum Health):Usually fixed, loaded from data pack configurations.
HP (Current Health):Runtime data that must be serialized into save files.

Declaring Configuration Data

Refer to the genConfig-related annotations in the ReadMe of [GlimmerWorksCli](https://github.com/Cold-Mint/GlimmerWorksCli).

Declaring Runtime Data

Refer to the genRunTime-related annotations in the ReadMe of [GlimmerWorksCli](https://github.com/Cold-Mint/GlimmerWorksCli).
