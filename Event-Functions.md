# Event Functions

```js
let functionBuilder = new EventFunctionBuilder()
functionBuilder    
    .method1()
    .method2()
    .method3()

builder.addFunction(functionBuilder)

builder.addFunction(
    new EventFunctionBuilder()
    .method1()
    .method2()
    .method3()
)
```

```js
builder
    .method1()
    .method2()
    .method3()
```
> [!CAUTION]
> For version 1.x, both formats are supported, but starting from 2.x, only `addFunction`

### addGiveAttributeFunction
> [!NOTE]
> At the start of the event, the player will be given an attribute

```js
builder.addGiveAttributeFunction(UUID attributeID, Attribute attribute, double value, AttributeModifier.Operation operation)
```
```js
const AttributeModifier = Java.loadClass("net.minecraft.world.entity.ai.attributes.AttributeModifier")
const Attributes = Java.loadClass("net.minecraft.world.entity.ai.attributes.Attributes")
const UUID = Java.loadClass("java.util.UUID")

builder.addGiveAttributeFunction(UUID.fromString("91a64edb-8c0d-4a75-94b5-97fb50b3ce6f"), Attributes.ARMOR_TOUGHNESS, 0.5, AttributeModifier.Operation.ADDITION)
```

### addGiveEffectAroundBlockFunction
> [!NOTE]
> If the player is near specific blocks, an effect will be given.

```js
builder.addGiveEffectAroundBlockFunction(int radius, Function<BlockState, MobEffectInstance> predicate)
```
```js
const Blocks = Java.loadClass("net.minecraft.world.level.block.Blocks")
const AbstractFurnaceBlock = Java.loadClass("net.minecraft.world.level.block.AbstractFurnaceBlock")
const MobEffects = Java.loadClass("net.minecraft.world.effect.MobEffects")
const MobEffectInstance = Java.loadClass("net.minecraft.world.effect.MobEffectInstance")

builder.addGiveEffectAroundBlockFunction(5, (block) => {
        if(block.getBlock() instanceof AbstractFurnaceBlock || block.is(Blocks.CRAFTING_TABLE)) {
            return new MobEffectInstance(MobEffects.DIG_SPEED, 40, 0, true, false);
        }
        return null;
    })
```

### addGiveEffectFunction
> [!NOTE]
> When the event starts, the player will be given an effect.
```js
builder.addGiveEffectFunction(MobEffectInstance effectInstance)
```
```js
const MobEffects = Java.loadClass("net.minecraft.world.effect.MobEffects")
const MobEffectInstance = Java.loadClass("net.minecraft.world.effect.MobEffectInstance")

builder.addGiveEffectFunction(new MobEffectInstance(MobEffects.DIG_SPEED, 40, 0, true, false))
```

### addReplaceAroundBlockFunction
> [!NOTE]
> Blocks will be replaced around the player during the event.

```js
builder.addReplaceAroundBlockFunction(int size, Function<BlockState, @Nullable BlockState> predicate)
```
```js
const CropBlock = Java.loadClass("net.minecraft.world.level.block.CropBlock")

builder.addReplaceAroundBlockFunction(4, (block) => {
    if(block instanceof CropBlock) {
        return block.getStateForAge(block.getMaxAge())
    }
    return null;
})
```

### addRainDamageFunction
> [!NOTE]
> If the player is in the rain, damage will be inflicted.
```js
WeatherType.THUNDER
WeatherType.RAIN
WeatherType.NONE

builder.addRainDamageFunction(float damage, WeatherType type)
builder.addRainDamageFunction(float damage, int damageDelay, WeatherType type)
```
```js
builder.addRainDamageFunction(10.0, WeatherType.THUNDER)
builder.addRainDamageFunction(10.0, 30, WeatherType.THUNDER)
```

### addRainEffectFunction
> [!NOTE]
> If the player is in the rain, he will receive an effect
```js
WeatherType.THUNDER
WeatherType.RAIN
WeatherType.NONE

builder.addRainDamageFunction(MobEffectInstance effect, WeatherType type)
builder.addRainDamageFunction(MobEffectInstance effect, int checkEffectDelay, WeatherType type)
```
```js
const MobEffects = Java.loadClass("net.minecraft.world.effect.MobEffects")
const MobEffectInstance = Java.loadClass("net.minecraft.world.effect.MobEffectInstance")

builder.addRainDamageFunction(new MobEffectInstance(MobEffects.DIG_SPEED, 40, 0, true, false), WeatherType.THUNDER)
builder.addRainDamageFunction(new MobEffectInstance(MobEffects.DIG_SPEED, 40, 0, true, false), 45, WeatherType.THUNDER)
```

