# Animations Reference

## Konva.Animation

Used for frame-based animations with control over each frame.

### Basic Animation

```js
const anim = new Konva.Animation(function (frame) {
  // frame.time - Time in milliseconds since animation started
  // frame.timeDiff - Time since last frame in milliseconds
  // frame.frameRate - Current frame rate
  
  // Update shape based on timeDiff for smooth animation
  circle.x(circle.x() + frame.timeDiff * 0.1);
  
  // Or use absolute time
  const angle = (frame.time / 1000) * Math.PI;  // Rotate once per second
  
}, layer);

anim.start();
anim.stop();
```

### Animation Methods

```js
// Start/Stop
animation.start();
animation.stop();
animation.isRunning();  // Returns boolean

// Get frame info
const frame = animation.getFrame();
console.log(frame.time);
console.log(frame.timeDiff);
console.log(frame.frameRate);

// Performance
animation.setFrameRate(60);
animation.getFrameRate();
```

### Example: Bouncing Ball

```js
const ball = new Konva.Circle({
  x: 50,
  y: 50,
  radius: 20,
  fill: 'red',
});

const velocity = { x: 3, y: 3 };
const bounds = { minX: 20, maxX: 480, minY: 20, maxY: 480 };

const anim = new Konva.Animation(function (frame) {
  let x = ball.x() + velocity.x * (frame.timeDiff / 16);
  let y = ball.y() + velocity.y * (frame.timeDiff / 16);
  
  // Bounce off walls
  if (x <= bounds.minX || x >= bounds.maxX) {
    velocity.x *= -1;
    x = Math.max(bounds.minX, Math.min(bounds.maxX, x));
  }
  if (y <= bounds.minY || y >= bounds.maxY) {
    velocity.y *= -1;
    y = Math.max(bounds.minY, Math.min(bounds.maxY, y));
  }
  
  ball.x(x);
  ball.y(y);
  
}, layer);

anim.start();
```

### Example: Pulsing Animation

```js
const anim = new Konva.Animation(function (frame) {
  const scale = 1 + Math.sin(frame.time / 500) * 0.2;
  shape.scaleX(scale);
  shape.scaleY(scale);
}, layer);

anim.start();
```

## Konva.Tween

Used for property transitions with easing.

### Basic Tween

```js
const tween = new Konva.Tween({
  node: circle,
  duration: 1,                    // Duration in seconds
  x: 300,
  y: 200,
  rotation: Math.PI * 2,
  scaleX: 1.5,
  scaleY: 1.5,
  opacity: 1,
  fill: 'blue',
  easing: Konva.Easings.EaseInOut,
});

tween.play();
```

### Tween Methods

```js
// Control
tween.play();
tween.pause();
tween.reverse();                  // Play in reverse
tween.reset();                    // Reset to start
tween.finish();                   // Jump to end
tween.seek(0.5);                  // Seek to 0.5 seconds

// State
tween.isPlaying();                // Returns boolean
const duration = tween.getDuration();

// Destroy
tween.destroy();
```

### Easing Functions

```js
// Linear
Konva.Easings.Linear

// Ease In (starts slow, ends fast)
Konva.Easings.EaseIn
Konva.Easings.EaseInCubic
Konva.Easings.EaseInQuad
Konva.Easings.EaseInQuart
Konva.Easings.EaseInQuint
Konva.Easings.EaseInSine
Konva.Easings.EaseInExpo
Konva.Easings.EaseInCirc
Konva.Easings.EaseInBack
Konva.Easings.EaseInElastic
Konva.Easings.EaseInBounce

// Ease Out (starts fast, ends slow)
Konva.Easings.EaseOut
Konva.Easings.EaseOutCubic
Konva.Easings.EaseOutQuad
Konva.Easings.EaseOutQuart
Konva.Easings.EaseOutQuint
Konva.Easings.EaseOutSine
Konva.Easings.EaseOutExpo
Konva.Easings.EaseOutCirc
Konva.Easings.EaseOutBack
Konva.Easings.EaseOutElastic
Konva.Easings.EaseOutBounce

// Ease In Out (starts slow, fast middle, ends slow)
Konva.Easings.EaseInOut
Konva.Easings.EaseInOutCubic
Konva.Easings.EaseInOutQuad
Konva.Easings.EaseInOutQuart
Konva.Easings.EaseInOutQuint
Konva.Easings.EaseInOutSine
Konva.Easings.EaseInOutExpo
Konva.Easings.EaseInOutCirc
Konva.Easings.EaseInOutBack
Konva.Easings.EaseInOutElastic
Konva.Easings.EaseInOutBounce
```

### Tween Events

```js
const tween = new Konva.Tween({
  node: circle,
  duration: 1,
  x: 300,
  onFinish: function () {
    console.log('tween finished');
  },
  onUpdate: function () {
    console.log('progress:', tween.getProgress());
  },
});

tween.on('finish', function () {
  console.log('animation finished');
});
```

### Tween Progress

```js
tween.getProgress();              // Returns 0-1
tween.setProgress(0.5);           // Set progress
```

### Shorthand: .to()

