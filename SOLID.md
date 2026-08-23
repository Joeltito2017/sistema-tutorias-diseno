# Principios SOLID

## SRP - Single Responsibility Principle

Cada clase posee una única responsabilidad.

Ejemplos:

- Estudiante: solicitar tutorías.
- Docente: administrar horarios.
- Reserva: gestionar reservas.
- Notificador: enviar notificaciones.

Esta separación facilita el mantenimiento y evita que una clase tenga demasiadas funciones.

---

## DIP - Dependency Inversion Principle

ServicioReservas depende de abstracciones y no de implementaciones concretas.

Por ejemplo:

ServicioReservas utiliza la interfaz Notificador en lugar de depender directamente de un sistema de correo electrónico.

Esto permite cambiar la tecnología de notificación sin modificar la lógica del negocio.