### addReplaceAroundEntityFunction
> [!NOTE]
> Mobs will be replaced around the player during the event.
```js
builder.addReplaceAroundEntityFunction(int size, Function<Entity, EntityType<?>> predicate)
```
```js
const EntityType = Java.loadClass("net.minecraft.world.entity.EntityType")

builder.addReplaceAroundEntityFunction(10, (entity) => {
    if(entity.getType() == 'minecraft:zombie') {
        return EntityType.ALLAY;
    }
    return null;
})
```

### addReplaceBlockUnderPlayerFunction
> [!NOTE]
> During the event, blocks will be replaced under the player.
```js
builder.addReplaceBlockUnderPlayerFunction(Function<BlockState, @Nullable BlockState> predicate)
```
```js
const Blocks = Java.loadClass("net.minecraft.world.level.block.Blocks")

builder.addReplaceBlockUnderPlayerFunction((block) => {
    if(block.getBlock() instanceof CropBlock) {
        return Blocks.DIAMOND_BLOCK.defaultBlockState()
    }
    return null;
})
```

### addSpawnReplaceFunction
> [!NOTE]
> During the spawn event, creatures will be replaced.

```js
builder.addSpawnReplaceFunction(EntityType<?> toReplaceEntity, EntityType<?>[] replacableTypes)
```
> [!TIP]
> If the array is empty, it is applied to all mobs.

```js
const EntityType = Java.loadClass("net.minecraft.world.entity.EntityType")

//if array is empty then replace any entities
builder.addSpawnReplaceWithCustomFunction(EntityType.ZOMBIE, [])

//Only slime
builder.addSpawnReplaceWithCustomFunction(EntityType.ZOMBIE, [EntityType.SLIME])
```

### addSpawnReplaceWithCustomFunction
> [!NOTE]
> During the spawn event, the creatures will be replaced and a custom function will be applied.

```js
builder.addSpawnReplaceWithCustomFunction(EntityType<?> toReplaceEntity, EntityType<?>[] replacableTypes, BiConsumer<MobSpawnEvent.FinalizeSpawn, Entity> consumer);
```
> [!TIP]
> If the array is empty, it is applied to all mobs.

```js
const EntityType = Java.loadClass("net.minecraft.world.entity.EntityType")

//if array is empty then replace any entities
builder.addSpawnReplaceWithCustomFunction(EntityType.ZOMBIE, [], (event, entity) => {
    if(entity.getType() == 'minecraft:zombie') {
        entity.headArmorItem = 'minecraft:diamond_helmet'
        entity.chestArmorItem = 'minecraft:diamond_chestplate'
        entity.legsArmorItem = 'minecraft:diamond_leggings'
        entity.feetArmorItem = 'minecraft:diamond_boots'
    }
}) 

//Only slime
builder.addSpawnReplaceWithCustomFunction(EntityType.ZOMBIE, [EntityType.SLIME], (event, entity) => {
    if(entity.getType() == 'minecraft:zombie') {
        entity.headArmorItem = 'minecraft:diamond_helmet'
        entity.chestArmorItem = 'minecraft:diamond_chestplate'
        entity.legsArmorItem = 'minecraft:diamond_leggings'
        entity.feetArmorItem = 'minecraft:diamond_boots'
    }
}) 
```

### addWaterDamageFunction
> [!NOTE]
> If the player swims in the water, he will receive damage.

```js
builder.addWaterDamageFunction(float damage)
builder.addWaterDamageFunction(float damage, int damageDelay)
```

```js
builder.addWaterDamageFunction(10.0)
builder.addWaterDamageFunction(10.0, 30)
```

### addWaterEffectFunction
> [!NOTE]
> If the player swims in the water, he will receive the effect

```js
builder.addWaterEffectFunction(MobEffectInstance effect)
builder.addWaterEffectFunction(MobEffectInstance effect, int checkEffectDelay)
```

