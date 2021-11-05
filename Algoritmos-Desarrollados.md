## Backtracking
Como se mencionó en el apartado de estructuras, el algoritmo Backtracking se encuentra en dos funciones asociadas a la estructura de path. En la función *rec primero guarda la longitud del camino y luego entra en la revisión de cada camino recursivamente hasta encontrar el mejor camino, el cual retorna. Si un camino no existe, se lo salta. Por eso se inicializó la estructura con valores de "-1".

![algoritmo de Backtracking](https://github.com/cuadriante/datosII_proyectoII_rent_a_car/blob/master/Backtracking1.png)

_Figura 1. Primera parte del algoritmo donde se muestra su comportamiento recursivo._

Luego, compara los valores de cada nodo de la matriz con el valor de costo de combustible óptimo, llamado "max_gas", y borra la conexión entre los dos nodos localmente para evitar que el algoritmo vuelva a pasar por el mismo nodo.

![algoritmo de Backtracking](https://github.com/cuadriante/datosII_proyectoII_rent_a_car/blob/master/Backtracking2.png)

_Figura 2. Final del algoritmo, donde se muestra los cambios de variables mientras que busca el mejor camino._

El algoritmo, finalmente, escoge el mejor valor de max_gas que encontró y lo retorna. Si no encuentra un valor, es decir, si la ciudad seleccionada no tiene caminos hacia ella, retorna un valor de 1000.