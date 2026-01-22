# Node.js Reference

## Installation

### Canvas Backend (Default)

```bash
npm install konva canvas
```

### Skia Backend (Better Performance)

```bash
npm install konva skia-canvas
```

## Basic Setup

### Canvas Backend

```js
import Konva from 'konva';
import 'konva/canvas-backend';

const stage = new Konva.Stage({
  width: 800,
  height: 600,
});

const layer = new Konva.Layer();
stage.add(layer);

const rect = new Konva.Rect({
  x: 100,
  y: 100,
  width: 200,
  height: 150,
  fill: 'red',
  stroke: 'black',
  strokeWidth: 2,
});

layer.add(rect);
layer.draw();

// Export as buffer
const dataURL = stage.toDataURL();

// Or get raw buffer
const buffer = stage.toBuffer({
  mimeType: 'image/png',
  quality: 1,
});

// Save to file
const fs = require('fs');
fs.writeFileSync('output.png', buffer);
```

### Skia Backend

```js
import Konva from 'konva';
import 'konva/skia-backend';

const stage = new Konva.Stage({
  width: 800,
  height: 600,
});

// ... same as canvas backend
```

## Complete Example

```js
import Konva from 'konva';
import 'konva/canvas-backend';
import fs from 'fs';

async function generateImage() {
  const stage = new Konva.Stage({
    width: 800,
    height: 600,
  });

  const layer = new Konva.Layer();
  stage.add(layer);

  // Background
  const background = new Konva.Rect({
    x: 0,
    y: 0,
    width: 800,
    height: 600,
    fill: '#f0f0f0',
  });
  layer.add(background);

  // Title text
  const title = new Konva.Text({
    x: 400,
    y: 50,
    text: 'Generated with Konva',
    fontSize: 32,
    fontFamily: 'Arial',
    fill: '#333',
  });
  title.offsetX(title.width() / 2);
  layer.add(title);

  // Shapes
  const circle = new Konva.Circle({
    x: 200,
    y: 300,
    radius: 80,
    fill: 'red',
    stroke: 'black',
    strokeWidth: 2,
    shadowColor: 'black',
    shadowBlur: 10,
    shadowOffset: { x: 5, y: 5 },
    shadowOpacity: 0.3,
  });
  layer.add(circle);

  const rect = new Konva.Rect({
    x: 400,
    y: 220,
    width: 200,
    height: 160,
    fill: 'blue',
    stroke: 'black',
    strokeWidth: 2,
    cornerRadius: 10,
  });
  layer.add(rect);

  // Draw
  layer.draw();

  // Export
  const dataURL = stage.toDataURL({
    pixelRatio: 2,
    mimeType: 'image/png',
  });

  // Convert data URL to buffer
  const base64Data = dataURL.replace(/^data:image\/png;base64,/, '');
  fs.writeFileSync('output.png', base64Data, 'base64');

  console.log('Image generated successfully!');
}

generateImage().catch(console.error);
```

## High-Quality Export

```js
function exportHighQuality(stage, filename) {
  const dataURL = stage.toDataURL({
    pixelRatio: 3,  // 3x resolution
    mimeType: 'image/png',
    quality: 1,
  });
  
  const base64Data = dataURL.replace(/^data:image\/png;base64,/, '');
  fs.writeFileSync(filename, base64Data, 'base64');
}
```

## Dynamic Image Generation

### Social Media Image

