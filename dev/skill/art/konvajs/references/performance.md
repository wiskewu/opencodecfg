# Performance Reference

## Caching

Caching converts complex shapes into static images, dramatically improving performance for complex rendering.

### Basic Caching

```js
// Cache a single shape
shape.cache();

// Cache with custom bounds
shape.cache({
  x: shape.x() - padding,
  y: shape.y() - padding,
  width: shape.width() + padding * 2,
  height: shape.height() + padding * 2,
});

// Clear cache
shape.clearCache();
```

### Cache Options

```js
shape.cache({
  x: 0,                    // Cache region x
  y: 0,                    // Cache region y
  width: 200,              // Cache region width
  height: 200,             // Cache region height
  pixelRatio: 1,           // Pixel ratio (1 = normal, 2 = high DPI)
  imageSmoothingEnabled: true,  // Image smoothing
});
```

### When to Cache

```js
// Cache shapes with filters
image.cache();
image.filters([Konva.Filters.Blur, Konva.Filters.Shadow]);

// Cache shapes with shadows
shape.cache();

// Cache complex custom shapes
customShape.cache();

// Cache text
text.cache();

// Don't cache simple shapes
const rect = new Konva.Rect({
  fill: 'red',
  stroke: 'black',
});
// No need to cache simple shapes
```

### Cache Layers

```js
// Cache entire layer
layer.cache();

// Cache with options
layer.cache({
  x: 0,
  y: 0,
  width: stage.width(),
  height: stage.height(),
  pixelRatio: 2,
});

// Clear layer cache
layer.clearCache();
```

## Layer Management

### Separate Static and Dynamic Content

```js
// Static background layer (rarely changes)
const backgroundLayer = new Konva.Layer();
stage.add(backgroundLayer);

// Dynamic content layer (changes frequently)
const shapeLayer = new Konva.Layer();
stage.add(shapeLayer);

// Only redraw the dynamic layer
shapeLayer.batchDraw();
```

### Use batchDraw

```js
// Instead of layer.draw()
layer.draw();        // Force immediate draw
layer.batchDraw();   // Batch for better performance (preferred)
```

### Layer Optimization

```js
// Cache static layer
backgroundLayer.cache();

// Disable hit graph for static layers
backgroundLayer.hitGraphEnabled(false);

// Batch draws
shapeLayer.batchDraw();
```

## Reducing Draw Calls

### Group Operations

```js
// Create a group for batch operations
const group = new Konva.Group();

group.add(shape1);
group.add(shape2);
group.add(shape3);

layer.add(group);

// Operate on entire group
group.y(100);           // Move all shapes
group.scale({ x: 2 });  // Scale all shapes
group.visible(false);   // Hide all shapes

// Batch draw after group operations
layer.batchDraw();
```

### Use find Efficiently

```js
// Cache find results
const circles = layer.find('Circle');

// Don't repeatedly search
// Bad
layer.find('Circle').forEach(c => c.fill('red'));
layer.find('Circle').forEach(c => c.stroke('black'));

// Good
const circles = layer.find('Circle');
circles.forEach(c => {
  c.fill('red');
  c.stroke('black');
});
layer.batchDraw();
```

## Hit Graph Optimization

### Disable Hit Graph

```js
// For shapes that don't need events
shape.listening(false);

// For layers with many non-interactive shapes
layer.hitGraphEnabled(false);
```

### Cache Hit Graph

```js
// Cache hit graph separately
layer.cacheHitGraph();

// Or when caching shapes
shape.cache();
```

### Optimize Hit Detection

```js
// Use simpler shapes for hit detection
// Instead of complex custom shapes, use invisible rectangles
const hitArea = new Konva.Rect({
  x: shape.x(),
  y: shape.y(),
  width: shape.width(),
  height: shape.height(),
  listening: true,
  visible: false,
});
layer.add(hitArea);
```

## Animation Performance

### Use timeDiff

