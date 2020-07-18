# Listas enlazadas

Se hizo uso de listas enlazadas, compuestas por nodos para el almacenamiento de cualquier tipo de dato, en la solución del proyecto se utilizaron para almacenar la información de los genes de cada individuo del algoritmo genetico.

Estas listas están basadas en el uso de punteros, y funcionan de la siguiente manera: La instancia de Lista contiene un puntero a el primer nodo. Luego cada nodo subsecuente contiene un puntero al siguiente nodo. Por lo cual, para agregar nuevos componentes (o para obtener alguno ya existente), se debe de recorrer iterativamente la lista hasta la posición buscada, si en algún momento se llega a un puntero nodo es porque se ha alcanzado el fin de la lista.

La presente implementación contiene también un método para eliminar un nodo de la lista, esto lo hace al reconectar el nodo anterior y el nodo siguiente, sin olvidar de tomar en cuenta los posibles casos excepcionales que podrían ocasionar fallos de memoria si no se les trata de manera adecuada.

![](https://1.bp.blogspot.com/-u6h-InlwD-U/Uop2YjlWINI/AAAAAAAAAEE/wFxBw5i-DBc/s1600/lista.png)

# Matriz