```js
async function generateSocialImage(data) {
  const stage = new Konva.Stage({
    width: 1200,
    height: 630,  // Open Graph recommended size
  });

  const layer = new Konva.Layer();
  stage.add(layer);

  // Gradient background
  const background = new Konva.Rect({
    x: 0,
    y: 0,
    width: 1200,
    height: 630,
    fillLinearGradientStartPoint: { x: 0, y: 0 },
    fillLinearGradientEndPoint: { x: 1200, y: 630 },
    fillLinearGradientColorStops: [0, '#667eea', 1, '#764ba2'],
  });
  layer.add(background);

  // Title
  const title = new Konva.Text({
    x: 100,
    y: 100,
    text: data.title,
    fontSize: 64,
    fontFamily: 'Arial',
    fontStyle: 'bold',
    fill: 'white',
    width: 1000,
  });
  layer.add(title);

  // Subtitle
  const subtitle = new Konva.Text({
    x: 100,
    y: 200,
    text: data.subtitle,
    fontSize: 32,
    fontFamily: 'Arial',
    fill: 'rgba(255,255,255,0.8)',
    width: 1000,
  });
  layer.add(subtitle);

  // Author
  const author = new Konva.Text({
    x: 100,
    y: 500,
    text: `By ${data.author}`,
    fontSize: 24,
    fontFamily: 'Arial',
    fill: 'rgba(255,255,255,0.6)',
  });
  layer.add(author);

  // Logo/Brand
  const logo = new Konva.Text({
    x: 1000,
    y: 550,
    text: data.brand,
    fontSize: 24,
    fontFamily: 'Arial',
    fill: 'rgba(255,255,255,0.6)',
  });
  logo.offsetX(logo.width());
  layer.add(logo);

  layer.draw();

  // Export
  const buffer = stage.toBuffer({
    mimeType: 'image/png',
    quality: 1,
  });

  return buffer;
}

// Usage
const imageBuffer = await generateSocialImage({
  title: 'Amazing New Feature',
  subtitle: 'Revolutionize your workflow today',
  author: 'John Doe',
  brand: 'MyCompany',
});

fs.writeFileSync('social.png', imageBuffer);
```

## Chart Generation

```js
async function generateBarChart(data) {
  const stage = new Konva.Stage({
    width: 800,
    height: 600,
  });

  const layer = new Konva.Layer();
  stage.add(layer);

  const margin = { top: 50, right: 50, bottom: 50, left: 50 };
  const chartWidth = 800 - margin.left - margin.right;
  const chartHeight = 600 - margin.top - margin.bottom;

  const barWidth = chartWidth / data.length - 20;
  const maxValue = Math.max(...data.values);

  // Background
  layer.add(new Konva.Rect({
    x: 0,
    y: 0,
    width: 800,
    height: 600,
    fill: '#ffffff',
  }));

  // Title
  layer.add(new Konva.Text({
    x: 400,
    y: 25,
    text: data.title,
    fontSize: 24,
    fontFamily: 'Arial',
    fill: '#333',
  }));
  layer.add(new Konva.Text({
    x: 400,
    y: 25,
    text: data.title,
    fontSize: 24,
    fontFamily: 'Arial',
    fill: '#333',
  }));
  title.offsetX(title.width() / 2);

  // Bars
  data.labels.forEach((label, i) => {
    const value = data.values[i];
    const barHeight = (value / maxValue) * chartHeight;
    const x = margin.left + i * (barWidth + 20) + 10;
    const y = margin.top + chartHeight - barHeight;

    // Bar
    layer.add(new Konva.Rect({
      x,
      y,
      width: barWidth,
      height: barHeight,
      fill: data.colors[i] || '#4a90d9',
      cornerRadius: [4, 4, 0, 0],
    }));

    // Label
    layer.add(new Konva.Text({
      x,
      y: margin.top + chartHeight + 10,
      width: barWidth,
      text: label,
      fontSize: 14,
      fontFamily: 'Arial',
      fill: '#666',
      align: 'center',
    }));

    // Value
    layer.add(new Konva.Text({
      x,
      y: y - 25,
      width: barWidth,
      text: value.toString(),
      fontSize: 14,
      fontFamily: 'Arial',
      fill: '#333',
      align: 'center',
    }));
  });

  layer.draw();

  return stage.toBuffer({ mimeType: 'image/png' });
}

// Usage
const chartBuffer = await generateBarChart({
  title: 'Monthly Sales',
  labels: ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun'],
  values: [12000, 19000, 15000, 25000, 22000, 30000],
  colors: ['#667eea', '#764ba2', '#6B8DD6', '#8E37D6', '#B721FF', '#21D4FD'],
});

fs.writeFileSync('chart.png', chartBuffer);
```

## Document Processing

