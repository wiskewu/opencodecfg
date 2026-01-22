# Shapes API Reference

## Konva.Shape

Base class for all shapes. Custom shapes can be created using `sceneFunc` and `hitFunc`.

### Parameters

| Name | Type | Description |
|------|------|-------------|
| fill | `String` | Fill color |
| stroke | `String` | Stroke color |
| strokeWidth | `Number` | Stroke width |
| lineJoin | `String` | 'miter', 'round', 'bevel' |
| lineCap | `String` | 'butt', 'round', 'square' |
| dash | `Array` | Dash pattern |
| shadowColor | `String` | Shadow color |
| shadowBlur | `Number` | Shadow blur |
| shadowOffset | `Object` | Shadow offset |
| shadowOpacity | `Number` | Shadow opacity |
| fillEnabled | `Boolean` | Enable fill |
| strokeEnabled | `Boolean` | Enable stroke |
| shadowEnabled | `Boolean` | Enable shadow |
| dashEnabled | `Boolean` | Enable dash |
| perfectDrawEnabled | `Boolean` | Enable perfect draw |
| shadowForStrokeEnabled | `Boolean` | Shadow for stroke |
| strokeScaleEnabled | `Boolean` | Stroke scale |
| hitStrokeWidth | `Number\|'auto'` | Hit stroke width |

### Methods

| Method | Description | Returns |
|--------|-------------|---------|
| `sceneFunc(func)` | Set custom draw function | `Function` |
| `hitFunc(func)` | Set custom hit function | `Function` |
| `hasShadow()` | Check if has shadow | `Boolean` |
| `hasFill()` | Check if has fill | `Boolean` |
| `hasStroke()` | Check if has stroke | `Boolean` |
| `intersects(point)` | Check if point intersects | `Boolean` |
| `getSelfRect()` | Get self rectangle | `Object` |
| `drawHitFromCache(alpha)` | Draw hit from cache | `Konva.Shape` |
| `stroke(color)` | Get/set stroke color | `String` |
| `strokeWidth(width)` | Get/set stroke width | `Number` |
| `fill(color)` | Get/set fill color | `String` |
| `lineJoin(join)` | Get/set line join | `String` |
| `lineCap(cap)` | Get/set line cap | `String` |
| `miterLimit(limit)` | Get/set miter limit | `Number` |
| `dash(array)` | Get/set dash array | `Array` |
| `dashOffset(offset)` | Get/set dash offset | `Number` |
| `shadowColor(color)` | Get/set shadow color | `String` |
| `shadowBlur(blur)` | Get/set shadow blur | `Number` |
| `shadowOpacity(opacity)` | Get/set shadow opacity | `Number` |
| `shadowOffset(offset)` | Get/set shadow offset | `Object` |
| `shadowOffsetX(x)` | Get/set shadow offset X | `Number` |
| `shadowOffsetY(y)` | Get/set shadow offset Y | `Number` |
| `fillEnabled(bool)` | Get/set fill enabled | `Boolean` |
| `strokeEnabled(bool)` | Get/set stroke enabled | `Boolean` |
| `shadowEnabled(bool)` | Get/set shadow enabled | `Boolean` |
| `dashEnabled(bool)` | Get/set dash enabled | `Boolean` |
| `strokeScaleEnabled(bool)` | Get/set stroke scale | `Boolean` |
| `hitStrokeWidth(width)` | Get/set hit stroke width | `Number` |
| `fillAfterStrokeEnabled(bool)` | Fill after stroke | `Boolean` |

### Gradient Properties

| Property | Description |
|----------|-------------|
| `fillLinearGradientStartPoint` | Linear gradient start point |
| `fillLinearGradientEndPoint` | Linear gradient end point |
| `fillLinearGradientColorStops` | Linear gradient color stops |
| `fillRadialGradientStartPoint` | Radial gradient start point |
| `fillRadialGradientEndPoint` | Radial gradient end point |
| `fillRadialGradientStartRadius` | Radial gradient start radius |
| `fillRadialGradientEndRadius` | Radial gradient end radius |
| `fillRadialGradientColorStops` | Radial gradient color stops |
| `fillPatternImage` | Pattern image |
| `fillPatternOffset` | Pattern offset |
| `fillPatternScale` | Pattern scale |
| `fillPatternRotation` | Pattern rotation |
| `fillPatternRepeat` | Pattern repeat |
| `fillPriority` | Fill priority |

