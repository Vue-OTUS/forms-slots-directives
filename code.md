# Формы, слоты, директивы

## v-model на html тегах

Документация: https://vuejs.org/guide/components/v-model

### Классический пример input=text

```vue
<template>
  <h1>v-model</h1>
  <pre>text={{ text }}</pre>
  <input v-model="text" />
</template>

<script setup>
import { ref } from 'vue'

const text = ref('')
</script>
```

### input=checkbox

#### Обычный

```vue
<template>
  <h1>v-model checkbox</h1>
  <div>
    <p>Check is {{ check }}</p>
    <label
      ><input
        type="checkbox"
        v-model="check"
      />
      check me</label
    >
  </div>
</template>

<script setup>
import { ref } from 'vue'
const check = ref(false)
</script>
```

#### с value

```vue
<script setup>
import { ref } from 'vue'

const check = ref([])
</script>

<template>
  <h1>v-model checkbox</h1>

  <div>
    <p>Check is {{ check }}</p>
    <label
      ><input
        type="checkbox"
        value="first"
        v-model="check"
      />
      first</label
    >
    <label
      ><input
        type="checkbox"
        value="second"
        v-model="check"
      />
      second</label
    >
  </div>
</template>
```

#### true-value и false-value

```vue
<template>
  <h1>v-model checkbox</h1>
  <pre>first={{ first }}, second={{ second }}</pre>
  <div>
    <label
      ><input
        type="checkbox"
        true-value="enabled"
        false-value="disabled"
        v-model="first"
      />
      first</label
    >
    <label
      ><input
        type="checkbox"
        true-value="on"
        false-value="off"
        v-model="second"
      />
      second</label
    >
  </div>
</template>

<script setup>
import { ref } from 'vue'

const first = ref('enabled')
const second = ref('off')
</script>
```

### input=radio

```vue
<template>
  <h1>v-model radio</h1>
  <div>
    <p>Are you agree? {{ agree }}</p>
    <label
      ><input
        type="radio"
        value="yes"
        v-model="agree"
      />
      Yes</label
    >
    <label
      ><input
        type="radio"
        value="no"
        v-model="agree"
      />
      No</label
    >
  </div>
</template>

<script setup>
import { ref } from 'vue'

const agree = ref('no')
</script>
```

### select

```vue
<template>
  <h1>v-model select</h1>
  <div>Selected: {{ selected }}</div>

  <select v-model="selected">
    <option
      disabled
      value=""
    >
      Please select one
    </option>
    <option value="1">A</option>
    <option value="2">B</option>
    <option value="3">C</option>
  </select>
</template>

<script setup>
import { ref } from 'vue'

const selected = ref('')
</script>
```

### модификаторы: lazy, number, trim

```vue
<template>
  <h1>v-model модификаторы: lazy, number, trim</h1>
  <pre>text=|{{ text }}|, type={{ typeof text }}</pre>
  <input v-model="text" />
</template>

<script setup>
import { ref } from 'vue'

const text = ref('')
</script>
```

## v-model на собственных компонентах

Наш кастомный компонент:

```vue
<script setup>
import { ref } from 'vue'

const text = ref('')
const count = '0'
</script>

<template>
  <div>
    <label>
      <slot>Enter: </slot>
      <input v-model="text" />
    </label>
    <button>X</button>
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
```

## Слоты

Документация: https://vuejs.org/guide/components/slots.html

Компонент со слотами

```vue
<template>
  <div
    style="border: 3px solid transparent; padding: 1rem"
    :style="{ 'border-color': currentColor }"
  >
    <slot></slot>
  </div>
</template>

<script setup>
const colors = ['red', 'green', 'blue']

const currentColor = colors[Math.round(Math.random() * 1000) % colors.length]
</script>
```

## Пользовательские директивы

Документация: https://vuejs.org/guide/reusability/custom-directives.html

В main.js файле:

```js
app.directive('red', (el, bindings, vnode, prevVNode) => {
  console.log(`el`, el)
  console.log(`bindings`, bindings)
  console.log(`vnode`, vnode)
  console.log(`prevVNode`, prevVNode)
})
```
