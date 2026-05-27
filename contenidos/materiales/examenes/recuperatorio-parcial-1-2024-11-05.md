# Estructuras de Datos - Recuperatorio Primer Parcial - 05/11/2024

(recuperatorio-parcial-1-2024-11-05-ejercicio-1)=

## Ejercicio 1

Programar una función `contar() -> int` que cada vez que sea llamada devuelva un número entero, iniciando en 0 la primera vez, 1 la segunda, etc.

Ejemplo:

```python
print(contar()) # -> 0
print(contar()) # -> 1
print(contar()) # -> 2
print(contar()) # -> 3
```

(recuperatorio-parcial-1-2024-11-05-ejercicio-2)=

## Ejercicio 2

Escribir una función en Python que reciba la ubicación de un archivo de texto, y reemplace todas las vocales con tilde por la misma vocal sin tilde.

Considerar que el archivo contiene solo texto en castellano y está codificado como UTF-8.

```{admonition} Pista
---
class: hint
---
Se puede usar el método `texto.replace(vocal_con_tilde, vocal_sin_tilde)` para reemplazar todas las apariciones de `vocal_con_tilde` en la cadena de caracteres del texto.
```

(recuperatorio-parcial-1-2024-11-05-ejercicio-3)=

## Ejercicio 3

Dibujar un grafo dirigido con pesos en las aristas, que tenga una arista con peso negativo (pero sin ciclo negativo) y que falle el algoritmo de Dijkstra.

Justificar la respuesta.

(recuperatorio-parcial-1-2024-11-05-ejercicio-4)=

## Ejercicio 4

Dado el siguiente grafo:

```{image} ../../../imagenes/sitio/materiales/examenes/recuperatorio-parcial-1-2024-11-05/grafo-ejercicio-4.png
---
width: 100%
height: 100%
---
```

Se desea calcular el camino mínimo desde `A` hacia todos los demás vértices:

1. Escribir en pseudocódigo el algoritmo correspondiente. Tiene que ser lo más eficiente posible.
2. Mostrar el paso a paso de su ejecución.
3. ¿Cuál es el orden del algoritmo?
