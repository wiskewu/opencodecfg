# Drag and Drop Reference

## Basic Drag

### Enable Drag

```js
shape.draggable(true);

// Shorthand
const circle = new Konva.Circle({
  x: 100,
  y: 100,
  radius: 50,
  draggable: true,  // Enable drag
});
```

### Drag Events

```js
shape.on('dragstart', function () {
  console.log('drag started');
  this.moveToTop();  // Bring to front
});

shape.on('dragmove', function () {
  const pos = this.position();
  console.log('dragging:', pos.x, pos.y);
});

shape.on('dragend', function () {
  console.log('drag ended');
  console.log('final position:', this.x(), this.y());
});
```

### Cursor Styling

```js
shape.on('mouseover', function () {
  document.body.style.cursor = 'move';
});

shape.on('mouseout', function () {
  document.body.style.cursor = 'default';
});
```

## Drag Bounds

### Simple Bounds (Object)

```js
shape.dragBounds({
  minX: 0,
  maxX: stage.width() - shape.width(),
  minY: 0,
  maxY: stage.height() - shape.height(),
});
```

### Complex Bounds (Function)

```js
shape.dragBoundFunc(function (pos) {
  // Restrict to circle area
  const center = { x: 200, y: 200 };
  const radius = 100;
  
  const dx = pos.x - center.x;
  const dy = pos.y - center.y;
  const distance = Math.sqrt(dx * dx + dy * dy);
  
  if (distance > radius) {
    // Constrain to circle edge
    const angle = Math.atan2(dy, dx);
    return {
      x: center.x + radius * Math.cos(angle),
      y: center.y + radius * Math.sin(angle)
    };
  }
  
  return pos;
});
```

### Rectangular Bounds Function

```js
shape.dragBoundFunc(function (pos) {
  const minX = 50;
  const maxX = 300;
  const minY = 50;
  const maxY = 300;
  
  return {
    x: Math.max(minX, Math.min(maxX, pos.x)),
    y: Math.max(minY, Math.min(maxY, pos.y)),
  };
});
```

### Snap to Grid

```js
const gridSize = 50;

shape.dragBoundFunc(function (pos) {
  return {
    x: Math.round(pos.x / gridSize) * gridSize,
    y: Math.round(pos.y / gridSize) * gridSize,
  };
});
```

## Drag and Drop with Drop Events

### Simulating Drop Events

```js
// Track drag state
let isDragging = false;

shape.on('dragstart', function () {
  isDragging = true;
});

shape.on('dragend', function () {
  isDragging = false;
  
  // Check if dropped on target
  const pos = stage.getPointerPosition();
  const target = stage.getIntersection(pos);
  
  if (target && target.hasName('dropzone')) {
    console.log('dropped on dropzone');
    // Handle drop
  }
});

// Or use stage click for drop
stage.on('click', function (e) {
  if (isDragging) {
    const pos = stage.getPointerPosition();
    const target = stage.getIntersection(pos);
    
    if (target && target.hasName('dropzone')) {
      console.log('drop detected');
    }
  }
});
```

### Complete Drag and Drop Implementation

```js
const stage = new Konva.Stage({
  container: 'container',
  width: 500,
  height: 500,
});

const layer = new Konva.Layer();
stage.add(layer);

// Create drop zone
const dropZone = new Konva.Rect({
  x: 300,
  y: 50,
  width: 150,
  height: 150,
  fill: 'lightgray',
  stroke: 'gray',
  strokeWidth: 2,
  name: 'dropzone',
});
layer.add(dropZone);

// Create draggable shape
const draggable = new Konva.Circle({
  x: 100,
  y: 100,
  radius: 50,
  fill: 'red',
  draggable: true,
});
layer.add(draggable);

// Style cursor
draggable.on('mouseover', function () {
  document.body.style.cursor = 'move';
});
draggable.on('mouseout', function () {
  document.body.style.cursor = 'default';
});

// Drag events
draggable.on('dragstart', function () {
  this.moveToTop();
  this.scaleX(1.1);
  this.scaleY(1.1);
  layer.batchDraw();
});

draggable.on('dragmove', function () {
  const pos = this.position();
  const target = stage.getIntersection(pos);
  
  // Visual feedback when over drop zone
  if (target && target.hasName('dropzone')) {
    dropZone.stroke('green');
    dropZone.strokeWidth(4);
  } else {
    dropZone.stroke('gray');
    dropZone.strokeWidth(2);
  }
  layer.batchDraw();
});

draggable.on('dragend', function () {
  this.scaleX(1);
  this.scaleY(1);
  
  const pos = this.position();
  const target = stage.getIntersection(pos);
  
  if (target && target.hasName('dropzone')) {
    // Snap to drop zone
    this.position({
      x: dropZone.x() + dropZone.width() / 2,
      y: dropZone.y() + dropZone.height() / 2,
    });
    this.fill('green');
    console.log('dropped successfully');
  } else {
    this.fill('red');
  }
  
  dropZone.stroke('gray');
  dropZone.strokeWidth(2);
  layer.batchDraw();
});
```

