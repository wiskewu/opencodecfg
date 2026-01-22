# Filters Reference

## Applying Filters

Filters can only be applied to `Konva.Image` nodes. The image must be cached first.

### Basic Filter Application

```js
const image = new Konva.Image({
  x: 50,
  y: 50,
  image: imageObj,
  draggable: true,
});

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

// Redraw after filter changes
layer.batchDraw();
```

### Filter Methods

```js
// Cache with options
image.cache({
  x: image.x() - padding,
  y: image.y() - padding,
  width: image.width() + padding * 2,
  height: image.height() + padding * 2,
  pixelRatio: 2,  // Higher quality
});

// Clear cache
image.clearCache();

// Reapply filters after cache cleared
image.filters([Konva.Filters.Blur]);
image.cache();
```

## Available Filters

### Blur

```js
image.filters([Konva.Filters.Blur]);
image.blurRadius(10);  // 0-100, default 0
```

### Brighten

```js
image.filters([Konva.Filters.Brighten]);
image.brightness(0.5);  // -1 to 1, default 0
```

### Brightness

```js
image.filters([Konva.Filters.Brightness]);
image.brightness(0);    // -255 to 255, default 0
```

### Contrast

```js
image.filters([Konva.Filters.Contrast]);
image.contrast(1);      // -1 to 1, default 0
```

### Grayscale

```js
image.filters([Konva.Filters.Grayscale]);
// No additional properties needed
```

### HSL

```js
image.filters([Konva.Filters.HSL]);
image.hue(0);           // -360 to 360, default 0
image.saturation(0);    // -1 to 1, default 0
image.luminance(0);     // -1 to 1, default 0
```

### HSV

```js
image.filters([Konva.Filters.HSV]);
image.hue(0);           // -360 to 360, default 0
image.saturation(1);    // 0 to 2, default 1
image.value(1);         // 0 to 2, default 1
```

### Invert

```js
image.filters([Konva.Filters.Invert]);
// No additional properties needed
```

### Noise

```js
image.filters([Konva.Filters.Noise]);
image.noise(0.2);       // 0 to 1, default 0
```

### Pixelate

```js
image.filters([Konva.Filters.Pixelate]);
image.pixelSize(8);     // Pixel size, default 8
```

### RGB

```js
image.filters([Konva.Filters.RGB]);
image.red(1);           // 0 to 2, default 1
image.green(1);         // 0 to 2, default 1
image.blue(1);          // 0 to 2, default 1
```

### Sepia

```js
image.filters([Konva.Filters.Sepia]);
// No additional properties needed
```

### Solarize

```js
image.filters([Konva.Filters.Solarize]);
// No additional properties needed
```

### Threshold

```js
image.filters([Konva.Filters.Threshold]);
image.threshold(128);   // 0-255, default 128
```

### Emboss

```js
image.filters([Konva.Filters.Emboss]);
image.embossStrength(0.5);   // 0-1, default 0.5
image.embossWhiteLevel(0.5); // 0-1, default 0.5
image.embossDirection('top-left'); // 'top-left', 'top', 'top-right', 'right', 'bottom-right', 'bottom', 'bottom-left', 'left'
image.embossBlend(true);          // boolean, default false
```

### Enhance

```js
image.filters([Konva.Filters.Enhance]);
image.enhance(0.5);        // -1 to 1, default 0
```

### Kaleidoscope

```js
image.filters([Konva.Filters.Kaleidoscope]);
image.kaleidoscopeAngle(0);  // 0-360 degrees
image.kaleidoscopeLevel(6);  // 1-10, default 6
```

### Mask

```js
// Create mask image first
const maskImage = new Image();
maskImage.src = 'mask.png';
maskImage.onload = function () {
  const mask = new Konva.Image({
    image: maskImage,
    // ... mask configuration
  });
  
  image.filters([Konva.Filters.Mask]);
  image.mask(mask);
  image.maskEnabled(true);
};
```

## Custom Filters

### Creating a Custom Filter

```js
// Define filter function
Konva.Filters.MyFilter = function (imageData) {
  const data = imageData.data;
  for (let i = 0; i < data.length; i += 4) {
    // Access RGBA channels
    const r = data[i];
    const g = data[i + 1];
    const b = data[i + 2];
    const a = data[i + 3];
    
    // Modify pixel values
    data[i] = 255 - r;     // Invert red
    data[i + 1] = 255 - g; // Invert green
    data[i + 2] = 255 - b; // Invert blue
    // Alpha remains unchanged
  }
};

// Apply custom filter
image.filters([Konva.Filters.MyFilter]);
image.cache();
```

