In this game, the **Biome** of each block is determined by the following environmental parameters:

* Temperature

* Humidity

* Elevation

* Erosion

* Weirdness

* SurfaceProximity

These values are produced by the procedural noise fields defined in
[WorldContext](https://github.com/Cold-Mint/GlimmerWorks/blob/master/core/world/WorldContext.h)


which acts as the central container for all climate-related noise generators.

Each biome has its own “ideal” values for temperature, humidity, elevation, and erosion.
When generating the world, the game compares a tile’s parameters with every biome’s ideal values and selects the biome with the closest match.

> The tile is assigned to the biome whose climate conditions it most closely resembles.


### Temperature

Temperature represents how warm a region is.
It is usually generated using low-frequency noise, optionally modified by latitude or season effects.


#### Effects

High temperature → deserts, savannas

Medium temperature → plains, forests

Low temperature → tundra, snowy biomes

#### Range

0.0 (cold) → 1.0 (hot)


### Humidity

Humidity measures environmental moisture.
It is derived from the humidity noise field in WorldContext.

#### Effects

Low humidity → drylands, deserts

Medium → grasslands, woodlands

High → jungles, swamps

#### Range

0.0 (dry) → 1.0 (humid)

Humidity is often combined with temperature to classify climate zones.


### Elevation

Elevation represents terrain height relative to sea level.
This value comes from the elevation/height noise stored in WorldContext, and is used both for terrain shaping and biome selection.

#### Effects

Low elevation → beaches, wetlands

Medium → plains, forests

High → mountains, cliffs

#### Range

0.0 (bedrock, the lowest possible terrain level) → 1.0 (mountain peak, the highest possible elevation)


### Erosion

Erosion controls the smoothness or ruggedness of the terrain.
Instead of simulating real erosion, this parameter is driven by a dedicated erosion noise field inside WorldContext.

#### Effects

Low erosion → sharp mountains, steep slopes

Medium → rolling hills

High → flatlands, plateaus

#### Range

0.0 (rugged) → 1.0 (smooth)

Erosion helps cluster mountains and plains into natural-looking regions.


### Weirdness

Weirdness controls how unusual or “exotic” a region feels.
It is generated from a dedicated weirdness noise field inside WorldContext, and is mainly used to introduce rare or special biome variations.

While temperature, humidity, and elevation shape the realistic climate,
weirdness introduces fantastical or unusual features, helping break monotony.

#### Effects

Low weirdness → normal, expected biome variants
Medium weirdness → slightly unusual features (mushroom groves, colored forests)
High weirdness → rare or exotic biomes (magical zones, corrupted land, alien-like terrain)

Weirdness is often used to:

unlock special biomes only above a threshold,

add unexpected landforms,

create variation within the same climate region,

give the world a touch of fantasy or mystery.

#### Range

0.0 (normal, realistic) → 1.0 (exotic, fantastical)

Higher weirdness makes regions deviate more from natural climates, enabling rare biome types.

### SurfaceProximity

Surface Proximity controls the degree to which an area is close to the actual surface of the current terrain.

#### Effects
- Low Surface Proximity (approaching 0.0) → Far from the actual surface, deep underground, mainly consisting of bedrock, underground rock layers, and deep cave landforms.
- Medium Surface Proximity (approaching 0.5) → Close to the actual surface, mainly consisting of conventional surface landforms (plains, mountains, riverbeds, etc.), and is the main distribution area for most conventional biomes.
- High Surface Proximity (approaching 1.0) → Far from the actual surface, extending upward into the sky, mainly consisting of floating islands, high-altitude airspace, and high-altitude special landforms.
#### Range
0.0 (Deep Underground, Bedrock) → 1.0 (High Altitude, Maximum Sky Limit)
The more Surface Proximity deviates from 0.5, the farther the area is from the actual surface, thus generating special landforms and biomes exclusive to high altitudes or underground; the closer it is to 0.5, the more the area is aligned with the local actual surface, generating terrain and biomes related to conventional surfaces.

***
在本游戏中，每个方块的**生物群系（Biome）**由以下环境参数决定：

- 温度（Temperature）
- 湿度（Humidity）
- 海拔（Elevation）
- 侵蚀度（Erosion）
- 奇异度（Weirdness）
- 地表接近度（surfaceProximity）

这些数值由定义在
[WorldContext](https://github.com/Cold-Mint/GlimmerWorks/blob/master/core/world/WorldContext.h)
中的**程序化噪声场**生成。

`WorldContext` 是所有与气候相关的噪声生成器的**统一管理容器**。

每个生物群系都拥有自己对**温度、湿度、海拔、侵蚀度**的“理想值”。
生成世界时，游戏会将当前方块的参数与所有生物群系的理想值进行比对，并选择**最匹配**的那一个。

> 该方块会被分配到气候条件与其最接近的生物群系。

### 温度（Temperature）
温度代表一个区域的炎热程度。
通常由**低频噪声**生成，可额外受纬度或季节影响修正。

#### 影响
- 高温 → 沙漠、稀树草原
- 中温 → 平原、森林
- 低温 → 苔原、雪地生物群系

#### 取值范围
0.0（寒冷） → 1.0（炎热）

### 湿度（Humidity）
湿度衡量环境中的水分含量。
数值来源于 `WorldContext` 中的湿度噪声场。

#### 影响
- 低湿度 → 干旱地带、沙漠
- 中湿度 → 草原、林地
- 高湿度 → 丛林、沼泽

#### 取值范围
0.0（干燥） → 1.0（湿润）

湿度通常会与温度**结合**，用于划分气候带。


### 海拔（Elevation）
海拔代表地形相对于海平面的高度。
该数值来自 `WorldContext` 中存储的海拔/高度噪声，同时用于**地形塑造**和**生物群系选择**。

#### 影响
- 低海拔 → 沙滩、湿地
- 中海拔 → 平原、森林
- 高海拔 → 山脉、悬崖

#### 取值范围
0.0（基岩，最低地形） → 1.0（山峰，最高海拔）


### 侵蚀度（Erosion）
侵蚀度控制地形的**平滑/崎岖程度**。
该参数并非模拟真实物理侵蚀，而是由 `WorldContext` 内专用的侵蚀噪声场驱动。

#### 影响
- 低侵蚀 → 尖锐山脉、陡峭斜坡
- 中侵蚀 → 连绵丘陵
- 高侵蚀 → 平坦陆地、高原

### 取值范围
0.0（崎岖） → 1.0（平滑）

侵蚀度有助于让山脉和平原自然成片分布。

### 奇异度（Weirdness）
奇异度控制一个区域的**特殊/奇幻程度**。
由 `WorldContext` 内专用的奇异度噪声场生成，主要用于引入**稀有或特殊的生物群系变体**。

温度、湿度、海拔负责塑造**真实感气候**，
而奇异度则负责加入**奇幻、非常规**的特征，避免世界单调重复。

#### 影响
- 低奇异度 → 普通、常规的生物群系变体
- 中奇异度 → 略微特殊的地貌（蘑菇林、彩色森林等）
- 高奇异度 → 稀有或奇幻生物群系（魔法区域、腐化之地、外星风格地形）

奇异度常用于：
- 解锁达到阈值后才会出现的特殊生物群系
- 添加意想不到的地形结构
- 在同一气候区域内制造更多变化
- 为世界增添奇幻与神秘色彩

#### 取值范围
0.0（普通、写实） → 1.0（奇特、奇幻）

奇异度越高，区域就越偏离自然气候，从而生成更稀有的生物群系。


### 地表贴近度（SurfaceProximity）
地表贴近度控制一个区域与当前地形真实地表的贴近程度。
#### 影响
- 低地表贴近度（趋近于0.0）→ 远离真实地表，深入地下深层，以基岩、地下岩层、深层洞穴地貌为主
- 中地表贴近度（趋近于0.5）→ 贴近真实地表，以常规地表地貌（平原、山林、河床等）为主，是大多数常规生物群系的主要分布区域
- 高地表贴近度（趋近于1.0）→ 远离真实地表，向高空延伸，以浮空岛、高空空域、高空特殊地貌为主
#### 取值范围
0.0（地下深层、基岩）→ 1.0（高空、最高天空上限）
地表贴近度越偏离0.5，区域就越远离真实地表，从而生成高空或地下专属的特殊地貌与生物群系；越趋近于0.5，区域越贴合本地真实地表，生成常规地表相关的地形与生物群系。

