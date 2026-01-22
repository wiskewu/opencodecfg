# Framework Integration

## React - react-konva

### Installation

```bash
npm install konva react-konva
```

### Basic Setup

```jsx
import React from 'react';
import { Stage, Layer, Circle, Rect } from 'react-konva';

const App = () => {
  return (
    <Stage width={500} height={500}>
      <Layer>
        <Circle
          x={250}
          y={250}
          radius={70}
          fill="red"
          stroke="black"
          strokeWidth={4}
        />
        <Rect
          x={100}
          y={100}
          width={100}
          height={100}
          fill="blue"
        />
      </Layer>
    </Stage>
  );
};

export default App;
```

### State Management

```jsx
import React, { useState } from 'react';
import { Stage, Layer, Circle } from 'react-konva';

const App = () => {
  const [position, setPosition] = useState({ x: 250, y: 250 });
  
  return (
    <Stage
      width={500}
      height={500}
      onMouseMove={(e) => {
        const stage = e.target.getStage();
        const pointerPosition = stage.getPointerPosition();
        setPosition(pointerPosition);
      }}
    >
      <Layer>
        <Circle
          x={position.x}
          y={position.y}
          radius={50}
          fill="red"
          draggable
        />
      </Layer>
    </Stage>
  );
};
```

### Ref Handling

```jsx
import React, { useRef } from 'react';
import { Stage, Layer, Circle } from 'react-konva';

const App = () => {
  const circleRef = useRef(null);
  
  const handleClick = () => {
    // Access the Konva node
    circleRef.current.fill('blue');
    circleRef.current.moveToTop();
  };
  
  return (
    <Stage width={500} height={500}>
      <Layer>
        <Circle
          ref={circleRef}
          x={250}
          y={250}
          radius={70}
          fill="red"
          onClick={handleClick}
        />
      </Layer>
    </Stage>
  );
};
```

### Drag and Drop

```jsx
import React, { useState } from 'react';
import { Stage, Layer, Circle } from 'react-konva';

const App = () => {
  const [position, setPosition] = useState({ x: 250, y: 250 });
  
  return (
    <Stage width={500} height={500}>
      <Layer>
        <Circle
          x={position.x}
          y={position.y}
          radius={70}
          fill="red"
          draggable
          onDragEnd={(e) => {
            setPosition({
              x: e.target.x(),
              y: e.target.y(),
            });
          }}
        />
      </Layer>
    </Stage>
  );
};
```

### Transformers

```jsx
import React, { useState, useRef } from 'react';
import { Stage, Layer, Rect, Transformer } from 'react-konva';

const App = () => {
  const [selectedId, setSelectedId] = useState(null);
  const transformerRef = useRef();
  const rectRef = useRef();
  
  React.useEffect(() => {
    if (selectedId && transformerRef.current) {
      const node = rectRef.current;
      transformerRef.current.nodes([node]);
      transformerRef.current.getLayer().batchDraw();
    }
  }, [selectedId]);
  
  return (
    <Stage
      width={500}
      height={500}
      onMouseDown={(e) => {
        if (e.target === e.target.getStage()) {
          setSelectedId(null);
          transformerRef.current.nodes([]);
        } else {
          const clickedOn = e.target;
          if (clickedOn.attrs.id) {
            setSelectedId(clickedOn.attrs.id);
          }
        }
      }}
    >
      <Layer>
        <Rect
          ref={rectRef}
          id="rect1"
          x={100}
          y={100}
          width={100}
          height={100}
          fill="red"
          draggable
        />
        <Transformer ref={transformerRef} />
      </Layer>
    </Stage>
  );
};
```

### Images

```jsx
import React, { useState } from 'react';
import { Stage, Layer, Image } from 'react-konva';
import useImage from 'use-image';

const URLImage = ({ src, ...props }) => {
  const [image] = useImage(src);
  
  return (
    <Image
      image={image}
      {...props}
    />
  );
};

const App = () => {
  return (
    <Stage width={500} height={500}>
      <Layer>
        <URLImage
          src="https://example.com/image.jpg"
          x={50}
          y={50}
          draggable
        />
      </Layer>
    </Stage>
  );
};
```

## Vue - vue-konva

### Installation

```bash
npm install konva vue-konva
```

### Setup

```js
// main.js
import Vue from 'vue';
import VueKonva from 'vue-konva';

Vue.use(VueKonva);
```

### Basic Usage

```vue
<template>
  <v-stage :config="stageConfig">
    <v-layer>
      <v-circle :config="circleConfig" />
    </v-layer>
  </v-stage>
</template>

<script>
export default {
  data() {
    return {
      stageConfig: {
        width: 500,
        height: 500,
      },
      circleConfig: {
        x: 250,
        y: 250,
        radius: 70,
        fill: 'red',
        draggable: true,
      },
    };
  },
};
</script>
```

### Reactive Props

```vue
<template>
  <v-stage :config="stageConfig">
    <v-layer>
      <v-circle
        :config="circleConfig"
        @click="handleClick"
        @dragend="handleDragEnd"
      />
    </v-layer>
  </v-stage>
</template>

<script>
export default {
  data() {
    return {
      stageConfig: {
        width: 500,
        height: 500,
      },
      circleConfig: {
        x: 250,
        y: 250,
        radius: 70,
        fill: 'red',
      },
    };
  },
  methods: {
    handleClick() {
      this.circleConfig.fill('blue');
    },
    handleDragEnd(e) {
      this.circleConfig.x = e.target.x();
      this.circleConfig.y = e.target.y();
    },
  },
};
</script>
```

