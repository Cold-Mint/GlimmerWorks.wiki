## WorldVector2D

Global world-space coordinates for the scene; native coordinate type for creatures, item drops and all in-game entities, persisted in storage. Values remain unaffected by camera movement, zoom level or window resolution changes. Tile positional logic derives from this coordinate system.

场景全局世界坐标，生物、掉落物、实体逻辑原生坐标，持久化存储；不受相机移动、缩放、窗口分辨率变化影响。瓦片逻辑基准坐标从该类型派生。

## TileVector2D

Tile-grid index coordinates measured in whole tile units (integer values). Used to index tile rows and columns for map lookup, chunk management and tile collision detection. Can be converted into WorldVector2D and is never used directly for screen rendering.

瓦片格子索引坐标，以单个瓦片为单位（整数），用来定位地图瓦片行列；可换算为 WorldVector2D，专用于地图区块、瓦片碰撞检索，不直接参与屏幕渲染。

## ScreenVector2D

Absolute screen pixel coordinates, the sole input accepted by all rendering APIs. Calculated on-the-fly during rendering either from world/tile coordinates via camera transformation, or from normalized coordinates multiplied by screen dimensions. Must never be stored as persistent member variables inside UI or entity classes; reserved exclusively for temporary runtime calculation in render passes.

屏幕像素绝对坐标，所有渲染接口唯一入参。由「世界坐标 / 瓦片坐标经相机运算」或「归一化坐标乘屏幕尺寸」实时计算得出，禁止作为 UI、实体类成员变量长期存储，仅渲染临时使用。

## DesignVector2D