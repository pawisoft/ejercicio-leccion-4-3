<template>
  <div>
    <h3>{{ alumno ? 'Editar Alumno' : 'Registrar Alumno' }}</h3>
    <form @submit.prevent="procesarFormulario">
      <div class="mb-3">
        <label class="form-label">Nombre Completo</label>
        <input type="text" class="form-control" v-model="form.nombre" required>
      </div>

      <div class="mb-3">
        <label class="form-label">Asignatura</label>
        <select class="form-select" v-model="form.asignatura" required>
          <option disabled value="">Seleccione...</option>
          <option>Matemáticas</option>
          <option>Lenguaje</option>
          <option>Ciencias</option>
          <option>Historia</option>
        </select>
      </div>

      <div class="mb-3">
        <label class="form-label">Nota 1</label>
        <input type="number" class="form-control" v-model.number="form.nota1" min="1" max="7" required>
      </div>

      <div class="mb-3">
        <label class="form-label">Nota 2</label>
        <input type="number" class="form-control" v-model.number="form.nota2" min="1" max="7" required>
      </div>

      <button type="submit" class="btn btn-primary">
        {{ alumno ? 'Actualizar' : 'Registrar' }}
      </button>
    </form>
  </div>
</template>

<script setup>
import { reactive, watch } from 'vue'

const props = defineProps({
  alumno: {
    type: Object,
    default: null
  }
})

const emit = defineEmits(['registraDato', 'actualizaDato'])

const form = reactive({
  nombre: '',
  asignatura: '',
  nota1: null,
  nota2: null
})

// Si llega un alumno para editar, autocompleta el formulario
watch(() => props.alumno, (nuevo) => {
  if (nuevo) {
    Object.assign(form, nuevo)
  } else {
    form.nombre = ''
    form.asignatura = ''
    form.nota1 = null
    form.nota2 = null
  }
}, { immediate: true })

function procesarFormulario() {
  if (props.alumno) {
    emit('actualizaDato', { ...form })
  } else {
    emit('registraDato', { ...form })
  }
}
</script>