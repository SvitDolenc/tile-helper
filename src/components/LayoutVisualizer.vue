<script setup>
import { computed, ref, watch, onMounted, onUnmounted } from "vue";

const props = defineProps({
  roomShapePoints: {
    type: Array,
    default: () => [],
  },
  roomWidth: Number,
  roomLength: Number,
  tileWidth: Number,
  tileLength: Number,
  gap: Number, // in mm
  isDrawing: Boolean,
  pattern: { type: String, default: "straight" },
  staggerOffset: { type: Number, default: 0.5 },
});

const emit = defineEmits(["addPoint", "updatePoint", "update:cursor"]);

const gapCm = computed(() => props.gap / 10);

// Offsets in cm
const offsetX = ref(0);
const offsetY = ref(0);

// Drawing / Editing State
const cursorSvgPoint = ref({ x: 0, y: 0 });
const snappedPoint = ref(null);
const draggingPointIndex = ref(null);

// Compute Bounding Box
const boundingBox = computed(() => {
  if (!props.roomShapePoints || props.roomShapePoints.length === 0) {
    return {
      x: 0,
      y: 0,
      width: props.roomWidth,
      height: props.roomLength,
      maxX: props.roomWidth,
      maxY: props.roomLength,
    };
  }

  let minX = Infinity,
    minY = Infinity,
    maxX = -Infinity,
    maxY = -Infinity;
  props.roomShapePoints.forEach((p) => {
    if (p.x < minX) minX = p.x;
    if (p.y < minY) minY = p.y;
    if (p.x > maxX) maxX = p.x;
    if (p.y > maxY) maxY = p.y;
  });

  return {
    x: minX,
    y: minY,
    width: maxX - minX,
    height: maxY - minY,
    maxX,
    maxY,
  };
});

const polygonPointsString = computed(() => {
  if (!props.roomShapePoints || props.roomShapePoints.length === 0) return null;
  return props.roomShapePoints.map((p) => `${p.x},${p.y}`).join(" ");
});

// Dimensions Labels
const wallDimensions = computed(() => {
  if (!props.roomShapePoints || props.roomShapePoints.length < 2) return [];

  const dims = [];
  const pts = props.roomShapePoints;

  const isClosed = !props.isDrawing && pts.length > 2;
  const count = pts.length + (isClosed ? 1 : 0);

  for (let i = 0; i < count - 1; i++) {
    const p1 = pts[i];
    const p2 = pts[(i + 1) % pts.length];

    const dist = Math.sqrt(Math.pow(p2.x - p1.x, 2) + Math.pow(p2.y - p1.y, 2));
    if (dist < 1) continue;

    const mx = (p1.x + p2.x) / 2;
    const my = (p1.y + p2.y) / 2;

    dims.push({
      x: mx,
      y: my,
      text: Math.round(dist) + " cm",
    });
  }
  return dims;
});

// Drawing Helper
const drawingState = computed(() => {
  if (!props.isDrawing) return null;
  const points = props.roomShapePoints;
  const lastPoint = points.length > 0 ? points[points.length - 1] : null;

  if (!lastPoint) return { showPreview: false };

  const current = snappedPoint.value || cursorSvgPoint.value;

  const dx = current.x - lastPoint.x;
  const dy = current.y - lastPoint.y;
  const distinctLength = Math.sqrt(dx * dx + dy * dy);

  return {
    showPreview: true,
    x1: lastPoint.x,
    y1: lastPoint.y,
    x2: current.x,
    y2: current.y,
    length: Math.round(distinctLength),
  };
});

// Grid Logic
const centerGrid = () => {
  const bb = boundingBox.value;
  const tileW = props.tileWidth + gapCm.value;
  const tilesX = Math.floor(bb.width / tileW);
  const remX = bb.width - (tilesX * tileW - gapCm.value);
  offsetX.value = bb.x + remX / 2;

  const tileH = props.tileLength + gapCm.value;
  const tilesY = Math.floor(bb.height / tileH);
  const remY = bb.height - (tilesY * tileH - gapCm.value);
  offsetY.value = bb.y + remY / 2;
};