### Add Watermark

```js
async function addWatermark(inputPath, outputPath, watermarkText) {
  // Load source image
  const imageObj = new Image();
  imageObj.src = inputPath;
  
  await new Promise((resolve) => {
    imageObj.onload = resolve;
  });

  const stage = new Konva.Stage({
    width: imageObj.width,
    height: imageObj.height,
  });

  const layer = new Konva.Layer();
  stage.add(layer);

  // Original image
  layer.add(new Konva.Image({
    x: 0,
    y: 0,
    image: imageObj,
    width: imageObj.width,
    height: imageObj.height,
  }));

  // Watermark
  const watermark = new Konva.Text({
    x: imageObj.width - 20,
    y: imageObj.height - 20,
    text: watermarkText,
    fontSize: 24,
    fontFamily: 'Arial',
    fill: 'rgba(255,255,255,0.5)',
    opacity: 0.5,
  });
  watermark.offsetX(watermark.width());
  watermark.offsetY(watermark.height());
  layer.add(watermark);

  layer.draw();

  // Export
  const buffer = stage.toBuffer({
    mimeType: 'image/png',
    quality: 1,
  });

  fs.writeFileSync(outputPath, buffer);
}

// Usage
await addWatermark('input.png', 'output.png', '© 2024 My Company');
```

### PDF Generation (with PDFKit)

```js
const PDFDocument = require('pdfkit');
const fs = require('fs');

async function generatePDF(stage, outputPath) {
  const dataURL = stage.toDataURL({
    pixelRatio: 2,
    mimeType: 'image/png',
  });

  const doc = new PDFDocument();
  doc.pipe(fs.createWriteStream(outputPath));

  // Add title
  doc.fontSize(24).text('Generated Report', 100, 100);

  // Add image
  const imageBuffer = Buffer.from(dataURL.split(',')[1], 'base64');
  doc.image(imageBuffer, 100, 150, {
    width: 400,
  });

  // Add text
  doc.moveDown();
  doc.fontSize(16).text('This is an automatically generated report.', 100, 550);

  doc.end();
}

// Usage
const stage = createChartStage();
await generatePDF(stage, 'report.pdf');
```

## Batch Processing

```js
async function processBatch(inputDir, outputDir, processor) {
  const files = fs.readdirSync(inputDir);
  
  for (const file of files) {
    const inputPath = `${inputDir}/${file}`;
    const outputPath = `${outputDir}/${file}`;
    
    await processor(inputPath, outputPath);
    console.log(`Processed: ${file}`);
  }
}

// Example: Add border to all images
await processBatch('input', 'output', async (inputPath, outputPath) => {
  const imageObj = new Image();
  imageObj.src = inputPath;
  
  await new Promise((resolve) => {
    imageObj.onload = resolve;
  });

  const stage = new Konva.Stage({
    width: imageObj.width + 20,
    height: imageObj.height + 20,
  });

  const layer = new Konva.Layer();
  stage.add(layer);

  // Add border
  layer.add(new Konva.Rect({
    x: 0,
    y: 0,
    width: stage.width(),
    height: stage.height(),
    fill: 'white',
  }));

  // Add image
  layer.add(new Konva.Image({
    x: 10,
    y: 10,
    image: imageObj,
  }));

  layer.draw();

  const buffer = stage.toBuffer({ mimeType: 'image/png' });
  fs.writeFileSync(outputPath, buffer);
});
```

## Considerations

1. **No DOM**: Konva in Node.js doesn't need a DOM
2. **Canvas Export**: Use `toDataURL()` or `toBuffer()` for images
3. **Memory**: Be mindful of memory with multiple canvases
4. **Performance**: Skia backend is faster for complex scenes
5. **SSR Frameworks**: For Next.js, use dynamic imports with `ssr: false`
6. **Fonts**: Load fonts using `FontFace` API or system fonts
7. **CORS**: Handle CORS for images from URLs

```js
// Load custom font in Node.js
const font = new FontFace('MyFont', 'url(path/to/font.woff2)');
await font.load();
document.fonts.add(font);
```
