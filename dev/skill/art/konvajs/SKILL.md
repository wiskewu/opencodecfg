---
name: konvajs
description: Create interactive 2D graphics and canvas applications using Konva.js. Use when building canvas-based visualizations, drawing tools, image editors, games, drag-and-drop interfaces, interactive diagrams, and any HTML5 Canvas application requiring event handling, animations, filters, and transformations. Supports React, Vue, Angular, and Node.js environments.
---

# Konva.js

## Overview

Konva.js is an HTML5 Canvas JavaScript framework that extends the 2d context by enabling canvas interactivity for desktop and mobile applications. It enables high performance animations, transitions, node nesting, layering, filtering, caching, event handling, and much more.

## Quick Start

**Installation:**

```bash
npm install konva
```

**Basic Setup:**

```js
import Konva from 'konva';

const stage = new Konva.Stage({
  container: 'container',  // id of container <div>
  width: 500,
  height: 500,
});

const layer = new Konva.Layer();
const circle = new Konva.Circle({
  x: stage.width() / 2,
  y: stage.height() / 2,
  radius: 70,
  fill: 'red',
  stroke: 'black',
  strokeWidth: 4,
});

layer.add(circle);
stage.add(layer);
```

## Node Hierarchy

Konva uses a hierarchical node structure similar to DOM:

```
                   Stage
                     |
               +-----+-----+
               |           |
             Layer       Layer
               |           |
         +-----+-----+   Shape
         |           |
       Group       Group
         |           |
         +       +---+---+
         |       |       |
      Shape   Group    Shape
                 |
                 +
                 |
               Shape
```

## Core Concepts

See `references/core-concepts.md` for:

- Stage creation and management
- Layer system and caching
- Shape properties and styling
- Group nesting and organization

## Shapes

Konva provides prebuilt shapes and custom shape creation:

**Built-in Shapes:**

- `Konva.Rect` - Rectangles
- `Konva.Circle` - Circles
- `Konva.Ellipse` - Ellipses
- `Konva.Line` - Lines (simple, polygon, spline, blob)
- `Konva.Image` - Images
- `Konva.Text` - Text
- `Konva.TextPath` - Text along path
- `Konva.Star` - Stars
- `Konva.RegularPolygon` - Regular polygons
- `Konva.Path` - SVG paths
- `Konva.Label` - Labels with text and tag

**Custom Shapes:**

```js
var triangle = new Konva.Shape({
  sceneFunc: function (context) {
    context.beginPath();
    context.moveTo(20, 50);
    context.lineTo(220, 80);
    context.quadraticCurveTo(150, 100, 260, 170);
    context.closePath();
    context.fillStrokeShape(this);
  },
  fill: '#00D2FF',
  stroke: 'black',
  strokeWidth: 4,
});
```

See `references/shapes.md` for complete shape reference.

## Styling

**Fill Styles:**

```js
// Solid color
shape.fill('red');

// Gradient
shape.fillLinearGradientStartPoint({ x: 0, y: 0 });
shape.fillLinearGradientEndPoint({ x: 100, y: 100 });
shape.fillLinearGradientColorStops([0, 'red', 1, 'blue']);

// Radial gradient
shape.fillRadialGradientStartPoint({ x: 0, y: 0 });
shape.fillRadialGradientStartRadius(0);
shape.fillRadialGradientEndPoint({ x: 0, y: 0 });
shape.fillRadialGradientEndRadius(100);
shape.fillRadialGradientColorStops([0, 'red', 1, 'blue']);
```

**Stroke Styles:**

```js
shape.stroke('black');
shape.strokeWidth(4);
shape.lineCap('round');
shape.lineJoin('round');
shape.dash([10, 5]);
```

**Shadow:**

```js
shape.shadowColor('black');
shape.shadowOffsetX(20);
shape.shadowOffsetY(25);
shape.shadowBlur(40);
shape.shadowOpacity(0.5);
```

**Opacity:**

```js
shape.opacity(0.5);
```

See `references/styling.md` for complete styling reference.

## Events

Konva supports events for desktop and mobile:

**Mouse Events:**

- `click`, `dblclick`
- `mousedown`, `mouseup`
- `mouseover`, `mouseout`, `mouseenter`, `mouseleave`
- `wheel`

**Touch Events:**

- `touchstart`, `touchend`
- `tap`, `dbltap`
- `touchmove`

