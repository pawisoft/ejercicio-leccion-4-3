<template>
  <div class="container mt-4">
    <div class="row">
      <!-- Formulario Estudiantes-->
      <div class="col-md-4">
        <FormularioAlumno
          :alumno="alumnoEditar"
          @registraDato="agregarAlumno"
          @actualizaDato="actualizarAlumno"
        />
      </div>

      <!-- Tabla Estudiantes -->
      <div class="col-md-8">
        <TablaAlumnos
          :alumnos="listaAlumnos"
          @editaRegistro="seleccionarAlumno"
          @eliminaRegistro="eliminarAlumno"
        />
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import FormularioAlumno from './components/FormularioAlumno.vue'
import TablaAlumnos from './components/TablaAlumnos.vue'

const listaAlumnos = ref([])
const alumnoEditar = ref(null)

function agregarAlumno(nuevo) {
  listaAlumnos.value.push(nuevo)
}

function seleccionarAlumno(alumno) {
  alumnoEditar.value = { ...alumno }
}

function actualizarAlumno(actualizado) {
  const index = listaAlumnos.value.findIndex(a => a.nombre === alumnoEditar.value.nombre)
  if (index !== -1) {
    listaAlumnos.value[index] = actualizado
  }
  alumnoEditar.value = null
}

function eliminarAlumno(index) {
  listaAlumnos.value.splice(index, 1)
}
</script>