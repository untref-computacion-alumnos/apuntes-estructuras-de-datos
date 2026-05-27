# Estructuras de Datos - Recuperatorio Segundo Parcial - 20/11/2025

(recuperatorio-parcial-2-2025-11-20-ejercicio-1)=

## Ejercicio 1

Escribir una función en Python llamada `convertir_registros_a_json(archivo_csv: str, archivo_json: str) -> None` que lea un archivo CSV, que no tiene una fila de encabezado y cuyos campos están separados por el símbolo numeral `#` y que genere un archivo JSON, donde cada registro se almacena como un diccionario de Python y todos los registros en una lista.

En el archivo CSV cada registro corresponde a una línea de un pedido y tiene el formato `producto#cantidad#precio_unitario`.

Si una línea del archivo CSV no contiene exactamente tres campos, o si los campos `cantidad` o `precio_unitario` no pueden convertirse a sus tipos esperados (entero/flotante), la función tiene que igonrar esa línea y mostrar el error por pantalla sin detener la ejecución.

Ejemplo de entrada en `datos.csv`:

```csv
Laptop#2#850.50
Mouse#5#15.99
Teclado#3#49.99
ErrorDeCampo#
Monitor#1#299.00
```

(recuperatorio-parcial-2-2025-11-20-ejercicio-2)=

## Ejercicio 2

Escribir una función en Python llamada `obtener_xml_osm(way_id)` que consulte la API de OpenStreetMap para obtener un camino o límite específico "way".

La función tiene que devolver el objeto raíz (_root_) del árbol XML parseado, o `None` en caso de un error.

El endpoint a usar es `https://api.openstreetmap.org/api/0.6/way/{way_id}`.

Ejemplo: Way ID de prueba `1275831310` (Sede Caseros I UNTREF)

```xml
<osm version="0.6" generator="CGImap 0.8.8 (api0.6)">
  <way id="1275831310" visible="true" version="1" changeset="117869389" timestamp="2022-02-24T18:04:47Z" user="UNTREF" uid="8229989">
    <tag k="addr:city" v="Caseros" />
    <tag k="addr:housenumber" v="4828;4838" />
    <tag k="addr:postcode" v="B1678ABJ" />
    <tag k="addr:street" v="602 - Valentín Gómez" />
    <tag k="amenity" v="university" />
    <tag k="name" v="UNTREF - Sede Caseros I" />
    ...
  </way>
</osm>
```

(recuperatorio-parcial-2-2025-11-20-ejercicio-3)=

## Ejercicio 3

Dado el objeto raiz (_root_) del XML anterior, escribir las expresiones XPath necesarias para:

1. Listar los valores del atributo `k` (por ejemplo, "addr:city", "addr:housenumber", etc.).
2. Listar el valor del atributo `v` para el tag cuya clave `k` es "addr:street".
3. Listar los valores del atributo `v` dentro de cualquier tag cuyo atributo `k` comience con el prefijo "addr:", "addr:city", "addr:housenumber", "addr:postcode" y "addr:street".

(recuperatorio-parcial-2-2025-11-20-ejercicio-4)=

## Ejercicio 4

Explicar para qué se usa el algoritmo _BSBI_ (_Blocked Sort-Based Indexing_).

Explicar qué hace en cada fase y escribir el pseudocódigo detallado.