**Attribute Change Events:**

- `xChange`, `yChange`, `scaleXChange`, etc.
- `fillChange`, `strokeChange`

**Drag Events:**

- `dragstart`, `dragmove`, `dragend`

**Keyboard Events:**

- `keydown`, `keyup`

**Listening Control:**

```js
// Disable event listening
shape.listening(false);

// Enable event listening
shape.listening(true);

// Check listening status
console.log(shape.listening());
```

**Event Binding:**

```js
circle.on('mouseover', function () {
  console.log('cursor entered');
});

circle.on('xChange', function () {
  console.log('position changed');
});

circle.on('dragend', function () {
  console.log('drag stopped');
});

// Multiple events
circle.on('mouseout touchend', function () {
  console.log('user input');
});

// Remove event listener
circle.off('mouseover');

// Remove all events
circle.off();
```

See `references/events.md` for complete events reference.

## Drag and Drop

**Enable Drag:**

```js
shape.draggable(true);
```

**Drag Events:**

```js
shape.on('dragstart', function () {
  console.log('drag started');
});

shape.on('dragmove', function () {
  console.log('dragging');
});

shape.on('dragend', function () {
  console.log('drag ended');
});
```

**Drag Bounds:**

```js
// Simple bounds
shape.dragBounds({
  minX: 0,
  maxX: stage.width(),
  minY: 0,
  maxY: stage.height()
});

// Complex bounds function
shape.dragBoundFunc(function (pos) {
  // Restrict to circle area
  const center = { x: 200, y: 200 };
  const radius = 100;
  const dx = pos.x - center.x;
  const dy = pos.y - center.y;
  const distance = Math.sqrt(dx * dx + dy * dy);
  
  if (distance > radius) {
    const angle = Math.atan2(dy, dx);
    return {
      x: center.x + radius * Math.cos(angle),
      y: center.y + radius * Math.sin(angle)
    };
  }
  return pos;
});
```

**Cursor Styling:**

```js
shape.on('mouseover', function () {
  document.body.style.cursor = 'pointer';
});

shape.on('mouseout', function () {
  document.body.style.cursor = 'default';
});
```

See `references/drag-drop.md` for complete drag and drop reference.

## Animations

**Konva.Animation - Frame-based Animation:**

```js
var anim = new Konva.Animation(function (frame) {
  var time = frame.time;
  var timeDiff = frame.timeDiff;
  var frameRate = frame.frameRate;
  
  // Update based on timeDiff for smooth animation
  shape.x(shape.x() + timeDiff * 0.1);
}, layer);

anim.start();
anim.stop();
anim.isRunning();
```

**Konva.Tween - Tween Animations:**

```js
var tween = new Konva.Tween({
  node: rect,
  duration: 1,
  x: 140,
  y: 100,
  rotation: Math.PI * 2,
  opacity: 1,
  strokeWidth: 6,
  easing: Konva.Easings.EaseInOut,
});

tween.play();
tween.pause();
tween.reverse();
tween.reset();
tween.finish();
tween.seek(0.5); // Seek to 0.5 seconds
```

**Shorthand with .to():**

```js
circle.to({
  duration: 1,
  fill: 'green',
  x: 100,
  rotation: Math.PI,
});
```

**Easing Functions:**

- `Konva.Easings.Linear`
- `Konva.Easings.EaseIn`
- `Konva.Easings.EaseOut`
- `Konva.Easings.EaseInOut`
- `Konva.Easings.BackEaseIn`
- `Konva.Easings.BackEaseOut`
- `Konva.Easings.BackEaseInOut`
- `Konva.Easings.ElasticEaseIn`
- `Konva.Easings.ElasticEaseOut`
- `Konva.Easings.ElasticEaseInOut`
- `Konva.Easings.BounceEaseIn`
- `Konva.Easings.BounceEaseOut`
- `Konva.Easings.BounceEaseInOut`

See `references/animations.md` for complete animation reference.

## Filters

**Apply Filters:**

```js
// Cache the image first
image.cache();

// Apply single filter
image.filters([Konva.Filters.Blur]);
image.blurRadius(10);

// Apply multiple filters
image.filters([
  Konva.Filters.Blur,
  Konva.Filters.Brightness,
]);
image.blurRadius(5);
image.brightness(0.2);
```

**Available Filters:**

