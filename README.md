
---TOMANDO NOTA---

Leccion aplicada en la actividad:

-Se aplica Emit en FormularioAlumno (es decir, emite RegistrarDato), lo que hace que el Padre lo agregue en su lista de alumnos.

-Se aplica Emit editaRegistro, y el padre guarda el registro del alumno (alumnoEditar), y al formulario lo pasa como prop.

-Cuando el formulario detecta que se está editando, emite actualizaDato.

-Entonces el padre hace el reemplazo, actualiza el registro en listaAlumnos, y limpia alumnoEditar.

-También el componente TablaAlumnos emite eliminaRegistro, y hace que el padre borre al alumno y sus datos.
