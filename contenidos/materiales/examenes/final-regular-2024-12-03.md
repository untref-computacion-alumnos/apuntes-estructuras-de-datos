# Estructuras de Datos - Final Regular - 03/12/2024

(final-regular-2023-12-03-ejercicio-1)=

## Ejercicio 1

¿Qué devuelve la función `f`? Mostrar un ejemplo de uso.

```python
def f(g):
  def wrapper(*args, **kwargs):
    inicio = time.time()
    resultado = g(*args, **kwargs)
    fin = time.time()
    return (fin - inicio, resultado)
  return wrapper
```

```{admonition} Pista
---
class: hint
---
`time.time()` retorna el tiempo en segundos desde `epoch` como un número de coma flotante.
```

(final-regular-2023-12-03-ejercicio-2)=

## Ejercicio 2

Dibujar un grafo donde el algoritmo de Bellman-Ford falle.

Escribir en pseudocódigo el algoritmo.

Mostrar la ejecución en el grafo dibujado.

(final-regular-2023-12-03-ejercicio-3)=

## Ejercicio 3

Escribir una expresión regular que acepte fechas en formato `dd-mm-aaaa` entre el 12 de octubre de 2024 y el 21 de noviembre de 2024 inclusive.

Ejemplos que acepta:

- 12/10/2024
- 02-11-2024
- 1/11/2024

Ejemplos que no acepta:

- 12-10/2024
- 02/10/2024
- 1/11/2025

(final-regular-2023-12-03-ejercicio-4)=

## Ejercicio 4

Escribir una función en Python que reciba una lista de tuplas `(palabra, doc_id)` y genere y guarde en disco un índice invertido con formato JSON.

Los `doc_id` para cada una de las palabras no tienen que repetirse.
