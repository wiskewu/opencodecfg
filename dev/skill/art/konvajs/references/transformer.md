# Transformer Reference

The Transformer is a special tool that provides shape selection, resizing, and rotation capabilities.

## Basic Setup

```js
const tr = new Konva.Transformer();
layer.add(tr);

// Attach to shapes
tr.nodes([shape1, shape2]);

// Or attach single shape
tr.nodes([shape]);

// Get currently selected nodes
const selectedNodes = tr.nodes();

// Clear selection
tr.nodes([]);
```

## Transformer Events

```js
tr.on('transformstart', function () {
  console.log('transform started');
});

tr.on('transform', function () {
  console.log('transforming');
  const node = tr.nodes()[0];
  console.log('scale:', node.scaleX(), node.scaleY());
  console.log('rotation:', node.rotation());
});

tr.on('transformend', function () {
  console.log('transform ended');
});

tr.on('resizestart', function () {
  console.log('resize started');
});

tr.on('resize', function () {
  console.log('resizing');
});

tr.on('resizeend', function () {
  console.log('resize ended');
});

tr.on('rotatestart', function () {
  console.log('rotation started');
});

tr.on('rotate', function () {
  console.log('rotating');
});

tr.on('rotateend', function () {
  console.log('rotation ended');
});
```

## Styling the Transformer

### Basic Styling

```js
// Border
tr.borderStroke('black');
tr.borderStrokeWidth(2);

// Anchors
tr.anchorFill('white');
tr.anchorStroke('black');
tr.anchorStrokeWidth(2);
tr.anchorSize(8);
tr.anchorCornerRadius(0);  // Rounded anchor corners

// Rotation handle
tr.rotateEnabled(true);           // Show rotation handle
tr.rotateEnabledOrthogonal(true); // Show orthogonal rotation handles
tr.rotateAnchorOffset(30);        // Distance of rotation handle
```

### Anchor Configuration

```js
// Enable/disable specific anchors
tr.enabledAnchors([
  'top-left',
  'top-center',
  'top-right',
  'middle-left',
  'middle-right',
  'bottom-left',
  'bottom-center',
  'bottom-right',
]);

// Disable all anchors (rotation only)
tr.enabledAnchors([]);

// Only corner anchors (no side anchors)
tr.enabledAnchors([
  'top-left',
  'top-right',
  'bottom-left',
  'bottom-right',
]);
```

### Hide/Show Transformer Parts

```js
tr.enabledHandles({
  tl: true,  // top-left
  tr: true,  // top-right
  br: true,  // bottom-right
  bl: true,  // bottom-left
  mt: false, // middle-top
  mb: false, // middle-bottom
  ml: false, // middle-left
  mr: false, // middle-right
  rot: true, // rotation
});
```

### Rotation Snaps

```js
// Snap rotation to specific angles
tr.rotationSnaps([0, 45, 90, 135, 180, 225, 270, 315]);

// Disable snaps
tr.rotationSnaps([]);

// Snap threshold
tr.rotationSnapTolerance(15);  // degrees
```

### Scale Snaps

```js
// Snap scale to specific values
tr.scaleSnaps([0.5, 1, 1.5, 2, 3]);

// Disable scale snaps
tr.scaleSnaps([]);
```

## Bound Box Function

The `boundBoxFunc` allows you to constrain the transformation:

```js
// Prevent resizing below minimum size
tr.boundBoxFunc(function (oldBox, newBox) {
  if (newBox.width < 5 || newBox.height < 5) {
    return oldBox;  // Reject this transformation
  }
  return newBox;
});

// Keep aspect ratio
tr.boundBoxFunc(function (oldBox, newBox) {
  const scaleX = newBox.width / oldBox.width;
  const scaleY = newBox.height / oldBox.height;
  
  // If scales differ significantly, reject
  if (Math.abs(scaleX - scaleY) > 0.01) {
    return oldBox;
  }
  
  return newBox;
});

// Constrain to specific area
tr.boundBoxFunc(function (oldBox, newBox) {
  const maxWidth = 300;
  const maxHeight = 300;
  
  if (newBox.width > maxWidth || newBox.height > maxHeight) {
    // Calculate new dimensions within limits
    const ratio = oldBox.width / oldBox.height;
    let width = newBox.width;
    let height = newBox.height;
    
    if (width > maxWidth) {
      width = maxWidth;
      height = width / ratio;
    }
    if (height > maxHeight) {
      height = maxHeight;
      width = height * ratio;
    }
    
    return {
      ...newBox,
      width,
      height,
    };
  }
  
  return newBox;
});
```

## Complete Selection Implementation

