<template>
  <div class="container my-4">
    <h2 class="mb-4" style="color: rgb(47, 27, 119); text-align: center;">🛸 Intergalactics Pet Finder 🛸</h2>

    <div>
        <img src="@/assets/nutria.jpg" alt="Alien mascota" class="img-fluid rounded" style="max-width: 300px; margin-left: 40%;" />
    </div>
    <!-- Formulario de Registro -->
    <form @submit.prevent="guardarMascota" class="mb-4">
      <div class="mb-3">
        <label class="form-label">Nombre de la criatura</label>
        <input type="text" class="form-control"
               v-model.trim="form.nombre" />
      </div>

      <div class="mb-3">
        <label class="form-label">Edad (años luz)</label>
        <input type="number" class="form-control"
               v-model.number="form.edad" />
      </div>

      <div class="mb-3">
        <label class="form-label">Planeta de origen</label>
        <select class="form-select" v-model="form.planeta">
          <option disabled value="">Seleccione...</option>
          <option>Neptuno</option>
          <option>Viltrum</option>
          <option>Kepler-22b</option>
        </select>
      </div>

      <div class="mb-3">
        <label class="form-label">Dieta</label>
        <div class="form-check">
          <input class="form-check-input" type="radio" value="Herbívoro"
                 v-model="form.dieta" />
          <label class="form-check-label">Herbívoro</label>
        </div>
        <div class="form-check">
          <input class="form-check-input" type="radio" value="Carnívoro"
                 v-model="form.dieta" />
          <label class="form-check-label">Carnívoro</label>
        </div>
        <div class="form-check">
          <input class="form-check-input" type="radio" value="Consume Energía"
                 v-model="form.dieta" />
          <label class="form-check-label">Consume Energía</label>
        </div>
      </div>

      <div class="mb-3 form-check">
        <input class="form-check-input" type="checkbox"
               v-model="form.amigable" />
        <label class="form-check-label">¿Es amigable con humanos?</label>
      </div>

      <div class="mb-3">
        <label class="form-label">Habilidades especiales</label>
        <textarea class="form-control" rows="3"
                  v-model="form.habilidades"></textarea>
      </div>

      <button type="submit" class="btn btn-success me-2"
              :disabled="!form.nombre">
        {{ editando !== null ? 'Guardar cambios' : 'Registrar' }}
      </button>
      <button type="button" class="btn btn-secondary"
              @click="cancelarEdicion" v-if="editando !== null">
        Cancelar
      </button>
    </form>

    <!-- Tabla de Mascotas -->
    <div v-if="mascotas.length > 0">
      <table class="table table-bordered">
        <thead class="table-dark">
          <tr>
            <th>Nombre</th>
            <th>Edad</th>
            <th>Planeta</th>
            <th>Dieta</th>
            <th>Amigable</th>
            <th>Habilidades</th>
            <th>Acciones</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(m, index) in mascotas" :key="index"
              :class="{'table-warning': !m.amigable}">
            <td>{{ m.nombre }}</td>
            <td>{{ m.edad }}</td>
            <td>
              <span class="badge"
                    :class="badgePlaneta(m.planeta)">
                {{ m.planeta }}
              </span>
            </td>
            <td>{{ m.dieta }}</td>
            <td>{{ m.amigable ? 'Sí' : 'No' }}</td>
            <td>{{ m.habilidades }}</td>
            <td>
              <button class="btn btn-sm btn-primary me-2"
                      @click="editarMascota(index)">Editar</button>
              <button class="btn btn-sm btn-danger"
                      @click="eliminarMascota(index)">Eliminar</button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
    <div v-else class="alert alert-info">
      🌟 Todos los alienígenas han sido adoptados 🌟
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const form = ref({
  nombre: '',
  edad: null,
  planeta: '',
  dieta: '',
  amigable: false,
  habilidades: ''
})

const mascotas = ref([])
const editando = ref(null)

function guardarMascota() {
  if (editando.value !== null) {
    mascotas.value[editando.value] = { ...form.value }
    editando.value = null
  } else {
    mascotas.value.push({ ...form.value })
  }
  resetForm()
}

function editarMascota(index) {
  form.value = { ...mascotas.value[index] }
  editando.value = index
}

function eliminarMascota(index) {
  if (confirm('¿Seguro que quieres eliminar esta mascota?')) {
    mascotas.value.splice(index, 1)
    cancelarEdicion()
  }
}

function cancelarEdicion() {
  editando.value = null
  resetForm()
}

function resetForm() {
  form.value = {
    nombre: '',
    edad: null,
    planeta: '',
    dieta: '',
    amigable: false,
    habilidades: ''
  }
}

function badgePlaneta(planeta) {
  switch (planeta) {
    case 'Marte': return 'bg-danger'
    case 'Saturno': return 'bg-warning text-dark'
    case 'Kepler-22b': return 'bg-info text-dark'
    default: return 'bg-secondary'
  }
}
</script>