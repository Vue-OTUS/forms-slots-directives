<template>
  <div
    style="border: 3px solid transparent; padding: 1rem"
    :style="{ 'border-color': currentColor }"
  >
    <slot :currentColor="currentColor"></slot>
  </div>
</template>

<script setup>
const colors = ['red', 'green', 'blue']

const currentColor = colors[Math.round(Math.random() * 1000) % colors.length]
</script>
