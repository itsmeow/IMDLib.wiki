## About

IMDLib's `EntityRegistrarHandler` and `EntityTypeContainer` system handles the following:

- Creation and registration of `EntityType`s
- Registration of natural spawning
- Registration of spawn costs
- Registration of spawn placement locations
- Creation and registration of spawn eggs
- Registration of entity attributes
- Creation of spawning configuration
- Custom configuration fields
- Creation and registration of entity heads
- Entity texture variants
- Entity containers (buckets, bottles, etc)

This is all provided through an extremely efficient and clean builder interface.

# Usage

IMDLib uses exclusively a deferred-registry like system. All entities should be put into `public static final` fields, preferably in a class along the lines of `ModEntities`.

The entity interface is provided via `IMDLib::entityHandler(String modid)`.

```java
public static final EntityRegistrarHandler H = IMDLib.entityHandler(MOD_ID);
```

You can then register a basic entity using `H.add`. Please note some functions in this example depend on your mappings. I will be using *official mappings*.

This is the minimum required code to register an entity and its attributes.

```java
public static final EntityTypeContainer<ExampleEntity> EXAMPLE = H.add(ExampleEntity.class, ExampleEntity::new, "example", () -> Mob.createMobAttributes(), b -> b);
```

Additional methods will be documented below. All methods are added to the lambda parameter (`b -> b.exampleMethod()`)

## Spawning

Spawns are added via the `spawn` method.

Parameters: `EntityClassification spawnType, int spawnWeight, int minSpawnGroup, int maxSpawnGroup`

```java
b -> b.spawn(EntityClassification.CREATURE, 10, 1, 5)
```

### Spawn Biomes

This is required if `spawn` is set, otherwise it will not be applied in any biomes.

Spawn Biomes are provided by a variety of methods, supporting `BiomeDictionary`/`BiomeTypes`.

On Architectury, IMDLib includes a wrapper for Forge's `BiomeDictionary` called `BiomeTypes`. This example will use `BiomeTypes`, but it can be safely replaced with `BiomeDictionary.Type` on Forge.

#### List of types

This will add the spawn to all biomes within the type.

```java
b -> b.biomes(BiomeTypes.FOREST, BiomeTypes.HOT)
```

#### List of types (overworld)

This will filter to only biomes with the OVERWORLD type.

```java
b -> b.biomesOverworld(BiomeTypes.FOREST, BiomeTypes.HOT)
```

#### List of biomes (supplier)

This provides a consistent interface to delay the generation of biome lists to when the biomes are loaded, because Minecraft loads biomes when the world is loaded. This is the best user-facing way to dynamically provide biomes. The supplier called after biomes have loaded.

```java
b -> b.biomes(() -> BiomeTypes.getBiomes(BiomeTypes.FOREST))
```

#### BiomeListBuilder function

This will construct a `BiomeListBuilder` and pass it to a lambda for use. See `BiomeListBuilder` for more details.

```java
b -> b.biomes(c -> c.withTypes(BiomeTypes.FOREST).withoutTypes(BiomeTypes.COLD).extra(Biomes.DESERT).onlyOverworld())
```

## Spawn Placement

Spawn placement is provided by multiple methods.

Generally, spawn placement provides a predicate which returns true if the entity should spawn there or not. The placement type and height map type determine where the spawning engine will attempt to place your entity.

### General Placement

This is the full method providing full control over spawn placement.

Parameters: `SpawnPlacements.Type type, Heightmap.Types heightMap, SpawnPlacements.SpawnPredicate<T> predicate`

```java
b -> b.placement(SpawnPlacements.Type.NO_RESTRICTIONS, Heightmap.Types.MOTION_BLOCKING, null)
```

A null predicate will always return true. The above configuration will attempt to place the entity anywhere there is not a solid block (including mid-air).

### Default Placement

This is a convenience method that wraps `placement`. It provides only a predicate, and passes `SpawnPlacements.Type.ON_GROUND, Heightmap.Types.MOTION_BLOCKING_NO_LEAVES`. This value is used by most vanilla ground creatures.

```java
b -> b.defaultPlacement(ExampleEntity::placement)
```

### Water Placement

This is a convenience method that wraps `placement`. It passes `SpawnPlacements.Type.IN_WATER, Heightmap.Types.MOTION_BLOCKING_NO_LEAVES`. It can either accept a custom predicate or use a default.

The default predicate checks the following:
- Y position is greater than 45
- Y position less than the sea level minus one
- The block fluid state is of the `WATER` type.

```java
b -> b.waterPlacement()
```

OR

```java
b -> b.waterPlacement(ExampleEntity::placement)
```

## Spawn Costs

This will register spawn costs.

Parameters: `double costPer, double biomeMaxCost`

```java
b -> b.spawnCosts(1D, 10D)
```

## Eggs

This will create and register a spawn egg.

Parameters: `int solidColor, int spotColor`

```java
b -> b.egg(0x000000, 0xffffff)
```

## Size

This will set the hitbox size of the entity. If not specified, it defaults to 1 by 1.

Parameters: `float width, float height`

```java
b -> b.size(1.5F, 3F)
```

## Despawn

This will enable despawning by default on the entity. This is recommended for WATER EntityClassifications due to how Minecraft's water spawning system works.

```java
b -> b.despawn()
```