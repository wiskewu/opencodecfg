# Core API Reference

## Konva.Stage

```javascript
new Konva.Stage(config)
```

### Parameters

| Name | Type | Description |
|------|------|-------------|
| config | `Object` | Configuration object |
| container | `String\|Element` | Container selector or DOM element |
| width | `Number` | Stage width |
| height | `Number` | Stage height |
| draggable | `Boolean` | Makes stage draggable |

### Methods

| Method | Description | Returns |
|--------|-------------|---------|
| `setContainer(container)` | Set container DOM element | - |
| `clear()` | Clear all layers | - |
| `getPointerPosition()` | Get absolute pointer position | `Vector2d\|null` |
| `getIntersection(pos)` | Get visible intersection shape | `Konva.Node` |
| `getLayers()` | Get array of layers | `Array` |
| `setPointersPositions(event)` | Register pointers positions | - |
| `batchDraw()` | Batch draw | `Konva.Stage` |
| `container()` | Get/set container DOM element | `DomElement` |
| `width(w)` | Get/set width | `Number` |
| `height(h)` | Get/set height | `Number` |

### Inherited Methods (from Container)

| Method | Description | Returns |
|--------|-------------|---------|
| `getChildren(filterFunc)` | Get direct descendant nodes | `Array` |
| `hasChildren()` | Check if node has children | `Boolean` |
| `add(children)` | Add child nodes | `Container` |
| `find(selector)` | Find nodes by selector | `Array` |
| `findOne(selector)` | Find first node | `Konva.Node` |

## Konva.Layer

```javascript
new Konva.Layer(config)
```

### Parameters

| Name | Type | Description |
|------|------|-------------|
| clearBeforeDraw | `Boolean` | Clear canvas before draw (default: true) |

### Methods

| Method | Description | Returns |
|--------|-------------|---------|
| `getCanvas()` | Get layer canvas wrapper | `Konva.Canvas` |
| `getNativeCanvasElement()` | Get native canvas element | `HTMLCanvasElement` |
| `getHitCanvas()` | Get layer hit canvas | `Konva.Canvas` |
| `getContext()` | Get layer canvas context | `Konva.Context` |
| `batchDraw()` | Batch draw | `Konva.Layer` |
| `getIntersection(pos)` | Get visible intersection shape | `Konva.Node` |
| `enableHitGraph()` | Enable hit graph (deprecated) | `Layer` |
| `disableHitGraph()` | Disable hit graph (deprecated) | `Layer` |
| `imageSmoothingEnabled(bool)` | Get/set image smoothing | `Boolean` |
| `clearBeforeDraw(bool)` | Get/set clear before draw flag | `Boolean` |
| `hitGraphEnabled(bool)` | Get/set hit graph enabled | `Boolean` |

## Konva.Node

```javascript
new Konva.Node(config)
```

### Parameters

| Name | Type | Description |
|------|------|-------------|
| x | `Number` | X position |
| y | `Number` | Y position |
| width | `Number` | Width |
| height | `Number` | Height |
| visible | `Boolean` | Visibility |
| listening | `Boolean` | Event listening |
| id | `String` | Unique id |
| name | `String` | Non-unique name |
| opacity | `Number` | Opacity (0-1) |
| scale | `Object` | Scale object |
| scaleX | `Number` | Scale X |
| scaleY | `Number` | Scale Y |
| rotation | `Number` | Rotation in degrees |
| draggable | `Boolean` | Draggable |
| dragDistance | `Number` | Drag distance |
| dragBoundFunc | `Function` | Drag bound function |

### Methods

#### Cache & Performance

| Method | Description | Returns |
|--------|-------------|---------|
| `cache(config)` | Cache node for performance | `Konva.Node` |
| `clearCache()` | Clear cached canvas | `Konva.Node` |
| `isCached()` | Check if cached | `Boolean` |
| `getClientRect(config)` | Get client rectangle | `Object` |

#### Events

| Method | Description | Returns |
|--------|-------------|---------|
| `on(evtStr, handler)` | Bind events | `Konva.Node` |
| `off(evtStr)` | Remove event bindings | `Konva.Node` |
| `fire(eventType, evt, bubble)` | Fire event | `Konva.Node` |

#### Hierarchy

| Method | Description | Returns |
|--------|-------------|---------|
| `getParent()` | Get parent container | `Konva.Node` |
| `getLayer()` | Get layer ancestor | `Konva.Layer` |
| `getStage()` | Get stage ancestor | `Konva.Stage` |
| `moveTo(newContainer)` | Move to another container | `Konva.Node` |
| `addName(name)` | Add name | `Konva.Node` |
| `hasName(name)` | Check if has name | `Boolean` |
| `removeName(name)` | Remove name | `Konva.Node` |

#### Transform

