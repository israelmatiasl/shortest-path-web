<template>
  <div class="card result-card">
    <div class="card-body">
      <h5 class="card-title">Resultado</h5>

      <ul class="list-group list-group-flush">
        <li class="list-group-item"><strong>Desde:</strong> {{ result.fromDepot }}</li>
        <li class="list-group-item"><strong>Hasta:</strong> {{ result.to }}</li>
        <li class="list-group-item"><strong>Ruta:</strong> {{ result.path.join(' → ') }}</li>
        <li class="list-group-item"><strong>Distancia total:</strong> {{ result.distance }} km</li>
      </ul>
    </div>
  </div>
</template>

<script setup>
const props = defineProps({
  result: Object
})
</script>

<style scoped>
.result-card { margin-top: 1rem; border-left: 4px solid #2ecc71; }
</style>