### Filter with Parameters

```js
// Define parameterized filter
Konva.Filters.MyCustomFilter = function (imageData) {
  const data = imageData.data;
  const factor = this.filterStrength || 0.5;
  
  for (let i = 0; i < data.length; i += 4) {
    const r = data[i];
    const g = data[i + 1];
    const b = data[i + 2];
    
    data[i] = r + (255 - r) * factor;
    data[i + 1] = g + (255 - g) * factor;
    data[i + 2] = b + (255 - b) * factor;
  }
};

// Apply with parameter
image.filters([Konva.Filters.MyCustomFilter]);
image.filterStrength(0.3);  // Custom property
image.cache();
```

### WebGL Filter

```js
Konva.Filters.MyWebGLFilter = function (imageData) {
  // WebGL-based filter for better performance
  const gl = this._getWebGLContext();
  // ... WebGL implementation
};
```

## Filter Presets

### Vintage Effect

```js
function applyVintage(imageNode) {
  imageNode.cache();
  imageNode.filters([
    Konva.Filters.Sepia,
    Konva.Filters.Contrast,
    Konva.Filters.Brightness,
  ]);
  imageNode.sepia(0.3);
  imageNode.contrast(0.1);
  imageNode.brightness(0.05);
}
```

### Grayscale with Contrast

```js
function applyGrayscaleHighContrast(imageNode) {
  imageNode.cache();
  imageNode.filters([
    Konva.Filters.Grayscale,
    Konva.Filters.Contrast,
  ]);
  imageNode.contrast(0.5);
}
```

### Warm Tone

```js
function applyWarmTone(imageNode) {
  imageNode.cache();
  imageNode.filters([
    Konva.Filters.RGB,
    Konva.Filters.Saturation,
  ]);
  imageNode.red(1.1);       // Increase red
  imageNode.green(1.0);
  imageNode.blue(0.9);      // Decrease blue
  imageNode.saturation(0.2);
}
```

## Complete Filter Example

```js
const stage = new Konva.Stage({
  container: 'container',
  width: 600,
  height: 500,
});

const layer = new Konva.Layer();
stage.add(layer);

// Load image
const imageObj = new Image();
imageObj.onload = function () {
  const image = new Konva.Image({
    x: 50,
    y: 50,
    image: imageObj,
    width: 400,
    height: 300,
    draggable: true,
  });
  
  layer.add(image);
  
  // Create filter controls
  const controls = document.createElement('div');
  controls.innerHTML = `
    <label>Blur: <input type="range" min="0" max="50" value="0"></label>
    <label>Brightness: <input type="range" min="-50" max="50" value="0"></label>
    <label>Contrast: <input range" min="-1" max="1" step="0.1" value="0"></label>
    <label>Grayscale: <input type="checkbox"></label>
  `;
  document.body.appendChild(controls);
  
  // Apply filters
  image.cache();
  image.filters([
    Konva.Filters.Blur,
    Konva.Filters.Brightness,
    Konva.Filters.Contrast,
    Konva.Filters.Grayscale,
  ]);
  
  // Handle slider changes
  controls.querySelector('input[type="range"]:nth-of-type(1)').addEventListener('input', (e) => {
    image.blurRadius(parseInt(e.target.value));
    layer.batchDraw();
  });
  
  controls.querySelector('input[type="range"]:nth-of-type(2)').addEventListener('input', (e) => {
    image.brightness(parseInt(e.target.value));
    layer.batchDraw();
  });
  
  controls.querySelector('input[type="range"]:nth-of-type(3)').addEventListener('input', (e) => {
    image.contrast(parseFloat(e.target.value));
    layer.batchDraw();
  });
  
  controls.querySelector('input[type="checkbox"]').addEventListener('change', (e) => {
    // Grayscale doesn't have a value, just enable/disable
    layer.batchDraw();
  });
};

imageObj.src = 'path/to/image.jpg';
imageObj.crossOrigin = 'anonymous';
```

## Performance Tips

1. **Cache once, update efficiently**: Cache the image first, then only update specific filter properties.

2. **Use lower pixelRatio for preview**:
   ```js
   image.cache({ pixelRatio: 1 });  // Lower quality, faster
   // vs
   image.cache({ pixelRatio: 2 });  // Higher quality, slower
   ```

3. **Limit filter complexity**: Complex filters like Kaleidoscope and Emboss are more expensive.

4. **Use filters sparingly**: Too many filters on many images will slow down rendering.

5. **Consider WebGL**: For complex filter chains, consider using a WebGL-based implementation.
