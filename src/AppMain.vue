<template>
  <h1
    @click="change"
    v-css:[target].lazy="color"
  >
    Используем директивы
  </h1>

  <FancyBlock
    v-for="value in [1, 2, 3]"
    :key="value"
  >
    <template #default="{ currentColor }">
      <pre>text {{ value }}={{ text }}</pre>
      <MyInput
        v-model.trim.qwe.uppercase="text"
        v-model:count="clearCount"
      >
        asdf sdfghdf sadgf as
      </MyInput>

      <button
        :style="{ backgroundColor: currentColor }"
        style="color: white"
      >
        Clear
      </button>
    </template>
  </FancyBlock>
</template>

<script setup>
import { ref } from 'vue'
import MyInput from './MyInput.vue'
import FancyBlock from './FancyBlock.vue'

const text = ref('init')
const clearCount = ref(4)

const color = ref('green')
const target = ref('color')

function change() {
  color.value = 'yellow'
  target.value = 'backgroundColor'
}
</script>