const tiles = computed(() => {
  if (props.roomShapePoints.length < 3 && !props.roomWidth) return [];

  const result = [];
  const tW = props.tileWidth;
  const tH = props.tileLength;
  const g = gapCm.value;
  const bb = boundingBox.value;
  if (bb.width <= 0) return [];

  const stepX = tW + g;
  const stepY = tH + g;

  // Stagger Stift
  const staggerX =
    props.pattern === "stagger" ? stepX * props.staggerOffset : 0;

  // We need to expand column range if staggering, because a shifted row might need an extra tile on the left/right.
  // Add 1 extra tile buffer to start/end cols.

  const startCol =
    Math.floor((bb.x - offsetX.value - tW - staggerX) / stepX) - 1;
  const endCol = Math.floor((bb.maxX - offsetX.value + staggerX) / stepX) + 1;
  const startRow = Math.floor((bb.y - offsetY.value - tH) / stepY);
  const endRow = Math.floor((bb.maxY - offsetY.value) / stepY) + 1;

  if ((endCol - startCol) * (endRow - startRow) > 5000) return [];

  for (let c = startCol; c <= endCol; c++) {
    for (let r = startRow; r <= endRow; r++) {
      let x = offsetX.value + c * stepX;
      const y = offsetY.value + r * stepY;

      // Apply Stagger
      if (props.pattern === "stagger" && Math.abs(r % 2) === 1) {
        x += staggerX;
      }

      const visibleX1 = Math.max(x, bb.x);
      const visibleX2 = Math.min(x + tW, bb.maxX);
      const visibleW = visibleX2 - visibleX1;

      const visibleY1 = Math.max(y, bb.y);
      const visibleY2 = Math.min(y + tH, bb.maxY);
      const visibleH = visibleY2 - visibleY1;

      if (visibleW > 0.1 && visibleH > 0.1) {
        result.push({
          x,
          y,
          width: tW,
          height: tH,
          id: `${c}-${r}`,
          visibleWidth: visibleW,
          visibleHeight: visibleH,
        });
      }
    }
  }
  return result;
});

const stats = computed(() => {
  const total = tiles.value.length;
  let minW = Infinity;
  let minH = Infinity;
  tiles.value.forEach((t) => {
    if (t.visibleWidth < minW) minW = t.visibleWidth;
    if (t.visibleHeight < minH) minH = t.visibleHeight;
  });
  return {
    totalTiles: total,
    minCutWidth: minW === Infinity ? 0 : minW.toFixed(1),
    minCutHeight: minH === Infinity ? 0 : minH.toFixed(1),
  };
});

// Interaction
const svgRef = ref(null);

const getSvgPoint = (clientX, clientY) => {
  if (!svgRef.value) return { x: 0, y: 0 };
  const pt = svgRef.value.createSVGPoint();
  pt.x = clientX;
  pt.y = clientY;
  return pt.matrixTransform(svgRef.value.getScreenCTM().inverse());
};

const handleMouseDown = (e, index) => {
  if (props.isDrawing) return;
  draggingPointIndex.value = index;
  e.stopPropagation();
};

const handleMouseUp = () => {
  draggingPointIndex.value = null;
};

const handleMouseMove = (e) => {
  const svgP = getSvgPoint(e.clientX, e.clientY);

  let rawX = Math.round(svgP.x / 5) * 5;
  let rawY = Math.round(svgP.y / 5) * 5;

  if (draggingPointIndex.value !== null) {
    emit("updatePoint", { index: draggingPointIndex.value, x: rawX, y: rawY });
    return;
  }

  if (props.isDrawing) {
    if (props.roomShapePoints.length > 0) {
      const last = props.roomShapePoints[props.roomShapePoints.length - 1];
      const dx = Math.abs(rawX - last.x);
      const dy = Math.abs(rawY - last.y);
      const snapThreshold = 20;
      if (dx < snapThreshold) rawX = last.x;
      else if (dy < snapThreshold) rawY = last.y;
    }
    if (props.roomShapePoints.length > 2) {
      const start = props.roomShapePoints[0];
      const dist = Math.sqrt(
        Math.pow(rawX - start.x, 2) + Math.pow(rawY - start.y, 2)
      );
      if (dist < 20) {
        rawX = start.x;
        rawY = start.y;
      }
    }
    cursorSvgPoint.value = { x: svgP.x, y: svgP.y };
    snappedPoint.value = { x: rawX, y: rawY };
  }
};

