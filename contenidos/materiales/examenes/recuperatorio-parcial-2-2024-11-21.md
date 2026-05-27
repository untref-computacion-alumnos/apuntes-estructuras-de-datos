# Estructuras de Datos - Recuperatorio Segundo Parcial - 21/11/2024

(recuperatorio-parcial-2-2024-11-21-ejercicio-1)=

## Ejercicio 1

Escribir una función `href_mails()` en Python que reciba el siguiente archivo `mails.xml` con el formato dado:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<feed>
  <title>Gmail - Inbox for mafranzone@untref.edu.ar</title>
  <tagline>New messages in your Gmail Inbox</tagline>
  <fullcount>3280</fullcount>
  <link rel="alternate" href="https://mail.google.com/mail" type="text/html" />
  <modified>2024-11-18T15:10:16Z</modified>
  <entry>
    <title>Martin, did this researcher author this publication?</title>
    <summary>Did Rosita Wachenchauzer author this publication with you? Help Rosita complete their
      profile by telling us if they wrote this publication Did Rosita Wachenchauzer author this
      publication with you?</summary>
    <link rel="alternate"
      href="https://mail.google.com/mail?account_id=mafranzone@untref.edu.ar&amp;message_id=1933fd304b588c3d&amp;view=conv&amp;extsrc=atom"
      type="text/html" />
    <modified>2024-11-18T15:10:14Z</modified>
    <issued>2024-11-18T15:10:14Z</issued>
    <id>tag:gmail.google.com,2004:1816073458624793661</id>
    <author>
      <name>ResearchGate</name>
      <email>no-reply@researchgatemail.net</email>
    </author>
  </entry>
  <entry>
    <title>"Elecciones en la UBA"</title>
    <summary>Rosita wrote: La última semana de noviembre hay elecciones en la facultad de ingeniería</summary>
    <link rel="alternate"
      href="https://mail.google.com/mail?account_id=mafranzone@untref.edu.ar&amp;message_id=1933e97bae0d6c2c&amp;view=conv&amp;extsrc=atom"
      type="text/html" />
    <modified>2024-11-18T09:25:51Z</modified>
    <issued>2024-11-18T09:25:51Z</issued>
    <id>tag:gmail.google.com,2004:1816051792170806316</id>
    <author>
      <name>Rosita Wachenchauzer</name>
      <email>rw@gmail.com</email>
    </author>
  </entry>
  <entry>
    <title>52 JAIIO</title>
    <summary>Las Jornadas Argentinas de Informática (JAIIO) se realizan desde 1961, organizadas por
      la Sociedad Argentina de Informática (SADIO).</summary>
    <link rel="alternate"
      href="https://mail.google.com/mail?account_id=mafranzone@untref.edu.ar&amp;message_id=1933c2c66921bcdf&amp;view=conv&amp;extsrc=atom"
      type="text/html" />
    <modified>2024-11-17T22:09:23Z</modified>
    <issued>2024-11-17T22:09:23Z</issued>
    <id>tag:gmail.google.com,2004:1816009232183573727</id>
    <author>
      <name>Rosita Wachenchauzer</name>
      <email>rw@gmail.com</email>
    </author>
  </entry>
</feed>
```

Y devuelva una lista con los valores de los atributos `@href` de todos los nodos links.

Por ejemplo:

```python
links: list[str] = href_mails("mails.xml")

# [
#   "https://mail.google.com/mail?...&message_id=1933fd304b588c3d&view=conv&extsrc=atom",
#   "https://mail.google.com/mail?...&message_id=1933e97bae0d6c2c&view=conv&extsrc=atom",
#   "https://mail.google.com/mail?...&message_id=1933c2c66921bcdf&view=conv&extsrc=atom"
# ]
```

(recuperatorio-parcial-2-2024-11-21-ejercicio-2)=

## Ejercicio 2

Escribir una función `id_mails()` en Python que reciba la lista que devuelve la función del {ref}`recuperatorio-parcial-2-2024-11-21-ejercicio-1` y devuelva una lista con el valor de los `message_id`.

Usar expresiones regulares.

Por ejemplo:

```python
id_mensajes: list[str] = id_mails(links)

# [
#   "1933fd304b588c3d",
#   "1933e97bae0d6c2c",
#   "1933c2c66921bcdf"
# ]
```

(recuperatorio-parcial-2-2024-11-21-ejercicio-3)=

## Ejercicio 3

Escribir una función en Python que reciba una lista de tuplas, donde el primer elemento de la tupla es el `message_id` y el segundo un resumen de un correo electrónico y genere un índice invertido (sin incluir _stop words_ y sin lematizar, pasando todo a minúsculas y eliminando tildes) con todas las palabras de los resúmenes.

Como paso intermedio, antes de generar el índice, tiene que generar una lista de tuplas `(palabra, message_id)`.

Por ejemplo:

```python
primera_lista: list[tuple] = [
  ("1933fd304b588c3d", "Did Rosita Wachenchauzer author this publication with you? Help Rosita complete their profile by telling us if they wrote this publication Did Rosita Wachenchauzer author this publication with you?"), 
  ("1933e97bae0d6c2c", "Rosita wrote: La última semana de noviembre hay elecciones en la facultad de ingeniería"),
  ("1933c2c66921bcdf", "Las Jornadas Argentinas de Informática (JAIIO) se realizan desde 1961, organizadas por la Sociedad Argentina de Informática (SADIO).")
]

lista_intermedia: list[tuple] = [
  ("rosita", "1933fd304b588c3d"),
  ("wachenchauzer", "1933fd304b588c3d"),
  ("author", "1933fd304b588c3d"),
  ("publication", "1933fd304b588c3d"),
  ("help", "1933fd304b588c3d"),
  ("rosita", "1933e97bae0d6c2c"),
  ("complete", "1933fd304b588c3d"),
  ("profile", "1933fd304b588c3d"),
  ("telling", "1933fd304b588c3d"),
  ("wrote", "1933fd304b588c3d"),
  ("publication", "1933fd304b588c3d"),
  ("rosita", "1933e97bae0d6c2c"),
  ("wrote", "1933e97bae0d6c2c"),
  ("ultima", "1933e97bae0d6c2c"),
  ("semana", "1933e97bae0d6c2c"),
  ("noviembre", "1933e97bae0d6c2c"),
  ("elecciones", "1933e97bae0d6c2c"),
  ("facultad", "1933e97bae0d6c2c"),
  ("ingenieria", "1933e97bae0d6c2c"),
  ("jornadas", "1933c2c66921bcdf"),
  ("argentinas", "1933c2c66921bcdf"),
  ("informatica", "1933c2c66921bcdf"),
  ("jaiio", "1933c2c66921bcdf"),
  ("realizan", "1933c2c66921bcdf"),
  ("1961", "1933c2c66921bcdf"),
  ("organizadas", "1933c2c66921bcdf"),
  ("sociedad", "1933c2c66921bcdf"),
  ("argentina", "1933c2c66921bcdf"),
  ("informatica", "1933c2c66921bcdf"),
  ("sadio", "1933c2c66921bcdf")
]
```

```{admonition} Tip
---
class: tip
---
`from nltk.corpus import stopwords`
`stop_words = frozenset(stopwords.words("spanish") + stopwords.words("english"))`
```

(recuperatorio-parcial-2-2024-11-21-ejercicio-4)=

## Ejercicio 4

Escribir un programa que reciba la lista de URLs generada en el punto 1 y visite en línea cada página y guarde cada documento en disco, con nombres `mail1.html`, `mail2.html`, `mail3.html`, etc.
