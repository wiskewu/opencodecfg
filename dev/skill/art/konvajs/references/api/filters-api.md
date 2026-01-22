# Filters API Reference

## Konva.Filters

Filters can only be applied to `Konva.Image` nodes. The image must be cached first.

```javascript
image.cache();
image.filters([Konva.Filters.FilterName]);
image.filterProperty(value);
```

## Built-in Filters

### Blur

```javascript
image.filters([Konva.Filters.Blur]);
image.blurRadius(10);  // 0-100, default 0
```

### Brighten

```javascript
image.filters([Konva.Filters.Brighten]);
image.brightness(0.5);  // -1 to 1, default 0
```

### Brightness

```javascript
image.filters([Konva.Filters.Brightness]);
image.brightness(0);    // -255 to 255, default 0
```

### Contrast

```javascript
image.filters([Konva.Filters.Contrast]);
image.contrast(1);      // -1 to 1, default 0
```

### Grayscale

```javascript
image.filters([Konva.Filters.Grayscale]);
// No additional properties
```

### HSL

```javascript
image.filters([Konva.Filters.HSL]);
image.hue(0);           // -360 to 360, default 0
image.saturation(0);    // -1 to 1, default 0
image.luminance(0);     // -1 to 1, default 0
```

### HSV

```javascript
image.filters([Konva.Filters.HSV]);
image.hue(0);           // -360 to 360, default 0
image.saturation(1);    // 0 to 2, default 1
image.value(1);         // 0 to 2, default 1
```

### Invert

```javascript
image.filters([Konva.Filters.Invert]);
// No additional properties
```

### Noise

```javascript
image.filters([Konva.Filters.Noise]);
image.noise(0.2);       // 0 to 1, default 0
```

### Pixelate

```javascript
image.filters([Konva.Filters.Pixelate]);
image.pixelSize(8);     // Pixel size, default 8
```

### RGB

```javascript
image.filters([Konva.Filters.RGB]);
image.red(1);           // 0 to 2, default 1
image.green(1);         // 0 to 2, default 1
image.blue(1);          // 0 to 2, default 1
```

### Sepia

```javascript
image.filters([Konva.Filters.Sepia]);
// No additional properties
```

### Solarize

```javascript
image.filters([Konva.Filters.Solarize]);
// No additional properties
```

### Threshold

```javascript
image.filters([Konva.Filters.Threshold]);
image.threshold(128);   // 0-255, default 128
```

### Emboss

```javascript
image.filters([Konva.Filters.Emboss]);
image.embossStrength(0.5);   // 0-1, default 0.5
image.embossWhiteLevel(0.5); // 0-1, default 0.5
image.embossDirection('top-left');  // 'top-left', 'top', 'top-right', 'right', etc.
image.embossBlend(true);      // boolean, default false
```

### Enhance

```javascript
image.filters([Konva.Filters.Enhance]);
image.enhance(0.5);        // -1 to 1, default 0
```

### Kaleidoscope

```javascript
image.filters([Konva.Filters.Kaleidoscope]);
image.kaleidoscopeAngle(0);  // 0-360 degrees
image.kaleidoscopeLevel(6);  // 1-10, default 6
```

### Mask

```javascript
// Create mask image
var maskImage = new Image();
maskImage.onload = function() {
  var mask = new Konva.Image({
    image: maskImage,
    // ... configuration
  });
  
  image.filters([Konva.Filters.Mask]);
  image.mask(mask);
  image.maskEnabled(true);
};
maskImage.src = 'mask.png';
```

### Posterize

```javascript
image.filters([Konva.Filters.Posterize]);
image.levels(0.5);  // 0 to 1, default 0.5
```

### RGBA

```javascript
image.filters([Konva.Filters.RGBA]);
image.red(255);     // 0-255
image.green(255);   // 0-255
image.blue(255);    // 0-255
image.alpha(1);     // 0-1
```

## CSS Filters

Konva also supports CSS-style filters (no caching required):

```javascript
image.filters([
  'blur(5px)',
  'brightness(1.2)',
  'contrast(1.5)',
  'grayscale(1)',
  'hue-rotate(90deg)',
  'invert(1)',
  'opacity(0.8)',
  'saturate(2)',
  'sepia(1)'
]);
```