```js
circle.to({
  duration: 1,
  x: 300,
  y: 200,
  rotation: Math.PI,
  fill: 'blue',
  easing: Konva.Easings.EaseInOut,
});

// Chain multiple tweens
rect.to({
  duration: 0.5,
  x: 100,
}).to({
  duration: 0.5,
  fill: 'red',
});
```

### Chained Tweens

```js
const tween1 = new Konva.Tween({
  node: circle,
  duration: 1,
  x: 200,
  easing: Konva.Easings.EaseInOut,
});

const tween2 = new Konva.Tween({
  node: circle,
  duration: 1,
  y: 200,
  easing: Konva.Easings.EaseInOut,
});

// Play sequentially
tween1.play();
tween1.on('finish', function () {
  tween2.play();
});

// Or use onFinish callback
tween1.on('finish', () => tween2.play());
```

### Parallel Tweens

```js
const tween1 = new Konva.Tween({ node: circle, duration: 1, x: 200 });
const tween2 = new Konva.Tween({ node: rect, duration: 1, y: 200 });

tween1.play();
tween2.play();

// Wait for both to finish
Promise.all([tween1, tween2]).then(() => {
  console.log('both finished');
});
```

## Animation Loops

### Infinite Loop

```js
const anim = new Konva.Animation(function (frame) {
  const angle = (frame.time / 1000) * Math.PI;
  circle.x(200 + Math.cos(angle) * 100);
  circle.y(200 + Math.sin(angle) * 100);
}, layer);

anim.start();  // Runs indefinitely
```

### Finite Loop

```js
const anim = new Konva.Animation(function (frame) {
  if (frame.time > 5000) {  // Stop after 5 seconds
    anim.stop();
    return;
  }
  // Animation logic
}, layer);

anim.start();
```

### Ping-Pong (Reverse) Loop

```js
let goingUp = true;
const anim = new Konva.Animation(function (frame) {
  let y = circle.y();
  
  if (goingUp) {
    y += 2;
    if (y >= 400) goingUp = false;
  } else {
    y -= 2;
    if (y <= 50) goingUp = true;
  }
  
  circle.y(y);
}, layer);

anim.start();
```

## Example: Complete Animation Suite

```js
const stage = new Konva.Stage({
  container: 'container',
  width: 500,
  height: 500,
});

const layer = new Konva.Layer();
stage.add(layer);

// Create multiple shapes
const shapes = [];
for (let i = 0; i < 5; i++) {
  const circle = new Konva.Circle({
    x: 250,
    y: 250,
    radius: 20 + i * 10,
    fill: Konva.Util.getRandomColor(),
    opacity: 0.8,
  });
  shapes.push(circle);
  layer.add(circle);
}

// Animation 1: Rotate around center
const rotationAnim = new Konva.Animation(function (frame) {
  shapes.forEach((shape, i) => {
    const angle = (frame.time / 1000) + (i * (Math.PI * 2 / shapes.length));
    const radius = 100 + i * 20;
    shape.x(250 + Math.cos(angle) * radius);
    shape.y(250 + Math.sin(angle) * radius);
  });
}, layer);

rotationAnim.start();

// Animation 2: Pulsing scale (toggle with button)
let pulseAnim = null;

function startPulse() {
  pulseAnim = new Konva.Animation(function (frame) {
    const scale = 1 + Math.sin(frame.time / 500) * 0.3;
    shapes.forEach(shape => {
      shape.scale({ x: scale, y: scale });
    });
  }, layer);
  pulseAnim.start();
}

function stopPulse() {
  if (pulseAnim) {
    pulseAnim.stop();
    shapes.forEach(shape => shape.scale({ x: 1, y: 1 }));
  }
}

// Tween example: Move shape on click
shape.on('click', function () {
  this.to({
    duration: 0.5,
    x: Math.random() * 400 + 50,
    y: Math.random() * 400 + 50,
    rotation: this.rotation() + 360,
    easing: Konva.Easings.ElasticEaseOut,
  });
});
```

## Animation Best Practices

### Use batchDraw

```js
// Instead of layer.draw() in animations
const anim = new Konva.Animation(function (frame) {
  // Animation logic
  layer.batchDraw();  // Better performance
}, layer);
```

### Use timeDiff

```js
// For frame-rate independent animation
const anim = new Konva.Animation(function (frame) {
  const speed = 0.1;  // pixels per millisecond
  circle.x(circle.x() + frame.timeDiff * speed);
}, layer);
```

### Avoid Creating Objects in Animation Loop

```js
// Bad
const anim = new Konva.Animation(function (frame) {
  const pos = { x: 0, y: 0 };  // Creates object every frame
}, layer);

// Good
const pos = { x: 0, y: 0 };
const anim = new Konva.Animation(function (frame) {
  pos.x = circle.x() + 1;
  circle.x(pos.x);
}, layer);
```

### Cache Complex Shapes

```js
// Cache shape before animating
complexShape.cache();

const anim = new Konva.Animation(function (frame) {
  // Animation with cached shape is faster
}, layer);
```

## Animation with Audio

```js
const audio = new Audio('sound.mp3');

const anim = new Konva.Animation(function (frame) {
  // Sync animation with audio
  if (audio.paused && frame.time > 0) {
    audio.play();
  }
}, layer);

anim.start();
```
