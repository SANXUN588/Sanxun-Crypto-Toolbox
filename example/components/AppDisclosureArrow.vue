<script setup lang="ts">
withDefaults(defineProps<{ expanded?: boolean | null; tone?: string; compact?: boolean; plain?: boolean }>(), { expanded: null })
</script>

<template>
  <span class="app-disclosure-arrow" :class="{ compact, plain }" :data-expanded="expanded ?? undefined" :style="tone ? { '--disclosure-tone': tone } : undefined" aria-hidden="true">
    <svg viewBox="0 0 24 24" fill="none" focusable="false"><path d="m6 9 6 6 6-6" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round" /></svg>
  </span>
</template>