```js
const MobEffects = Java.loadClass("net.minecraft.world.effect.MobEffects")
const MobEffectInstance = Java.loadClass("net.minecraft.world.effect.MobEffectInstance")

builder.addWaterEffectFunction(new MobEffectInstance(MobEffects.DIG_SPEED, 40, 0, true, false))
builder.addWaterEffectFunction(new MobEffectInstance(MobEffects.DIG_SPEED, 40, 0, true, false), 45)
```

### addManaCuriosGiveFunction (Botania)
> [!NOTE]
> The mana items in the jewelry will gradually fill up

```js
builder.addManaCuriosGiveFunction(int minMana, int maxMana)
```

```js
builder.addManaCuriosGiveFunction(1, 5)
```

### addManaPoolGiveFunction (Botania)
> [!NOTE]
> The mana pools will gradually fill up

```js
builder.addManaPoolGiveFunction(int minMana, int maxMana)
```

```js
builder.addManaPoolGiveFunction(1, 5)
```


### addRandomAroundSpawnEntityFunction
> [!NOTE]
> A creature will spawn periodically around the player.

```js

//timePerSpawn = 120 (default)
builder.addRandomAroundSpawnEntityFunction(int minCount, int maxCount, int radius, EntityType<?> entityType)
builder.addRandomAroundSpawnEntityFunction(int minCount, int maxCount, int radius, EntityType<?> entityType, int timePerSpawn)
```

```js
const EntityType = Java.loadClass("net.minecraft.world.entity.EntityType")

builder.addRandomAroundSpawnEntityFunction(5,10,20, EntityType.ZOMBIE)
builder.addRandomAroundSpawnEntityFunction(5,10,20, EntityType.ZOMBIE, 200)
```


### addRandomAroundSpawnEntityWithCustomFunction
> [!NOTE]
> A creature will spawn periodically around the player and a custom function will be applied.

```js
builder.addRandomAroundSpawnEntityWithCustomFunction(int minCount, int maxCount, int radius, EntityType<?> entityType, Consumer<Entity> consumer)
builder.addRandomAroundSpawnEntityWithCustomFunction(int minCount, int maxCount, int radius, EntityType<?> entityType, int timePerSpawn, Consumer<Entity> consumer)
```

```js
const EntityType = Java.loadClass("net.minecraft.world.entity.EntityType")

builder.addRandomAroundSpawnEntityFunction(5,10,20, EntityType.ZOMBIE, (entity) => {
    entity.headArmorItem = 'minecraft:diamond_helmet'
    entity.chestArmorItem = 'minecraft:diamond_chestplate'
    entity.legsArmorItem = 'minecraft:diamond_leggings'
    entity.feetArmorItem = 'minecraft:diamond_boots'
})

builder.addRandomAroundSpawnEntityFunction(5,10,20, EntityType.ZOMBIE, 200, (entity) => {
    entity.headArmorItem = 'minecraft:diamond_helmet'
    entity.chestArmorItem = 'minecraft:diamond_chestplate'
    entity.legsArmorItem = 'minecraft:diamond_leggings'
    entity.feetArmorItem = 'minecraft:diamond_boots'
})
```

### addDropItemFromEntityFunction
> [!NOTE]
> Allows you to add a unique loot from mobs during an event in the form of an item.

```js
builder.addDropItemFromEntityFunction(ResourceLocation[] entityTypes, Map<ItemStack, Double> contents)
```
> [!TIP]
> If the array is empty, it is applied to all mobs.

```js
const JavaMap = Java.loadClass("java.util.Map")
let contents = JavaMap.of(Item.of('minecraft:diamond'), 66.0, Item.of('minecraft:stick'), 90.0)

builder.addDropItemFromEntityFunction(["minecraft:slime"], contents)
```

### addDropLootTableFromEntityFunction
> [!NOTE]
> Allows you to add a unique loot from mobs during an event in the form of an Loot Table.
```js
builder.addDropLootTableFromEntityFunction(ResourceLocation[] entityTypes, Map<ResourceLocation, Double> contents)
```
> [!TIP]
> If the array is empty, it is applied to all mobs.

```js
const JavaMap = Java.loadClass("java.util.Map")
let contents = JavaMap.of("minecraft:chest/dungeon", 66.0)

builder.addDropLootTableFromEntityFunction(["minecraft:slime"], contents)
```