- `Konva.Filters.Blur` - Blur effect
- `Konva.Filters.Brighten` - Brightness adjustment
- `Konva.Filters.Brightness` - Advanced brightness
- `Konva.Filters.Contrast` - Contrast adjustment
- `Konva.Filters.Emboss` - Emboss effect
- `Konva.Filters.Enhance` - Auto-enhance
- `Konva.Filters.Grayscale` - Grayscale conversion
- `Konva.Filters.HSL` - HSL color adjustment
- `Konva.Filters.HSV` - HSV color adjustment
- `Konva.Filters.Invert` - Color inversion
- `Konva.Filters.Kaleidoscope` - Kaleidoscope effect
- `Konva.Filters.Mask` - Masking
- `Konva.Filters.Noise` - Noise effect
- `Konva.Filters.Pixelate` - Pixelate effect
- `Konva.Filters.RGB` - RGB adjustment
- `Konva.Filters.Sepia` - Sepia effect
- `Konva.Filters.Solarize` - Solarize effect
- `Konva.Filters.Threshold` - Threshold effect

**Custom Filter:**

```js
Konva.Filters.Custom = function (imageData) {
  for (var i = 0; i < imageData.data.length; i += 4) {
    var r = imageData.data[i];
    imageData.data[i] = 255 - r;
    var g = imageData.data[i + 1];
    imageData.data[i + 1] = 255 - g;
    var b = imageData.data[i + 2];
    imageData.data[i + 2] = 255 - b;
  }
};

image.filters([Konva.Filters.Custom]);
```

See `references/filters.md` for complete filter reference.

## Transformer (Selection & Transform)

**Basic Setup:**

```js
const tr = new Konva.Transformer();
layer.add(tr);

// Attach to shape
tr.nodes([shape]);

// Get selected nodes
console.log(tr.nodes());

// Clear selection
tr.nodes([]);
```

**Transformer Events:**

```js
tr.on('transformstart', function () {
  console.log('transform started');
});

tr.on('transform', function () {
  console.log('transforming');
});

tr.on('transformend', function () {
  console.log('transform ended');
});
```

**Styling:**

```js
tr.borderStroke('black');
tr.borderStrokeWidth(4);
tr.anchorFill('white');
tr.anchorStroke('black');
tr.anchorStrokeWidth(2);
tr.anchorSize(8);
tr.rotateEnabled(true);
tr.rotateEnabledOrthogonal(true);
tr.enabledAnchors(['top-left', 'top-right', 'bottom-left', 'bottom-right']);

// Hide specific anchors
tr.rotateEnabled(false);  // Hide rotation handle
tr.enabledAnchors([]);    // Disable all resize anchors
```

**Bound Box Function:**

```js
tr.boundBoxFunc(function (oldBox, newBox) {
  // Limit minimum size
  if (newBox.width < 5 || newBox.height < 5) {
    return oldBox;
  }
  // Keep aspect ratio
  const scaleX = newBox.width / oldBox.width;
  const scaleY = newBox.height / oldBox.height;
  if (Math.abs(scaleX - scaleY) > 0.1) {
    return oldBox;
  }
  return newBox;
});
```

**Rotation/Scale Snaps:**

```js
// Snap rotation to 45 degree increments
tr.rotationSnaps([0, 45, 90, 135, 180, 225, 270, 315]);

// Snap scale to specific values
tr.scaleSnaps([0.5, 1, 1.5, 2, 3]);
```

See `references/transformer.md` for complete transformer reference.

## Selectors

**Find by Type:**

```js
layer.find('Circle'); // Returns array of all circles
stage.find('Rect');   // Find all rectangles in stage
```

**Find by ID:**

```js
layer.findOne('#face');
stage.findOne('#shapeId');
```

**Find by Name:**

```js
layer.find('.red');      // Find by name (like CSS class)
layer.find('.circle');   // Find all with name 'circle'
```

**Custom Filtering:**

```js
layer.find('Shape').filter(function (node) {
  return node.x() > 100 && node.y() > 100;
});
```

## Serialization

**Save to JSON:**

```js
var json = stage.toJSON();
localStorage.setItem('myStage', json);
```

**Load from JSON:**

```js
var json = localStorage.getItem('myStage');
var stage = Konva.Node.create(json, 'container');
```

**Manual State Management:**