| Method | Description | Returns |
|--------|-------------|---------|
| `position(pos)` | Get/set position | `Object` |
| `x(x)` | Get/set X | `Number` |
| `y(y)` | Get/set Y | `Number` |
| `rotation(rotation)` | Get/set rotation | `Number` |
| `scale(scale)` | Get/set scale | `Object` |
| `scaleX(x)` | Get/set scale X | `Number` |
| `scaleY(y)` | Get/set scale Y | `Number` |
| `skew(skew)` | Get/set skew | `Object` |
| `offsetX(x)` | Get/set offset X | `Number` |
| `offsetY(y)` | Get/set offset Y | `Number` |
| `getAbsolutePosition(Ancestor)` | Get absolute position | `Object` |
| `getAbsoluteTransform()` | Get absolute transform | `Konva.Transform` |
| `getTransform()` | Get transform | `Konva.Transform` |

#### Visibility & State

| Method | Description | Returns |
|--------|-------------|---------|
| `show()` | Show node | `Konva.Node` |
| `hide()` | Hide node | `Konva.Node` |
| `visible(bool)` | Get/set visible | `Boolean` |
| `opacity(opacity)` | Get/set opacity | `Number` |
| `isVisible()` | Check if visible | `Boolean` |
| `isListening()` | Check if listening | `Boolean` |

#### Z-Index

| Method | Description | Returns |
|--------|-------------|---------|
| `moveToTop()` | Move to top of siblings | `Boolean` |
| `moveUp()` | Move up | `Boolean` |
| `moveDown()` | Move down | `Boolean` |
| `moveToBottom()` | Move to bottom | `Boolean` |
| `zIndex(index)` | Get/set zIndex | `Number` |
| `getAbsoluteZIndex()` | Get absolute z-index | `Integer` |

#### Serialization

| Method | Description | Returns |
|--------|-------------|---------|
| `toObject()` | Convert to object | `Object` |
| `toJSON()` | Convert to JSON string | `String` |
| `clone(obj)` | Clone node | `Konva.Node` |

#### Export

| Method | Description | Returns |
|--------|-------------|---------|
| `toCanvas(config)` | Convert to canvas | `HTMLCanvasElement` |
| `toDataURL(config)` | Create data URL | `String` |
| `toImage(config)` | Convert to image | `Promise<Image>` |
| `toBlob(config)` | Convert to blob | `Promise<Blob>` |

#### Drag & Drop

| Method | Description | Returns |
|--------|-------------|---------|
| `draggable(bool)` | Get/set draggable | `Boolean` |
| `dragDistance(distance)` | Get/set drag distance | `Number` |
| `dragBoundFunc(func)` | Get/set drag bound function | `Function` |
| `startDrag()` | Initiate drag | - |
| `stopDrag()` | Stop drag | - |
| `isDragging()` | Check if dragging | `Boolean` |

#### Pointer

| Method | Description | Returns |
|--------|-------------|---------|
| `getPointerPosition()` | Get pointer position | `Vector2d` |
| `getRelativePointerPosition()` | Get relative pointer position | `Vector2d` |

#### Utility

| Method | Description | Returns |
|--------|-------------|---------|
| `getAttr(attr)` | Get attribute | `*` |
| `setAttrs(config)` | Set multiple attrs | `Konva.Node` |
| `setAttr(attr, val)` | Set attribute | `Konva.Node` |
| `getAttrs()` | Get all attrs | `Object` |
| `getClassName()` | Get class name | `String` |
| `getType()` | Get node type | `String` |
| `getDepth()` | Get node depth | `Integer` |
| `getAncestors()` | Get ancestors | `Array` |
| `findAncestors(selector)` | Find ancestors | `Array` |
| `remove()` | Remove from parent | `Konva.Node` |
| `destroy()` | Destroy node | - |
| `draw()` | Draw node | `Konva.Node` |
| `to(params)` | Tween properties | - |

## Konva.Container

```javascript
// Inherited by Stage, Layer, Group
```

### Methods

| Method | Description | Returns |
|--------|-------------|---------|
| `getChildren(filterFunc)` | Get direct children | `Array` |
| `hasChildren()` | Check if has children | `Boolean` |
| `removeChildren()` | Remove all children | - |
| `destroyChildren()` | Destroy all children | - |
| `add(...children)` | Add children | `Container` |
| `find(selector)` | Find descendants | `Array` |
| `findOne(selector)` | Find first descendant | `Konva.Node` |
| `isAncestorOf(node)` | Check if ancestor | `Boolean` |
| `getAllIntersections(pos)` | Get all intersecting shapes | `Array` |
| `clip(config)` | Get/set clip | `Object` |
| `clipFunc(func)` | Get/set clip function | `Function` |

## Konva.Group

```javascript
new Konva.Group(config)
```

Inherits all methods from `Konva.Container` and `Konva.Node`.

## Konva.FastLayer

Lightweight layer without hit graph support for better performance.

```javascript
new Konva.FastLayer(config)
```

### Methods

Same as `Konva.Layer` except hit detection methods are disabled.
