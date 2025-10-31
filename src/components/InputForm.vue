<template>
  <div class="card">
    <div class="card-body">
      <h2 class="card-title">Datos de entrada</h2>

      <div class="mb-3">
        <label class="form-label">Ubicación del accidente</label>
        <select class="form-select" v-model="accidentLocation">
          <option v-for="d in districts" :key="d">{{ d }}</option>
        </select>
      </div>

      <div class="mb-3">
        <label class="form-label">Bases de grúa (depots)</label>
        <div class="input-group">
          <select class="form-select" v-model="selectedDepot">
            <option v-for="d in districts" :key="d">{{ d }}</option>
          </select>
          <button class="btn btn-outline-primary" @click="addDepot" type="button">Agregar</button>
        </div>

        <ul class="list-group list-group-flush mt-2">
          <li class="list-group-item d-flex justify-content-between align-items-center" v-for="(d, i) in depots" :key="i">
            {{ d }}
            <button class="btn btn-sm btn-danger" @click="depots.splice(i, 1)">Eliminar</button>
          </li>
        </ul>
      </div>

      <GraphEditor :districts="districts" v-model="graph" />

      <div class="mt-4">
        <button class="btn btn-primary" @click="calculate">Calcular Ruta</button>
      </div>

      <div class="mt-3">
        <ResultView v-if="result" :result="result" />
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import GraphEditor from './GraphEditor.vue'
import ResultView from './ResultView.vue'

const districts = ['Miraflores', 'San Isidro', 'Barranco', 'Lince', 'Surco', 'Ate']
const accidentLocation = ref('San Isidro')
const depots = ref([])
const selectedDepot = ref(districts[0])
const graph = ref({
  Miraflores: { 'San Isidro': 7, Barranco: 3 },
  'San Isidro': { Miraflores: 7, Lince: 4 },
  Barranco: { Miraflores: 3, Surco: 5 },
  Lince: { 'San Isidro': 4, Surco: 6 },
  Surco: { Barranco: 5, Lince: 6, Ate: 10 },
  Ate: { Surco: 10 }
})
const result = ref(null)

function addDepot() {
  if (!depots.value.includes(selectedDepot.value)) {
    depots.value.push(selectedDepot.value)
  }
}

async function calculate() {
  const payload = {
    accidentLocation: accidentLocation.value,
    depots: depots.value,
    graph: graph.value
  }

  try {
    const res = await fetch('http://localhost:8080/shortest-path', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(payload)
    })

    if (!res.ok) throw new Error(await res.text())
    result.value = await res.json()
  } catch (err) {
    alert(err.message)
  }
}
</script>

<style scoped>
/* Mantengo pequeños ajustes locales en caso de necesitar separaciones extras */
.card { border-radius: 10px; }
</style>