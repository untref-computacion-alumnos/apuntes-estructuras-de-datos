# Estructuras de Datos - Final Regular - 20/02/2024

(final-regular-2024-02-20-ejercicio-1)=

## Ejercicio 1

Explicar por qué el algoritmo de Dijkstra no se tiene que aplicar en grafos dirigidos que contengan aristas con pesos negativos.

Dibujar un grafo donde falle el algoritmo de Dijkstra.

(final-regular-2024-02-20-ejercicio-2)=

## Ejercicio 2

En un archivo CSV se encuentra información de un grafo, como matriz de adyacencia. El archivo tiene como encabezado el nombre de los vértices y en cada fila se representa el peso de las aristas.

Escribir una función en Python que lea dicho archivo de disco y devuelva un diccionario que representa al grafo como listas de adyacencias, donde la clave es el nombre del vértice origen y el valor una lista de tuplas de la forma `(vertice_destino, peso)`.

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

(final-regular-2024-02-20-ejercicio-3)=

## Ejercicio 3

Dado el siguiente XML:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<geografia>
  <continentes>
    <continente nombre="Europa">
      <pais>España</pais>
      <pais>Francia</pais>
      <pais>Suiza</pais>
    </continente>
    <continente nombre="América">
      <pais>Argentina</pais>
      <pais>Jamaica</pais>
      <pais>Uruguay</pais>
    </continente>
  </continentes>
  <paises>
    <pais nombre="España">
      <sistema>monarquía</sistema>
      <superficie>504645</superficie>
      <moneda>euro</moneda>
      <moneda antigua="antigua">peseta</moneda>
      <idioma>español</idioma>
    </pais>
    <pais nombre="Francia">
      <sistema>república</sistema>
      <superficie>675417</superficie>
      <moneda>euro</moneda>
      <moneda antigua="antigua">franco francés</moneda>
      <idioma>francés</idioma>
    </pais>
    <pais nombre="Suiza">
      <sistema>república</sistema>
      <superficie>41290</superficie>
      <moneda>franco suizo</moneda>
      <idioma>francés</idioma>
    </pais>
    <pais nombre="Uruguay">
      <sistema>república</sistema>
      <superficie>176215</superficie>
      <moneda>peso uruguayo</moneda>
      <idioma>español</idioma>
    </pais>
    <pais nombre="Argentina">
      <sistema>república</sistema>
      <superficie>2780400</superficie>
      <moneda>peso argentino</moneda>
      <idioma>español</idioma>
    </pais>
    <pais nombre="Jamaica">
      <sistema>monarquía</sistema>
      <superficie>10991</superficie>
      <moneda>dólar jamaicano</moneda>
      <idioma>inglés</idioma>
    </pais>
  </paises>
  <rios>
    <rio>
      <nombre>Uruguay</nombre>
      <pais>Argentina</pais>
      <pais>Uruguay</pais>
    </rio>
  </rios>
</geografia>
```

Escribir expresiones XPath que devuelvan:

1. Todos los países que tienen como moneda al euro.
2. Los nombres de los ríos europeos (ríos que atraviesan países en el continente europeo).
3. Superficie de los países por donde pasa el río Uruguay.

(final-regular-2024-02-20-ejercicio-4)=

## Ejercicio 4

Escribir una expresión regular para validar contraseñas, las cuales tienen que cumplir con los siguientes requisitos:

1. Tiene que contener al menos un dígito `[0-9]`.
2. Tiene que contener al menos una letra minúscula `[a-zñ]`.
3. Tiene que contener al menos una letra mayúscula `[A-ZÑ]`.
4. Tiene que contener al menos un caracter especial `[*.!@#$%^&(){}[]:;<>,.?/~_+-=|\]`.
5. Tiene que tener una longitud de entre 8 y 32 caracteres.

(final-regular-2024-02-20-ejercicio-5)=

## Ejercicio 5

Dado el siguiente diccionario cuyas claves son el título del documento y el valor el contenido del mismo:

```json
{
  "doc1": "el perro y el gato viven en la casa",
  "doc2": "el perro juega con la pelota",
  "doc3": "la pelota es amarilla",
  "doc4": "el gato juega con la pelota y el perro juega con el gato"
}
```

1. Mostrar la matriz de incidencia.
2. Resolver las siguientes consultas booleanas y justificar:
   1. Todos los documentos donde aparezca la palabra perro pero no gato.
   2. Todos los documentos que no tengan la palabra amarilla.
   3. Todos los documentos donde se encuentre la palabra pelota o gato.
