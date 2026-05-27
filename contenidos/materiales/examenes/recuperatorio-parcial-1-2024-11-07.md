# Estructuras de Datos - Recuperatorio Primer Parcial - 07/11/2024

(recuperatorio-parcial-1-2024-11-07-ejercicio-1)=

## Ejercicio 1

Indicar si las siguientes afirmaciones son verdaderas o falsas y justificar:

1. La ventaja de usar registros de longitud fija y campos de longitud fija es que no se desperdicia memoria.
2. Es imposible tener campos de longitud variable y registros de longitud variables.
3. Se puede tener registros de longitud variable y registros de longitud variable.
4. Los archivos CSV son un ejemplo de registros de longitud variable, donde la longitud de los campos también es variable y se usa un caracter especial para separar los campos.
5. Para implementar registros de longitud fija que agrupen campos de longitud variable, se tiene que preceder cada campo con su longitud.
6. Con Python sólo se tiene acceso secuencial a los archivos de texto.

(recuperatorio-parcial-1-2024-11-07-ejercicio-2)=

## Ejercicio 2

En un archivo CSV se encuentra información de un grafo, como matriz de adyacencia. El archivo tiene como encabezado el nombre de los vértices y en cada fila se representa el peso de las aristas.

Escribir una función en Python que lea dicho archivo de disco y genere un archivo JSON donde se guarda el grafo como listas de adyacencias, donde la clave es el nombre del vértice origen y valor una lista de tuplas de la forma `(vertice_destino, peso)`.

Por ejemplo:

|   A   |   B   |   C   |   D   |   E   |   F   |
| :---: | :---: | :---: | :---: | :---: | :---: |
|       |   1   |       |   1   |       |       |
|   1   |       |       |       |   1   |       |
|       |       |       |   2   |  - 1  |       |
|       |   2   |       |       |       |   1   |
|   2   |       |       |       |       |   1   |
|       |       |       |       |       |       |

```json
{
  "A": [
    ("B", 1),
    ("D", 1),
  ],
  "B": [
    ("A", 1),
    ("E", 1),
  ],
  "C": [
    (“D”, 2),
    (“E”, -1),
  ],
  "D": [
    (“B”, 2),
    (“F”, 1),
  ],
  "E": [
    (“A”, 2),
    (“F”, 1),
  ],
}
```

(recuperatorio-parcial-1-2024-11-07-ejercicio-3)=

## Ejercicio 3

Dibujar un grafo dirigido que cumpla con las siguientes condiciones:

1. Sea bipartito.
2. No tenga orden topológico.
3. Tenga 6 vértices.
4. Todos los vérticess tengan grado de entrada 1.

(recuperatorio-parcial-1-2024-11-07-ejercicio-4)=

## Ejercicio 4

Dado el siguiente grafo:

```{image} ../../../imagenes/sitio/materiales/examenes/recuperatorio-parcial-1-2024-11-07/grafo-ejercicio-4.png
---
width: 100%
height: 100%
---
```

1. Mostrar en pseudocódigo el algoritmo para recorrer un grafo en profundidad.
2. Aplicarlo al grafo del ejemplo y mostrar el paso a paso.
3. ¿Cuál es el orden del algoritmo? Justificar.
4. ¿Cómo se puede saber si el grafo es conexo aplicando DFS?
