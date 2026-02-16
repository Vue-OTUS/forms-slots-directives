<script setup>
const [text, textModifiers] = defineModel()
const count = defineModel('count')

function clear() {
  text.value = ''
  count.value++
}
</script>

<template>
  <div>
    <label>
      Enter:
      <input v-model="text" />
    </label>
    <button @click="clear()">X</button>
    <pre>length = {{ text.length }}, xCount = {{ count }}</pre>
  </div>
</template>

<style scoped>
input {
  font-size: 2rem;
  padding: 1rem;
  border: 2px solid yellow;
  border-radius: 10px;
}

button {
  background-color: yellow;
  font-size: 2rem;
  padding: 1rem;
}
</style>
