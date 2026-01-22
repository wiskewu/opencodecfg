# Transformer API Reference

## Konva.Transformer

Shape selection, resize, and rotation control.

```javascript
new Konva.Transformer(config)
```

### Parameters

| Name | Type | Description |
|------|------|-------------|
| nodes | `Array` | Array of nodes to transform |
| enabledAnchors | `Array` | Array of enabled anchor names |
| rotateEnabled | `Boolean` | Enable rotation handle |
| rotateEnabledOrthogonal | `Boolean` | Show orthogonal rotation handles |
| borderStroke | `String` | Border stroke color |
| borderStrokeWidth | `Number` | Border stroke width |
| anchorFill | `String` | Anchor fill color |
| anchorStroke | `String` | Anchor stroke color |
| anchorStrokeWidth | `Number` | Anchor stroke width |
| anchorSize | `Number` | Anchor size in pixels |
| anchorCornerRadius | `Number` | Anchor corner radius |
| rotationSnaps | `Array` | Array of snap angles |
| rotationSnapTolerance | `Number` | Snap tolerance in degrees |
| scaleSnaps | `Array` | Array of snap scale values |
| boundBoxFunc | `Function` | Custom bound box function |
| keepRatio | `Boolean` | Keep aspect ratio |

### Anchor Names

```javascript
// Full anchors
['top-left', 'top-center', 'top-right', 'middle-left', 'middle-right', 'bottom-left', 'bottom-center', 'bottom-right']

// Corners only
['top-left', 'top-right', 'bottom-left', 'bottom-right']

// Side anchors
['top-center', 'middle-left', 'middle-right', 'bottom-center']
```

### Methods

| Method | Description | Returns |
|--------|-------------|---------|
| `nodes()` | Get selected nodes | `Array<Konva.Node>` |
| `nodes([nodes])` | Set selected nodes | `Konva.Transformer` |
| `getNodes()` | Get nodes (alias) | `Array<Konva.Node>` |
| `setNodes([nodes])` | Set nodes (alias) | `Konva.Transformer` |
| `attachTo(node)` | Attach to single node | `Konva.Transformer` |
| `detach()` | Detach all nodes | `Konva.Transformer` |
| `findSelectedNode()` | Find first selected node | `Konva.Node` |
| `getTransform()` | Get transform | `Konva.Transform` |
| `moveToTop()` | Move to top | - |
| `moveToBottom()` | Move to bottom | - |
| `stopDrag()` | Stop drag | - |
| `destroy()` | Destroy transformer | - |

### Styling Methods

| Method | Description | Returns |
|--------|-------------|---------|
| `borderStroke(color)` | Get/set border stroke | `String` |
| `borderStrokeWidth(width)` | Get/set border width | `Number` |
| `anchorFill(color)` | Get/set anchor fill | `String` |
| `anchorStroke(color)` | Get/set anchor stroke | `String` |
| `anchorStrokeWidth(width)` | Get/set anchor stroke width | `Number` |
| `anchorSize(size)` | Get/set anchor size | `Number` |
| `anchorCornerRadius(radius)` | Get/set corner radius | `Number` |
| `rotateEnabled(bool)` | Get/set rotation enabled | `Boolean` |
| `rotateEnabledOrthogonal(bool)` | Get/set orthogonal rotation | `Boolean` |
| `rotationSnaps(angles)` | Get/set rotation snap angles | `Array` |
| `rotationSnapTolerance(tolerance)` | Get/set snap tolerance | `Number` |
| `scaleSnaps(values)` | Get/set scale snap values | `Array` |
| `enabledAnchors(names)` | Get/set enabled anchors | `Array` |
| `keepRatio(bool)` | Get/set keep ratio | `Boolean` |
| `boundBoxFunc(func)` | Get/set bound box function | `Function` |

### Events

| Event | Description |
|-------|-------------|
| `transformstart` | Transform started |
| `transform` | Transform in progress |
| `transformend` | Transform ended |
| `resizestart` | Resize started |
| `resize` | Resize in progress |
| `resizeend` | Resize ended |
| `rotatestart` | Rotation started |
| `rotate` | Rotation in progress |
| `rotateend` | Rotation ended |