const handleClick = () => {
  if (props.isDrawing && snappedPoint.value) {
    emit("addPoint", snappedPoint.value);
  }
};

onMounted(() => {
  window.addEventListener("mouseup", handleMouseUp);
});
onUnmounted(() => {
  window.removeEventListener("mouseup", handleMouseUp);
});

const viewBox = computed(() => {
  const padding = 100;
  const bb = boundingBox.value;
  const x = bb.x - padding;
  const y = bb.y - padding;
  const w = bb.width + padding * 2;
  const h = bb.height + padding * 2;
  return `${x} ${y} ${w} ${h}`;
});

defineExpose({ centerGrid });
</script>

<template>
  <div class="visualizer-container">
    <div class="toolbar">
      <button @click="centerGrid" class="btn-primary">Auto Center Grid</button>

      <div class="range-controls">
        <label>Shift X: {{ offsetX.toFixed(1) }} cm</label>
        <input
          type="range"
          v-model.number="offsetX"
          :min="boundingBox.x - props.tileWidth"
          :max="boundingBox.maxX + props.tileWidth"
          step="0.5"
        />

        <label>Shift Y: {{ offsetY.toFixed(1) }} cm</label>
        <input
          type="range"
          v-model.number="offsetY"
          :min="boundingBox.y - props.tileLength"
          :max="boundingBox.maxY + props.tileLength"
          step="0.5"
        />
      </div>
    </div>

    <div class="stats-bar">
      <span
        >Tiles: <strong>{{ stats.totalTiles }}</strong></span
      >
      <span :class="{ warning: stats.minCutWidth < 5 }"
        >Min Cut W: <strong>{{ stats.minCutWidth }}</strong></span
      >
      <span :class="{ warning: stats.minCutHeight < 5 }"
        >Min Cut H: <strong>{{ stats.minCutHeight }}</strong></span
      >
    </div>

    <div class="svg-wrapper">
      <svg
        ref="svgRef"
        :viewBox="viewBox"
        preserveAspectRatio="xMidYMid meet"
        @click="handleClick"
        @mousemove="handleMouseMove"
        class="interactive-svg"
        :class="{
          'is-drawing': isDrawing,
          'is-dragging': draggingPointIndex !== null,
        }"
      >
        <defs>
          <clipPath id="roomClip">
            <polygon
              v-if="polygonPointsString && roomShapePoints.length > 2"
              :points="polygonPointsString"
            />
            <rect
              v-else-if="!isDrawing"
              :x="0"
              :y="0"
              :width="roomWidth"
              :height="roomLength"
            />
          </clipPath>

          <filter x="0" y="0" width="1" height="1" id="solid">
            <feFlood flood-color="white" result="bg" />
            <feMerge>
              <feMergeNode in="bg" />
              <feMergeNode in="SourceGraphic" />
            </feMerge>
          </filter>
        </defs>

        <!-- Background -->
        <polygon
          v-if="polygonPointsString && roomShapePoints.length > 2"
          :points="polygonPointsString"
          fill="#fff"
          stroke="none"
        />
        <rect
          v-else-if="!isDrawing"
          x="0"
          y="0"
          :width="roomWidth"
          :height="roomLength"
          fill="#fff"
          stroke="none"
        />

        <!-- Grid -->
        <g
          v-if="roomShapePoints.length > 2 || !isDrawing"
          clip-path="url(#roomClip)"
        >
          <rect
            v-for="tile in tiles"
            :key="tile.id"
            :x="tile.x"
            :y="tile.y"
            :width="tile.width"
            :height="tile.height"
            fill="#e2e8f0"
            stroke="#94a3b8"
            stroke-width="1"
            class="tile"
          />
        </g>

        <!-- Outline -->
        <polygon
          v-if="polygonPointsString && roomShapePoints.length > 2"
          :points="polygonPointsString"
          fill="none"
          stroke="#1e293b"
          stroke-width="2"
        />
        <rect
          v-else-if="!isDrawing"
          x="0"
          y="0"
          :width="roomWidth"
          :height="roomLength"
          fill="none"
          stroke="#1e293b"
          stroke-width="2"
        />

        <!-- Dimensions -->
        <g v-if="!isDrawing || roomShapePoints.length > 2">
          <text
            v-for="(d, i) in wallDimensions"
            :key="`dim-${i}`"
            :x="d.x"
            :y="d.y"
            text-anchor="middle"
            dominant-baseline="middle"
            font-size="12"
            fill="#0f172a"
            font-weight="bold"
            style="pointer-events: none; text-shadow: 0px 0px 3px white"
          >
            {{ d.text }}
          </text>
        </g>

        <!-- Draggable Handles -->
        <g v-if="!isDrawing">
          <circle
            v-for="(p, i) in roomShapePoints"
            :key="`v-${i}`"
            :cx="p.x"
            :cy="p.y"
            r="6"
            fill="#2563eb"
            stroke="#fff"
            stroke-width="2"
            class="vertex-handle"
            @mousedown="(e) => handleMouseDown(e, i)"
          />
        </g>

        <!-- Drawing Mode Overlay -->
        <g v-if="isDrawing">
          <circle
            v-for="(p, i) in roomShapePoints"
            :key="`p-${i}`"
            :cx="p.x"
            :cy="p.y"
            r="4"
            fill="#2563eb"
          />
          <polyline
            v-if="polygonPointsString"
            :points="polygonPointsString"
            fill="none"
            stroke="#2563eb"
            stroke-width="2"
          />
          <g v-if="drawingState && drawingState.showPreview">
            <line
              :x1="drawingState.x1"
              :y1="drawingState.y1"
              :x2="drawingState.x2"
              :y2="drawingState.y2"
              stroke="#ef4444"
              stroke-width="2"
              stroke-dasharray="5,5"
            />
            <text
              :x="(drawingState.x1 + drawingState.x2) / 2"
              :y="(drawingState.y1 + drawingState.y2) / 2 - 10"
              font-size="12"
              fill="#ef4444"
              font-weight="bold"
              text-anchor="middle"
              style="pointer-events: none"
            >
              {{ drawingState.length }} cm
            </text>
            <circle
              :cx="drawingState.x2"
              :cy="drawingState.y2"
              r="5"
              fill="none"
              stroke="#ef4444"
              stroke-width="2"
            />
          </g>
        </g>
      </svg>
    </div>
  </div>
