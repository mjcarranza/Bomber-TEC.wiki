### Introducción:
BomberTec es un juego que consiste en varios personajes atrapados en en un laberinto. Los jugadores van dejando bombas para eliminar a los otros jugadores y el ganador es el último que queda en el laberinto.

### Distribución del mapa:
El mapa se compone de un laberinto con bloques distribuidos de manera aleatoria. El algoritmo deja rutas disponibles para que los jugadores puedan caminar. Para esto revisa con backtracking que no existan campos cerrados por bloques no destruibles. La cantidad de obstáculos y caminos son escogidos por el programador. Existen 2 tipos de bloques para llenar el mapa: 
* Destruibles: Se pueden destruir por bombas.
* No Destruibles: No se pueden destruir por bombas.

### Modo de juego:

**Jugador vs inteligencia artificial(IA):** 

8 jugadores juegan todos contra todos en un mapa, el último que sigue en pie gana la partida. El jugador maneja 1 de los personajes. Los personajes pueden ejecutar acciones, entre estas, esconderse, buscar power ups, seguir enemigos y dejar bombas. La acción que se ejecute en el frame va a ser escogida por medio de probabilidades de ejecutar la acción. Estas probabilidades son modificables por el algoritmo genético ejecutado cada cierta cantidad de frames. A continuación se detallan los genes y el flujo del algoritmo.

**Flujo del algoritmo genético:**

Cada n cantidad de frames y al inicio del juego se inicializa el algoritmo, escogiendo la población inicial. Cada m cantidad de frames, se ejecutará una acción aleatoria de acuerdo a las probabilidades de la IA. Una vez finalizados los frames del genético, se evaluan las IA, para ver cuales tuvieron mejores resultados, y se cruzan para intercambiar los valores de la IA por los más funcionales según el algoritmo. Luego durante la mutación, el algoritmo se asegurará que las probabilidades queden sumando 100%, y se repite el proceso hasta terminar la partida.

**Cambio de estados:**

En caso de que la IA termine de realizar la acción antes de que se termine la cantidad de frames o no se termine antes de terminar el frame, se va a ejecutar otra acción de acuerdo a las probabilidades escogidas por el genético.

**Acciones:**

* Probabilidad de esconderse.
* Probabilidad de buscar power up.
* Probabilidad de buscar enemigos.
* Probabilidad de dejar una bomba.
_Estos valores deben sumar en su totalidad un 100%._

**Stats:**

Son características que diferencian cada personaje, entre ellos:
* Velocidad: Que tan rápido se mueve.
* Vida Máxima: Cuántas veces le puede pegar una bomba
* Evasión: Probabilidad de esquivar una bomba.
* Radio de explosión: Que tan largo llega la explosión de las bombas.
* Cualquier otro stats que se crea necesario para llegar a la solución.
_Estos stats deben sumar un número total el cual debe ser igual para todos los personajes._

**Movimiento de la IA:**

Deberá calcular una ruta a seguir hacia el enemigo, power up o escondite más cercano, para esto se usará A*.

**Función de Fitness:**

Se necesitan dos condiciones necesarias para evaluar a los mejores enemigos. Entre ellas:
* El enemigo que haya dejado la bomba más cercana al jugador, calculado por medio de ** A* **.
* El enemigo que haya acertado más bombas al jugador.

**Power Ups:**

Son de un único uso, aparecerán en el mapa de manera aleatoria cada cierto tiempo.
* Bomba Cruz: En lugar de explotar por radio. Estas explotan en cruz hasta pegar con una pared.
* Curaciones: Cura al que lo agarre un poco de vida.
* Escudo: Permite recibir un golpe de bomba sin recibir daño.
* Zapato: Permite patear bombas lejos del personaje.