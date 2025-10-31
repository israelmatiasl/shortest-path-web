<template>
  <div class="graph">
    <h3>Red de distritos (Grafo)</h3>

    <div class="new-edge mb-3 row g-2 align-items-center">
      <div class="col-md-4">
        <select class="form-select" v-model="from">
          <option disabled value="">Desde</option>
          <option v-for="d in districts" :key="d">{{ d }}</option>
        </select>
      </div>

      <div class="col-md-4">
        <select class="form-select" v-model="to">
          <option disabled value="">Hasta</option>
          <option v-for="d in districts" :key="d">{{ d }}</option>
        </select>
      </div>

      <div class="col-md-2">
        <input class="form-control" type="number" v-model.number="distance" placeholder="Distancia (km)" />
      </div>

      <div class="col-md-2">
        <button class="btn btn-outline-success w-100" @click="addConnection">Agregar</button>
      </div>
    </div>

    <div class="edges">
      <div v-for="(neighbors, node) in modelValue" :key="node" class="mb-3">
        <div class="d-flex justify-content-between align-items-center">
          <button class="btn btn-link text-start p-0" type="button" data-bs-toggle="collapse" :data-bs-target="'#' + collapseId(node)" :aria-controls="collapseId(node)">
            <strong>{{ node }}</strong>
          </button>

          <div>
            <button class="btn btn-sm btn-outline-danger me-2" @click="deleteNode(node)" type="button">Eliminar nodo</button>
            <button class="btn btn-sm btn-outline-secondary" type="button" data-bs-toggle="collapse" :data-bs-target="'#' + collapseId(node)" aria-expanded="false" :aria-controls="collapseId(node)">Ver</button>
          </div>
        </div>

        <div :id="collapseId(node)" class="collapse mt-2">
          <ul class="list-group list-group-flush">
            <li class="list-group-item d-flex justify-content-between align-items-center" v-for="(dist, dest) in neighbors" :key="dest">
              <div>{{ dest }} → {{ dist }} km</div>
              <button class="btn btn-sm btn-outline-danger" @click="deleteEdge(node, dest)" type="button">Eliminar</button>
            </li>
          </ul>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const props = defineProps({
  districts: Array,
  modelValue: Object
})
const emit = defineEmits(['update:modelValue'])

const from = ref('')
const to = ref('')
const distance = ref(null)

function sanitizeId(node) {
  return String(node).replace(/\s+/g, '-').replace(/[^A-Za-z0-9-_]/g, '').toLowerCase()
}

function collapseId(node) {
  return 'collapse-' + sanitizeId(node)
}

function addConnection() {
  if (!from.value || !to.value || !distance.value) return

  const graph = { ...props.modelValue }

  if (!graph[from.value]) graph[from.value] = {}
  graph[from.value][to.value] = distance.value

  emit('update:modelValue', graph)

  from.value = ''
  to.value = ''
  distance.value = null
}

function deleteEdge(node, dest) {
  const graph = { ...props.modelValue }
  if (!graph[node] || graph[node][dest] === undefined) return

  delete graph[node][dest]

  if (Object.keys(graph[node]).length === 0) {
    delete graph[node]
  }

  emit('update:modelValue', graph)
}

function deleteNode(node) {
  const graph = { ...props.modelValue }
  if (!graph[node]) return

  delete graph[node]

  for (const n of Object.keys(graph)) {
    if (graph[n] && graph[n][node] !== undefined) {
      delete graph[n][node]
      if (Object.keys(graph[n]).length === 0) delete graph[n]
    }
  }

  emit('update:modelValue', graph)
}
</script>

<style scoped>
.graph { margin-top: 1rem; }
</style>