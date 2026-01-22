# Core Concepts

## Stage

The Stage is the root container for all Konva nodes. It contains layers and handles the canvas element.

```js
const stage = new Konva.Stage({
  container: 'container',      // Required: ID of container DOM element
  width: 800,                   // Width in pixels
  height: 600,                  // Height in pixels
});
```

### Stage Methods

```js
// Get/set dimensions
stage.width(800);
stage.height(600);
const width = stage.width();
const height = stage.height();

// Get container
const container = stage.container();

// Get layers
const layers = stage.getLayers();
stage.add(layer);              // Add layer
stage.destroy();               // Destroy stage and all children

// Get pointer position
const pos = stage.getPointerPosition();

// Convert coordinates
const transform = stage.getAbsoluteTransform();
const localPoint = transform.point({ x: 100, y: 100 });
```

## Layer

Each Layer contains two canvas renderers: a scene renderer (visible) and a hit graph renderer (hidden, for event detection).

```js
const layer = new Konva.Layer({
  hitGraphEnabled: true,       // Enable hit detection
});
```

### Layer Methods

```js
// Drawing
layer.draw();                  // Draw immediately
layer.batchDraw();             // Batch for better performance
layer.drawScene();             // Only draw scene canvas
layer.drawHit();               // Only draw hit graph

// Children management
layer.add(shape);
layer.add(group);
layer.getChildren();           // Get all children
layer.getChildren((node) => node.name() === 'rect');  // Filtered
layer.destroyChildren();       // Remove all children
layer.find('Circle');          // Find descendants
layer.findOne('#id');          // Find by ID

// Caching
layer.cache();                 // Cache entire layer
layer.clearCache();            // Clear cache

// Hit graph
layer.cacheHitGraph();         // Cache hit graph
layer.hitGraphEnabled(false);  // Disable hit detection
```

## Node Hierarchy

Konva nodes form a tree structure:

```
Stage
├── Layer
│   ├── Shape
│   ├── Group
│   │   ├── Shape
│   │   └── Group
│   │       └── Shape
│   └── Shape
└── Layer
    └── Shape
```

### Common Node Methods

```js
// Position
node.x(100);
node.y(100);
node.position({ x: 100, y: 100 });
const pos = node.position();

// Size
node.width(200);
node.height(150);
node.size({ width: 200, height: 150 });

// Scale
node.scaleX(2);
node.scaleY(2);
node.scale({ x: 2, y: 2 });

// Rotation
node.rotation(45);  // Degrees
const rotation = node.rotation();

// Offset (for rotation/scale origin)
node.offsetX(50);
node.offsetY(50);
node.offset({ x: 50, y: 50 });

// Transforms
node.transformsEnabled('all');  // 'all', 'none', 'position', 'rotation', 'scale'
node.getTransform();

// Hierarchy
node.parent();                  // Get parent
node.getAncestors();            // Get all ancestors
node.moveToTop();               // Move to top of siblings
node.moveToBottom();            // Move to bottom of siblings
node.zIndex(5);                 // Set z-index
node.zIndex();                  // Get z-index

// Cloning
const clone = node.clone({
  fill: 'blue',
  stroke: 'black',
});

// Names and IDs
node.id('myShape');             // Set ID
const id = node.id();           // Get ID
node.name('circle shape');      // Set name (can have multiple)
const name = node.name();       // Get name
node.hasName('circle');         // Check if has name

// Visibility
node.show();
node.hide();
node.visible(true);
const visible = node.visible();

// Destruction
node.destroy();
node.isDestroyed();
```

## Group

Groups are containers that can hold shapes and other groups. They help organize complex scenes.

```js
const group = new Konva.Group({
  x: 100,
  y: 100,
  draggable: true,
});
```

### Group Methods

```js
// All common node methods apply
group.add(shape);
group.add(otherGroup);
group.getChildren();

// Group-specific
group.clip({ x: 0, y: 0, width: 100, height: 100 });
group.clipEnabled(true);
```

## Node Type Checking

```js
// Check node type
node.className;  // Returns 'Stage', 'Layer', 'Rect', 'Circle', etc.

// Instance checks
if (node instanceof Konva.Circle) {
  // It's a circle
}

if (node.getClassName() === 'Rect') {
  // It's a rectangle
}
```

## Coordinate Systems

### Absolute vs Local Coordinates

```js
// Get absolute position (relative to stage)
const absPos = node.getAbsolutePosition();

// Get relative position (relative to parent)
const relPos = node.position();

// Convert between coordinate systems
const transform = node.getAbsoluteTransform();
const localFromAbsolute = transform.invert().point(absolutePoint);
const absoluteFromLocal = transform.point(localPoint);
```

### Client vs Scene Coordinates

```js
// Get client rectangle (screen pixels, includes all transforms)
const clientRect = node.getClientRect();

// Get absolute bounding box
const box = node.getClientRect();

// Check intersection
if (Konva.Util.haveIntersection(box1, box2)) {
  // Shapes intersect
}
```
