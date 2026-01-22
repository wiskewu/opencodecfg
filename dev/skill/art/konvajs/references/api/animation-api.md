# Animation API Reference

## Konva.Animation

Frame-based animation engine.

```javascript
new Konva.Animation(frameFunc, layer)
```

### Parameters

| Name | Type | Description |
|------|------|-------------|
| frameFunc | `Function` | Animation function |
| layer | `Konva.Layer` | Layer to animate |

### Frame Object

The frame function receives a `frame` object with:

| Property | Type | Description |
|----------|------|-------------|
| time | `Number` | Time in milliseconds since animation started |
| timeDiff | `Number` | Time since last frame in milliseconds |
| frameRate | `Number` | Current frame rate |

### Methods

| Method | Description | Returns |
|--------|-------------|---------|
| `start()` | Start animation | - |
| `stop()` | Stop animation | - |
| `isRunning()` | Check if running | `Boolean` |
| `getFrame()` | Get current frame | `Object` |
| `setFrameRate(fps)` | Set frame rate | - |
| `getFrameRate()` | Get frame rate | `Number` |

### Example

```javascript
var anim = new Konva.Animation(function(frame) {
  // frame.time - Time elapsed
  // frame.timeDiff - Time since last frame
  var dist = (frame.timeDiff * speed) / 1000;
  
  circle.x(circle.x() + dist);
  
  // Loop animation
  if (circle.x() > stage.width()) {
    circle.x(0);
  }
}, layer);

anim.start();
anim.stop();
```

## Konva.Tween

Property tweening engine.

```javascript
new Konva.Tween(config)
```

### Parameters

| Name | Type | Description |
|------|------|-------------|
| node | `Konva.Node` | Node to tween |
| duration | `Number` | Duration in seconds |
| node properties | `*` | Properties to tween (x, y, rotation, etc.) |
| easing | `Function` | Easing function |
| onFinish | `Function` | Finish callback |
| onUpdate | `Function` | Update callback |
| onStart | `Function` | Start callback |

### Methods

| Method | Description | Returns |
|--------|-------------|---------|
| `play()` | Play animation | `Konva.Tween` |
| `pause()` | Pause animation | `Konva.Tween` |
| `reverse()` | Reverse direction | `Konva.Tween` |
| `reset()` | Reset to start | `Konva.Tween` |
| `finish()` | Jump to end | `Konva.Tween` |
| `seek(time)` | Seek to position | `Konva.Tween` |
| `isPlaying()` | Check if playing | `Boolean` |
| `getDuration()` | Get duration | `Number` |
| `getProgress()` | Get progress (0-1) | `Number` |
| `setProgress(progress)` | Set progress | - |
| `destroy()` | Destroy tween | - |

### Example

```javascript
var tween = new Konva.Tween({
  node: circle,
  duration: 1,
  x: 300,
  y: 200,
  rotation: Math.PI * 2,
  opacity: 1,
  easing: Konva.Easings.EaseInOut,
  onFinish: function() {
    console.log('tween finished');
  }
});

tween.play();
tween.pause();
tween.reverse();
tween.seek(0.5);  // Seek to 0.5 seconds
```

## Konva.Easings

Built-in easing functions.

```javascript
Konva.Easings.EaseInOut
```

### Available Easing Functions

| Easing | Description |
|--------|-------------|
| `Linear` | Constant speed |
| `EaseIn` | Accelerate |
| `EaseOut` | Decelerate |
| `EaseInOut` | Accelerate then decelerate |
| `BackEaseIn` | Overshoot and return |
| `BackEaseOut` | Overshoot at end |
| `BackEaseInOut` | Overshoot at start and end |
| `ElasticEaseIn` | Elastic bounce at start |
| `ElasticEaseOut` | Elastic bounce at end |
| `ElasticEaseInOut` | Elastic bounce at start and end |
| `BounceEaseIn` | Bounce at start |
| `BounceEaseOut` | Bounce at end |
| `BounceEaseInOut` | Bounce at start and end |

### Example

```javascript
var tween = new Konva.Tween({
  node: rect,
  duration: 1,
  x: 300,
  easing: Konva.Easings.ElasticEaseOut,
  onFinish: function() {
    console.log('Animation complete');
  }
});
```

## Node.to() Method

Shorthand for creating tweens.

```javascript
node.to(config)
```

### Example

```javascript
// Simple tween
circle.to({
  x: 100,
  y: 100,
  duration: 0.5
});

// With easing and callback
rect.to({
  rotation: Math.PI * 2,
  duration: 1,
  easing: Konva.Easings.EaseInOut,
  onFinish: function() {
    console.log('Done');
  }
});

// Multiple properties
circle.to({
  x: 200,
  y: 200,
  scaleX: 1.5,
  scaleY: 1.5,
  opacity: 0.5,
  duration: 0.8
});
```

## Animation Best Practices

### Frame-rate Independent Animation

```javascript
var speed = 100; // pixels per second

var anim = new Konva.Animation(function(frame) {
  // Use timeDiff for smooth animation regardless of frame rate
  var dist = speed * frame.timeDiff / 1000;
  circle.x(circle.x() + dist);
}, layer);
```

### Looping Animation

```javascript
var anim = new Konva.Animation(function(frame) {
  var angle = (frame.time / 1000) * Math.PI;
  circle.x(250 + Math.cos(angle) * 100);
  circle.y(250 + Math.sin(angle) * 100);
}, layer);
anim.start();
```

### Chaining Tweens

```javascript
var tween1 = new Konva.Tween({
  node: circle,
  duration: 0.5,
  x: 200
});

var tween2 = new Konva.Tween({
  node: circle,
  duration: 0.5,
  y: 200
});

tween1.play();
tween1.on('finish', function() {
  tween2.play();
});
```

### Stopping All Animations

```javascript
var anim = new Konva.Animation(function(frame) {
  // Animation logic
}, layer);

anim.start();

// Stop animation
anim.stop();

// To remove animation completely
anim.destroy();
```

### Pausing and Resuming

```javascript
var anim = new Konva.Animation(function(frame) {
  // Animation logic
}, layer);

anim.start();

// Pause
anim.pause();

// Resume
anim.play();
```
