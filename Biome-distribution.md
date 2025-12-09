In this game, each tile’s biome is determined by five environmental parameters:

* Temperature

* Humidity

* Elevation

* Erosion

* Weirdness


These values are produced by the procedural noise fields defined in
[WorldContext](https://github.com/Cold-Mint/GlimmerWorks/blob/master/core/world/WorldContext.h)


which acts as the central container for all climate-related noise generators.

Each biome has its own “ideal” values for temperature, humidity, elevation, and erosion.
When generating the world, the game compares a tile’s parameters with every biome’s ideal values and selects the biome with the closest match.

> The tile is assigned to the biome whose climate conditions it most closely resembles.

---

### Temperature

Temperature represents how warm a region is.
It is usually generated using low-frequency noise, optionally modified by latitude or season effects.


#### Effects

High temperature → deserts, savannas

Medium temperature → plains, forests

Low temperature → tundra, snowy biomes

#### Range

0.0 (cold) → 1.0 (hot)

---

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

---

### Elevation

Elevation represents terrain height relative to sea level.
This value comes from the elevation/height noise stored in WorldContext, and is used both for terrain shaping and biome selection.

#### Effects

Low elevation → beaches, wetlands

Medium → plains, forests

High → mountains, cliffs

#### Range

0.0 (bedrock, the lowest possible terrain level) → 1.0 (mountain peak, the highest possible elevation)

---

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

---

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


