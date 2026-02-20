<template>
  <div>
    <h3>Listado de Alumnos</h3>
    <table class="table table-striped">
      <thead>
        <tr>
          <th>Nombre</th>
          <th>Asignatura</th>
          <th>Nota 1</th>
          <th>Nota 2</th>
          <th>Promedio</th>
          <th>Acciones</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(alumno, index) in alumnos" :key="index">
          <td>{{ alumno.nombre }}</td>
          <td>{{ alumno.asignatura }}</td>
          <td>{{ alumno.nota1 }}</td>
          <td>{{ alumno.nota2 }}</td>
          <td>{{ ((alumno.nota1 + alumno.nota2) / 2).toFixed(2) }}</td>
          <td>
            <button class="btn btn-warning btn-sm me-2"
              @click="$emit('editaRegistro', alumno)">
              Editar
            </button>
            <button class="btn btn-danger btn-sm"
              @click="$emit('eliminaRegistro', index)">
              Eliminar
            </button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup>
defineProps({
  alumnos: {
    type: Array,
    required: true
  }
})
defineEmits(['editaRegistro', 'eliminaRegistro'])
</script>