```js
const anim = new Konva.Animation(function (frame) {
  const speed = 0.1;  // pixels per millisecond
  shape.x(shape.x() + frame.timeDiff * speed);
}, layer);
```

### Throttle Animations

```js
// Skip frames if running behind
let lastDraw = 0;

const anim = new Konva.Animation(function (frame) {
  // Update logic
  
  // Only draw if enough time has passed
  if (frame.time - lastDraw > 16) {  // ~60fps
    layer.batchDraw();
    lastDraw = frame.time;
  }
}, layer);
```

### Use Tweens for Simple Animations

```js
// Tween is more efficient than Animation for simple transitions
circle.to({
  duration: 0.5,
  x: 100,
  easing: Konva.Easings.EaseOut,
});
```

## Image Optimization

### Preload Images

```js
const imageObj = new Image();
imageObj.onload = function () {
  const image = new Konva.Image({
    image: imageObj,
    // ...
  });
  layer.add(image);
};
imageObj.src = 'large-image.jpg';
```

### Use Appropriate Image Sizes

```js
// Don't load larger images than needed
// Use thumbnail for preview, full image for export
```

### Cache Images

```js
const image = new Konva.Image({
  image: imageObj,
  draggable: true,
});
image.cache();
```

## Memory Management

### Destroy Unused Shapes

```js
// Remove shape from layer
shape.destroy();

// Clear entire layer
layer.destroyChildren();

// Destroy stage
stage.destroy();
```

### Remove Event Listeners

```js
// Remove all listeners
shape.off();

// Remove specific listener
shape.off('click', handler);
```

### Clear Caches

```js
// Clear caches when not needed
shape.clearCache();
layer.clearCache();
```

## Large Canvas Optimization

### Use Multiple Layers

```js
// Divide canvas into layers
const backgroundLayer = new Konva.Layer();
const uiLayer = new Konva.Layer();
const effectsLayer = new Konva.Layer();

stage.add(backgroundLayer);
stage.add(effectsLayer);
stage.add(uiLayer);
```

### Viewport Culling

```js
// Only draw visible shapes
function updateVisibleArea() {
  const viewport = stage.viewport();
  
  layer.getChildren().forEach(function (node) {
    const clientRect = node.getClientRect();
    
    if (Konva.Util.haveIntersection(viewport, clientRect)) {
      node.visible(true);
    } else {
      node.visible(false);
    }
  });
}
```

### Lazy Loading

```js
// Only create shapes when needed
let shapesLoaded = false;

stage.on('zoom', function () {
  if (!shapesLoaded && stage.scaleX() > 0.5) {
    loadHighDetailShapes();
    shapesLoaded = true;
  }
});
```

## Debugging Performance

### Measure Frame Rate

```js
let frameCount = 0;
let lastTime = Date.now();

const anim = new Konva.Animation(function (frame) {
  frameCount++;
  
  const currentTime = Date.now();
  if (currentTime - lastTime >= 1000) {
    console.log('FPS:', frameCount);
    frameCount = 0;
    lastTime = currentTime;
  }
}, layer);

anim.start();
```

### Profile Rendering

```js
// Measure render time
const start = performance.now();
layer.draw();
const end = performance.now();
console.log('Render time:', end - start, 'ms');
```

## Performance Checklist

- [ ] Use `batchDraw()` instead of `draw()`
- [ ] Cache complex shapes and shapes with filters
- [ ] Use multiple layers for static/dynamic content
- [ ] Disable hit graph for non-interactive shapes
- [ ] Use `listening: false` for shapes without events
- [ ] Preload images before creating Konva images
- [ ] Use appropriate pixelRatio for caching
- [ ] Destroy unused shapes to free memory
- [ ] Use groups for batch operations
- [ ] Throttle animations if needed
- [ ] Separate static and dynamic content
- [ ] Use tweens for simple property transitions
- [ ] Consider viewport culling for large scenes
- [ ] Profile and measure performance
