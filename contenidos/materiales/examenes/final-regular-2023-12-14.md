# Estructuras de Datos - Final Regular - 14/12/2023

(final-regular-2023-12-14-ejercicio-1)=

## Ejercicio 1

Indicar si las siguientes afirmaciones son verdaderas o falsas y justificar:

1. El orden topológico en un grafo dirigido es único.
2. Dado un grafo no dirigido y no ponderado es posible calcular el camino mínimo de un vértice a todos los demás en $O(|A| + |V|)$.
3. El algoritmo de Dijkstra siempre falla si hay por lo menos una arista de peso negativo.
4. El algoritmo de Dijkstra no se puede aplicar en un grafo dirigido con ciclos.
5. El algoritmo de Bellman-Ford solo funciona si el grafo tiene aristas con pesos negativos.
6. Si un grafo tiene ciclos de longitud impar, es decir, que involucra una cantidad impar de aristas, entonces no puede ser bipartito.
7. En la implementación del algoritmo _BFS_ se pueden reemplazar la cola por una pila.
8. En la implementación del algoritmo de orden topológico se puede reemplazar la cola por una pila.
9. El algoritmo de Bellman-Ford además de calcular caminos mínimos también se usa para detectar ciclos negativos.

(final-regular-2023-12-14-ejercicio-2)=

## Ejercicio 2

Indicar si las siguientes afirmaciones son verdaderas o falsas y justificar:

1. Un registro es un conjunto de datos pertenecientes a una misma entidad.
2. Un campo es la mínima unidad de información que se puede almacenar sobre una entidad.
3. Los registros son agrupaciones de campos.
4. Los campos siempre son de longitud fija.
5. Los registros pueden ser de longitud fija o variable.
6. Un archivo CSV permite organizar los campos de cada entidad por columnas.
7. En Python no es necesario cerrar los archivos después de abrirlos si se abren dentro del entorno `with`.

(final-regular-2023-12-14-ejercicio-3)=

## Ejercicio 3

Escribir una expresión regular que acepte números enteros entre $1050$ y $2015$ inclusive.

Ejemplos que acepta:

- $1050$
- $1061$
- $1087$
- $1985$
- $1100$
- $2014$
- $2015$

(final-regular-2023-12-14-ejercicio-4)=

## Ejercicio 4

Con el corpus de documentos dado, mostrar el índice invertido correspondiente sobre un árbol B+ de orden 3. Considerar que no se lematizan las palabras y que no se indexan las _stop words_ `de`, `la` y `por`.

El índice invertido generado tiene que permitir búsquedas con comodines. Por ejemplo, `s*a` tiene que devolver `sola`, `sala` y `salida`

No considerar las _stop words_ (en, el, más, de, un, la, hacia).

- **documento_1**: Ana sale sola de la sala.
- **documento_2**: La salida es por ahí.
- **documento_3**: El sol sale solitario.
