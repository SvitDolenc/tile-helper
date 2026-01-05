<script setup>
import { ref, watch } from "vue";

const props = defineProps({
  width: Number, // Rec: Width
  length: Number, // Rec: Length
  shapeType: String,
  lMainWidth: Number,
  lMainLength: Number,
  lStemWidth: Number,
  lStemLength: Number,
  lPosition: String, // 'top-left', 'top-right', 'bottom-left', 'bottom-right'

  // Drawing state
  isDrawing: Boolean, // If true, show drawing controls
});

const emit = defineEmits([
  "update:width",
  "update:length",
  "update:shapeType",
  "update:lMainWidth",
  "update:lMainLength",
  "update:lStemWidth",
  "update:lStemLength",
  "update:lPosition",
  "enableDrawing",
  "undoPoint",
  "finishDrawing",
]);

const shapeOptions = [
  { label: "Rectangle", value: "rectangle" },
  { label: "L-Shape", value: "l-shape" },
  { label: "Custom (Draw)", value: "custom" },
];

const positionOptions = [
  { label: "Top Left", value: "top-left" },
  { label: "Top Right", value: "top-right" },
  { label: "Bottom Left", value: "bottom-left" },
  { label: "Bottom Right", value: "bottom-right" },
];
</script>

<template>
  <div class="config-section">
    <h3>Room Configuration</h3>

    <div class="input-group">
      <label>Shape</label>
      <select
        :value="shapeType"
        @change="emit('update:shapeType', $event.target.value)"
      >
        <option v-for="opt in shapeOptions" :key="opt.value" :value="opt.value">
          {{ opt.label }}
        </option>
      </select>
    </div>

    <!-- Rectangle Inputs -->
    <div v-if="shapeType === 'rectangle'" class="sub-group">
      <div class="input-group">
        <label>Width (cm)</label>
        <input
          type="number"
          :value="width"
          @input="emit('update:width', Number($event.target.value))"
          min="100"
        />
      </div>
      <div class="input-group">
        <label>Length (cm)</label>
        <input
          type="number"
          :value="length"
          @input="emit('update:length', Number($event.target.value))"
          min="100"
        />
      </div>
    </div>

    <!-- L-Shape Inputs -->
    <div v-else-if="shapeType === 'l-shape'" class="sub-group">
      <p class="hint">Define the "Main" rectangle and the "Extension".</p>

      <h4>Main Section</h4>
      <div class="input-group">
        <label>Width (cm)</label>
        <input
          type="number"
          :value="lMainWidth"
          @input="emit('update:lMainWidth', Number($event.target.value))"
          min="100"
        />
      </div>
      <div class="input-group">
        <label>Length (cm)</label>
        <input
          type="number"
          :value="lMainLength"
          @input="emit('update:lMainLength', Number($event.target.value))"
          min="100"
        />
      </div>

      <h4>Extension (Stem)</h4>
      <div class="input-group">
        <label>Width (cm)</label>
        <input
          type="number"
          :value="lStemWidth"
          @input="emit('update:lStemWidth', Number($event.target.value))"
          min="50"
        />
      </div>
      <div class="input-group">
        <label>Length (cm)</label>
        <input
          type="number"
          :value="lStemLength"
          @input="emit('update:lStemLength', Number($event.target.value))"
          min="50"
        />
      </div>

      <div class="input-group">
        <label>Position of Extension</label>
        <select
          :value="lPosition"
          @change="emit('update:lPosition', $event.target.value)"
        >
          <option
            v-for="opt in positionOptions"
            :key="opt.value"
            :value="opt.value"
          >
            {{ opt.label }}
          </option>
        </select>
      </div>
    </div>

    <!-- Custom Inputs -->
    <div v-else-if="shapeType === 'custom'" class="sub-group">
      <div v-if="!isDrawing">
        <p class="hint">Draw a room by clicking corner points.</p>
        <button class="btn-primary" @click="emit('enableDrawing')">
          Start New Drawing
        </button>
      </div>
      <div v-else class="drawing-controls">
        <p class="hint">Click to add points. Snap to start to close.</p>
        <div class="btn-row">
          <button class="btn-secondary" @click="emit('undoPoint')">
            Undo Last
          </button>
          <button class="btn-secondary" @click="emit('finishDrawing')">
            Stop / Close
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.config-section {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-sm);
  margin-bottom: var(--spacing-md);
}

.sub-group {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-sm);
  padding-left: var(--spacing-xs);
  border-left: 2px solid var(--border-color);
  margin-top: var(--spacing-xs);
}

.input-group {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

input,
select {
  padding: 0.5rem;
  border: 1px solid var(--border-color);
  border-radius: var(--radius-sm);
  font-size: 1rem;
}

input:focus,
select:focus {
  outline: none;
  border-color: var(--primary-color);
  box-shadow: 0 0 0 2px rgba(37, 99, 235, 0.1);
}

h4 {
  font-size: 0.9rem;
  color: var(--text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin-top: var(--spacing-sm);
}

.hint {
  font-size: 0.85rem;
  color: var(--text-secondary);
}

.btn-primary {
  background: var(--primary-color);
  color: white;
  border: none;
  padding: 0.5rem;
  border-radius: var(--radius-sm);
}

.btn-secondary {
  background: white;
  border: 1px solid var(--border-color);
  padding: 0.5rem;
  border-radius: var(--radius-sm);
}

.btn-row {
  display: flex;
  gap: 0.5rem;
}

.drawing-controls {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}
</style>
