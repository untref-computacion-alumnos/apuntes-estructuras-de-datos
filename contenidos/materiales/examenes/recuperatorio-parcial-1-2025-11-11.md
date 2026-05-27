# Estructuras de Datos - Recuperatorio Primer Parcial - 11/11/2025

(recuperatorio-parcial-1-2025-11-11-ejercicio-1)=

## Ejercicio 1

Escribir una función decoradora para cronometrar los tiempos de ejecución de otras funciones.

Por ejemplo:

```python
@cronometrar
def factorial(numero: int):
  if numero < 0:
    raise ValueError("Número negativo")
  resultado = 1
  for num in range (2, numero + 1):
    resultado *= num
  return resultado

if __name__ == "__main__":
  numero = 5
  print(f"El factorial de {numero} es {factorial(numero)}")
```

Debería devolver:

```txt
Tiempo de ejecución de factorial: 2.86102294921875e-06 segundos
El factorial de 5 es 120
```

```{admonition} Pista
---
class: hint
---
`time.time()` permite obtener el tiempo actual del sistema.
```

(recuperatorio-parcial-1-2025-11-11-ejercicio-2)=

## Ejercicio 2

Escribir una función en Python que reciba como parámetro un grafo representado como matriz de adyacencias y devuelva un arreglo con los grados de entrada de cada vértice.

```python
if __name__ = "__main__":
  matriz: list[list] = [
    [0, 1, 0, 0],
    [0, 0, 1, 1],
    [1, 0, 0, 0],
    [0, 0, 1, 0]
  ]
  grados: list[int] = grado_entrada(matriz)
  print("Grados de entrada: ", grados) # -> Grados de entrada: [1, 1, 2, 1]
```

(recuperatorio-parcial-1-2025-11-11-ejercicio-3)=

## Ejercicio 3

Modificar el algoritmo de Dijkstra (escribir en pseudocódigo) para que en el caso de encontrar más de un camino mínimo entre 2 vértices elija el que atraviesa la menor cantidad de aristas.

Mostrar su aplicación al siguiente ejemplo:

```{image} ../../../imagenes/sitio/materiales/examenes/recuperatorio-parcial-1-2025-11-11/grafo-ejercicio-3.png
---
width: 100%
height: 100%
---
```

(recuperatorio-parcial-1-2025-11-11-ejercicio-4)=

## Ejercicio 4

Mostrar el pseudocódigo el algoritmo para determinar si un grafo es bipartito.

Aplicarlo al siguiente grafo, mostrando la ejecución paso a paso.

```{image} ../../../imagenes/sitio/materiales/examenes/recuperatorio-parcial-1-2025-11-11/grafo-ejercicio-4.png
---
width: 100%
height: 100%
---
```