</template>

<style scoped>
/* Previous styles + updates */
.visualizer-container {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-sm);
  width: 100%;
}
.toolbar {
  display: flex;
  flex-wrap: wrap;
  gap: var(--spacing-md);
  align-items: center;
  padding: var(--spacing-sm);
  background: var(--bg-color);
  border-radius: var(--radius-md);
}
.range-controls {
  display: flex;
  gap: var(--spacing-md);
  align-items: center;
}
.btn-primary {
  background: var(--primary-color);
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: var(--radius-sm);
}
.btn-primary:hover {
  background: var(--primary-hover);
}
.stats-bar {
  display: flex;
  gap: var(--spacing-lg);
  font-size: 0.9rem;
  padding: 0 var(--spacing-sm);
}
.warning {
  color: var(--danger-color);
  font-weight: bold;
}
.svg-wrapper {
  background: #f1f5f9;
  border-radius: var(--radius-md);
  overflow: hidden;
  min-height: 500px;
}
.interactive-svg {
  cursor: default;
}
.interactive-svg.is-drawing {
  cursor: crosshair;
}
.interactive-svg.is-dragging {
  cursor: move;
}
.vertex-handle {
  cursor: move;
  transition: r 0.1s ease;
}
.vertex-handle:hover {
  r: 8;
}
.tile:hover {
  fill: #cbd5e1;
}
</style>