### Computed Props

```vue
<template>
  <v-stage :config="stageConfig">
    <v-layer>
      <v-circle :config="circleConfig" />
    </v-layer>
  </v-stage>
</template>

<script>
export default {
  data() {
    return {
      width: 500,
      height: 500,
      position: { x: 250, y: 250 },
    };
  },
  computed: {
    stageConfig() {
      return {
        width: this.width,
        height: this.height,
      };
    },
    circleConfig() {
      return {
        x: this.position.x,
        y: this.position.y,
        radius: 70,
        fill: 'red',
        draggable: true,
      };
    },
  },
};
</script>
```

## Angular - ng2-konva

### Installation

```bash
npm install konva ng2-konva
```

### Setup

```typescript
// app.module.ts
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { KonvaModule } from 'ng2-konva';
import { AppComponent } from './app.component';

@NgModule({
  declarations: [AppComponent],
  imports: [BrowserModule, KonvaModule],
  bootstrap: [AppComponent],
})
export class AppModule {}
```

### Basic Usage

```typescript
// app.component.ts
import { Component } from '@angular/core';
import Konva from 'konva';

@Component({
  selector: 'app-root',
  template: `
    <div id="container"></div>
    <button (click)="changeColor()">Change Color</button>
  `,
})
export class AppComponent {
  stage: any;
  layer: any;
  circle: any;
  
  ngAfterViewInit() {
    this.stage = new Konva.Stage({
      container: 'container',
      width: 500,
      height: 500,
    });
    
    this.layer = new Konva.Layer();
    this.stage.add(this.layer);
    
    this.circle = new Konva.Circle({
      x: 250,
      y: 250,
      radius: 70,
      fill: 'red',
      draggable: true,
    });
    
    this.layer.add(this.circle);
  }
  
  changeColor() {
    this.circle.fill('blue');
    this.layer.batchDraw();
  }
}
```

### Angular Component Wrapper

```typescript
// konva.component.ts
import { Component, Input, ElementRef, AfterViewInit, OnDestroy } from '@angular/core';
import Konva from 'konva';

@Component({
  selector: 'konva-stage',
  template: '<div [id]="containerId"></div>',
})
export class KonvaStageComponent implements AfterViewInit, OnDestroy {
  @Input() width: number = 500;
  @Input() height: number = 500;
  @Input() containerId: string = 'konva-container';
  
  stage: any;
  layer: any;
  
  ngAfterViewInit() {
    this.stage = new Konva.Stage({
      container: this.containerId,
      width: this.width,
      height: this.height,
    });
    
    this.layer = new Konva.Layer();
    this.stage.add(this.layer);
  }
  
  ngOnDestroy() {
    this.stage.destroy();
  }
  
  getStage() {
    return this.stage;
  }
  
  getLayer() {
    return this.layer;
  }
}
```

## Svelte - svelte-konva

### Installation

```bash
npm install konva svelte-konva
```

### Usage

```svelte
<script>
  import { Stage, Layer, Circle } from 'svelte-konva';
  
  let x = 250;
  let y = 250;
  
  function handleDragEnd(e) {
    x = e.detail.target.x();
    y = e.detail.target.y();
  }
</script>

<Stage config={{ width: 500, height: 500 }}>
  <Layer>
    <Circle
      config={{
        x,
        y,
        radius: 70,
        fill: 'red',
        draggable: true,
      }}
      on:dragend={handleDragEnd}
    />
  </Layer>
</Stage>
```

## Framework Comparison

| Feature | React | Vue | Angular | Svelte |
|---------|-------|-----|---------|--------|
| npm package | react-konva | vue-konva | ng2-konva | svelte-konva |
| State sync | React state | Vue reactivity | Manual | Svelte stores |
| Performance | Good | Good | Good | Excellent |
| Learning curve | Low | Low | Medium | Low |
| Component model | JSX | Templates | Templates | JSX-like |
| Event handling | React events | Vue events | Angular events | Custom events |
| Lifecycle | useEffect | onMounted | ngAfterViewInit | onMount |
| Ref access | useRef | ref | ElementRef | bind:this |

## Best Practices

### Performance Tips

```jsx
// React: Memoize components
import { memo } from 'react';

const CircleShape = memo(({ x, y, color }) => (
  <Circle x={x} y={y} radius={50} fill={color} />
));

// Vue: Use computed for complex props
computed: {
  circleConfig() {
    return {
      x: this.x,
      y: this.y,
      radius: this.calculateRadius(),
      fill: this.color,
    };
  }
}

// Angular: Use OnPush change detection
@Component({
  changeDetection: ChangeDetectionStrategy.OnPush,
})
```

### Event Delegation

```jsx
// React: Attach to layer instead of individual shapes
<Layer onClick={handleLayerClick}>
  <Circle />
  <Rect />
</Layer>

// Vue: Same approach
<v-layer @click="handleLayerClick">
  <v-circle />
  <v-rect />
</v-layer>
```

### Avoid Memory Leaks

```jsx
// React: Clean up in useEffect
useEffect(() => {
  const anim = new Konva.Animation(...);
  anim.start();
  
  return () => {
    anim.stop();
  };
}, []);

// Vue: Clean up in onUnmounted
mounted() {
  this.anim = new Konva.Animation(...);
  this.anim.start();
},
beforeUnmount() {
  this.anim.stop();
}
```