## Drag Multiple Shapes

```js
// Group multiple shapes
const group = new Konva.Group({
  draggable: true,
});
group.add(shape1);
group.add(shape2);
layer.add(group);

// Or handle individual shapes
const shapes = [circle1, circle2, rect1, rect2];
let selectedShapes = [];

shapes.forEach(shape => {
  shape.on('click', function () {
    if (e.evt.shiftKey) {
      // Toggle selection with shift
      const index = selectedShapes.indexOf(this);
      if (index >= 0) {
        selectedShapes.splice(index, 1);
        this.opacity(1);
      } else {
        selectedShapes.push(this);
        this.opacity(0.5);
      }
    } else {
      // Select single
      selectedShapes.forEach(s => s.opacity(1));
      selectedShapes = [this];
      this.opacity(0.5);
    }
    layer.batchDraw();
  });
});

// Drag all selected shapes together
stage.on('dragmove', function () {
  if (selectedShapes.length > 0) {
    const dragNode = stage.findOne('.selected');
    if (dragNode) {
      const dx = dragNode.x() - dragNode.attrs.lastX;
      const dy = dragNode.y() - dragNode.attrs.lastY;
      
      selectedShapes.forEach(shape => {
        if (shape !== dragNode) {
          shape.x(shape.x() + dx);
          shape.y(shape.y() + dy);
        }
      });
    }
  }
});
```

## Drag Constraints

### Constrain to Parent

```js
group.on('dragmove', function () {
  const node = this;
  const parent = node.getParent();
  
  const x = node.x();
  const y = node.y();
  const width = node.width() * node.scaleX();
  const height = node.height() * node.scaleY();
  
  // Constrain to parent bounds
  if (x < 0) node.x(0);
  if (y < 0) node.y(0);
  if (x + width > parent.width()) node.x(parent.width() - width);
  if (y + height > parent.height()) node.y(parent.height() - height);
});
```

### Constrain Movement Axis

```js
// Horizontal only
shape.dragBoundFunc(function (pos) {
  return {
    x: pos.x,
    y: shape.y(),  // Keep original y
  };
});

// Vertical only
shape.dragBoundFunc(function (pos) {
  return {
    x: shape.x(),  // Keep original x
    y: pos.y,
  };
});
```

## Drag with Custom Drag Layer

```js
// Create a separate drag layer for smooth dragging
const dragLayer = new Konva.Layer();
stage.add(dragLayer);

shape.on('dragstart', function () {
  // Move to drag layer
  this.moveTo(dragLayer);
  dragLayer.batchDraw();
});

shape.on('dragend', function () {
  // Move back to main layer
  this.moveTo(layer);
  layer.batchDraw();
});
```

## Touch-specific Drag

```js
// Handle multi-touch drag
shape.on('touchstart', function (e) {
  const touches = e.evt.touches;
  if (touches.length === 2) {
    // Pinch detected
    this.startPinch();
  }
});

shape.on('touchmove', function (e) {
  const touches = e.evt.touches;
  if (touches.length === 2) {
    // Handle pinch
    const scale = calculatePinchScale(touches);
    this.scale({ x: scale, y: scale });
  }
});
```

## Performance Optimization

```js
// Use dragmove for frequent updates
shape.on('dragmove', function () {
  // Don't draw on every move
  // Use batchDraw or throttle
});

// Only redraw when drag ends
shape.on('dragmove', function () {
  // Just track position, don't redraw
});

shape.on('dragend', function () {
  layer.batchDraw();
});
```
