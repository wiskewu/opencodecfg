# Shapes Reference

## Rectangle

```js
const rect = new Konva.Rect({
  x: 50,
  y: 50,
  width: 100,
  height: 100,
  fill: 'red',
  stroke: 'black',
  strokeWidth: 2,
  cornerRadius: 10,      // Rounded corners
  cornerRadius: [10, 20, 30, 40],  // Individual corners
  dash: [10, 5],         // Dashed border
  shadowBlur: 10,
});
```

### Rectangle Properties

- `x`, `y` - Position
- `width`, `height` - Dimensions
- `cornerRadius` - Rounded corners (number or array of 4)
- `dash` - [dashArray, gapArray]

## Circle

```js
const circle = new Konva.Circle({
  x: 100,
  y: 100,
  radius: 50,
  fill: 'blue',
  stroke: 'black',
  strokeWidth: 2,
});
```

### Circle Properties

- `x`, `y` - Center position
- `radius` - Radius in pixels

## Ellipse

```js
const ellipse = new Konva.Ellipse({
  x: 100,
  y: 100,
  radiusX: 75,           // Horizontal radius
  radiusY: 50,           // Vertical radius
  fill: 'green',
  stroke: 'black',
  strokeWidth: 2,
});
```

### Ellipse Properties

- `x`, `y` - Center position
- `radiusX` - Horizontal radius
- `radiusY` - Vertical radius

## Line

```js
// Simple line
const line = new Konva.Line({
  points: [0, 0, 100, 50, 50, 100],
  stroke: 'black',
  strokeWidth: 2,
  lineCap: 'round',
  lineJoin: 'round',
  dash: [10, 5],
});

// Open polygon (same points)
line.closed(true);  // Close the path

// Smooth line (spline)
const spline = new Konva.Line({
  points: [0, 0, 100, 50, 50, 100],
  stroke: 'black',
  strokeWidth: 2,
  tension: 0.5,        // 0 = straight, 0.5 = smooth, 1 = very smooth
});

// Blob/Organic shape
const blob = new Konva.Line({
  points: [73, 192, 73, 192, 340, 192, 340, 200],
  stroke: 'black',
  strokeWidth: 2,
  fill: 'red',
  tension: 0.4,
  closed: true,        // Close the shape for fill
  bezier: true,        // Use bezier curves
});
```

### Line Properties

- `points` - Array of [x1, y1, x2, y2, ...]
- `tension` - Smoothness (0-1)
- `closed` - Close the path
- `bezier` - Use bezier curves for smoothness
- `lineCap` - 'butt', 'round', 'square'
- `lineJoin` - 'miter', 'round', 'bevel'

## RegularPolygon

```js
const pentagon = new Konva.RegularPolygon({
  x: 150,
  y: 150,
  sides: 5,
  radius: 70,
  fill: 'purple',
  stroke: 'black',
  strokeWidth: 2,
  rotation: 0,
});
```

### RegularPolygon Properties

- `x`, `y` - Center position
- `sides` - Number of sides (3+)
- `radius` - Distance from center to vertices
- `rotation` - Rotation in degrees

## Star

```js
const star = new Konva.Star({
  x: 150,
  y: 150,
  numPoints: 5,
  innerRadius: 30,
  outerRadius: 70,
  fill: 'yellow',
  stroke: 'orange',
  strokeWidth: 2,
});
```

### Star Properties

- `x`, `y` - Center position
- `numPoints` - Number of points
- `innerRadius` - Inner radius
- `outerRadius` - Outer radius
- `rotation` - Rotation in degrees

## Image

```js
const imageObj = new Image();
imageObj.onload = function () {
  const image = new Konva.Image({
    x: 50,
    y: 50,
    image: imageObj,
    width: 200,
    height: 150,
    draggable: true,
    crop: { x: 0, y: 0, width: 100, height: 100 },  // Crop region
  });
  layer.add(image);
};
imageObj.src = 'path/to/image.jpg';
```

### Image Properties

