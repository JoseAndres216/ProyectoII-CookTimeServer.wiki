# 1. Algoritmo utilizado para encontrar usuarios registrados: 
![FindUsers](https://user-images.githubusercontent.com/42503164/88358614-db511280-cd2c-11ea-9242-e04b028a359f.png)
El algoritmo mostrado anteriormente, fue utilizado para encontrar usuarios o empresas registradas en el servidor, un detalle importante, es el parámetro de tipo bool que recibe el método, pues este indica si el algoritmo trabajará sobre el árbol de los usuarios (BST) o en de las empresas (Splay), esto permite la reutilización del código, pues evita tener un algoritmo de búsqueda para cada estructura por separado. Este algoritmo se basa en la teoría del funcionamiento de los árboles binários de búsqueda, donde en cada comparación se elige izquierda o derecha, y se descartan la mitad de los elementos sin evaluar.

# 2. Búsquedas:
![searches](https://user-images.githubusercontent.com/42503164/88359090-a219a200-cd2e-11ea-8833-5ef385c4115b.png)
Para las búsquedas en el servidor, se implementó el algoritmo anterior, el cual recorre el árbol nivel por nivel, buscando posibles matches, utilizando expresiones regulares (regex) para determinar los matches, la condición de parada será cuando la cola se encuentre ya vacía (se acaba el árbol) o en el caso en que ya el contador llega a 0 e indica que se llenó la lista de resultados con la máxima cantidad de matches.
El algoritmo fue implementado también para la búsqueda de empresas y usuarios, para este último, se realizó la variante de recorrer el algoritmo dos veces, la primera buscando solamente los matches que son chefs, y la segunda vez, los demás resultados.

# API REST: 
![userSign](https://user-images.githubusercontent.com/42503164/88359403-b611d380-cd2f-11ea-982b-b8efcb83a172.png)