```js
// Save state
const state = {
  shapes: layer.getChildren().map(shape => ({
    x: shape.x(),
    y: shape.y(),
    type: shape.className,
    // other properties...
  }))
};

// Load state
state.shapes.forEach(shapeData => {
  // Reconstruct shapes
});
```

See `references/serialization.md` for complete serialization reference.

## Performance

**Caching:**

```js
// Cache a shape
shape.cache();

// Cache with custom bounds
shape.cache({
  x: shape.x() - padding,
  y: shape.y() - padding,
  width: shape.width() + padding * 2,
  height: shape.height() + padding * 2,
  pixelRatio: 2,  // Higher quality
});

// Clear cache
shape.clearCache();
```

**Layer Management:**

```js
// Separate static and dynamic content
const backgroundLayer = new Konva.Layer();
const shapeLayer = new Konva.Layer();
stage.add(backgroundLayer);
stage.add(shapeLayer);

// Only redraw affected layers
shapeLayer.batchDraw();  // Better than layer.draw()
```

**Hit Graph Optimization:**

```js
// Improve hit detection performance
layer.hitGraphEnabled(true);

// Cache hit graph separately
layer.cacheHitGraph();
```

See `references/performance.md` for complete performance guide.

## Framework Integration

**React - react-konva:**

```jsx
import { Stage, Layer, Circle, Rect } from 'react-konva';

const App = () => (
  <Stage width={500} height={500}>
    <Layer>
      <Circle
        x={250}
        y={250}
        radius={70}
        fill="red"
        draggable
        onClick={() => console.log('clicked')}
      />
    </Layer>
  </Stage>
);
```

**Vue - vue-konva:**

```vue
<template>
  <v-stage :config="stageSize">
    <v-layer>
      <v-circle :config="circleConfig" />
    </v-layer>
  </v-stage>
</template>

<script setup>
import { ref } from 'vue';

const stageSize = { width: 500, height: 500 };
const circleConfig = {
  x: 250,
  y: 250,
  radius: 70,
  fill: 'red',
  draggable: true
};
</script>
```

**Angular:**

```ts
import { Component } from '@angular/core';
import Konva from 'konva';

@Component({
  selector: 'app-canvas',
  template: '<div id="container"></div>'
})
export class CanvasComponent {
  ngAfterViewInit() {
    const stage = new Konva.Stage({
      container: 'container',
      width: 500,
      height: 500
    });
    // ... rest of code
  }
}
```

See `references/frameworks.md` for complete framework integration reference.

## Node.js Support

**Installation:**

```bash
# Canvas backend (default)
npm install konva canvas

# Skia backend (better performance)
npm install konva skia-canvas
```

**Usage:**

```js
import Konva from 'konva';
import 'konva/canvas-backend';  // or 'konva/skia-backend'

const stage = new Konva.Stage({
  width: 800,
  height: 600
});

// ... create shapes

// Export as image
const dataURL = stage.toDataURL();
```

**Common Use Cases:**

- Image generation for emails/reports
- Server-side chart rendering
- Document processing (PDF generation)
- Batch image processing

See `references/nodejs.md` for complete Node.js reference.

## Resources

- `references/core-concepts.md` - Stage, Layer, and node hierarchy
- `references/shapes.md` - Complete shape reference
- `references/styling.md` - Fill, stroke, shadow, and opacity
- `references/events.md` - Event handling and delegation
- `references/drag-drop.md` - Drag and drop with bounds
- `references/animations.md` - Animation and tweening
- `references/filters.md` - Image filters and effects
- `references/transformer.md` - Shape selection and transformation
- `references/serialization.md` - Save/load and state management
- `references/performance.md` - Caching and optimization
- `references/frameworks.md` - React, Vue, Angular integration
- `references/nodejs.md` - Server-side rendering

## API Reference

Complete API documentation for all Konva classes:

### Core API
- `references/api/core-api.md` - Stage, Layer, Node, Container, Group, FastLayer

### Shapes API
- `references/api/shapes-api.md` - All shape types (Rect, Circle, Line, Image, Text, Path, etc.)

### Animation API
- `references/api/animation-api.md` - Animation, Tween, and Easings

### Transformer API
- `references/api/transformer-api.md` - Shape selection and transformation controls

### Filters API
- `references/api/filters-api.md` - All filter functions and usage

### Utilities API
- `references/api/utilities-api.md` - Konva.Util, Transform, Context, Canvas
