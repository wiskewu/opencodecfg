# Styling Reference

## Fill

### Solid Color

```js
shape.fill('red');
shape.fill('#FF0000');
shape.fill('rgb(255, 0, 0)');
shape.fill('rgba(255, 0, 0, 0.5)');
```

### Linear Gradient

```js
shape.fillLinearGradientStartPoint({ x: 0, y: 0 });
shape.fillLinearGradientEndPoint({ x: 100, y: 100 });
shape.fillLinearGradientColorStops([
  0, 'red',           // 0% = red
  0.5, 'green',       // 50% = green
  1, 'blue'           // 100% = blue
]);
shape.fillPriority('linear-gradient');
```

### Radial Gradient

```js
shape.fillRadialGradientStartPoint({ x: 0, y: 0 });
shape.fillRadialGradientStartRadius(0);
shape.fillRadialGradientEndPoint({ x: 0, y: 0 });
shape.fillRadialGradientEndRadius(100);
shape.fillRadialGradientColorStops([
  0, 'white',         // Center = white
  1, 'black'          // Edge = black
]);
shape.fillPriority('radial-gradient');
```

### Pattern Fill

```js
// Create pattern from image
const patternImage = new Image();
patternImage.src = 'pattern.png';
patternImage.onload = function () {
  shape.fillPatternImage(patternImage);
  shape.fillPatternOffset({ x: 0, y: 0 });
  shape.fillPatternScale({ x: 1, y: 1 });
  shape.fillPatternRotation(0);
  shape.fillPatternOffset({ x: 10, y: 10 });
};
```

### Fill Priority

```js
// Control fill rendering order
shape.fillPriority('color');           // Color only
shape.fillPriority('linear-gradient'); // Linear gradient
shape.fillPriority('radial-gradient'); // Radial gradient
shape.fillPriority('pattern');         // Pattern
shape.fillPriority('multi');           // Multiple fills
```

## Stroke

### Basic Stroke

```js
shape.stroke('black');
shape.stroke('#000000');
shape.strokeWidth(4);
```

### Stroke Cap

```js
shape.lineCap('butt');   // Default, flat ends
shape.lineCap('round');  // Rounded ends
shape.lineCap('square'); // Square ends
```

### Stroke Join

```js
shape.lineJoin('miter');  // Sharp corners (default)
shape.lineJoin('round');  // Rounded corners
shape.lineJoin('bevel');  // Beveled corners
```

### Dashed Stroke

```js
shape.dash([10, 5]);           // 10px dash, 5px gap
shape.dash([10, 5, 2, 5]);     // Complex pattern
shape.dashEnabled(true);       // Enable dashes
```

### Stroke Scale Enabled

```js
shape.strokeScaleEnabled(true);  // Scale stroke with shape (default)
shape.strokeScaleEnabled(false); // Keep stroke constant width
```

## Shadow

```js
shape.shadowColor('black');
shape.shadowOffsetX(10);
shape.shadowOffsetY(10);
shape.shadowBlur(20);
shape.shadowOpacity(0.5);

// Or combined
shape.shadow({
  color: 'black',
  offset: { x: 10, y: 10 },
  blur: 20,
  opacity: 0.5
});
```

### Shadow with Stroke

```js
// Include stroke in shadow
shape.shadowForStrokeEnabled(true);  // Default
shape.shadowForStrokeEnabled(false); // Shadow only fill
```

## Opacity and Visibility

### Opacity

```js
shape.opacity(0.5);  // 50% opacity
shape.opacity();     // Get current opacity
```

### Global Composite Operation

```js
shape.globalCompositeOperation('source-over');  // Default
shape.globalCompositeOperation('lighter');      // Additive blending
shape.globalCompositeOperation('multiply');     // Multiply
shape.globalCompositeOperation('screen');       // Screen
shape.globalCompositeOperation('overlay');      // Overlay
shape.globalCompositeOperation('darken');       // Darken
shape.globalCompositeOperation('lighten');      // Lighten
shape.globalCompositeOperation('color-dodge');  // Color dodge
shape.globalCompositeOperation('color-burn');   // Color burn
shape.globalCompositeOperation('hard-light');   // Hard light
shape.globalCompositeOperation('soft-light');   // Soft light
shape.globalCompositeOperation('difference');   // Difference
shape.globalCompositeOperation('exclusion');    // Exclusion
shape.globalCompositeOperation('hue');          // Hue
shape.globalCompositeOperation('saturation');   // Saturation
shape.globalCompositeOperation('color');        // Color
shape.globalCompositeOperation('luminosity');   // Luminosity
```

### Visibility

```js
shape.visible(true);
shape.visible();  // Returns boolean
shape.show();
shape.hide();
```

### Listening

```js
shape.listening(true);   // Enable event listening (default)
shape.listening(false);  // Disable event listening
shape.listening();       // Returns boolean
```

## Perfect Draw

For pixel-perfect rendering:

```js
shape.perfectDrawEnabled(true);   // Enable (default)
shape.perfectDrawEnabled(false);  // Disable for better performance
```

## Shadow Cache

```js
// Separate shadow cache for complex shapes
shape.shadowCacheEnabled(true);
shape.shadowCacheEnabled(false);
```

## Example: Complex Styling

```js
const rect = new Konva.Rect({
  x: 50,
  y: 50,
  width: 200,
  height: 100,
  
  // Fill
  fill: 'linear-gradient',
  fillLinearGradientStartPoint: { x: 0, y: 0 },
  fillLinearGradientEndPoint: { x: 200, y: 0 },
  fillLinearGradientColorStops: [0, 'red', 0.5, 'yellow', 1, 'blue'],
  
  // Stroke
  stroke: 'black',
  strokeWidth: 2,
  lineCap: 'round',
  lineJoin: 'round',
  dash: [10, 5],
  
  // Shadow
  shadowColor: 'rgba(0,0,0,0.5)',
  shadowOffsetX: 5,
  shadowOffsetY: 5,
  shadowBlur: 10,
  
  // Other
  opacity: 0.9,
  cornerRadius: 10,
});
```

## Getting Style Properties

```js
// Get current fill
const fill = shape.fill();

// Get gradient properties
const startPoint = shape.fillLinearGradientStartPoint();
const endPoint = shape.fillLinearGradientEndPoint();
const colorStops = shape.fillLinearGradientColorStops();

// Get opacity
const opacity = shape.opacity();

// Get stroke settings
const stroke = shape.stroke();
const strokeWidth = shape.strokeWidth();
```
