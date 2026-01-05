<script setup>
import { ref, computed, watch } from "vue";
import RoomConfig from "./components/RoomConfig.vue";
import TileConfig from "./components/TileConfig.vue";
import LayoutVisualizer from "./components/LayoutVisualizer.vue";

// State
const roomWidth = ref(300);
const roomLength = ref(400);
const tileWidth = ref(60);
const tileLength = ref(60);
const gap = ref(2); // mm
const pattern = ref("straight");
const staggerOffset = ref(0.5); // 50% shift

// Shape State
const shapeType = ref("rectangle"); // 'rectangle', 'l-shape', 'custom'
const lMainWidth = ref(300);
const lMainLength = ref(200);
const lStemWidth = ref(150);
const lStemLength = ref(200);
const lPosition = ref("bottom-left");

const customPoints = ref([]); // For 'custom' mode
const isDrawing = ref(false);

// Compute Points
// We need to allow mutation if editing, but computed is read-only.
// If user edits a point, we MUST switch to 'custom' mode if not already,
// and populate customPoints with the current computed value.
const currentComputedPoints = computed(() => {
  if (shapeType.value === "rectangle") {
    return [
      { x: 0, y: 0 },
      { x: roomWidth.value, y: 0 },
      { x: roomWidth.value, y: roomLength.value },
      { x: 0, y: roomLength.value },
    ];
  } else if (shapeType.value === "l-shape") {
    const w1 = lMainWidth.value;
    const h1 = lMainLength.value;
    const w2 = lStemWidth.value;
    const h2 = lStemLength.value;

    if (lPosition.value === "bottom-left") {
      return [
        { x: 0, y: 0 },
        { x: w1, y: 0 },
        { x: w1, y: h1 },
        { x: w2, y: h1 },
        { x: w2, y: h1 + h2 },
        { x: 0, y: h1 + h2 },
      ];
    } else if (lPosition.value === "bottom-right") {
      return [
        { x: 0, y: 0 },
        { x: w1, y: 0 },
        { x: w1, y: h1 + h2 },
        { x: w1 - w2, y: h1 + h2 },
        { x: w1 - w2, y: h1 },
        { x: 0, y: h1 },
      ];
    } else {
      return [
        { x: 0, y: 0 },
        { x: w1, y: 0 },
        { x: w1, y: h1 },
        { x: w2, y: h1 },
        { x: w2, y: h1 + h2 },
        { x: 0, y: h1 + h2 },
      ];
    }
  } else if (shapeType.value === "custom") {
    if (customPoints.value.length < 3 && !isDrawing.value) {
      return [
        { x: 0, y: 0 },
        { x: 300, y: 0 },
        { x: 300, y: 300 },
        { x: 0, y: 300 },
      ];
    }
    return customPoints.value;
  }
  return [];
});

const roomShapePoints = computed(() => {
  return currentComputedPoints.value;
});

// drawing logic
const handleEnableDrawing = () => {
  customPoints.value = [];
  isDrawing.value = true;
};

const handleAddPoint = (point) => {
  if (!isDrawing.value) return;

  // Check if closing loop
  if (customPoints.value.length >= 3) {
    const start = customPoints.value[0];
    if (Math.abs(point.x - start.x) < 1 && Math.abs(point.y - start.y) < 1) {
      isDrawing.value = false;
      return;
    }
  }

  customPoints.value.push(point);
};

const handleUndoPoint = () => {
  if (customPoints.value.length > 0) {
    customPoints.value.pop();
  }
};

const handleFinishDrawing = () => {
  if (customPoints.value.length > 2) {
    isDrawing.value = false;
  } else {
    isDrawing.value = false;
    customPoints.value = [];
  }
};

const handleUpdatePoint = ({ index, x, y }) => {
  // If not custom, convert to custom first
  if (shapeType.value !== "custom") {
    // Deep copy current points
    customPoints.value = JSON.parse(
      JSON.stringify(currentComputedPoints.value)
    );
    shapeType.value = "custom";

    // Wait? draggingPointIndex refers to the index in the array passed to Visualizer.
    // If we switch to custom, Visualizer gets new array.
    // But the index should be preserved if point order is same.
  }

  // Now update customPoints
  if (customPoints.value[index]) {
    customPoints.value[index] = { x, y };
  }
};

