# Estructuras de Datos - Recuperatorio Segundo Parcial - 19/11/2024

(recuperatorio-parcial-2-2024-11-19-ejercicio-1)=

## Ejercicio 1

Escribir una función en Python `extraer_texto()` que reciba un nodo XML que no tiene nodos anidados y devuelva un texto. Usar expresiones regulares. Se puede suponer que siempre tiene texto.

Si el nodo está mal formado tiene que levantar una excepción.

Ejemplos:

```python
texto_1: str = extraer_texto("<titulo>El Quijote</titulo>") # —> "El Quijote"
texto_2: str = extraer_texto('<libro id="1" precio=300>XML from Scratch</libro>') # -> "XML from Scratch"
texto_3: str = extraer_texto("<p>Conocé qué números.</p>") # —> "Conocé qué números."
texto_4: str = extraer_texto("<p>Conocé qué números.</a>") # —> TypeError("Nodo mal formado")
```

(recuperatorio-parcial-2-2024-11-19-ejercicio-2)=

## Ejercicio 2

Dado el siguiente RSS con noticias:

```xml
<rss xmlns:dc="http://purl.org/dc/elements/1.1/"
  xmlns:content="http://purl.org/rss/1.0/modules/content/"
  xmlns:atom="http://www.w3.org/2005/Atom" version="2.0">
  <channel>
    <title><![CDATA[Clarin.com - Home - Lo último]]></title>
    <description><![CDATA[Clarin.com - Home - Lo último]]></description>
    <link>https://www.clarin.com/</link>
    <generator>RSS for Node</generator>
    <lastBuildDate>Mon, 18 Nov 2024 14:01:05 +0000</lastBuildDate>
    <copyright><![CDATA[Copyright 1996-2024 Clarin.com - All rights reserved]]></copyright>
    <language><![CDATA[es-AR]]></language>
    <ttl>10</ttl>
    <item>
      <title>
        <![CDATA[¿Por qué algunos hombres tienen nuez de Adán y las mujeres no? Se revela el misterio]]>
      </title>
      <description>
        <![CDATA[<ul><li>También llamada "manzana de Adán", este término tiene su origen en una antigua leyenda griega.</li><li>A las mujeres no se les ve y a algunos hombres se les nota mucho más que a otros.</li></ul>]]>
      </description>
      <link>https://www.clarin.com/internacional/..._WIYTRApfUE.html</link>
      <guid isPermaLink="true">https://www.clarin.com/.../..._WIYTRApfUE.html</guid>
      <pubDate>Mon, 18 Nov 2024 14:01:02 +0000</pubDate>
      <enclosure url="https://www.clarin.com/img/2024/11/11/YsXk3bqGH_1200x630__1.jpg"
        length="0" type="image/jpg" />
      <dc:creator>Clarin.com - Home</dc:creator>
    </item>
    <item>
      <title>
        <![CDATA[Quiniela de la Provincia: los hombres juegan más que las mujeres]]>
      </title>
      <description>
        <![CDATA[<p>Conocé qué números salieron hoy a la cabeza y todo lo que necesitás saber. A cruzar los dedos.</p>]]>
      </description>
      <link>https://www.clarin.com/.../..._8LEEIRmiDs.html</link>
      <guid isPermaLink="true">https://www.clarin.com/.../..._8LEEIRmiDs.html</guid>
      <pubDate>Mon, 18 Nov 2024 14:00:01 +0000</pubDate>
      <enclosure url="https://www.clarin.com/img/2020/06/30/7Q57WRXhE_1200x630__1.jpg"
        length="0" type="image/jpg" />
      <dc:creator>Clarin.com - Home</dc:creator>
    </item>
  </channel>
</rss>
```

Se pide escribir una función en Python que reciba un archivo `rss.xml` y devuelva una lista con todos los títulos de los ítems.

Considerar que los títulos vienen dentro de CDATA.

Debería devolver:

```python
[
  "¿Por qué algunos hombres tienen nuez de Adán y las mujeres no? Se revela el misterio",
  "Quiniela de la Provincia: los hombres juegan más que las mujeres"
]
```

(recuperatorio-parcial-2-2024-11-19-ejercicio-3)=

## Ejercicio 3

Dada la lista de títulos que devuelve la función del {ref}`recuperatorio-parcial-2-2024-11-19-ejercicio-2` se pide escribir una función en Python que tome dicha lista y genere un índice invertido (sin incluir _stop words_ y sin lematizar, pasando todo a minúsculas y eliminando tildes) donde la posición en la lista del título es el número de documento. El índice invertido tiene que ser un diccionario de Python:

```python
ii: dict = {
  "hombres": [0, 1],
  "nuez": [0],
  "adan": [0],
  "mujeres": [0, 1],
  "revela": [0],
  "misterio": [0],
  "quiniela": [1],
  "provincia": [1],
  "juegan": [1],
  "mas": [1]
}
```

```{admonition} Tip
---
class: tip
---
`from nltk.corpus import stopwords`
`stop_words = frozenset(stopwords.words("spanish"))`
```

(recuperatorio-parcial-2-2024-11-19-ejercicio-4)=

## Ejercicio 4

Escribir una función en Python que dada una dirección HTTP de un feed RSS lo consulte en línea y lo guarde en el archivo `rss.xml`.

Por ejemplo:

```python
obtener_rss("https://www.clarin.com/rss/lo-ultimo/")
```

Tiene que guardar en el disco el archivo `rss.xml` con el contenido obtenido.
