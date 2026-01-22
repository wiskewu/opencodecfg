# Utilities API Reference

## Konva.Util

### haveIntersection(r1, r2)

Check if two rectangles intersect.

```javascript
Konva.Util.haveIntersection(r1, r2)
```

**Parameters:**
- `r1` - Rectangle {x, y, width, height}
- `r2` - Rectangle {x, y, width, height}

**Returns:** `Boolean`

**Example:**
```javascript
var rect1 = { x: 0, y: 0, width: 100, height: 100 };
var rect2 = { x: 50, y: 50, width: 100, height: 100 };

var isIntersecting = Konva.Util.haveIntersection(rect1, rect2);
// Returns: true
```

### getRandomColor()

Get random hex color.

```javascript
Konva.Util.getRandomColor()
```

**Returns:** `String` - Hex color string

**Example:**
```javascript
var color = Konva.Util.getRandomColor();
// Returns: '#f2ac33' (random)
```

### isIOS()

Check if running on iOS.

```javascript
Konva.Util.isIOS()
```

**Returns:** `Boolean`

### isDragging

Global drag distance threshold.

```javascript
Konva.dragDistance = 3;  // Default: 3 pixels
```

### requestAnimFrame

Request animation frame.

```javascript
Konva.Util.requestAnimFrame(function)
```

### getArmedPointerNumber()

Get number of pointers in drag.

```javascript
Konva.Util.getArmedPointerNumber()
```

**Returns:** `Number`

### hexToRgb(hex)

Convert hex color to RGB.

```javascript
Konva.Util.hexToRgb(hex)
```

**Parameters:**
- `hex` - Hex color string

**Returns:** `Object` - {r, g, b}

**Example:**
```javascript
var rgb = Konva.Util.hexToRgb('#ff0000');
// Returns: {r: 255, g: 0, b: 0}
```

### rgbToHex(r, g, b)

Convert RGB to hex color.

```javascript
Konva.Util.rgbToHex(r, g, b)
```

**Parameters:**
- `r` - Red value (0-255)
- `g` - Green value (0-255)
- `b` - Blue value (0-255)

**Returns:** `String` - Hex color string

### getRGB(color)

Get RGB values from any color format.

```javascript
Konva.Util.getRGB(color)
```

**Parameters:**
- `color` - Color string (hex, rgb, rgba)

**Returns:** `Object` - {r, g, b}

**Example:**
```javascript
var rgb = Konva.Util.getRGB('rgb(255, 0, 0)');
// Returns: {r: 255, g: 0, b: 0}

var rgb2 = Konva.Util.getRGB('#00ff00');
// Returns: {r: 0, g: 255, b: 0}
```

## Konva.Transform

2D affine transformation.

```javascript
new Konva.Transform(config)
```

### Parameters

| Name | Type | Description |
|------|------|-------------|
| a | `Number` | Scale x |
| b | `Number` | Skew y |
| c | `Number` | Skew x |
| d | `Number` | Scale y |
| tx | `Number` | Translation x |
| ty | `Number` | Translation y |

### Methods

| Method | Description | Returns |
|--------|-------------|---------|
| `getMatrix()` | Get transform matrix | `Array` |
| `getTranslation()` | Get translation | `Object` |
| `invert()` | Get inverse transform | `Konva.Transform` |
| `translate(x, y)` | Translate | `Konva.Transform` |
| `scale(sx, sy)` | Scale | `Konva.Transform` |
| `rotate(deg)` | Rotate (degrees) | `Konva.Transform` |
| `point(point)` | Transform point | `Object` |

### Example

```javascript
var transform = new Konva.Transform();

// Get transform from node
var nodeTransform = node.getAbsoluteTransform();

// Transform a point
var point = transform.point({ x: 100, y: 100 });

// Get inverse
var inverse = transform.invert();

// Chain transformations
transform
  .translate(100, 100)
  .scale(2, 2)
  .rotate(45);
```

## Konva.Context

Canvas 2D context wrapper.

```javascript
layer.getContext()
```

### Methods