// Reset drawing if shape type changes manually (via selector)
watch(shapeType, (newVal, oldVal) => {
  if (newVal === "custom" && oldVal !== "custom") {
    // If switched TO custom manually, maybe preserve the shape?
    // For now, if user selects "Custom" from dropdown, we assume they want to Draw or Edit.
    // If we auto-switched due to drag, customPoints is ALREADY populated.
    if (customPoints.value.length === 0) {
      // Maybe populate with previous shape?
      // Ideally yes, but let's stick to "Draw" button logic for manual switch
    }
  } else if (newVal !== "custom") {
    isDrawing.value = false;
    customPoints.value = [];
  }
});
</script>

<template>
  <div class="app-container">
    <header class="app-header">
      <h1>Tile Layout Planner</h1>
    </header>
    <main class="main-content">
      <div class="controls-panel">
        <RoomConfig
          v-model:width="roomWidth"
          v-model:length="roomLength"
          v-model:shapeType="shapeType"
          v-model:lMainWidth="lMainWidth"
          v-model:lMainLength="lMainLength"
          v-model:lStemWidth="lStemWidth"
          v-model:lStemLength="lStemLength"
          v-model:lPosition="lPosition"
          :isDrawing="isDrawing"
          @enableDrawing="handleEnableDrawing"
          @undoPoint="handleUndoPoint"
          @finishDrawing="handleFinishDrawing"
        />
        <hr class="divider" />
        <TileConfig
          v-model:tileWidth="tileWidth"
          v-model:tileLength="tileLength"
          v-model:gap="gap"
          v-model:pattern="pattern"
          v-model:staggerOffset="staggerOffset"
        />

        <div class="info-box">
          <h4>Instructions</h4>
          <p v-if="!isDrawing">
            Adjust dimensions to fit your room. <strong>Drag corners</strong> to
            reshape. Use the offset sliders or "Auto Center" in the preview to
            optimize your cuts.
          </p>
          <p v-else class="drawing-hint">
            <strong>Drawing Mode:</strong> Click to add points. Lines will snap
            to orthogonal axes. Click on the start point to close the room.
          </p>
        </div>
      </div>

      <div class="visualization-panel">
        <LayoutVisualizer
          :room-width="roomWidth"
          :room-length="roomLength"
          :tile-width="tileWidth"
          :tile-length="tileLength"
          :gap="gap"
          :room-shape-points="roomShapePoints"
          :is-drawing="isDrawing"
          :pattern="pattern"
          :stagger-offset="staggerOffset"
          @addPoint="handleAddPoint"
          @updatePoint="handleUpdatePoint"
        />
      </div>
    </main>
  </div>
</template>

<style scoped>
.app-container {
  max-width: 100%;
  height: 100vh;
  margin: 0 auto;
  padding: var(--spacing-md);
  display: flex;
  flex-direction: column;
  gap: var(--spacing-md);
  overflow: hidden;
}

.app-header {
  text-align: center;
  padding-bottom: var(--spacing-sm);
  border-bottom: 1px solid var(--border-color);
  flex-shrink: 0;
}

.main-content {
  display: grid;
  grid-template-columns: 350px 1fr;
  gap: var(--spacing-lg);
  align-items: stretch;
  overflow: hidden; /* Prevent main content from scrolling body */
  flex-grow: 1;
}

@media (max-width: 900px) {
  .main-content {
    grid-template-columns: 1fr;
    overflow-y: auto; /* Allow scroll on mobile */
  }
}

.controls-panel {
  background: var(--surface-color);
  padding: var(--spacing-md);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-md);
  border: 1px solid var(--border-color);
  display: flex;
  flex-direction: column;
  overflow-y: auto; /* Allow controls to scroll */
}

.divider {
  border: none;
  border-top: 1px solid var(--border-color);
  margin: var(--spacing-md) 0;
}

.visualization-panel {
  background: var(--surface-color);
  padding: var(--spacing-md);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-md);
  border: 1px solid var(--border-color);

  /* Fill available space */
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

/* Ensure visualizer child fills height */
.visualization-panel :deep(.visualizer-container) {
  height: 100%;
}

.visualization-panel :deep(.svg-wrapper) {
  flex-grow: 1;
  min-height: 0; /* Allow shrink */
  background: #f1f5f9;
}

.visualization-panel :deep(svg) {
  width: 100%;
  height: 100%;
}

.info-box {
  background: #eff6ff;
  padding: var(--spacing-sm);
  border-radius: var(--radius-sm);
  color: #1e3a8a;
  font-size: 0.9rem;
  margin-top: auto; /* Push to bottom of controls if space permits */
}

.info-box h4 {
  color: #1e40af;
  margin-bottom: 0.5rem;
}

.drawing-hint {
  margin-top: 0.5rem;
  color: #c2410c;
}
</style>
