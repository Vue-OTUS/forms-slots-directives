<template>
  <header>
    <slot name="header">
      <h1>My page</h1>
    </slot>
  </header>
  <main>
    <slot></slot>
  </main>
  <footer>
    <slot name="footer"></slot>
  </footer>
</template>

<script setup lang="ts"></script>