- `image` - HTML Image object
- `width`, `height` - Display dimensions
- `crop` - { x, y, width, height }
- `imageSmoothingEnabled` - Enable image smoothing

## Text

```js
const text = new Konva.Text({
  x: 50,
  y: 50,
  text: 'Hello World',
  fontSize: 20,
  fontFamily: 'Arial',
  fill: 'black',
  width: 200,           // Wrap at this width
  padding: 10,          // Padding around text
  align: 'left',        // 'left', 'center', 'right'
  verticalAlign: 'top', // 'top', 'middle', 'bottom'
  lineHeight: 1.5,      // Line height multiplier
  letterSpacing: 2,     // Letter spacing
  textDecoration: 'underline',  // 'none', 'underline', 'line-through'
  fontStyle: 'bold italic',     // 'normal', 'bold', 'italic'
});
```

### Text Properties

- `text` - Text content
- `fontSize` - Font size in pixels
- `fontFamily` - Font family name
- `fontStyle` - 'normal', 'bold', 'italic' (comma-separated)
- `textDecoration` - 'none', 'underline', 'line-through'
- `width` - Wrap width
- `padding` - Padding
- `align` - 'left', 'center', 'right'
- `verticalAlign` - 'top', 'middle', 'bottom'
- `lineHeight` - Line height multiplier
- `letterSpacing` - Letter spacing

### Text Methods

```js
// Get text width/height
const textWidth = text.width();
const textHeight = text.height();

// Set text
text.text('New text');
text.text(['Line 1', 'Line 2', 'Line 3']);  // Multi-line

// Get text content
const lines = text.text();  // Returns array if set as array
```

## TextPath

```js
const textPath = new Konva.TextPath({
  x: 0,
  y: 0,
  data: 'M10,10 Q100,100 200,10',  // SVG path data
  text: 'Text along path',
  fontSize: 20,
  fontFamily: 'Arial',
  fill: 'black',
  fillEnabled: true,
  strokeEnabled: false,
});
```

### TextPath Properties

- `data` - SVG path data
- `text` - Text to render
- `fontSize`, `fontFamily`, `fill` - Same as Text
- `fillEnabled`, `strokeEnabled` - Rendering options

## Label

Labels consist of a Tag (background) and Text:

```js
const label = new Konva.Label({
  x: 100,
  y: 100,
  draggable: true,
});

label.add(new Konva.Tag({
  fill: 'black',
  pointerDirection: 'down',    // 'up', 'down', 'left', 'right'
  pointerWidth: 10,
  pointerHeight: 10,
  lineJoin: 'round',
  shadowColor: 'black',
  shadowBlur: 10,
  shadowOffset: { x: 10, y: 10 },
  shadowOpacity: 0.5,
}));

label.add(new Konva.Text({
  text: 'Tooltip text',
  fontFamily: 'Calibri',
  fontSize: 14,
  padding: 5,
  fill: 'white',
}));
```

### Tag Properties

- `fill` - Background color
- `pointerDirection` - Direction of pointer
- `pointerWidth`, `pointerHeight` - Pointer dimensions
- `cornerRadius` - Rounded corners
- `lineJoin` - 'miter', 'round', 'bevel'

## Path

```js
const path = new Konva.Path({
  x: 50,
  y: 50,
  data: 'M10,10 L50,10 L50,50 Z',  // SVG path data
  fill: 'red',
  stroke: 'black',
  strokeWidth: 2,
  scale: { x: 2, y: 2 },
  rotation: 45,
});
```

### Path Data Commands

- `M x,y` - Move to
- `L x,y` - Line to
- `H x` - Horizontal line
- `V y` - Vertical line
- `C x1,y1 x2,y2 x,y` - Cubic bezier
- `Q x1,y1 x,y` - Quadratic bezier
- `A rx,ry x-axis-rotation large-arc-flag sweep-flag x,y` - Arc
- `Z` - Close path

## Wedge

