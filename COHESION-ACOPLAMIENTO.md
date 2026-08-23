# Cohesión y Acoplamiento

## Cohesión

El diseño busca mantener una alta cohesión asignando una responsabilidad clara a cada clase.

Ejemplos:

- Estudiante: solicitar tutorías.
- Docente: administrar horarios.
- Reserva: registrar y controlar una tutoría.
- HorarioDisponible: gestionar disponibilidad.
- ServicioReservas: aplicar reglas de negocio.

Cada clase realiza tareas relacionadas con su propia responsabilidad.

---

## Acoplamiento

El diseño busca reducir el acoplamiento utilizando abstracciones.

ServicioReservas depende de Notificador y ReservaRepository, evitando depender directamente de tecnologías específicas.

Si en el futuro se cambia la base de datos o el mecanismo de notificación, la lógica principal de reservas no necesitará modificaciones importantes.

Esto facilita el mantenimiento y la evolución del sistema.
