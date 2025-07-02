# Modos de Juego y Creación de Salas.

## Descripción general

El sistema permite a los jugadores crear salas de juego con distintos modos de competencia. Cada sala define el conjunto de jugadores, las reglas de juego y el tipo de enfrentamiento. Actualmente se soportan dos modos principales:

- **Modo Torneo**  
- **Modo Battle Royale**

---

## Creación de una sala

Un jugador puede crear una nueva sala desde el lobby principal. Al crear la sala, deberá configurar:

* Nombre de la sala
* Modo de juego
* Cantidad máxima de jugadores
* Tamaño del tablero
* Número de minas a desactivar


Una vez creada, la sala queda visible en el lobby para que otros jugadores puedan unirse, siempre y cuando no haya alcanzado el número máximo de participantes.

---

## Modo Torneo

### Descripción

En el modo torneo, los jugadores se enfrentan en rondas 1 contra 1. El sistema empareja a los jugadores y los enfrenta en partidas individuales. Los ganadores de cada ronda avanzan a la siguiente fase hasta que solo quede un jugador, quien será el campeón del torneo.

### Reglas específicas

- Número mínimo de jugadores: 2  
- El sistema genera automáticamente el árbol del torneo.  
- Cada partida es independiente, con su propio tablero.  
- El jugador que desactive más minas o sobreviva más tiempo gana la ronda.  

### Flujo de torneo

1. Se completa la sala con los jugadores.
2. Se inicia el torneo con emparejamientos generados automáticamente.
3. Se juegan rondas en paralelo o secuencialmente.
4. Avanzan los ganadores a la siguiente fase.
5. La final define al ganador del torneo.

---

## Modo Battle Royale

### Descripción

En el modo battle royale, hasta 15 jugadores se enfrentan en un mismo tablero compartido. El objetivo es ser el último jugador en pie o desactivar la mayor cantidad de minas antes de que se acaben.

### Reglas específicas

- Número mínimo de jugadores: 2  
- Número máximo de jugadores: 16  
- Todos los jugadores comparten la misma partida y tablero.  
- Los jugadores pueden colocarse trampas entre sí.  
- La partida termina cuando:
  - Solo queda un jugador activo.
  - Todas las minas han sido desactivadas.

### Condiciones de victoria

- Si queda un solo jugador, este gana.  
- Si se acaban las minas, gana el jugador con más minas desactivadas (en caso de empate, gana quien sobrevivió más tiempo).  
- Los jugadores eliminados salen del tablero pero pueden observar la partida.