```js
const stage = new Konva.Stage({
  container: 'container',
  width: 600,
  height: 500,
});

const layer = new Konva.Layer();
stage.add(layer);

// Create transformer
const tr = new Konva.Transformer({
  borderStroke: 'blue',
  borderStrokeWidth: 2,
  anchorFill: 'lightblue',
  anchorStroke: 'blue',
  anchorStrokeWidth: 2,
  anchorSize: 8,
  rotateEnabled: true,
  rotationSnaps: [0, 45, 90, 135, 180, 225, 270, 315],
  rotationSnapTolerance: 10,
});
layer.add(tr);

// Create selectable shapes
const rect1 = new Konva.Rect({
  x: 50,
  y: 50,
  width: 100,
  height: 80,
  fill: 'red',
  name: 'selectable',
  draggable: true,
});

const rect2 = new Konva.Rect({
  x: 200,
  y: 100,
  width: 150,
  height: 100,
  fill: 'green',
  name: 'selectable',
  draggable: true,
});

layer.add(rect1);
layer.add(rect2);

// Handle click on shapes
stage.on('click tap', function (e) {
  // If clicked on empty stage area, deselect
  if (e.target === stage) {
    tr.nodes([]);
    return;
  }
  
  // If clicked on a selectable shape
  if (e.target.hasName('selectable')) {
    // Check for shift/ctrl key
    const isShiftPressed = e.evt.shiftKey || e.evt.ctrlKey || e.evt.metaKey;
    const clickedNode = e.target;
    const selectedNodes = tr.nodes();
    
    if (isShiftPressed) {
      // Toggle selection
      const index = selectedNodes.indexOf(clickedNode);
      if (index >= 0) {
        // Already selected, remove from selection
        selectedNodes.splice(index, 1);
      } else {
        // Add to selection
        selectedNodes.push(clickedNode);
      }
      tr.nodes(selectedNodes);
    } else {
      // Single selection
      tr.nodes([clickedNode]);
    }
  }
});

// Update selection rectangle
function updateSelection() {
  const nodes = tr.nodes();
  if (nodes.length > 0) {
    // Bring transformer to top
    tr.moveToTop();
  }
}

tr.on('transformstart transformend', updateSelection);
```

## Multi-Select with Selection Rectangle

```js
let selectionRectangle = new Konva.Rect({
  fill: 'rgba(0, 161, 255, 0.3)',
  stroke: 'rgba(0, 161, 255, 0.8)',
  strokeWidth: 1,
  visible: false,
});
layer.add(selectionRectangle);

let x1, y1, x2, y2;

stage.on('mousedown touchstart', function (e) {
  // Only start selection if clicking on empty area
  if (e.target !== stage) {
    return;
  }
  
  const pos = stage.getPointerPosition();
  x1 = pos.x;
  y1 = pos.y;
  x2 = pos.x;
  y2 = pos.y;
  
  selectionRectangle.visible(true);
  selectionRectangle.width(0);
  selectionRectangle.height(0);
  selectionRectangle.position({ x: x1, y: y1 });
});

stage.on('mousemove touchmove', function (e) {
  if (!selectionRectangle.visible()) {
    return;
  }
  
  const pos = stage.getPointerPosition();
  x2 = pos.x;
  y2 = pos.y;
  
  selectionRectangle.position({
    x: Math.min(x1, x2),
    y: Math.min(y1, y2),
  });
  selectionRectangle.size({
    width: Math.abs(x2 - x1),
    height: Math.abs(y2 - y1),
  });
  
  layer.batchDraw();
});

stage.on('mouseup touchend', function (e) {
  if (!selectionRectangle.visible()) {
    return;
  }
  
  selectionRectangle.visible(false);
  
  // Find all selectable shapes within selection
  const selectionBox = selectionRectangle.getClientRect();
  const selectableShapes = stage.find('.selectable');
  
  const selected = selectableShapes.filter(function (shape) {
    return Konva.Util.haveIntersection(
      selectionBox,
      shape.getClientRect()
    );
  });
  
  tr.nodes(selected);
  layer.batchDraw();
});
```

## Handling Transform End

When a transform ends, you may want to update the actual width/height instead of keeping scale:

```js
tr.on('transformend', function () {
  const nodes = tr.nodes();
  
  nodes.forEach(function (node) {
    // Reset scale to 1 and update actual dimensions
    const scaleX = node.scaleX();
    const scaleY = node.scaleY();
    
    // Only update if scale is not 1
    if (scaleX !== 1 || scaleY !== 1) {
      node.scaleX(1);
      node.scaleY(1);
      
      // Update dimensions based on scale
      if (node.className === 'Rect') {
        node.width(node.width() * scaleX);
        node.height(node.height() * scaleY);
      } else if (node.className === 'Circle') {
        node.radius(node.radius() * Math.max(scaleX, scaleY));
      } else if (node.className === 'Image') {
        node.width(node.width() * scaleX);
        node.height(node.height() * scaleY);
      }
    }
    
    // Reset rotation to 0 and update actual rotation
    if (node.rotation() !== 0) {
      // Rotation is already applied to the node
      // If you need to store it differently, do it here
    }
  });
  
  layer.batchDraw();
});
```

## Custom Transformer Anchor

```js
// Create custom anchor with custom behavior
Konva.Node.prototype.createCustomAnchor = function () {
  const anchor = new Konva.Circle({
    radius: 10,
    fill: 'red',
    stroke: 'black',
    strokeWidth: 2,
  });
  
  // Custom drag behavior
  anchor.on('dragmove', function () {
    // Custom logic
  });
  
  return anchor;
};

// Add custom anchor to transformer
tr.addAnchor({
  x: 0,
  y: 0,
  name: 'custom-anchor',
  createFunction: Konva.Node.prototype.createCustomAnchor,
});
```
