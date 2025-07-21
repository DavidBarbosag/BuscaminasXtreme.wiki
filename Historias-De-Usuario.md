# Historias de usuario

## Desactivación de minas

Como jugador,  
Quiero poder desactivar minas colocadas en el tablero,  
Para tener una oportunidad estratégica de avanzar sin perder.

Criterios de aceptación:  
* Si se desactiva una mina correctamente, se podrá pasar por encima de ella.
* Si la baldosa no es un amina se marca de todas maneras pero no suma al puntaje del jugador.
* Se puede quitar la marca.
---

## Visualización del mapa explorado

Como jugador,  
Quiero visualizar las celdas que ya no están ocultas y aquellas que están por explorar,  
Para planear mejor mis próximos movimientos.

Criterios de aceptación:  
* Las celdas exploradas deben mostrarse con un color o símbolo distinto.  
* Las celdas con minas desactivadas o colocadas deben estar claramente marcadas.  
* Las celdas no marcadas deben mantenerse ocultas.

---

## Visualización del número de minas adyacentes

Como jugador,  
Quiero ver cuántas minas hay alrededor de una celda al explorarla,  
Para tomar decisiones más informadas al moverme.

Criterios de aceptación:  
* Al explorar una celda sin mina, debe mostrarse el número de minas adyacentes.  
* Si no hay minas adyacentes, debe de saberse.  
* Esta información debe actualizarse dinámicamente para cada movimiento.

---

## Lógica de victoria o derrota

Como jugador,  
Quiero que el juego determine si gané o perdí según mis acciones,  
Para tener una resolución clara de cada partida.

Criterios de aceptación:  
* El juego termina cuando todas las minas están marcadas o todos los jugadores mueren.
* Debe mostrarse un mensaje claro de victoria o derrota.  
* El sistema debe bloquear más acciones al finalizar la partida.

--- 

## Ingreso al lobby del juego

Como jugador,  
Quiero ingresar a un lobby donde pueda encontrar partidas,  
Para unirme fácilmente a juegos multijugador disponibles.

Criterios de aceptación:  
* El jugador debe poder ingresar a un lobby desde el menú principal.  
* El lobby debe permitir unirse o crear una nueva.  
* El ingreso a las partidas es mediante un código único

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

## Movimiento en tiempo real

Como jugador,
Quiero que mis movimientos y acciones se vean reflejados en tiempo real para ser lo mas preciso y justo posible.

Criterios de aceptación:  
* Debe de existir algún mecanismo para poder sincronizar los movimientos
* El uso de Websockets es obligatorio para esta implementación

## Sistema de Puntuación

Como jugador,  
Quiero que mi puntuación se actualice cuando marco minas correctamente,  
Para poder competir con otros jugadores.

Criterios de aceptación:
- El marcado correcto de una mina suma 1 punto al jugador
- El desmarcado de una mina resta 1 punto
- La puntuación se mantiene persistente durante toda la partida
- La puntuación se muestra en el tablero de líderes


## Cambio de Modo de Juego

Como jugador,  
Quiero poder cambiar entre modo normal y modo táctico,  
Para colocar minas cuando esté en modo táctico.

Criterios de aceptación:
- El modo normal ('N') solo permite marcar
- El modo táctico ('T') permite colocar minas
- El cambio debe reflejarse inmediatamente
- Debe haber un indicador visual del modo actual


## Colocación Estratégica de Minas

Como jugador,  
Quiero poder colocar minas en posiciones específicas,  
Para crear estrategias defensivas/ofensivas.

Criterios de aceptación:
- Las minas solo pueden colocarse en celdas adyacentes
- No se pueden colocar minas donde ya hay elementos
- Cada mina colocada reduce el contador de minas disponibles
- Debe haber feedback visual al colocar minas

## Cambio de Modo Normal/Táctico

Como jugador,  
Quiero poder cambiar entre modo normal y táctico con la tecla P,  
Para alternar entre moverse y colocar minas estratégicamente.

Criterios de aceptación:
- La tecla P debe alternar entre modos 'N' (normal) y 'T' (táctico)
- En modo normal solo se permite movimiento (WASD)
- En modo táctico solo se permite colocar minas (flechas)
- El cambio debe reflejarse inmediatamente

## Movimiento con WASD

Como jugador,
Quiero moverme por el tablero usando las teclas WASD,
Para navegar estratégicamente evitando minas.

Criterios de aceptación:
- W: mover arriba (↑)
- A: mover izquierda (←)
- S: mover abajo (↓)
- D: mover derecha (→)
- No debe moverse si hay colisión con otro jugador
- El movimiento debe ser en tiempo real

## Colocación de Minas con Flechas

Como jugador en modo táctico,
Quiero colocar minas usando las teclas de flecha,
Para crear campos minados estratégicos.

Criterios de aceptación:
- Flecha ↑: colocar mina arriba
- Flecha ←: colocar mina izquierda
- Flecha ↓: colocar mina abajo
- Flecha →: colocar mina derecha
- Solo funciona en modo táctico ('T')
- Debe consumir una mina del inventario

## Marcado de Elementos con Flechas

Como jugador,
Quiero marcar/minar celdas adyacentes con teclas de flecha+Shift,
Para señalar peligros o colocar trampas.

Criterios de aceptación:
- Flecha ↑: marcar/desmarcar arriba
- Flecha ←: marcar/desmarcar izquierda
- Flecha ↓: marcar/desmarcar abajo
- Flecha →: marcar/desmarcar derecha
- Alterna entre estados marcado/desmarcado
- Suma/resta puntos al marcar minas correctamente

## Cambio de modos mediante la tecla p

Como jugador,
Quiero cambiar de modo (táctico o normal),
Para poder acceder a los diferentes controles del juego.

Criterios de aceptación:
- con solo la tecla p cambia entre modos
- El modo normal solo puede marcar baldosas
- el modo táctico solo puede poner minas

