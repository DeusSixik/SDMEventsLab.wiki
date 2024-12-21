# Event Render

```js

let renderBuilder = new EventRenderBuilder();

builder.addRender(renderBuilder)

//or 

builder.addRender(
    new EventRenderBuilder()
)
```

### addLogoRender

The image should be on the path `event_namespace:textures/events/even_name.png` (`sdmeventslab:textures/events/orda_event.png`)
To configure the display, see `Event Properties`

```js
renderBuilder.addLogoRender()
```

### addMoonTexture

```js
renderBuilder.addMoonTexture(ResourceLocation textureLocation)
```
```js
renderBuilder.addMoonTexture("sdmeventslab:textures/custom/moon_texture.png")
```

### addMoonColor

```js
renderBuilder.addMoonColor(float rColor, float gColor, float bColor, float aColor)
```
```js
renderBuilder.addMoonColor(0.2, 0.2, 0.2, 1)
```

### addMoonSize
```js
renderBuilder.addMoonSize(float size)
```
```js
renderBuilder.addMoonSize(25.0)
```

### addSunTexture
```js
renderBuilder.addSunTexture(ResourceLocation textureLocation)
```
```js
renderBuilder.addSunTexture("sdmeventslab:textures/custom/sun_texture.png")
```

### addSunColor
```js
renderBuilder.addSunColor(float rColor, float gColor, float bColor, float aColor)
```
```js
renderBuilder.addSunColor(0.2, 0.2, 0.2, 1)
```

### addSunSize
```js
renderBuilder.addSunSize(float size)
```
```js
renderBuilder.addSunSize(25.0)
```

### addSkyColor
```js
renderBuilder.addSkyColor(float rColor, float gColor, float bColor, float aColor)
```
```js
renderBuilder.addSkyColor(1, 0, 0, 1)
```

### addFogColor
```js
renderBuilder.addFogColor(float rColor, float gColor, float bColor)
```
```js
renderBuilder.addFogColor(0, 1, 0)
```

### addWaterColor
```js
renderBuilder.addWaterColor(float rColor, float gColor, float bColor)
```
```js
renderBuilder.addWaterColor(1, 0, 0)
```

### addWaterFogColor
```js
renderBuilder.addWaterFogColor(float rColor, float gColor, float bColor)
```
```js
renderBuilder.addWaterFogColor(1, 0, 0)
```