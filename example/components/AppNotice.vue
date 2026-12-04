<script setup lang="ts">
import { computed } from 'vue'

const props = withDefaults(defineProps<{
  tone?: 'info' | 'success' | 'warning' | 'error'
  embedded?: boolean
  fullWidth?: boolean
  prominent?: boolean
  group?: string
}>(), { tone: 'info' })
const urgent = computed(() => props.tone === 'error')
</script>

<template>
  <div class="app-notice" :data-tone="tone" :data-embedded="embedded || undefined" :data-full-width="fullWidth || undefined" :data-prominent="prominent || undefined" :role="urgent ? 'alert' : 'status'" :aria-live="urgent ? 'assertive' : 'polite'" aria-atomic="true">
    <svg class="app-notice-icon" viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="1.6" aria-hidden="true">
      <circle cx="10" cy="10" r="8" />
      <path v-if="tone === 'success'" d="m6 10 2.5 2.5L14 7" />
      <path v-else-if="tone === 'error'" d="m7 7 6 6m0-6-6 6" />
      <path v-else-if="tone === 'warning'" d="M10 5.5v6m0 2v1" />
      <path v-else d="M10 9v5m0-9v1" />
    </svg>
    <div class="app-notice-body">
      <div class="app-notice-content"><slot /></div>
      <div v-if="$slots.actions" class="app-notice-actions"><slot name="actions" /></div>
    </div>
  </div>
</template>
