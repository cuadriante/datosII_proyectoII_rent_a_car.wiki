## Clases

Se utilizaron clases para el desarrollo del trabajo que facilitaron la generación y manipulación del grafo, llamada la clase Graph. Esta clase primero genera una matriz de adyacencia de punteros inicializados con valores -1 para que no interfieran con el algoritmo de Backtracking. Tiene n cantidad de vértices, valor seleccionado por el usuario. Luego, rellena la matriz con una cantidad aleatoria de aristas, cada una con un valor aleatorio de costo de combustible, como lo muestra la imagen:
[imagen final Graph.cpp 1]
[imagen final Graph.cpp 2]

## Struct

Se utilizó una estructura con dos funciones adicionales para construir el algoritmo Backtracking. Primero se declaran las tres variables de importancia: el arreglo path, la longitud y el costo de gasolina máximo. Luego, se aloca ese path en memoria con la cantidad de rutas o caminos que tiene. Finalmente, se realiza el algoritmo de Backtracking utilizando una función recursiva. Primero, guarda la longitud del camino y luego entra en la revisión de cada camino recursivamente hasta encontrar el mejor camino, el cual retorna. Si no encuentra uno, es decir, si la ciudad seleccionada no tiene caminos hacia ella, retorna un valor de 1000.

[imagen final Path.cpp 1]
[imagen final Path.cpp 2]