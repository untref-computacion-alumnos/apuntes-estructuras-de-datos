# Estructuras de Datos - Final Regular - 12/12/2023

(final-regular-2023-12-12-ejercicio-1)=

## Ejercicio 1

Indicar si las siguientes afirmaciones son verdaderas o falsas y justificar:

1. En la representación del grafo con listas de adyacencias se ahorra memoria, en comparación con la representación con matriz de adyacencias, especialmente si el grafo no es denso.
2. El costo de los recorridos _BFS_ y _DFS_ son siempre $O(|A| + |V|)$ independientemente de si el grafo se representa con matriz de adyacencias o listas de adyacencias.
3. Si se usa una matriz de adyacencia para representar un grafo no dirigido, la matriz tiene que ser simétrica.
4. Para aplicar el algoritmo de Dijkstra, el grafo tiene que tener por lo menos un vértice con grado de entrada 0.
5. Para aplicar el algoritmo de Bellman-Ford, el grafo no tiene que tener ciclos.
6. Si un grafo es bipartito entonces no tiene ciclos de longitud impar.
7. En un grafo no dirigido y no ponderado se puede calcular el camino mínimo desde un vértice dado a todos los demás en $O(|A| + |V|)$.
8. Si un grafo no tiene ningún vértice con grado de entrada 0 no se puede calcular el orden topológico.

(final-regular-2023-12-12-ejercicio-2)=

## Ejercicio 2

Indicar si las siguientes afirmaciones son verdaderas o falsas y justificar:

1. La ventaja de usar registros de longitud fija y campos de longitud fija es que no se desperdicia memoria.
2. Es imposible tener campos de longitud variable y registros de longitud variables.
3. Se puede tener registros de longitud variable que agrupan una cantidad variable de campos.
4. Los archivos CSV son un ejemplo de registros de longitud variable, donde la longitud de los campos también es variable y se usa un caracter especial para separar los campos.
5. Para implementar registros de longitud fija que agrupen campos de longitud variable, se tiene que preceder cada campo con su longitud.
6. Con Python sólo se tiene acceso secuencial a los archivos de texto.

(final-regular-2023-12-12-ejercicio-3)=

## Ejercicio 3

Escribir una expresión regular que acepte cadenas que contengan palabras repetidas (se tiene que repetir la palabra completa).

Ejemplo que acepta:

- Las expresiones regulares son regulares.

Ejemplo que no acepta:

- Las expresiones regulares son irregulares.

(final-regular-2023-12-12-ejercicio-4)=

## Ejercicio 4

Con el corpus de documentos dado:

1. Mostrar la matriz de incidencia correspondiente.
2. Resolver las siguientes consultas booleanas:
   1. Documentos donde aparece azul pero no gastado.
   2. Documentos donde aparecen sur y portón.
   3. Documentos donde aparece mar o portón.

No considerar las _stop words_ (en, el, más, de, un, la, hacia).

- **documento_1**: Hay en el sur más de un portón gastado.
- **documento_2**: El portón azul es la salida hacia el mar.
- **documento_3**: La salida nunca es hacia el sur en el mar azul.
