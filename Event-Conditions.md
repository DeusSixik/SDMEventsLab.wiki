# Event Conditions

### addDayCondition

```js
/*
ConditionType.EQUALS
ConditionType.LESS
ConditionType.EQUALS_LESS
ConditionType.GREATER
ConditionType.EQUALS_GREATER
 */

builder.addDayCondition(long day, ConditionType predicate)
```

```js
builder.addDayCondition(1, ConditionType.LESS)
```

### addBiomeCondition (Only LOCAL)
```js
builder.addBiomeCondition(ResourceLocation biomeID)
```

```js
builder.addBiomeCondition('minecraft:desert')
```

### addDimensionCondition (Only LOCAL)
```js
builder.addDimensionCondition(ResourceLocation biomeID)
```

```js
builder.addDimensionCondition('minecraft:the_end')
```

### addWeatherCondition
```js
/*
WeatherType.THUNDER
WeatherType.RAIN
WeatherType.NONE
*/

builder.addWeatherCondition(WeatherType type)
```

```js
builder.addWeatherCondition(WeatherType.THUNDER)
```

### addPlayerOnlineCondition
```js
/*
ConditionType.EQUALS
ConditionType.LESS
ConditionType.EQUALS_LESS
ConditionType.GREATER
ConditionType.EQUALS_GREATER
 */
builder.addPlayerOnlineCondition(int countPlayers, ConditionType type)
```

```js
builder.addPlayerOnlineCondition(10, ConditionType.LESS)
```

## addCustomCondition
If you want to make your own conditions for the event

```js
let conditionBuilder = new EventConditionBuilder();

builder.addCustomCondition(conditionBuilder)

//or 

builder.addCustomCondition(
    new EventConditionBuilders()
)
```

### addGlobal
```js
conditionBuilder.addGlobal(Function<MinecraftServer, Boolean> consumer)
```

```js
conditionBuilder.addGlobal((server) => {
    return server.getPlayerList().getPlayerCount() >= 20;
})
```

### addLocal
```js
conditionBuilder.addLocal(Function<ServerPlayer, Boolean> consumer)
```

```js
conditionBuilder.addLocal((player) => {
    return player.getY() >= 10;
})
```