### addDropItemFromBlockFunction
> [!NOTE]
> Allows you to add a unique loot from blocks during an event in the form of an item.
```js
builder.addDropItemFromBlockFunction(ResourceLocation[] blocks, Map<ItemStack, Double> contents)
```
> [!TIP]
> If the array is empty, it is applied to all blocks.

```js
const JavaMap = Java.loadClass("java.util.Map")
let contents = JavaMap.of(Item.of('minecraft:diamond'), 66.0, Item.of('minecraft:stick'), 90.0)

builder.addDropItemFromBlockFunction(["minecraft:dirt"], contents)
```

### addDropLootTableFromBlockFunction
> [!NOTE]
> Allows you to add a unique loot from blocks during an event in the form of an Loot Table.
```js
builder.addDropLootTableFromBlockFunction(ResourceLocation[] blocks, Map<ResourceLocation, Double> contents)
```
> [!TIP]
> If the array is empty, it is applied to all blocks.

```js
const JavaMap = Java.loadClass("java.util.Map")
let contents = JavaMap.of("minecraft:chest/dungeon", 66.0)

builder.addDropLootTableFromBlockFunction(["minecraft:dirt"], contents)
```

### addDamageTickFunction
> [!NOTE]
> Deals damage to selected mobs or to all mobs on the map if the array is empty
```js
builder.addDamageTickFunction(ResourceLocation[] entityTypes, float damage, int damageDelay)
```
> [!TIP]
> If the array is empty, it is applied to all mobs.

```js
builder.addDamageTickFunction(["minecraft:slime"], 10, 60)
```

### addPlaySoundFunction
> [!NOTE]
> Plays a sound to the player at the beginning or end of the event
```js
/*
FunctionStage.START,
FunctionStage.END,
*/

builder.addPlaySoundFunction(SoundEvent soundEvent, SoundSource source, float volume, float pitch, EventFunction.FunctionStage stage)
```
```js
builder.addPlaySoundFunction('kubejs:wither.theme', 'player', 1, 1, FunctionStage.START)
```

### addPlaySoundAroundFunction
> [!NOTE]
> Plays a sound around the player at the beginning or end of an event
```js
/*
FunctionStage.START,
FunctionStage.END,
*/

builder.addPlaySoundAroundFunction(SoundEvent soundEvent, SoundSource source, float volume, float pitch, EventFunction.FunctionStage stage, int zone)
```
```js
builder.addPlaySoundAroundFunction('kubejs:wither.theme', 'player', 1, 1, FunctionStage.START, 20)
```

### addPlaySoundPerTickFunction
> [!NOTE]
> Periodically plays audio to the player during the event
```js
builder.addPlaySoundPerTickFunction(SoundEvent soundEvent, SoundSource source, float volume, float pitch, int tick)
```
```js
builder.addPlaySoundPerTickFunction('kubejs:wither.theme', 'player', 1, 1, 600)
```

### addPlaySoundAroundPerTickFunction
> [!NOTE]
> Periodically plays audio around the player during the event
```js
builder.addPlaySoundAroundPerTickFunction(SoundEvent soundEvent, SoundSource source, float volume, float pitch, int tick, int zone)
```
```js
builder.addPlaySoundAroundPerTickFunction('kubejs:wither.theme', 'player', 1, 1, 600, 20)
```

### addSendMessageFunction
> [!NOTE]
> Writes a message to the player at the beginning or end of the event
```js
/*
FunctionStage.START,
FunctionStage.END,
*/

builder.addSendMessageFunction(Component[] text, EventFunction.FunctionStage stage)
```
```js
builder.addSendMessageFunction(["Hello world!", "Event started!"], FunctionStage.START)
```

### addExecuteOnTimeGameFunction
> [!NOTE]
> Allows you to perform a function at a specific time
```js
builder.addExecuteOnTimeGameFunction(long time, BiConsumer<ServerPlayer, MinecraftServer> consumer)
```
```js
builder.addExecuteOnTimeGameFunction(7500, (player, server) => {
    player.sendSystemMessage("Hello World!")
})
```

### addBlockInteractFunction
> [!NOTE]
> Allows you to perform the logic when interacting with the block
```js
builder.addBlockInteractFunction(Block[] blocks, TriConsumer<ServerPlayer, BlockPos, BlockState> consumer)
```
```js
builder.addBlockInteractFunction(["minecraft:dirt"], (player, pos, block) => {
    player.sendSystemMessage("Block interact!")
})
```


