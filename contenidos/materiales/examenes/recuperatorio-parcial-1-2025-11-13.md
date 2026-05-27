# Estructuras de Datos - Recuperatorio Primer Parcial - 13/11/2025

(recuperatorio-parcial-1-2025-11-13-ejercicio-1)=

## Ejercicio 1

Escribir una función `cifrar` que reciba un mensaje y una clave y devuelva otra función que tenga el mensaje oculto en su clausura, tal que si se llama a la función con la clave correcta devuelva el mensaje original y en caso contrario "Clave incorrecta".

Ejemplo de ejecución:

```python
# Se crea la función con el mensaje oculto
mensaje_oculto: str = cifrar("Este es un mensaje super secreto", "password123")
resultado_1: str = mensaje_oculto("incorrecta")
print(f"Resultado: {resultado_1}\n") # salida: Clave incorrecta
resultado_2: str = mensaje_oculto("password123")
print(f"Resultado: {resultado_2}") # salida: Este es un mensaje super secreto
```

(recuperatorio-parcial-1-2025-11-13-ejercicio-2)=

## Ejercicio 2

Escribir una función `revertir_grafo` en Python que reciba un grafo dirigido como matríz de adyacencias y devuelva el grafo correspondiente a invertir todas las aristas.

Ejemplo de grafo original:

```python
[
  [0, 1, 0, 0],
  [0, 0, 1, 1],
  [1, 0, 0, 0],
  [0, 0, 1, 0]
]
```

```{image} ../../../imagenes/sitio/materiales/examenes/recuperatorio-parcial-1-2025-11-13/grafo-ejercicio-2-1.png
---
width: 100%
height: 100%
---
```

Grafo revertido:

```python
[
  [0, 0, 1, 0],
  [1, 0, 0, 0],
  [0, 1, 0, 1],
  [0, 1, 0, 0]
]
```

```{image} ../../../imagenes/sitio/materiales/examenes/recuperatorio-parcial-1-2025-11-13/grafo-ejercicio-2-2.png
---
width: 100%
height: 100%
---
```

```{admonition} Nota
---
class: tip
---
Representar con 0 la ausencia de arista entre dos vértices.
```

(recuperatorio-parcial-1-2025-11-13-ejercicio-3)=

## Ejercicio 3

Modificar el algoritmo de Khan para calcular el orden topológico de un _DAG_, tal que recorra el grafo en profundidad.

El algoritmo tiene que ser recursivo.

Mostrar en pseudocódigo.

Mostrar paso a paso su aplicación al siguiente grafo.

```{image} ../../../imagenes/sitio/materiales/examenes/recuperatorio-parcial-1-2025-11-13/grafo-ejercicio-3.png
---
width: 100%
height: 100%
---
```

(recuperatorio-parcial-1-2025-11-13-ejercicio-4)=

## Ejercicio 4

¿Qué algoritmo se puede utilizar para detercar ciclos negativos en grafos dirigidos?

Mostrar el pseudocódigo y aplicarlo al siguiente grafo mostrando su ejecución paso a paso.

```{image} ../../../imagenes/sitio/materiales/examenes/recuperatorio-parcial-1-2025-11-13/grafo-ejercicio-4.png
---
width: 100%
height: 100%
---
```
