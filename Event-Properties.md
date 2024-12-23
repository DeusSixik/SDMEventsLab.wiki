# Event Properties

```js

let propertyBuilder = new EventPropertyBuilder();

builder.addEventProperty(propertyBuilder)

//or 

builder.addEventProperty(
    new EventPropertyBuilder()
)
```

### setDayTime
> [!NOTE]
> The time that there will be no events after the completion of this

```js
propertyBuilder.setDayTime(int days)
propertyBuilder.setDayTime(2)
```

### setDamage
> [!NOTE]
> Parameters for increasing the player's damage during the event %

```js
propertyBuilder.setDamage(double damage)
propertyBuilder.setDamage(-30.0)
```

### setProtection
> [!NOTE]
> Options for increasing the player's defense during the event %

```js
propertyBuilder.setProtection(double protection)
propertyBuilder.setProtection(-30.0)
```

### setChanceStartEvent
> [!NOTE]
> Chance of triggering an event

```js
propertyBuilder.setChanceStartEvent(double protection)
propertyBuilder.setChanceStartEvent(50.0)
```

### setCanEndByAnyCondition
> [!NOTE]
> Can an event be completed with a fulfilled condition?

```js
propertyBuilder.setCanEndByAnyCondition(boolean value)
propertyBuilder.setCanEndByAnyCondition(true)
```

### setPlayerCanUseShield
> [!NOTE]
> Can players use the shield

```js
propertyBuilder.setPlayerCanUseShield(boolean value)
propertyBuilder.setPlayerCanUseShield(true)
```

### setPlayerCanStayOnSun
> [!NOTE]
> Is the player burning in the sun

```js
propertyBuilder.setPlayerCanStayOnSun(boolean value)
propertyBuilder.setPlayerCanStayOnSun(true)
```

### setCanFriendlyStayOnSun
> [!NOTE]
> Are peaceful monsters burning in the sun

```js
propertyBuilder.setCanFriendlyStayOnSun(boolean value)
propertyBuilder.setCanFriendlyStayOnSun(true)
```

### setCanCropsSurvivors
> [!NOTE]
> Can the seeds live or die during the event

```js
propertyBuilder.setCanCropsSurvivors(boolean value)
propertyBuilder.setCanCropsSurvivors(true)
```

### setCropsCantDeath
> [!NOTE]
> Seedlings that cannot die during the event

```js
propertyBuilder.setCropsCantDeath(ResourceLocation[] cropsIds)
propertyBuilder.setCropsCantDeath(["minecraft:carrot", "minecraft:potato"])
```

### setCanAnimalsTame
> [!NOTE]
> Can animals reproduce

```js
propertyBuilder.setCanAnimalsTame(boolean value)
propertyBuilder.setCanAnimalsTame(true)
```

### setAnimalsCantTame
> [!NOTE]
> Animals that cannot reproduce
```js
propertyBuilder.setAnimalsCantTame(EntityType<?>[] entityTypes)
propertyBuilder.setAnimalsCantTame(["minecraft:cow"])
```

### setCanZombieBurnInSun
> [!NOTE]
> Do zombies burn in the sun
```js
propertyBuilder.setCanZombieBurnInSun(boolean value)
propertyBuilder.setCanZombieBurnInSun(true)
```

### setCanSkeletonBurnInSun
> [!NOTE]
> Do skeleto burn in the sun
```js
propertyBuilder.setCanSkeletonBurnInSun(boolean value)
propertyBuilder.setCanSkeletonBurnInSun(true)
```

### setLogoSize
> [!NOTE]
> The size of the logo on the screen (if the logo is enabled in the render)

```js
propertyBuilder.setLogoSize(int logoSizeX, int logoSizeY)
propertyBuilder.setLogoSize(137, 20)
```

### setTimeToShowLogo
> [!NOTE]
> The time when the logo appeared (if the logo is enabled in the render)

```js
propertyBuilder.setTimeToShowLogo(int timeToShowLogo)
propertyBuilder.setTimeToShowLogo(50)
```

### setLogoAlphaPerTick
> [!NOTE]
> How much transparency increases (if the logo is enabled in the render)

```js
propertyBuilder.setLogoAlphaPerTick(double logoAlphaPerTick)
propertyBuilder.setLogoAlphaPerTick(5.1)
```

### setRenderTitleInScreenAfterLogo
> [!NOTE]
> Should I render the logo in the lower left part of the screen (if the logo is enabled in the render)
```js
propertyBuilder.setRenderTitleInScreenAfterLogo(boolean value)
propertyBuilder.setRenderTitleInScreenAfterLogo(true)
```

# Event Structure Property
```js
builder.addStructureProperty(EventStructurePropertyBuilder.create(ResourceLocation[] structures))
```
```js
builder.addStructureProperty(
    EventStructurePropertyBuilder.create(["minecraft:iglo"])
)
``` 

### addFunction
> [!NOTE]
> If you need functions that will work only in this structure
```js
builder.addFunction(EventFunctionBuilder functionBuilder)
```
```js
builder.addFunction(new EventFunctionBuilder())
```

### addBlackListDestroyBlock
```js
builder.addBlackListDestroyBlock(Block[] block)
```
```js
builder.addBlackListDestroyBlock(["minecraft:dirt"])
```

### addBlackListPlaceBlocks
```js
builder.addBlackListPlaceBlocks(Block[] block)
```
```js
builder.addBlackListPlaceBlocks(["minecraft:dirt"])
```

### addBlackListUsableBlocks
```js
builder.addBlackListUsableBlocks(Block[] block)
```
```js
builder.addBlackListUsableBlocks(["minecraft:dirt"])
```

### setDisablePvP
```js
builder.setDisablePvP(boolean disablePvP)
```
```js
builder.setDisablePvP(false)
```

### setDisableMobDamage
```js
builder.setDisableMobDamage(boolean disableMobDamage)
```
```js
builder.setDisableMobDamage(false)
```

### setDisableEntityInteract
```js
builder.setDisableEntityInteract(boolean disableEntityInteract)
```
```js
builder.setDisableEntityInteract(false)
```

# Event Biome Property
```js
builder.addBiomeProperty(EventBiomePropertyBuilder.create(ResourceLocation[] biomes))
```
```js
builder.addBiomeProperty(
    EventBiomePropertyBuilder.create(["minecraft:desert"])
)
``` 

### addFunction
> [!NOTE]
> If you need functions that will work only in this biomes
```js
builder.addFunction(EventFunctionBuilder functionBuilder)
```
```js
builder.addFunction(new EventFunctionBuilder())
```

# Event Dimension Property
```js
builder.addDimensionProperty(EventDimensionPropertyBuilder.create(ResourceLocation[] dimensions))
```
```js
builder.addDimensionProperty(
    EventDimensionPropertyBuilder.create(["minecraft:the_end"])
)
``` 

### addFunction
> [!NOTE]
> If you need functions that will work only in this dimensions
```js
builder.addFunction(EventFunctionBuilder functionBuilder)
```
```js
builder.addFunction(new EventFunctionBuilder())
```