## addCustomFunction
> [!NOTE]
> If you suddenly want to implement your own logic for an event, then you can do it using a custom function.

```js

let functionBuilder = new EventCustomFunctionBuilder();

builder.addCustomFunction(functionBuilder)

//or 

builder.addCustomFunction(
    new EventCustomFunctionBuilder()
)
```

### addEventStart
```js
functionBuilder.addEventStart(Consumer<MinecraftServer> consumer)
```
```js
functionBuilder.addEventStart((server) => {
    server.overworld().setWeatherParameters(0, 24000, true, false);

    console.log("Event started!");
})
```

### addEventEnd
```js
functionBuilder.addEventEnd(Consumer<MinecraftServer> consumer)
```
```js
functionBuilder.addEventEnd((server) => {
    server.overworld().setWeatherParameters(24000, 0, false, false);
    console.log("Event ended!");
})
```

### addEventTick
```js
functionBuilder.addEventTick(Consumer<MinecraftServer> consumer)
```
```js
functionBuilder.addEventTick((server) => {
    console.log("Event tick!");
})
```

### addPlayerRespawnEvent
```js
functionBuilder.addPlayerRespawnEvent(Consumer<PlayerEvent.PlayerRespawnEvent> consumer)
```
```js
functionBuilder.addPlayerRespawnEvent((event) => {
    const player = event.getEntity();
    player.give(Item.of('minecraft:diamond_sword', '{Damage:0}'))
    console.log("player respawned");
})
```

### addPlayerItemPickupEvent
```js
functionBuilder.addPlayerItemPickupEvent(Consumer<PlayerEvent.ItemPickupEvent> consumer)
```
```js
functionBuilder.addPlayerItemPickupEvent((event) => {
    const player = event.getEntity();
    console.log("Player Item Pickuped");
})
```

### addEntitySpawnEvent
```js
functionBuilder.addEntitySpawnEvent(Consumer<MobSpawnEvent.FinalizeSpawn> consumer)
```
```js
functionBuilder.addEntitySpawnEvent((event) => {
    const mob = event.getEntity();
    const level = event.getLevel();
    const posX = event.getX();
    const posY = event.getY();
    const posZ = event.getZ();

    console.log("Entity spawned!");
})
```

### addPlayerTickEvent
```js
functionBuilder.addPlayerTickEvent(Consumer<TickEvent.PlayerTickEvent> consumer)
```
```js
functionBuilder.addPlayerTickEvent((event) => {
    const player = event.player;

    console.log("Player tick!");
})
```

### addLivingDeathEvent
```js
functionBuilder.addLivingDeathEvent(Consumer<LivingDeathEvent> consumer)
```
```js
functionBuilder.addLivingDeathEvent((event) => {
    const livingEntity = event.getEntity();
    const damageSource = event.getSource();

    console.log("Entity death!");
})
```

### addEntityInteractEvent
```js
functionBuilder.addEntityInteractEvent(Consumer<PlayerInteractEvent.EntityInteract> consumer)
```
```js
functionBuilder.addEntityInteractEvent((event) => {
    const player = event.getEntity();
    const entity = event.getTarget();
    const hand = event.getHand();
    const face = event.getFace();
    const item = event.getItemStack();
    const pos = event.getPos();

    console.log("Player Entity interact!");
})
```

### applyEffectToPlayer
```js
functionBuilder.applyEffectToPlayer(Consumer<ServerPlayer> applyEffectPlayer, Consumer<ServerPlayer> resetFromPlayer)
```
```js
functionBuilder.applyEffectToPlayer((addedPlayer) => {
    console.log("Add something to player")
}, (removePlayer) => {
    console.log("Remove something from player")
})
```

### addBlockInteractEvent
```js
functionBuilder.addBlockInteractEvent(Consumer<PlayerInteractEvent.RightClickBlock> consumer)
```
```js
functionBuilder.addBlockInteractEvent((event) => {
    console.log("Block interaction event")
})
```

### addBlockAttackEvent
```js
functionBuilder.addBlockAttackEvent(Consumer<PlayerInteractEvent.LeftClickBlock> consumer)
```
```js
functionBuilder.addBlockAttackEvent((event) => {
    console.log("Block attack event")
})
```