```js
const wedge = new Konva.Wedge({
  x: 100,
  y: 100,
  radius: 70,
  angle: 60,            // Angle in degrees
  rotation: 0,
  fill: 'orange',
  stroke: 'black',
  strokeWidth: 2,
});
```

### Wedge Properties

- `x`, `y` - Center position
- `radius` - Radius
- `angle` - Angle in degrees
- `rotation` - Starting rotation in degrees

## Arc

```js
const arc = new Konva.Arc({
  x: 100,
  y: 100,
  innerRadius: 40,
  outerRadius: 70,
  angle: 180,
  rotation: 0,
  fill: 'red',
  stroke: 'black',
  strokeWidth: 2,
});
```

### Arc Properties

- `x`, `y` - Center position
- `innerRadius` - Inner radius
- `outerRadius` - Outer radius
- `angle` - Angle in degrees
- `rotation` - Starting rotation in degrees

## Ring

```js
const ring = new Konva.Ring({
  x: 100,
  y: 100,
  innerRadius: 30,
  outerRadius: 70,
  fill: 'gold',
  stroke: 'black',
  strokeWidth: 2,
});
```

### Ring Properties

- `x`, `y` - Center position
- `innerRadius` - Inner radius
- `outerRadius` - Outer radius

## Custom Shape

```js
const customShape = new Konva.Shape({
  x: 50,
  y: 50,
  sceneFunc: function (context, shape) {
    context.beginPath();
    context.moveTo(0, 0);
    context.lineTo(100, 0);
    context.quadraticCurveTo(150, 50, 100, 100);
    context.lineTo(0, 100);
    context.closePath();
    
    // Fill and stroke using shape properties
    context.fillStrokeShape(shape);
  },
  fill: 'blue',
  stroke: 'black',
  strokeWidth: 2,
  hitFunc: function (context, shape) {
    // Custom hit detection (optional)
    context.beginPath();
    context.rect(0, 0, 100, 100);
    context.fillStrokeShape(shape);
  },
});
```

### Custom Shape Methods

- `sceneFunc(context, shape)` - Rendering function
- `hitFunc(context, shape)` - Custom hit detection (for complex shapes)
- `fillFunc(context, shape)` - Custom fill logic
- `strokeFunc(context, shape)` - Custom stroke logic

## Sprite

```js
const sprite = new Konva.Sprite({
  x: 50,
  y: 50,
  image: imageObj,
  animation: 'idle',        // Current animation
  animations: {             // Animation definitions
    idle: [
      0, 0, 50, 50,    // frame 1: x, y, width, height
      50, 0, 50, 50,   // frame 2
      100, 0, 50, 50,  // frame 3
    ],
    run: [
      0, 50, 50, 50,
      50, 50, 50, 50,
    ]
  },
  frameRate: 10,            // Frames per second
  frameIndex: 0,            // Current frame
});
```

### Sprite Methods

```js
sprite.startAnimation();
sprite.stopAnimation();
sprite.animation('run');  // Switch animation
const isPlaying = sprite.isAnimating();
```

## Shape Properties Summary

All shapes support these common properties:

| Property | Description |
|----------|-------------|
| `x`, `y` | Position |
| `width`, `height` | Dimensions |
| `scaleX`, `scaleY` | Scale factor |
| `rotation` | Rotation in degrees |
| `offsetX`, `offsetY` | Offset for transform origin |
| `fill` | Fill color/gradient |
| `fillPriority` | 'color', 'linear-gradient', etc. |
| `stroke` | Stroke color |
| `strokeWidth` | Stroke width |
| `opacity` | Opacity (0-1) |
| `visible` | Visibility |
| `listening` | Event listening |
| `name` | Name for selection |
| `id` | Unique ID |
| `draggable` | Enable drag |
| `shadowColor` | Shadow color |
| `shadowBlur` | Shadow blur |
| `shadowOffset` | Shadow offset |
| `shadowOpacity` | Shadow opacity |
| `perfectDrawEnabled` | Enable pixel-perfect drawing |
| `shadowForStrokeEnabled` | Include stroke in shadow |