### Complete Example

```javascript
// Create transformer
var tr = new Konva.Transformer({
  borderStroke: 'blue',
  borderStrokeWidth: 2,
  anchorFill: 'lightblue',
  anchorStroke: 'blue',
  anchorStrokeWidth: 2,
  anchorSize: 8,
  rotateEnabled: true,
  rotateEnabledOrthogonal: true,
  rotationSnaps: [0, 45, 90, 135, 180, 225, 270, 315],
  rotationSnapTolerance: 10,
  enabledAnchors: ['top-left', 'top-right', 'bottom-left', 'bottom-right']
});

layer.add(tr);

// Select shape on click
stage.on('click tap', function(e) {
  if (e.target === stage) {
    tr.nodes([]);  // Deselect
    return;
  }
  
  if (e.target.hasName('selectable')) {
    tr.nodes([e.target]);
  }
});

// Handle transform end
tr.on('transformend', function() {
  var node = tr.nodes()[0];
  console.log('Final scale:', node.scaleX(), node.scaleY());
  console.log('Final rotation:', node.rotation());
});
```

### Bound Box Function

Custom constraint for transform:

```javascript
tr.boundBoxFunc(function(oldBox, newBox) {
  // Limit minimum size
  if (newBox.width < 5 || newBox.height < 5) {
    return oldBox;
  }
  
  // Keep aspect ratio
  var scaleX = newBox.width / oldBox.width;
  var scaleY = newBox.height / oldBox.height;
  
  if (Math.abs(scaleX - scaleY) > 0.01) {
    return oldBox;
  }
  
  return newBox;
});
```

### Rotation Snaps

```javascript
// Snap to 45-degree increments
tr.rotationSnaps([0, 45, 90, 135, 180, 225, 270, 315]);

// Disable snaps
tr.rotationSnaps([]);

// Custom snap tolerance
tr.rotationSnapTolerance(15);  // degrees
```

### Multi-Select with Selection Rectangle

```javascript
var selectionRectangle = new Konva.Rect({
  fill: 'rgba(0, 161, 255, 0.3)',
  stroke: 'rgba(0, 161, 255, 0.8)',
  strokeWidth: 1,
  visible: false
});
layer.add(selectionRectangle);

var x1, y1, x2, y2;

stage.on('mousedown touchstart', function(e) {
  if (e.target !== stage) return;
  
  var pos = stage.getPointerPosition();
  x1 = pos.x;
  y1 = pos.y;
  x2 = pos.x;
  y2 = pos.y;
  
  selectionRectangle.visible(true);
  selectionRectangle.position({ x: x1, y: y1 });
  selectionRectangle.width(0);
  selectionRectangle.height(0);
});

stage.on('mousemove touchmove', function(e) {
  if (!selectionRectangle.visible()) return;
  
  var pos = stage.getPointerPosition();
  x2 = pos.x;
  y2 = pos.y;
  
  selectionRectangle.position({
    x: Math.min(x1, x2),
    y: Math.min(y1, y2)
  });
  selectionRectangle.size({
    width: Math.abs(x2 - x1),
    height: Math.abs(y2 - y1)
  });
  layer.batchDraw();
});

stage.on('mouseup touchend', function(e) {
  if (!selectionRectangle.visible()) return;
  
  selectionRectangle.visible(false);
  
  var selBox = selectionRectangle.getClientRect();
  var selectable = stage.find('.selectable');
  
  var selected = selectable.filter(function(shape) {
    return Konva.Util.haveIntersection(selBox, shape.getClientRect());
  });
  
  tr.nodes(selected);
});
```

### Update Node After Transform

When transform ends, reset scale and update actual dimensions:

```javascript
tr.on('transformend', function() {
  var node = tr.nodes()[0];
  
  var scaleX = node.scaleX();
  var scaleY = node.scaleY();
  
  if (scaleX !== 1 || scaleY !== 1) {
    node.scaleX(1);
    node.scaleY(1);
    
    if (node.className === 'Rect') {
      node.width(node.width() * scaleX);
      node.height(node.height() * scaleY);
    }
  }
});
```
