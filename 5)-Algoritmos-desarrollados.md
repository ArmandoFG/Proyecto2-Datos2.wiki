Para el desarrollo del juego fue necesario implementar 5 algoritmos para los movimientos, evolución y vista de los enemigos. De los 5 algoritmos solo el algoritmo genético no trabaja usando la matriz, los demás algoritmos usan 5 diferentes matrices ya que cada una corresponde a cada nivel del juego, en el cual el 0 corresponde a las rutas y 1 corresponde a los muros.

# Algoritmo Bresenham

Este algoritmo se encarga de crear una vista lineal al chuchu, en el cual tendrá 6 distintas direcciones que se escogen al azar, en el cual la vista tiene un limite de tamaño en el cual solo puede abarcar 5 posiciones dentro de la matriz o ya sea el caso en el que encuentre un muro en su vista.

Al algoritmo se le debe pasar la matriz del nivel, las coordenadas de la posición del chuchu, después se genera al azar hacia cual dirección debe ir dirigida la vista del chuchu. 

![3](https://user-images.githubusercontent.com/48070900/87755567-72b1e500-c7c4-11ea-8ea5-d75ec160897c.png)

Despues de analizar hacia cual dirección debe ser la vista se analiza si la siguiente celda de la matriz es un 0 y que no se pase de los limites de la matriz, si estas condiciones se cumplen la vista del chuchu aumentará en linea recta hasta que algunas de estas dos condiciones sean cumplidas, ya sea que el limite de la vista llegue a 4 o se encuentre un muro o margen de la matriz.

![2](https://user-images.githubusercontent.com/48070900/87755933-3337c880-c7c5-11ea-96ee-eee527678f00.png)

# Algoritmo Genetico

Este algoritmo crea una población inicial para los espectros, debido a que por cada nivel hay un máximo de 3 espectros la población inicial será de 3, cada espectro tendra 4 genes los cuales surgen al azar.

![genetico1](https://user-images.githubusercontent.com/48070900/87756327-f7e9c980-c7c5-11ea-961d-d718da61335b.png)

Para el inicio de cada nivel se da una selección de los individuos para el cruce, en este caso ya que la poblacion es de 3 individuos se escogen dos para el cruce y el otro se elimina para ingresar al nuevo, para cada uno se calcula el fitness sumando los valores de cada gen y los dos con el mejor fitness son elegidos para el cruce.

![genetico4](https://user-images.githubusercontent.com/48070900/87756733-b0177200-c7c6-11ea-9cc5-6d4f2f6fa627.png)

En el cruce se toma al azar cuantos genes va a heredar el hijo del padre y la madre, tambien al azar se toma si tendra mutacion o no y se ingresará al individuo en la nueva población.

![genetico7](https://user-images.githubusercontent.com/48070900/87756973-10a6af00-c7c7-11ea-8567-20e52d2023f7.png)
![genetico8](https://user-images.githubusercontent.com/48070900/87757013-24521580-c7c7-11ea-9ede-a4c38806cc8d.png)
![genetico9](https://user-images.githubusercontent.com/48070900/87757029-2d42e700-c7c7-11ea-8121-10f1ff26c1ee.png)

# Backtracking

El algoritmo de backtracking es un algoritmo de programación de búsqueda a través de todas las posibles soluciones, en la solución del proyecto fue utilizado para que los espectros se devuelvan a sus respectivas rutas de patrullaje, esto se hace mediante una matriz donde el 2, 3 y 4 representan cada una de las rutas de los distintos espectros.

Primero comprueba que aun no ha llegado a la ruta de patrullaje y de que no haya muros, si estas dos condiciones no se cumplen continua avanzando.

![1](https://user-images.githubusercontent.com/48070900/87841144-798e3580-c860-11ea-93a6-6a6c07dccb02.PNG)

El algoritmo almacena en una lista las posiciones en (x,y) por donde ya ha pasado para así evitar pasar por las mismas rutas anteriores.

![2](https://user-images.githubusercontent.com/48070900/87841175-b4906900-c860-11ea-8d1a-c9ad11bc1c18.PNG)

Vuelve a comprobar los muros y los bordes del mapa, ademas comprueba que la ruta no sea repetida, si todo es correcto desmarca todas las marcas realizadas en este paso debido a que no hubo problemas.

![3](https://user-images.githubusercontent.com/48070900/87841202-e0abea00-c860-11ea-9ee2-1b884097c5b0.PNG)

# Algoritmo A*

El algoritmo de A* es un algoritmo de pathfinding, siendo este uno de los más eficaces en la actualidad. Dicho algoritmo busca aproximar cuales son los puntos más prometedores para explorar mediante el uso de una heúristica ideal, que toma en cuenta el valor mínimo conocido para llegar a un punto y algún valor mínimo teórico para llegar hasta el punto final. 

El primer paso corresponde a agregar el primer nodo a una lista de nodos abiertos

![A1](https://user-images.githubusercontent.com/16198077/87841703-8876e700-c864-11ea-8910-1028e47f3509.png)

Mientras que la lista de nodos abiertos no sea nula se realiza lo siguiente:

Se encuentra el nodo con la mejor heurística en la lista de nodos abierto:

![A2](https://user-images.githubusercontent.com/16198077/87841704-890f7d80-c864-11ea-9a43-4fec780f6c78.png)

Se agrega dicho nodo a la lista de nodos cerrados, y se elimina de la lista de nodos abiertos: 

![A3](https://user-images.githubusercontent.com/16198077/87841820-75184b80-c865-11ea-8860-add674f81bc4.png)

Se busca en el vecindario del este mismo nodo, y se agregan a la lista de nodos abiertos los que no estén en ninguna de las listas

![A4](https://user-images.githubusercontent.com/16198077/87841857-b6106000-c865-11ea-8d40-491a0f5bb1c6.png)

Se evalúa la distancia del nodo actual al objetivo, y si son vecinos se guarda el camino que se ha seguido en una lista y el método termina su ejecución.

![A5](https://user-images.githubusercontent.com/16198077/87841849-ac86f800-c865-11ea-8963-0a4666ef71f1.png)

# Algoritmo Breadcumbing 

El algoritmo de Breadcumbing es un algoritmo de pathfinding usualmente usado en juegos. Su traducción a español corresponde a algo similar a  ¨Seguir migajas¨, bajo la idea de que el jugador va dejando migajas que los espectros siguen. Por lo cual, el algoritmo consiste en guardar los puntos visitados por el jugador y su orden, para que los enemigos sigan este camino y lo persigan.

El algoritmo se ejecuta de la siguiente manera, tomando en cuenta que el jugador actualiza su historial de posiciones en una lista:

1. Se analiza si la posición actual del espectro ha sido visitada por el jugador, en caso de que sea así se actualiza el valor de la última posición alcanzada por el espectro:

![Br1](https://user-images.githubusercontent.com/16198077/87842099-1b188580-c867-11ea-9094-2ba873de86b7.png)

2. Luego, se le asigna la siguiente posición en la que estuvo el jugador al espectro, si el espectro está en la última posición se mantiene igual:

![Br2](https://user-images.githubusercontent.com/16198077/87842100-1c49b280-c867-11ea-8db4-73e3c87a7740.png)

