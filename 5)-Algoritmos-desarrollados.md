Para el desarrollo del juego fue necesario implementar 5 algoritmos para los movimientos, evolución y vista de los enemigos. De los 5 algoritmos solo el algoritmo genético no trabaja usando la matriz, los demás algoritmos usan 5 diferentes matrices ya que cada una corresponde a cada nivel del juego, en el cual el 0 corresponde a las rutas y 1 corresponde a los muros.

# Algoritmo Bresemham

Este algoritmo se encarga de crear una vista lineal al chuchu, en el cual tendrá 6 distintas direcciones que se escogen al azar, en el cual la vista tiene un limite de tamaño en el cual solo puede abarcar 5 posiciones dentro de la matriz o ya sea el caso en el que encuentre un muro en su vista.

Al algoritmo se le debe pasar la matriz del nivel, las coordenadas de la posición del chuchu, después se genera al azar hacia cual dirección  

![3](https://user-images.githubusercontent.com/48070900/87755567-72b1e500-c7c4-11ea-8ea5-d75ec160897c.png)
