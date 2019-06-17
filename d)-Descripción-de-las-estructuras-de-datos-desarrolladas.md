### Listas Enlazadas

Para el manejo datos, en el proyecto no se podían utilizar, ni listas de C++ ni arrays, por lo tanto era necesario hacer y utilizar listas anidadas para las principales clases y funciones del juego. Para poder hacer funcionar una lista con nodos conectados, es necesario primero crear una clase lista, la cual contienen como atrubuto un "Inicio", este es un objeto tipo Nodo, los nodos tendran en sus atrubutos data y next, data es el dato el cual la lista esta manejando, y next es el seiguiente nodo en la lista. Para no crear clase lista y nodo de un tipo de objeto especifico, se pueden hacer clases de tipo genérico, a la hora de contruir la lista, se le asigna un tipo de objeto que va a manejar la lista.

### Arbol binario

La base de datos en el proyecto guarda los datos en un archivo de texto. Antes de guardalos datos la hora de cerrar la BD, se comprimen los archivos usando huffman, el cual, require un arbol binario para guardar la representacion de los simbolos del string de datos. Para guardar el arbol binario en un archivo de texto, se guardan los simbolos, con si frecuencia, ademas de el dato comprimido completo.