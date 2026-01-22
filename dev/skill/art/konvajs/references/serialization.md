# Serialization Reference

## Basic Serialization

### Save to JSON

```js
// Save entire stage
const json = stage.toJSON();
console.log(json);

// Save to localStorage
localStorage.setItem('myStage', json);

// Save to file (Node.js)
const fs = require('fs');
fs.writeFileSync('stage.json', stage.toJSON());
```

### Load from JSON

```js
// Load from localStorage
const json = localStorage.getItem('myStage');
const stage = Konva.Node.create(json, 'container');

// Load from file (Node.js)
const fs = require('fs');
const json = fs.readFileSync('stage.json', 'utf8');
const stage = Konva.Node.create(json);
```

## Custom Serialization

### Manual State Management

For complex applications, manual state management is often better than using `toJSON()`:

```js
// Save state
const state = {
  shapes: layer.getChildren().map(function (node) {
    return {
      type: node.className,
      x: node.x(),
      y: node.y(),
      width: node.width(),
      height: node.height(),
      fill: node.fill(),
      rotation: node.rotation(),
      // other properties...
    };
  }),
};

// Load state
function loadState(state) {
  layer.destroyChildren();
  
  state.shapes.forEach(function (shapeData) {
    let shape;
    
    if (shapeData.type === 'Rect') {
      shape = new Konva.Rect(shapeData);
    } else if (shapeData.type === 'Circle') {
      shape = new Konva.Circle(shapeData);
    } else if (shapeData.type === 'Image') {
      // For images, you need to reload the image
      const imageObj = new Image();
      imageObj.onload = function () {
        const image = new Konva.Image({
          ...shapeData,
          image: imageObj,
        });
        layer.add(image);
      };
      imageObj.src = shapeData.imageSrc;
      return; // Skip adding here, will be added in onload
    }
    
    if (shape) {
      layer.add(shape);
    }
  });
  
  layer.batchDraw();
}
```

### Selective Properties

Only save critical state, not visual properties:

```js
const state = {
  // Critical application state
  entities: [
    { id: 'player', x: 100, y: 100, health: 100 },
    { id: 'enemy', x: 300, y: 200, type: 'goblin' },
  ],
  // UI state
  view: {
    zoom: 1.5,
    offset: { x: 50, y: 50 },
  },
};
```

## Undo/Redo Implementation

### Basic Undo/Redo

```js
class HistoryManager {
  constructor() {
    this.history = [];
    this.currentStep = -1;
  }
  
  save(state) {
    // Remove any future history if we're not at the end
    this.history = this.history.slice(0, this.currentStep + 1);
    
    // Add new state
    this.history.push(JSON.stringify(state));
    this.currentStep++;
    
    // Limit history size
    if (this.history.length > 50) {
      this.history.shift();
      this.currentStep--;
    }
  }
  
  undo() {
    if (this.currentStep > 0) {
      this.currentStep--;
      return JSON.parse(this.history[this.currentStep]);
    }
    return null;
  }
  
  redo() {
    if (this.currentStep < this.history.length - 1) {
      this.currentStep++;
      return JSON.parse(this.history[this.currentStep]);
    }
    return null;
  }
  
  canUndo() {
    return this.currentStep > 0;
  }
  
  canRedo() {
    return this.currentStep < this.history.length - 1;
  }
}
```

### Using with Konva

```js
const history = new HistoryManager();

// Save state before making changes
function saveState() {
  const state = getApplicationState();
  history.save(state);
}

function getApplicationState() {
  return {
    shapes: layer.getChildren().map(node => ({
      type: node.className,
      id: node.id(),
      x: node.x(),
      y: node.y(),
      width: node.width(),
      height: node.height(),
      fill: node.fill(),
      rotation: node.rotation(),
      // other properties
    })),
  };
}

// Listen for changes
shape.on('dragend', function () {
  saveState();
});

shape.on('transformend', function () {
  saveState();
});

// Add new shape
function addShape(shape) {
  layer.add(shape);
  saveState();
}

// Delete shape
function deleteShape(shape) {
  shape.destroy();
  layer.batchDraw();
  saveState();
}

// Undo
document.getElementById('undoBtn').addEventListener('click', function () {
  const state = history.undo();
  if (state) {
    loadState(state);
  }
});

// Redo
document.getElementById('redoBtn').addEventListener('click', function () {
  const state = history.redo();
  if (state) {
    loadState(state);
  }
});
```

## Save/Load with Images

