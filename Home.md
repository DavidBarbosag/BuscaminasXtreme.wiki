# Buscaminas Xtreme
***
## Autor: David Alfonso Barbosa Gómez
***
## Resumen 

Buscaminas Xtreme es una reinvención moderna del clásico juego de buscaminas, transformándolo en una experiencia multijugador competitiva y dinámica. El proyecto introduce nuevas mecánicas como movimiento por teclado, colocación estratégica de bombas y modo jugador contra jugador, con el objetivo de brindar una experiencia táctica y más interactiva que el juego original.

## Descripción:

### Antecedentes:

El buscaminas clásico es un videojuego de lógica para un solo jugador que ha sido incluido tradicionalmente en sistemas Windows. A pesar de su simplicidad, ha mantenido una base sólida de usuarios gracias a su mecánica adictiva y retos de deducción. Sin embargo, ha permanecido prácticamente sin cambios desde su creación.

### Problema que se resuelve:

El juego original está limitado por:

* Su enfoque en un solo jugador.

* Interacción únicamente mediante mouse.

* Falta de profundidad estratégica moderna.

![{81364900-A09D-4F4C-9CBF-D61A6D4ECCAA}](https://github.com/user-attachments/assets/0ca9f46d-013f-4781-809f-424c03152499)


Buscaminas Xtreme busca abordar estas limitaciones al introducir:

* Un sistema multijugador.

* Movimiento por teclado de un avatar o ficha sobre el tablero.

* Posibilidad de colocar bombas adicionales.

* Modo competitivo con turnos y puntuación.

![{C961D0DD-D830-4941-B789-A14EA3AE6D60}](https://github.com/user-attachments/assets/bc15fedb-ee78-4bef-8895-5e4eb8064097)

***

# Historias de Usuario

## Movimiento del jugador por el tablero

Como jugador,

Quiero poder moverme por el tablero usando las teclas de dirección,
Para tener un mayor control y dinamismo al interactuar con el juego.

Criterios de aceptación:
* El jugador debe poder moverse con las teclas W, A, S, D.

* El movimiento debe estar restringido a las dimensiones del tablero.


## Colocación de bombas extra

Como jugador,

Quiero tener la posibilidad de colocar bombas adicionales estratégicamente,
Para complicar el avance de mi oponente.

Criterios de aceptación:
* El jugador debe tener un número limitado de bombas adicionales por partida.

* Las bombas no deben ser colocadas en celdas ya reveladas.

* Si un oponente pisa una bomba, pierde puntos o tiene alguna penalización.



## Asignación de teclas

Como jugador,

Quiero tener el control completo de las funcionalidades del juego, como moverse, ubicar y desactivar minas y explorar mapa.

Criterios de aceptación:
* El jugador debe tener claro los controles del juego.

## Iniciar una partida multijugador

Como usuario,

Quiero iniciar una partida multijugador con otro jugador en línea,
Para competir con amigos en tiempo real.

Criterios de aceptación:
* Debe existir una opción de lobby para invitar o unirse a una partida.

* El sistema debe sincronizar los tableros y turnos.

* El juego debe ser justo: ambos jugadores deben tener condiciones de juego simétricas.

## Finalización y puntuación de partida
Como jugador,
Quiero conocer el resultado de la partida y la puntuación obtenida,
Para saber si gané y comparar mi desempeño con otros.

Criterios de aceptación:
* El sistema debe mostrar quién ganó al final del juego.

* Debe calcular la puntuación basada en: celdas reveladas, bombas colocadas exitosamente, tiempo, etc.

* Se debe guardar un historial local de partidas con nombre del jugador y puntaje.

