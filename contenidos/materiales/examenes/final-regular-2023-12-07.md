# Estructuras de Datos - Final Regular - 07/12/2023

(final-regular-2023-12-07-ejercicio-1)=

## Ejercicio 1

1. Dibujar un grafo dirigido que cumpla con las siguientes condiciones:
   1. Tenga 6 vértices (`A`, `B`, `C`, `D`, `E`, `F`).
   2. Un posible orden topológico sea `A, B, C, D, E, F`.
   3. No sea bipartito.
   4. Tenga tres vértices de grado de entrada 0.
   5. Tenga tres vértices de grado de entrada 2.
   6. Desde los vértices de grado de entrada 0 no se puedan alcanzar todos los demás vértices.
2. Representar el grafo con matriz de adyacencias.

(final-regular-2023-12-07-ejercicio-2)=

## Ejercicio 2

Dibujar un grafo dirigido con pesos en las aristas, que tenga una arista con peso negativo y que no falle el algoritmo de Dijkstra.

Justificar la respuesta.

(final-regular-2023-12-07-ejercicio-3)=

## Ejercicio 3

Escribir una función en Python que reciba un texto y devuelva una lista de palabras que terminen en **oso** u **osa** y que no estén precedidas por **odi**.

Ejemplo de palabras que acepta:

- amor**osa**
- **oso**
- cariñ**oso**
- di**osa**

Ejemplos de palabras que no acepta:

- _odi_**oso**
- _odi_**osa**
- mel*odi***oso**
- mel*odi***osa**

(final-regular-2023-12-07-ejercicio-4)=

## Ejercicio 4

Indicar si las siguientes sentencias son verdaderas o falsas y justificar:

1. Las stop words son un conjunto de palabras que no se indexan porque son palabras de uso general, como preposiciones, artículos, pronombres, etc.
2. La ventaja de implementar un índice invertido sobre un árbol B en lugar de un diccionario de Python es que el acceso a cada término es $O(1)$.
3. El algoritmo _BSBI_ lee cada documento a anexar una sola vez.
4. El algoritmo _BSBI_, para generar un índice invertido, procesa de a uno, cada uno de los documentos de la colección produciendo índices invertidos de cada documento que se guarda en disco.
5. El algoritmo _BSBI_, para generar un índice invertido, utiliza los términos directamente en lugar de `terminos_id` y así ahorra espacio en memoria al no tener que mantener un diccionario de términos a `terminos_id`.
