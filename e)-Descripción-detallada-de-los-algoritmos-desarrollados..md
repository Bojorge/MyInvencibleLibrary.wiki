### Huffman

Algoritmo de compresion de datos que funciona de la siguiente manera: hay que crear un arbol binario en el que cada nodo hoja tiene el caracter, junto a sus frecuencias, y de forma consecutiva se van uniendo cada pareja de nodos que menos frecuencia sumen, pasando a crear un nuevo nodo intermedio que contiene dicha suma. Se procede a realizar esta acción hasta que no quedan nodos hoja por unir a ningún nodo superior, y se ha formado el árbol binario.
Posteriormente,las aristas que unen cada uno de los nodos se nombran con ceros y unos (hijo derecho e izquierdo respectivamente). El código resultante para cada carácter es la lectura, siguiendo la rama, desde la raíz hacia cada carácter de cada una de las etiquetas de las aristas. 

### RAID 5

Los bloques de datos se dividen en las unidades y en una unidad se escribe la suma de comprobación de paridad de todos los datos de bloques. Los datos de paridad no se escriben en una unidad fija, se distribuyen en todas las unidades. Usando los datos de paridad, el ordenador puede recalcular los datos de uno de los otros bloques de datos, en caso de que esos datos ya no estén disponibles. Eso significa que una matriz RAID 5 puede soportar el fallo de una sola unidad sin perder datos o acceder a ellos. 

### XOR
Para la creacion de la paridad en el RAID 5, despues de deividir los datos en grupos de 3 datos, es neceseasario aplicarle el XOR , o disyunción exclusiva, a los primeros dos grupos, y con el resultado y el tercer dato tambien, para obtener una paridad de los datos. Una disyunción exclusiva solamente es verdadera cuando ambas frases tienen valores diferentes y es falsa si las dos frases son ambas verdaderas o ambas falsas.

a   |   b  -> a ↮ b \
F   |   F   ->  F \
V   |   F   ->  V \
F   |   V   ->  V \
V   |   V   ->  F 
