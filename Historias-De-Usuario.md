# Historias de usuario

## Desactivación de minas

Como jugador,  
Quiero poder desactivar minas colocadas en el tablero,  
Para tener una oportunidad estratégica de avanzar sin perder.

Criterios de aceptación:  
* El jugador debe tener un número limitado de intentos de desactivación.  
* Si se desactiva una mina correctamente, esta desaparece del tablero.  
* Si se falla, el jugador recibe una penalización (como perder un turno o puntos).

---

## Visualización del mapa explorado

Como jugador,  
Quiero visualizar las celdas que ya he explorado y aquellas que están por explorar,  
Para planear mejor mis próximos movimientos.

Criterios de aceptación:  
* Las celdas exploradas deben mostrarse con un color o símbolo distinto.  
* Las celdas con minas desactivadas o colocadas deben estar claramente marcadas.  
* Las celdas no exploradas deben mantenerse ocultas.

---

## Reconexión a partida en curso

Como jugador,  
Quiero poder reconectarme si me desconecto durante una partida,  
Para no perder mi progreso y seguir compitiendo.

Criterios de aceptación:  
* El sistema debe mantener el estado del juego en el servidor.  
* El jugador debe volver a su posición actual al reconectarse.  
* No debe haber penalización por desconexión si es breve.

---

## Persistencia del estado de juego

Como desarrollador,  
Quiero que el estado del juego se guarde automáticamente,  
Para que las partidas puedan continuar tras fallos o interrupciones.

Criterios de aceptación:  
* El tablero debe guardarse en una base de datos (como MongoDB).  
* El estado del juego debe actualizarse cada vez que hay un cambio relevante.  
* El sistema debe poder recuperar una partida desde su última versión guardada.

---

## Visualización del número de minas adyacentes

Como jugador,  
Quiero ver cuántas minas hay alrededor de una celda al explorarla,  
Para tomar decisiones más informadas al moverme.

Criterios de aceptación:  
* Al explorar una celda sin mina, debe mostrarse el número de minas adyacentes.  
* Si no hay minas adyacentes, debe revelarse automáticamente la zona segura.  
* Esta información debe actualizarse dinámicamente para cada movimiento.

---

## Lógica de victoria o derrota

Como jugador,  
Quiero que el juego determine si gané o perdí según mis acciones,  
Para tener una resolución clara de cada partida.

Criterios de aceptación:  
* El juego termina si un jugador llega al objetivo o pisa una mina.  
* Debe mostrarse un mensaje claro de victoria o derrota.  
* El sistema debe bloquear más acciones al finalizar la partida.

--- 

## Ingreso al lobby del juego

Como jugador,  
Quiero ingresar a un lobby donde pueda esperar y encontrar partidas,  
Para unirme fácilmente a juegos multijugador disponibles.

Criterios de aceptación:  
* El jugador debe poder ingresar a un lobby desde el menú principal.  
* El lobby debe mostrar partidas disponibles y permitir unirse o crear una nueva.  
* El sistema debe actualizar en tiempo real la lista de jugadores conectados y partidas activas.

---

## Alta disponibilidad del sistema

Como administrador,  
Quiero que el sistema tenga alta disponibilidad mediante balanceo de carga,  
Para garantizar que el juego esté siempre accesible, incluso con muchos usuarios.

Criterios de aceptación:  
* Debe existir un balanceador de carga que distribuya las solicitudes entre los servicios.  
* Si un servicio falla, otro debe tomar su lugar sin afectar la experiencia del usuario.  
* El sistema debe permitir escalar horizontalmente los microservicios.

---

## Control de sesiones

Como desarrollador,  
Quiero manejar correctamente las sesiones de los jugadores,  
Para evitar duplicaciones, interferencias o accesos no autorizados.

Criterios de aceptación:  
* Cada jugador debe tener una sesión única con un identificador.  
* Al cerrar la pestaña o aplicación, la sesión debe caducar o pausarse.  
* Las sesiones deben validarse en cada acción crítica (movimiento, colocación de minas, etc.).
