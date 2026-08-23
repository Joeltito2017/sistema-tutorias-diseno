# Sistema de Gestión de Tutorías

Proyecto académico desarrollado para la asignatura Diseño de Software de la Universidad Espíritu Santo.

## Propósito del proyecto

Diseñar el modelo inicial de un Sistema de Gestión de Tutorías aplicando orientación a objetos, principios SOLID, alta cohesión, bajo acoplamiento, modelado UML, Java, Maven y control de versiones con Git/GitHub.

## Descripción del problema

El sistema permite gestionar tutorías académicas entre estudiantes y docentes.

Los estudiantes pueden solicitar tutorías y los docentes pueden publicar horarios disponibles. El sistema registra las reservas y permite confirmar, cancelar o reprogramar una tutoría.

La lógica del sistema debe impedir que un horario sea reservado más de una vez y debe mantenerse separada de las tecnologías específicas de persistencia y notificación.

## Reglas de negocio

- Un horario disponible solo puede reservarse una vez.
- Una reserva debe relacionar un estudiante con un horario publicado por un docente.
- Una reserva puede encontrarse pendiente, confirmada, cancelada o reprogramada.
- Una reserva cancelada no puede confirmarse nuevamente.
- Al cancelar una reserva, el horario debe volver a estar disponible.
- Los eventos importantes de una reserva deben comunicarse al estudiante.
- La lógica del dominio no debe depender directamente de una base de datos específica.
- La lógica de reservas no debe depender directamente de una tecnología concreta de notificación.

## Clases principales y responsabilidades

### Usuario

Clase abstracta que contiene la información común de las personas que utilizan el sistema, como identificador, nombre y correo electrónico.

### Estudiante

Representa al usuario que solicita una tutoría y participa en una reserva.

### Docente

Representa al usuario que publica y administra sus horarios disponibles para tutorías.

### HorarioDisponible

Representa un periodo de tiempo publicado por un docente. Controla si el horario se encuentra disponible, reservado o liberado.

### Reserva

Representa una tutoría solicitada por un estudiante. Mantiene la relación entre el estudiante y el horario, además de controlar el estado de la reserva.

### EstadoReserva

Enumeración que representa los estados permitidos de una reserva:

- PENDIENTE
- CONFIRMADA
- CANCELADA
- REPROGRAMADA

### ServicioReservas

Coordina los casos de uso relacionados con la creación, confirmación, cancelación y reprogramación de reservas. Utiliza abstracciones para acceder a la persistencia y enviar notificaciones.

### ReservaRepository

Interfaz que define las operaciones necesarias para almacenar, buscar y consultar reservas, sin depender de una tecnología específica.

### Notificador

Interfaz que define la operación necesaria para comunicar eventos relevantes a los usuarios.

## Decisiones de diseño

### Encapsulación

Los atributos de las clases se mantienen privados. Las reglas del dominio se protegen mediante métodos específicos.

Por ejemplo, HorarioDisponible utiliza los métodos reservar() y liberar() en lugar de permitir que cualquier componente modifique directamente su disponibilidad.

Reserva utiliza los métodos confirmar(), cancelar() y reprogramar() para controlar las transiciones válidas de su estado.

### Herencia

Estudiante y Docente heredan de Usuario porque ambos representan tipos especializados de usuario y comparten información común.

La herencia se utiliza para representar una relación válida de tipo "es un":

- Un Estudiante es un Usuario.
- Un Docente es un Usuario.

### Composición y asociaciones

Reserva se relaciona con Estudiante y HorarioDisponible para representar el encuentro académico.

Se utiliza esta relación en lugar de hacer que Reserva herede de Estudiante o de HorarioDisponible, porque una reserva no es un tipo de estudiante ni un tipo de horario.

## Cohesión y acoplamiento

El diseño mantiene una alta cohesión porque cada clase posee una responsabilidad específica:

- Reserva controla el ciclo de vida de una tutoría.
- HorarioDisponible controla la disponibilidad.
- ServicioReservas coordina las reglas del caso de uso.
- ReservaRepository gestiona la abstracción de persistencia.
- Notificador gestiona la abstracción de comunicación.

El acoplamiento se reduce porque ServicioReservas depende de las interfaces ReservaRepository y Notificador, y no de implementaciones concretas.

Si se cambia el almacenamiento en memoria por una base de datos, la lógica de reservas no deberá modificarse. De igual manera, el correo electrónico podrá sustituirse por otro mecanismo de notificación sin alterar el dominio.

## Principios SOLID aplicados

### SRP: Principio de Responsabilidad Única

Cada clase posee una responsabilidad claramente delimitada.

Reserva administra su estado, HorarioDisponible controla la disponibilidad, ReservaRepository abstrae la persistencia y Notificador se ocupa de la comunicación.

Esta separación evita que una sola clase concentre reglas de negocio, almacenamiento y envío de mensajes, lo que facilita el mantenimiento y las pruebas.

### DIP: Principio de Inversión de Dependencias

ServicioReservas depende de las abstracciones ReservaRepository y Notificador.

De esta manera, la lógica principal no depende directamente de una base de datos ni de un servicio de correo electrónico. Esto permite sustituir las implementaciones sin modificar el servicio.

### OCP: Principio Abierto/Cerrado

El sistema permite incorporar nuevas implementaciones de Notificador o ReservaRepository sin modificar ServicioReservas.

Por ejemplo, será posible agregar una notificación por consola, correo electrónico o mensajería implementando la interfaz Notificador.

## Diagrama UML

La definición inicial del modelo se encuentra en el archivo:

`UML.txt`

El diagrama UML definitivo se incorporará en la carpeta `docs` y se mantendrá coherente con las clases e interfaces implementadas en Java.

## Tecnologías utilizadas

- Java
- Maven
- PlantUML
- Git
- GitHub
- IntelliJ IDEA

## Estructura prevista del proyecto

```text
sistema-tutorias-diseno/
├── README.md
├── pom.xml
├── docs/
│   ├── modelo-clases.puml
│   └── modelo-clases.png
└── src/
    ├── main/
    │   └── java/
    │       └── edu/uees/tutorias/
    │           ├── domain/
    │           ├── service/
    │           ├── repository/
    │           ├── notification/
    │           └── exception/
    └── test/
        └── java/
            └── edu/uees/tutorias/