## Mixed Filters

Combine CSS and function filters:

```javascript
image.cache();
image.filters([
  'blur(3px)',           // CSS filter
  Konva.Filters.Invert,  // function filter
  'brightness(1.5)'      // CSS filter
]);
```

## Caching

### Basic Caching

```javascript
image.cache();
```

### Caching with Options

```javascript
image.cache({
  x: image.x() - padding,
  y: image.y() - padding,
  width: image.width() + padding * 2,
  height: image.height() + padding * 2,
  pixelRatio: 2,    // Higher quality
  drawBorder: true  // Debug border
});
```

### Clear Cache

```javascript
image.clearCache();
```

## Complete Example

```javascript
var imageObj = new Image();
imageObj.onload = function() {
  var image = new Konva.Image({
    x: 50,
    y: 50,
    image: imageObj,
    draggable: true
  });
  
  layer.add(image);
  
  // Cache and apply filters
  image.cache();
  image.filters([
    Konva.Filters.Blur,
    Konva.Filters.Contrast
  ]);
  image.blurRadius(5);
  image.contrast(0.3);
  
  layer.batchDraw();
  
  // Add slider controls
  var slider = document.createElement('input');
  slider.type = 'range';
  slider.min = '0';
  slider.max = '50';
  slider.value = image.blurRadius();
  
  slider.addEventListener('input', function() {
    image.blurRadius(parseInt(this.value));
    layer.batchDraw();
  });
  
  document.body.appendChild(slider);
};
imageObj.src = 'path/to/image.jpg';
```

## Custom Filters

### Create Custom Filter

```javascript
Konva.Filters.MyFilter = function(imageData) {
  var data = imageData.data;
  for (var i = 0; i < data.length; i += 4) {
    var r = data[i];
    var g = data[i + 1];
    var b = data[i + 2];
    
    // Custom filter logic
    data[i] = 255 - r;     // Invert red
    data[i + 1] = 255 - g; // Invert green
    data[i + 2] = 255 - b; // Invert blue
  }
};

// Apply
image.filters([Konva.Filters.MyFilter]);
image.cache();
```

### Custom Filter with Parameters

```javascript
Konva.Filters.MyCustomFilter = function(imageData) {
  var data = imageData.data;
  var factor = this.filterStrength || 0.5;
  
  for (var i = 0; i < data.length; i += 4) {
    data[i] = data[i] + (255 - data[i]) * factor;
    data[i + 1] = data[i + 1] + (255 - data[i + 1]) * factor;
    data[i + 2] = data[i + 2] + (255 - data[i + 2]) * factor;
  }
};

image.filters([Konva.Filters.MyCustomFilter]);
image.filterStrength(0.3);
image.cache();
```

## Filter Presets

### Vintage Effect

```javascript
function applyVintage(imageNode) {
  imageNode.cache();
  imageNode.filters([
    Konva.Filters.Sepia,
    Konva.Filters.Contrast,
    Konva.Filters.Brightness
  ]);
  imageNode.sepia(0.3);
  imageNode.contrast(0.1);
  imageNode.brightness(0.05);
}
```

### Grayscale High Contrast

```javascript
function applyGrayscaleHighContrast(imageNode) {
  imageNode.cache();
  imageNode.filters([
    Konva.Filters.Grayscale,
    Konva.Filters.Contrast
  ]);
  imageNode.contrast(0.5);
}
```

### Warm Tone

```javascript
function applyWarmTone(imageNode) {
  imageNode.cache();
  imageNode.filters([
    Konva.Filters.RGB,
    Konva.Filters.Saturation
  ]);
  imageNode.red(1.1);
  imageNode.green(1.0);
  imageNode.blue(0.9);
  imageNode.saturation(0.2);
}
```

## Performance Tips

1. Use CSS filters for simple effects (no caching needed)
2. Cache once, then update filter properties
3. Use lower pixelRatio for preview (pixelRatio: 1)
4. Limit complex filter chains
5. Consider using `image.filters([])` to disable all filters
