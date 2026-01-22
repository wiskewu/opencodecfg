# Events Reference

## Event Types

### Mouse Events

```js
shape.on('click', handler);
shape.on('dblclick', handler);
shape.on('mousedown', handler);
shape.on('mouseup', handler);
shape.on('mouseover', handler);
shape.on('mouseout', handler);
shape.on('mouseenter', handler);
shape.on('mouseleave', handler);
shape.on('wheel', handler);
```

### Touch Events

```js
shape.on('touchstart', handler);
shape.on('touchend', handler);
shape.on('touchmove', handler);
shape.on('tap', handler);
shape.on('dbltap', handler);
```

### Pointer Events (Unified mouse/touch)

```js
shape.on('pointerdown', handler);
shape.on('pointerup', handler);
shape.on('pointermove', handler);
shape.on('pointerover', handler);
shape.on('pointerout', handler);
shape.on('pointercancel', handler);
shape.on('pointerenter', handler);
shape.on('pointerleave', handler);
```

### Drag Events

```js
shape.on('dragstart', handler);
shape.on('dragmove', handler);
shape.on('dragend', handler);
```

### Keyboard Events

```js
shape.on('keydown', handler);
shape.on('keyup', handler);
```

### Attribute Change Events

```js
shape.on('xChange', handler);
shape.on('yChange', handler);
shape.on('scaleXChange', handler);
shape.on('scaleYChange', handler);
shape.on('rotationChange', handler);
shape.on('widthChange', handler);
shape.on('heightChange', handler);
shape.on('opacityChange', handler);
shape.on('fillChange', handler);
shape.on('strokeChange', handler);
shape.on('nameChange', handler);
shape.on('idChange', handler);
```

## Event Object

```js
shape.on('click', function (e) {
  // Event type
  console.log(e.type);  // 'click'
  
  // Target shape (the shape that received the event)
  console.log(e.target);
  
  // Current shape (the shape with the listener)
  console.log(e.currentTarget);
  
  // Stage
  const stage = e.target.getStage();
  
  // Pointer position
  const pos = stage.getPointerPosition();
  
  // Native event (for browser events)
  console.log(e.evt);  // MouseEvent or TouchEvent
  
  // Bubbles indicator
  console.log(e.bubbles);
  
  // Cancel bubbling
  // e.cancelBubble = true;
});
```

## Event Binding

### Single Event

```js
shape.on('click', function (e) {
  console.log('clicked');
});
```

### Multiple Events

```js
shape.on('click dblclick', function (e) {
  console.log('clicked or double-clicked');
});
```

### Event with Namespace

```js
shape.on('click.shape', function (e) {
  console.log('shape click');
});

shape.on('click.stroke', function (e) {
  console.log('stroke click');
});
```

### One-time Event

```js
shape.once('click', function (e) {
  console.log('This will only fire once');
});
```

## Event Removal

### Remove Specific Handler

```js
const handler = function (e) {
  console.log('clicked');
};

shape.on('click', handler);
shape.off('click', handler);  // Remove specific handler
```

### Remove All Handlers for Event Type

```js
shape.off('click');  // Remove all click handlers
```

### Remove All Handlers with Namespace

```js
shape.off('.shape');  // Remove all 'shape' namespace handlers
```

### Remove All Handlers

```js
shape.off();  // Remove all event handlers
```

## Event Delegation

### Attach to Stage/Layer

```js
layer.on('click', function (e) {
  // Check if target is a circle
  if (e.target.className === 'Circle') {
    console.log('circle clicked:', e.target);
  }
});
```

### Event Bubbling

Events bubble up the hierarchy:

```js
// Event starts at shape, bubbles to layer, then stage
shape.on('click', function (e) {
  console.log('shape');
  e.cancelBubble = true;  // Stop bubbling
});

layer.on('click', function (e) {
  console.log('layer');
});
```

## Stage Events

```js
stage.on('click', function (e) {
  // Click on empty stage area
  if (e.target === stage) {
    console.log('clicked on stage');
  }
});

stage.on('mousemove', function (e) {
  const pos = stage.getPointerPosition();
  // Track mouse position
});

stage.on('resize', function (e) {
  console.log('stage resized');
});
```

## Pointer Position

```js
stage.on('mousemove', function (e) {
  // Get pointer position relative to stage
  const pos = stage.getPointerPosition();
  console.log('x:', pos.x, 'y:', pos.y);
  
  // Get pointer position relative to specific node
  const transform = shape.getAbsoluteTransform();
  const localPos = transform.invert().point(pos);
  console.log('local x:', localPos.x, 'local y:', localPos.y);
});
```

## Touch Considerations

```js
// Prevent default touch behavior (scrolling)
stage.on('touchstart touchmove', function (e) {
  // Prevent default browser scrolling
  e.evt.preventDefault();
});

// Get touch from event
shape.on('touchstart', function (e) {
  const touch = e.evt.touches[0];
  const pos = stage.getPointerPosition();
});
```

## Mobile Events

```js
// Mobile-specific events
shape.on('touchstart touchmove touchend', function (e) {
  // Handle multi-touch
  const touches = e.evt.touches;
  for (let i = 0; i < touches.length; i++) {
    console.log('Touch', i, ':', touches[i].clientX, touches[i].clientY);
  }
});

// Tap detection
shape.on('tap', function (e) {
  console.log('tap detected');
});
```

## Keyboard Events

```js
// Keyboard events are attached to the window or container
window.addEventListener('keydown', function (e) {
  console.log('key pressed:', e.key);
});

// Or using Konva on a shape (shape must be focused or draggable)
shape.on('keydown', function (e) {
  if (e.key === 'ArrowLeft') {
    shape.x(shape.x() - 10);
  }
});
shape.focus();  // Focus the shape
```

## Custom Events

```js
// Fire custom event
shape.fire('myCustomEvent', { data: 'some data' });

// Listen for custom event
shape.on('myCustomEvent', function (e) {
  console.log('custom event received:', e.data);
});
```

## Event Listener Options

```js
// Use capture phase (events captured on way down)
shape.on('click', handler, true);
```

## Performance Considerations

```js
// Disable hit graph for performance
layer.hitGraphEnabled(false);

// Cache shape for better hit detection
shape.cache();

// Use event delegation instead of many handlers
layer.on('click', function (e) {
  if (e.target.hasName('clickable')) {
    // Handle click
  }
});
```

## Example: Complete Event Handling

```js
const circle = new Konva.Circle({
  x: 100,
  y: 100,
  radius: 50,
  fill: 'red',
  draggable: true,
});

// Mouse events
circle.on('mouseover', function () {
  document.body.style.cursor = 'pointer';
  this.fill('darkred');
  layer.batchDraw();
});

circle.on('mouseout', function () {
  document.body.style.cursor = 'default';
  this.fill('red');
  layer.batchDraw();
});

// Click event
circle.on('click tap', function () {
  console.log('circle clicked');
});

// Drag events
circle.on('dragstart', function () {
  this.moveToTop();
});

circle.on('dragend', function () {
  console.log('dragged to:', this.x(), this.y());
});

// Attribute change events
circle.on('xChange yChange', function () {
  console.log('position changed');
});

// Custom event
circle.on('customAction', function () {
  console.log('custom action');
});

// Fire custom event after 1 second
setTimeout(() => {
  circle.fire('customAction');
}, 1000);
```
