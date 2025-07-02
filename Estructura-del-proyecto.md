# Estructura del proyecto

Este proyecto está desarrollado con una arquitectura basada en microservicios para lograr escalabilidad, mantenibilidad y alta disponibilidad.

## Microservicios principales

### gameService
Encargado de la lógica central del juego:
- Generación del tablero y colocación de minas.
- Gestión de turnos, movimientos, acciones de los jugadores.
- Actualización del estado del juego y sincronización.
- Persistencia de estados de partida.

### roomService
Responsable de la creación y gestión de salas:
- Manejo de salas privadas y públicas.
- Asignación de jugadores a salas.
- Configuración del modo de juego (torneo o battle royale).
- Control de inicio de partida desde una sala.


###  gatewayService
Actúa como punto de entrada al sistema:
- Rutea peticiones a los microservicios correspondientes.
- Maneja políticas de seguridad y control de acceso.
- Facilita el balanceo de carga y la escalabilidad del sistema.

### authService
- Encargado de la generación y validación de códigos de acceso a salas:
- No requiere registro ni inicio de sesión tradicionales.
- El sistema genera un código único de sala que los jugadores deben usar para ingresar.
- Gestiona la validez, unicidad y expiración de los códigos.



## Diagrama de componentes

![ComponentDiagramImage](https://github.com/user-attachments/assets/fe9cb7af-9f3f-41d2-beb2-00346cc59542)

## Relación entre microservicios

- El `client` (frontend) se comunica exclusivamente con el `gatewayService`.
- El `gatewayService` valida las peticiones y las redirige.
- El `roomService` coordina la creación y asignación de jugadores a partidas.
- El `gameService` se activa cuando una partida está lista y se encarga de ejecutar la lógica.

Esta división permite que cada componente pueda escalarse o modificarse de manera independiente según la carga o evolución del proyecto.