| Method | Description |
|--------|-------------|
| `clear(bounds)` | Clear canvas |
| `fillShape(shape)` | Fill shape |
| `strokeShape(shape)` | Stroke shape |
| `fillStrokeShape(shape)` | Fill and stroke shape |
| `getNativeContext()` | Get native context |
| `setTransform(a, b, c, d, tx, ty)` | Set transform |
| `resetTransform()` | Reset transform |

## Konva.Canvas

Canvas wrapper.

```javascript
layer.getCanvas()
```

### Methods

| Method | Description | Returns |
|--------|-------------|---------|
| `getContext()` | Get context | `Konva.Context` |
| `getElement()` | Get native canvas | `HTMLCanvasElement` |
| `getWidth()` | Get width | `Number` |
| `setWidth(width)` | Set width | - |
| `getHeight()` | Get height | `Number` |
| `setHeight(height)` | Set height | - |
| `getPixelRatio()` | Get pixel ratio | `Number` |
| `setPixelRatio(ratio)` | Set pixel ratio | - |

## Konva.Easings

Easing functions for tweens. See `animation-api.md` for details.

## Konva.Filters

Filter functions for images. See `filters-api.md` for details.

## Global Settings

### Drag Distance

```javascript
Konva.dragDistance = 3;  // Pixels before drag starts
```

### Pixel Ratio

```javascript
Konva.pixelRatio = window.devicePixelRatio;
```

### Show Warnings

```javascript
Konva.showWarnings = true;
```

## Color Utilities

```javascript
// Parse color
var parsed = Konva.Util.getRGB('rgba(255, 0, 0, 0.5)');
// {r: 255, g: 0, b: 0, a: 0.5}

// Convert formats
var hex = Konva.Util.rgbToHex(255, 0, 0);
// '#ff0000'

var rgb = Konva.Util.hexToRgb('#ff0000');
// {r: 255, g: 0, b: 0}
```

## Clone and Serialization

```javascript
// Clone node with new properties
var clone = node.clone({
  x: 100,
  fill: 'blue'
});

// Convert to JSON
var json = node.toJSON();

// Create from JSON
var newNode = Konva.Node.create(json);
```

## Debounce

```javascript
// Custom debounce implementation
function debounce(func, wait) {
  var timeout;
  return function() {
    var context = this, args = arguments;
    clearTimeout(timeout);
    timeout = setTimeout(function() {
      func.apply(context, args);
    }, wait);
  };
}

// Usage
var debouncedDraw = debounce(function() {
  layer.batchDraw();
}, 100);
```

## Throttle

```javascript
// Custom throttle implementation
function throttle(func, limit) {
  var inThrottle;
  return function() {
    var args = arguments;
    var context = this;
    if (!inThrottle) {
      func.apply(context, args);
      inThrottle = true;
      setTimeout(function() {
        inThrottle = false;
      }, limit);
    }
  };
}
```

## Frame Utilities

```javascript
// Convert degrees to radians
function toRadians(deg) {
  return deg * Math.PI / 180;
}

// Convert radians to degrees
function toDegrees(rad) {
  return rad * 180 / Math.PI;
}

// Linear interpolation
function lerp(start, end, t) {
  return start + (end - start) * t;
}

// Clamp value
function clamp(value, min, max) {
  return Math.min(Math.max(value, min), max);
}
```

## Common Patterns

### Check Node Type

```javascript
// Get class name
var className = node.getClassName();
// 'Circle', 'Rect', 'Layer', etc.

// Get node type
var type = node.getType();
// 'Shape', 'Layer', 'Group', 'Stage'

// Instance check
if (node instanceof Konva.Circle) {
  // It's a circle
}
```

### Find Ancestors

```javascript
// Get parent group
var group = node.findAncestor('Group');

// Get first ancestor with specific name
var ancestor = node.findAncestor('.myGroup');

// Get all ancestors of type Layer
var layers = node.findAncestors('Layer');
```

### Event Delegation

```javascript
// Attach to layer
layer.on('click', 'Circle', function(evt) {
  // Only triggered when a Circle is clicked
  var circle = evt.target;
  console.log('Circle clicked:', circle);
});

// Multiple selectors
layer.on('click tap', 'Circle, Rect', function(evt) {
  var shape = evt.target;
});
```