### Custom Shape Example

```javascript
var customShape = new Konva.Shape({
  sceneFunc: function(context, shape) {
    context.beginPath();
    context.moveTo(0, 0);
    context.lineTo(100, 0);
    context.quadraticCurveTo(150, 50, 100, 100);
    context.lineTo(0, 100);
    context.closePath();
    context.fillStrokeShape(shape);
  },
  fill: 'red',
  stroke: 'black',
  strokeWidth: 2
});
```

## Konva.Rect

```javascript
new Konva.Rect(config)
```

### Parameters

| Name | Type | Description |
|------|------|-------------|
| width | `Number` | Width |
| height | `Number` | Height |
| cornerRadius | `Number\|Array` | Corner radius |

### Example

```javascript
var rect = new Konva.Rect({
  x: 50,
  y: 50,
  width: 100,
  height: 100,
  fill: 'red',
  stroke: 'black',
  strokeWidth: 2,
  cornerRadius: 10
});
```

## Konva.Circle

```javascript
new Konva.Circle(config)
```

### Parameters

| Name | Type | Description |
|------|------|-------------|
| radius | `Number` | Radius |

### Example

```javascript
var circle = new Konva.Circle({
  x: 100,
  y: 100,
  radius: 50,
  fill: 'blue'
});
```

## Konva.Ellipse

```javascript
new Konva.Ellipse(config)
```

### Parameters

| Name | Type | Description |
|------|------|-------------|
| radiusX | `Number` | Horizontal radius |
| radiusY | `Number` | Vertical radius |

## Konva.Arc

```javascript
new Konva.Arc(config)
```

### Parameters

| Name | Type | Description |
|------|------|-------------|
| innerRadius | `Number` | Inner radius |
| outerRadius | `Number` | Outer radius |
| angle | `Number` | Angle in degrees |
| rotation | `Number` | Rotation in degrees |

## Konva.Wedge

```javascript
new Konva.Wedge(config)
```

### Parameters

| Name | Type | Description |
|------|------|-------------|
| radius | `Number` | Radius |
| angle | `Number` | Angle in degrees |
| rotation | `Number` | Rotation in degrees |

## Konva.Ring

```javascript
new Konva.Ring(config)
```

### Parameters

| Name | Type | Description |
|------|------|-------------|
| innerRadius | `Number` | Inner radius |
| outerRadius | `Number` | Outer radius |

## Konva.RegularPolygon

```javascript
new Konva.RegularPolygon(config)
```

### Parameters

| Name | Type | Description |
|------|------|-------------|
| sides | `Number` | Number of sides |
| radius | `Number` | Radius |

## Konva.Star

```javascript
new Konva.Star(config)
```

### Parameters

| Name | Type | Description |
|------|------|-------------|
| numPoints | `Number` | Number of points |
| innerRadius | `Number` | Inner radius |
| outerRadius | `Number` | Outer radius |

## Konva.Line

```javascript
new Konva.Line(config)
```

### Parameters

| Name | Type | Description |
|------|------|-------------|
| points | `Array` | Array of points [x1, y1, x2, y2, ...] |
| tension | `Number` | Tension for smooth curves |
| closed | `Boolean` | Close the path |
| bezier | `Boolean` | Use bezier curves |

### Line Types

```javascript
// Simple line
new Konva.Line({
  points: [0, 0, 100, 50, 50, 100],
  stroke: 'black',
  closed: false
});

// Polygon
new Konva.Line({
  points: [0, 0, 100, 0, 100, 100, 0, 100],
  fill: 'green',
  closed: true
});

// Smooth line (spline)
new Konva.Line({
  points: [0, 0, 100, 50, 50, 100],
  stroke: 'black',
  tension: 0.5,
  closed: true
});
```

## Konva.Image

```javascript
new Konva.Image(config)
```

### Parameters

| Name | Type | Description |
|------|------|-------------|
| image | `Image` | HTML Image object |
| width | `Number` | Display width |
| height | `Number` | Display height |
| crop | `Object` | Crop region {x, y, width, height} |

### Example

```javascript
var imageObj = new Image();
imageObj.onload = function() {
  var image = new Konva.Image({
    x: 50,
    y: 50,
    image: imageObj,
    width: 200,
    height: 150,
    crop: { x: 0, y: 0, width: 100, height: 100 }
  });
  layer.add(image);
};
imageObj.src = 'path/to/image.jpg';
```

