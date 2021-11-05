## Backtracking
Como se mencionó en el apartado de estructuras, el algoritmo Backtracking se encuentra en dos funciones asociadas a la estructura de path. Con el algoritmo Backtracking propio, en la función *rec, primero, guarda la longitud del camino y luego entra en la revisión de cada camino recursivamente hasta encontrar el mejor camino, el cual retorna.

![algoritmo de Backtracking](https://github.com/cuadriante/datosII_proyectoII_rent_a_car/blob/master/Backtracking1.png)

### Figura 1. Primera parte del algoritmo donde se muestra su comportamiento recursivo.


 Si no encuentra uno, es decir, si la ciudad seleccionada no tiene caminos hacia ella, retorna un valor de 1000.

![algoritmo de Backtracking](https://github.com/cuadriante/datosII_proyectoII_rent_a_car/blob/master/Backtracking2.png)

### Figura 2. Final del algoritmo, donde se muestra los cambios de variables mientras que busca el mejor camino.