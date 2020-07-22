# Estructuras de datos utilizadas
### Árboles:
Estos son estructuras de datos jerárquicas, siendo estos más pequeños arriba donde estará la raíz, y más grandes en la parte de abajo donde están su hijos, estos funcionan con nodos que tendrán un valor o un dato que indicará que tan arriba o abajo estarán en el árbol, cada uno de estos tendrá hijos que son otros nodos con un valor o dato menor que el de su antecesor, si uno de estos hijos está al final de una "rama", este se llamará hoja.

### Árbol Binario:
Este tipo de árbol tiene la condición de que cada uno de los nodos puede tener máximo dos hijos, estos se llamarán hijo izquierdo y derecho. Este fue implementado para la búsqueda de usuarios y chefs dentro del servidor.

### Árbol AVL:
Este es similar al árbol binario pero tiene una condición diferente y esta es una condición de balanceo, esta funciona de forma que la rama izquierda y la derecha solo pueden diferir en su tamaño por una unidad, este es fue utilizado para guardar todas las recetas creadas en el servidor. 

### Árbol Splay:
Este también es similar al arbol binario con una peculiaridad, en este árbol los datos que son accesados de forma frecuente, serán movidos a la parte de superior del árbol. En este se guardaran las empresas.


### Cola:
Esta estructura funciona como una fila, se insertan elementos en un extremo de esta, y para la extración se toma el elemento que fue insertado primero, este ahora estará en el otro extremo de la fila (F.I.F.O). Utilizada para recorrer los arboles por niveles.

### Pila:
Esta funciona apilando datos similar a la cola, pero esta funciona accediendo al último dato que fue insertado (L.I.F.O). Si este es eliminado, se accederá al siguiente. Se usa para guardar y mostrar las notificaciones y también los post del newsfeed.


