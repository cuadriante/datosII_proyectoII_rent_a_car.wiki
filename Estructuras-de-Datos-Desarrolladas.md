## Clases

Se utilizaron clases para el desarrollo del trabajo que facilitaron la generación y manipulación del grafo, llamada la clase Graph. Esta clase primero genera una matriz de adyacencia de punteros inicializados con valores -1 para que no interfieran con el algoritmo de Backtracking. Tiene n cantidad de vértices, valor seleccionado por el usuario. Luego, rellena la matriz con una cantidad aleatoria de aristas, cada una con un valor aleatorio de costo de combustible, como lo muestra la imagen:
![Graph.h](https://github.com/cuadriante/datosII_proyectoII_rent_a_car/blob/master/Graph%20class%201.png)

_Figura 1. Declaración de la clase Graph, su constructor y métodos._

![Graph.cpp](https://github.com/cuadriante/datosII_proyectoII_rent_a_car/blob/master/Graph%20class%202.png)

_Figura 2. Implementación de los métodos de la clase._

## Struct

Se utilizó una estructura con dos funciones adicionales para construir el algoritmo Backtracking. Primero se declaran las tres variables de importancia: el arreglo path, la longitud y el costo de gasolina máximo. Luego, se aloca ese path en memoria con la cantidad de rutas o caminos que tiene. Finalmente, se realiza el algoritmo de Backtracking utilizando una función recursiva.

![struct](https://github.com/cuadriante/datosII_proyectoII_rent_a_car/blob/master/struct.png)

_Figura 3. Estructura y función auxiliar para el algoritmo de Backtracking._

## POO 

Se utilizaron objetos como botones y textboxes para poder movilizar el GUI y los objetos en la pantalla. Cada uno tiene su clase y header lo cual mediante métodos de reestructuración se manejan las aristas y nodos del grafo después del algoritmo de BackTracking.

## Vértices o VertixArray

Se utilizaron con el propósito de poder acomodar Líneas como aristas y botones como nodos de un grafo para poder encontrar la mejor ruta mediante el algoritmo de backtracking, mediante Arrays se pueden acumular y poder manejar mediante punteros en la pantalla.