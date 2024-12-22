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
The time that there will be no events after the completion of this

```js
propertyBuilder.setDayTime(int days)
propertyBuilder.setDayTime(2)
```

### setDamage
Parameters for increasing the player's damage during the event %

```js
propertyBuilder.setDamage(double damage)
propertyBuilder.setDamage(-30.0)
```

### setProtection
Options for increasing the player's defense during the event %

```js
propertyBuilder.setProtection(double protection)
propertyBuilder.setProtection(-30.0)
```

### setChanceStartEvent
Chance of triggering an event

```js
propertyBuilder.setChanceStartEvent(double protection)
propertyBuilder.setChanceStartEvent(50.0)
```

### setCanEndByAnyCondition
Can an event be completed with a fulfilled condition?

```js
propertyBuilder.setCanEndByAnyCondition(boolean value)
propertyBuilder.setCanEndByAnyCondition(true)
```

### setPlayerCanUseShield
Can players use the shield

```js
propertyBuilder.setPlayerCanUseShield(boolean value)
propertyBuilder.setPlayerCanUseShield(true)
```

### setPlayerCanStayOnSun
Is the player burning in the sun

```js
propertyBuilder.setPlayerCanStayOnSun(boolean value)
propertyBuilder.setPlayerCanStayOnSun(true)
```

### setCanFriendlyStayOnSun
Are peaceful monsters burning in the sun

```js
propertyBuilder.setCanFriendlyStayOnSun(boolean value)
propertyBuilder.setCanFriendlyStayOnSun(true)
```

### setCanCropsSurvivors
Can the seeds live or die during the event

```js
propertyBuilder.setCanCropsSurvivors(boolean value)
propertyBuilder.setCanCropsSurvivors(true)
```

### setCropsCantDeath
Seedlings that cannot die during the event

```js
propertyBuilder.setCropsCantDeath(ResourceLocation[] cropsIds)
propertyBuilder.setCropsCantDeath(["minecraft:carrot", "minecraft:potato"])
```

### setCanAnimalsTame
Can animals reproduce

```js
propertyBuilder.setCanAnimalsTame(boolean value)
propertyBuilder.setCanAnimalsTame(true)
```

### setAnimalsCantTame
Animals that cannot reproduce
```js
propertyBuilder.setAnimalsCantTame(EntityType<?>[] entityTypes)
propertyBuilder.setAnimalsCantTame(["minecraft:cow"])
```

### setCanZombieBurnInSun
Do zombies burn in the sun
```js
propertyBuilder.setCanZombieBurnInSun(boolean value)
propertyBuilder.setCanZombieBurnInSun(true)
```

### setCanSkeletonBurnInSun
Do skeleto burn in the sun
```js
propertyBuilder.setCanSkeletonBurnInSun(boolean value)
propertyBuilder.setCanSkeletonBurnInSun(true)
```

### setLogoSize
The size of the logo on the screen (if the logo is enabled in the render)

```js
propertyBuilder.setLogoSize(int logoSizeX, int logoSizeY)
propertyBuilder.setLogoSize(137, 20)
```

### setTimeToShowLogo
The time when the logo appeared (if the logo is enabled in the render)

```js
propertyBuilder.setTimeToShowLogo(int timeToShowLogo)
propertyBuilder.setTimeToShowLogo(50)
```

### setLogoAlphaPerTick
How much transparency increases (if the logo is enabled in the render)

```js
propertyBuilder.setLogoAlphaPerTick(double logoAlphaPerTick)
propertyBuilder.setLogoAlphaPerTick(5.1)
```

### setRenderTitleInScreenAfterLogo
Should I render the logo in the lower left part of the screen (if the logo is enabled in the render)
```js
propertyBuilder.setRenderTitleInScreenAfterLogo(boolean value)
propertyBuilder.setRenderTitleInScreenAfterLogo(true)
```

# Event Biome Property
# Event Structure Property
# Event Dimension Property