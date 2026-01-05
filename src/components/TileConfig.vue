<script setup>
defineProps({
  tileWidth: Number,
  tileLength: Number,
  gap: Number,
  pattern: String, // 'straight', 'stagger'
  staggerOffset: Number, // 0 to 1 (e.g. 0.5)
});

const emit = defineEmits([
  "update:tileWidth",
  "update:tileLength",
  "update:gap",
  "update:pattern",
  "update:staggerOffset",
]);
</script>

<template>
  <div class="config-section">
    <h3>Tile Configuration</h3>
    <div class="input-group">
      <label>Tile Width (cm)</label>
      <input
        type="number"
        :value="tileWidth"
        @input="emit('update:tileWidth', Number($event.target.value))"
        min="1"
      />
    </div>
    <div class="input-group">
      <label>Tile Length (cm)</label>
      <input
        type="number"
        :value="tileLength"
        @input="emit('update:tileLength', Number($event.target.value))"
        min="1"
      />
    </div>
    <div class="input-group">
      <label>Grout Spacing (mm)</label>
      <input
        type="number"
        :value="gap"
        @input="emit('update:gap', Number($event.target.value))"
        min="0"
        step="0.5"
      />
    </div>

    <div class="input-group">
      <label>Laying Pattern</label>
      <select
        :value="pattern"
        @change="emit('update:pattern', $event.target.value)"
      >
        <option value="straight">Straight / Grid</option>
        <option value="stagger">Stagger (Brick)</option>
      </select>
    </div>

    <div v-if="pattern === 'stagger'" class="input-group">
      <label>Stagger Offset (%)</label>
      <div class="range-row">
        <input
          type="range"
          :value="staggerOffset * 100"
          @input="
            emit('update:staggerOffset', Number($event.target.value) / 100)
          "
          min="0"
          max="100"
          step="10"
        />
        <span>{{ Math.round(staggerOffset * 100) }}%</span>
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

.input-group {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

input[type="number"],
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

.range-row {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}
.range-row input {
  flex-grow: 1;
}
</style>
