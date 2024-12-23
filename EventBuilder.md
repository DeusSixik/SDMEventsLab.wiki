# EventBuilder
It all starts in the builder. Imagine that you are building a construction kit

```js
/**
EventSide.GLOBAL - events are events that occur for all players on the server
EventSide.LOCAL - events are events that occur only for the player

EventBuilder.createEventString(eventID, eventType)
*/

let builder = EventBuilder.createEventString("sdmeventslab:metel_event", EventSide.GLOBAL);
```

now you need to add [functions](https://github.com/SagaDeoMissTeam/SDMEventsLab/wiki/Event-Functions) to the event.

```js
//All mobs that spawn will be replaced with zombies in diamond armor. Also, in the player's circle, all residents will be replaced with zombies.

let functionBuilder = new EventFunctionBuilder()
functionBuilder.addSpawnReplaceWithCustomFunction(EntityType.ZOMBIE, [], (event, entity) => {
        if(entity.getType() == 'minecraft:zombie') {
            entity.headArmorItem = 'minecraft:diamond_helmet'
            entity.chestArmorItem = 'minecraft:diamond_chestplate'
            entity.legsArmorItem = 'minecraft:diamond_leggings'
            entity.feetArmorItem = 'minecraft:diamond_boots'
        }
    }) 
    .addReplaceAroundEntityFunction(10, (entity) => {
        if(entity.type.equals(EntityType.ZOMBIE)) {
            return EntityType.VILLAGER;
        }
        return null;
    })

builder.addFunction(functionBuilder)
```

After adding the functions, you need to create the [conditions](https://github.com/SagaDeoMissTeam/SDMEventsLab/wiki/Event-Conditions) for the event to appear. If you don't do them, the event will try to start every day. **(Optional)**

```js
// if there are 2 or fewer players on the server and the day is 6 but not more than 12

builder.addPlayerOnlineCondition(2, ConditionType.EQUALS_LESS).addDayCondition(6, ConditionType.EQUALS_GREATER).addDayCondition(12, ConditionType.EQUALS_LESS)
```

Now you should [configure](https://github.com/SagaDeoMissTeam/SDMEventsLab/wiki/Event-Properties) the event parameter. **(Optional)**

```js
builder.addEventProperty(
    new EventPropertyBuilder()
    .setChanceStartEvent(33.3)
    .setPlayerCanUseShield(false)
    .setCanCropsSurvivors(false)
    .setCanZombieBurnInSun(false)
    .setRenderTitleInScreenAfterLogo(true)
    .setLogoSize(170, 62)
)
```

Now we will add unique [rendering](https://github.com/SagaDeoMissTeam/SDMEventsLab/wiki/Event-Render) effects for the event. **(Optional)**

```js
builder.addRender(
    new EventRenderBuilder()
    .addLogoRender()
    .addSunSize(150.0)
)
```

After setting up, you need to announce the creation of the event.

```js
builder.create();
```

## Full Script

```js
let builder = EventBuilder.createEventString("sdmeventslab:metel_event", EventSide.GLOBAL);
let functionBuilder = new EventFunctionBuilder()
functionBuilder.addSpawnReplaceWithCustomFunction(EntityType.ZOMBIE, [], (event, entity) => {
        if(entity.getType() == 'minecraft:zombie') {
            entity.headArmorItem = 'minecraft:diamond_helmet'
            entity.chestArmorItem = 'minecraft:diamond_chestplate'
            entity.legsArmorItem = 'minecraft:diamond_leggings'
            entity.feetArmorItem = 'minecraft:diamond_boots'
        }
    }) 
    .addReplaceAroundEntityFunction(10, (entity) => {
        if(entity.type.equals(EntityType.ZOMBIE)) {
            return EntityType.VILLAGER;
        }
        return null;
    })

builder.addFunction(functionBuilder)

builder.addPlayerOnlineCondition(2, ConditionType.EQUALS_LESS).addDayCondition(6, ConditionType.EQUALS_GREATER).addDayCondition(12, ConditionType.EQUALS_LESS)

builder.addEventProperty(
    new EventPropertyBuilder()
    .setChanceStartEvent(33.3)
    .setPlayerCanUseShield(false)
    .setCanCropsSurvivors(false)
    .setCanZombieBurnInSun(false)
    .setRenderTitleInScreenAfterLogo(true)
    .setLogoSize(170, 62)
)

builder.addRender(
    new EventRenderBuilder()
    .addLogoRender()
    .addSunSize(150.0)
)

builder.create();
```