## Konva.Text

```javascript
new Konva.Text(config)
```

### Parameters

| Name | Type | Description |
|------|------|-------------|
| text | `String` | Text content |
| fontSize | `Number` | Font size |
| fontFamily | `String` | Font family |
| fontStyle | `String` | Font style (bold, italic) |
| textDecoration | `String` | Text decoration |
| align | `String` | 'left', 'center', 'right' |
| verticalAlign | `String` | 'top', 'middle', 'bottom' |
| padding | `Number` | Padding |
| width | `Number` | Wrap width |
| lineHeight | `Number` | Line height multiplier |
| letterSpacing | `Number` | Letter spacing |

### Example

```javascript
var text = new Konva.Text({
  x: 50,
  y: 50,
  text: 'Hello World',
  fontSize: 24,
  fontFamily: 'Arial',
  fill: 'black',
  width: 200,
  padding: 10,
  align: 'center'
});
```

## Konva.TextPath

```javascript
new Konva.TextPath(config)
```

### Parameters

| Name | Type | Description |
|------|------|-------------|
| text | `String` | Text content |
| data | `String` | SVG path data |
| fontSize | `Number` | Font size |
| fontFamily | `String` | Font family |

### Example

```javascript
var textPath = new Konva.TextPath({
  x: 0,
  y: 0,
  data: 'M10,10 Q100,100 200,10',
  text: 'Text along path',
  fontSize: 20,
  fontFamily: 'Arial',
  fill: 'black'
});
```

## Konva.Path

```javascript
new Konva.Path(config)
```

### Parameters

| Name | Type | Description |
|------|------|-------------|
| data | `String` | SVG path data |
| dataArray | `Array` | Path data as array |

### Example

```javascript
var path = new Konva.Path({
  x: 50,
  y: 50,
  data: 'M10,10 L50,10 L50,50 Z',
  fill: 'red',
  stroke: 'black',
  strokeWidth: 2
});
```

## Konva.Label

Container for text with tag background.

```javascript
new Konva.Label(config)
```

### Example

```javascript
var label = new Konva.Label({
  x: 100,
  y: 100,
  draggable: true
});

label.add(new Konva.Tag({
  fill: 'black',
  pointerDirection: 'down',
  pointerWidth: 10,
  pointerHeight: 10,
  lineJoin: 'round',
  cornerRadius: 5
}));

label.add(new Konva.Text({
  text: 'Tooltip text',
  fontFamily: 'Calibri',
  fontSize: 14,
  padding: 5,
  fill: 'white'
}));
```

## Konva.Tag

Background for Label.

```javascript
new Konva.Tag(config)
```

### Parameters

| Name | Type | Description |
|------|------|-------------|
| fill | `String` | Fill color |
| pointerDirection | `String` | 'up', 'down', 'left', 'right' |
| pointerWidth | `Number` | Pointer width |
| pointerHeight | `Number` | Pointer height |
| cornerRadius | `Number` | Corner radius |

## Konva.Sprite

```javascript
new Konva.Sprite(config)
```

### Parameters

| Name | Type | Description |
|------|------|-------------|
| image | `Image` | Sprite sheet image |
| animation | `String` |
| animations | `Object` | | Current animation name Animations object |
| frameRate | `Number` | Frame rate (fps) |
| frameIndex | `Number` | Current frame index |

### Example

```javascript
var sprite = new Konva.Sprite({
  x: 50,
  y: 50,
  image: spriteImage,
  animation: 'idle',
  animations: {
    idle: [
      0, 0, 50, 50,
      50, 0, 50, 50,
      100, 0, 50, 50
    ],
    run: [
      0, 50, 50, 50,
      50, 50, 50, 50
    ]
  },
  frameRate: 10
});
```

## Konva.Arrow

```javascript
new Konva.Arrow(config)
```

### Parameters

| Name | Type | Description |
|------|------|-------------|
| points | `Array` | Array of points |
| pointerLength | `Number` | Arrow pointer length |
| pointerWidth | `Number` | Arrow pointer width |
| pointerAtEnding | `Boolean` | Pointer at ending |
| pointerAtBeginning | `Boolean` | Pointer at beginning |
| fill | `String` | Fill color |
| stroke | `String` | Stroke color |
| strokeWidth | `Number` | Stroke width |
