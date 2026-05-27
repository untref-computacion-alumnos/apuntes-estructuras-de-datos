# Estructuras de Datos - Recuperatorio Segundo Parcial - 18/11/2025

(recuperatorio-parcial-2-2025-11-18-ejercicio-1)=

## Ejercicio 1

Dado un índice invertido que cabe en memoria y que cuenta con el siguiente método:

- `buscar(palabra)`: Busca una palabra y devuelve un conjunto de `doc_id` y el diccionario. `dict_doc` cuyas claves son los `doc_id` y cuyo valor son los nombres de los documentos.

Se pide implementar un programa que permita realizar búsquedas más complejas utilizando los operadores _AND_ y _OR_.

Por ejemplo con $\text{palabra\_1 OR palabra\_2 AND palabra\_3}$.

Tiene que devolver un conjunto de nombres de documentos que cumplan con la consigna.

(recuperatorio-parcial-2-2025-11-18-ejercicio-2)=

## Ejercicio 2

Escribir una expresión regular que valide fechas entre el primero de enero de 202# y el 28 de febrero del año 202#, donde si el año es bisiesto (2020, 2024 y 2028) febrero puede tener 29 días.

El formato de la fecha es `dd/mm/aaaa`.

(recuperatorio-parcial-2-2025-11-18-ejercicio-3)=

## Ejercicio 3

Implementar un _spider_ en Python utilizando el framework `Scrapy` para rastrear el sitio web `https://quotes.toscrape.com/` y extraer contenido clave, manejando la paginación y la estructura de datos.

El scraper tiene que obtener las siguientes etiquetas:

- `text`: La frase o cita completa.
- `author`: El nombre completo del autor.
- `tags`: Una lista de todas las etiquetas (tags) asociadas a la cita.

```{admonition} Nota
---
class: tip
---
Usar selectores XML para obtener los datos.
```

El scraper tiene que empezar por `https://quotes.toscrape.com/page/1/` y cuando no encuentre más enlaces `next`, termina.

```xml
<div class="quote" itemscope itemtype="http://schema.org/CreativeWork">
  <span class="text" itemprop="text">“It is our choices, Harry, that show what we truly are, far more than our abilities.”</span>
  <span> by <small class="author" itemprop="author">J.K. Rowling</small>
    <a ref="/author/J-K-Rowling">(about)</a>
  </span>
  <div class="tags"> Tags: <meta class="keywords" itemprop="keywords" content="abilities,choices" />
    <a class="tag" href="/tag/abilities/page/1/">abilities</a>
    <a class="tag" href="/tag/choices/page/1/">choices</a>
  </div>
</div>
<div>
  <nav>
    <ul class="pager">
      <li class="next">
        <a href="/page/2/">Next <span aria-hidden="true">&rarr;</span></a>
      </li>
    </ul>
  </nav>
</div>
```

```python
class CitasSpider(scrapy.Spider):
  name: str = "citas"
  allowed_domains: list[str] = ["quotes.toscrape.com"]
  start_urls: list[str] = ["https://quotes.toscrape.com/page/1/"]

  def parse(self, response):
    pass
```

(recuperatorio-parcial-2-2025-11-18-ejercicio-4)=

## Ejercicio 4

Explicar en qué consiste el algoritmo _Single Pass In-Memory Indexing_ (_SPIMI_) y mostrar el pseudocódigo correspondiente.