```js
// Custom image loader
async function saveWithImages() {
  const state = {
    images: [],
  };
  
  // Collect image data
  const imageNodes = layer.find('Image');
  
  for (let i = 0; i < imageNodes.length; i++) {
    const node = imageNodes[i];
    const image = node.image();
    
    // Convert to data URL
    const dataURL = await imageToDataURL(image);
    
    state.images.push({
      id: node.id(),
      x: node.x(),
      y: node.y(),
      width: node.width(),
      height: node.height(),
      imageData: dataURL,  // Base64 data
    });
  }
  
  return JSON.stringify(state);
}

function imageToDataURL(image) {
  return new Promise(function (resolve) {
    const canvas = document.createElement('canvas');
    canvas.width = image.width;
    canvas.height = image.height;
    const ctx = canvas.getContext('2d');
    ctx.drawImage(image, 0, 0);
    resolve(canvas.toDataURL('image/png'));
  });
}

// Load images
function loadFromJSON(json) {
  const state = JSON.parse(json);
  
  state.images.forEach(function (imageData) {
    const img = new Image();
    img.onload = function () {
      const image = new Konva.Image({
        id: imageData.id,
        x: imageData.x,
        y: imageData.y,
        width: imageData.width,
        height: imageData.height,
        image: img,
      });
      layer.add(image);
      layer.batchDraw();
    };
    img.src = imageData.imageData;
  });
}
```

## Partial Updates

For better performance, update only changed properties:

```js
class StateManager {
  constructor() {
    this.state = {};
    this.originalState = {};
  }
  
  init(shapes) {
    shapes.forEach(shape => {
      const id = shape.id() || shape._id;
      this.state[id] = {
        x: shape.x(),
        y: shape.y(),
        width: shape.width(),
        height: shape.height(),
        fill: shape.fill(),
      };
      this.originalState[id] = { ...this.state[id] };
    });
  }
  
  getChanges() {
    const changes = {};
    
    for (const id in this.state) {
      const current = this.state[id];
      const original = this.originalState[id];
      
      for (const prop in current) {
        if (current[prop] !== original[prop]) {
          if (!changes[id]) {
            changes[id] = { id };
          }
          changes[id][prop] = current[prop];
        }
      }
    }
    
    return changes;
  }
  
  applyChanges(changes) {
    changes.forEach(change => {
      const shape = layer.findOne('#' + change.id);
      if (shape) {
        Object.keys(change).forEach(prop => {
          if (prop !== 'id' && change[prop] !== undefined) {
            if (prop === 'x') shape.x(change[prop]);
            else if (prop === 'y') shape.y(change[prop]);
            else if (prop === 'width') shape.width(change[prop]);
            else if (prop === 'height') shape.height(change[prop]);
            else if (prop === 'fill') shape.fill(change[prop]);
          }
        });
      }
    });
    
    layer.batchDraw();
  }
}
```

## Export to Image

```js
// Export stage as image
function exportAsImage() {
  const dataURL = stage.toDataURL({
    pixelRatio: 2,  // Higher resolution
    mimeType: 'image/png',
    quality: 1,
  });
  
  // Download
  const link = document.createElement('a');
  link.download = 'canvas-export.png';
  link.href = dataURL;
  document.body.appendChild(link);
  link.click();
  document.body.removeChild(link);
}

// Export specific layer
function exportLayerAsImage(layer) {
  const dataURL = layer.toDataURL({
    x: 0,
    y: 0,
    width: layer.getStage().width(),
    height: layer.getStage().height(),
    pixelRatio: 2,
    mimeType: 'image/png',
  });
  
  // Download
  const link = document.createElement('a');
  link.download = 'layer-export.png';
  link.href = dataURL;
  document.body.appendChild(link);
  link.click();
  document.body.removeChild(link);
}

// Export node as image
function exportNodeAsImage(node) {
  const dataURL = node.toDataURL({
    pixelRatio: 3,  // High resolution for detail
    mimeType: 'image/png',
  });
  
  // Download
  const link = document.createElement('a');
  link.download = 'shape-export.png';
  link.href = dataURL;
  document.body.appendChild(link);
  link.click();
  document.body.removeChild(link);
}
```

## Best Practices

1. **Separate State from View**: Keep your application state in plain JavaScript objects, not in Konva nodes.

2. **Use IDs**: Always assign unique IDs to shapes for reliable serialization.

3. **Handle Images Carefully**: Images cannot be serialized directly. Store image sources and reload them.

4. **Limit History Size**: Don't keep unlimited undo history.

5. **Use Batch Updates**: When loading state, use batch operations for better performance.

6. **Validate State**: Validate loaded state before applying it.

7. **Handle Events Separately**: Event listeners don't serialize. Reattach them after loading.
