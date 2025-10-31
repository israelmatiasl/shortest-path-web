<template>
  <div class="app">
    <h1>Calculador de Ruta Más Corta (Lima)</h1>
    <InputForm />
  </div>
</template>

<script setup>
import InputForm from './components/InputForm.vue'
</script>

<style>
body {
  font-family: system-ui, sans-serif;
  background: #f5f6fa;
  margin: 0;
  padding: 0;
}
.app {
  max-width: 900px;
  margin: auto;
  padding: 2rem;
}
</style>