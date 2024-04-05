Gran parte de lo que hace que Markdown sea genial es que nos permite escribir texto simple para genera un resultado formateado. Para asegurarnos de que todo el equipo de autores pueda tener un buen espacio de trabajo, tu Markdown debe ser simple y consistente con todo el cuerpo de trabajo.

Buscamos mantener un buen equilibrio de estos tres objetivos:
1.   El texto fuente es legible y portable.
2.   Los archivos de Markdown son fáciles de mantener con el tiempo entre todo el equipo.
3.   La sintaxis es simple y fácil de recordar.

## Estructura básica

En general, la mayoría de los documentos se benefician de alguna variación de la siguiente estructura básica:

```Markdown
# Título del documento

Pequeña introducción.

## Tema 1

Contenido

## Ver más

- https://link.cualquiera.com
```

1.  `# Título del documento`. El primer encabezado debe ser un encabezado de nivel 1 (solo un símbolo #). El primer encabezado de nivel 1 será usado como el título de la página.
2.  `Pequeña introducción`. Solo 1-3 oraciones que proporcionen una descripción general del tema. Imagina que eres alguien que no tiene ninguna idea sobre el tema que trata tu documento. Por ejemplo, si tu documento se titula “Ampliando Foo”. La introducción debería explicar los supuestos más básicos (¿qué es foo?, ¿por qué necesitaría ampliarlo?).
3.  `## Tema 1`. El resto de tus encabezados deben empezar con el nivel 2.
4.  `## Ver más`. Pon vínculos extras al final para aquellas personas que quieran saber más.

## Límite de caracteres por línea

El límite de caracteres que debe tener una línea es 80. Los URLs largos y las tablas son normalmente los culpables de la ruptura de esta regla. Salvo estas excepciones, mantente dentro de este límite. Además sigue la sangría de la línea anterior.

```Markdown
Lorem ipsum dolor sit amet, nec eius volumus patrioque cu, nec et commodo
hendrerit, id nobis saperet fuisset ius.
 
-   Malorum moderatius vim eu. In vix dico persecuti. Te nam saperet percipitur
    interesset. Ver [documentos](https://gerrit.googlesource.com/gitiles/+/master/Documentation/markdown.md).
```

Muchas veces, insertando una nueva línea antes de un enlace largo preserva la legibilidad y minimiza el rebose de caracteres.

```Markdown
Lorem ipsum dolor sit amet. Ver
[documentos](https://gerrit.googlesource.com/gitiles/+/master/Documentation/markdown.md)
para más detalles.
```


## Encabezados

### Encabezados estilo ATX

```Markdown
## Encabezado 2
```

Los encabezados subrayados con = o - pueden ser molestos de mantener y no encajan con el resto de la sintaxis de los encabezados. Alguien podría preguntarse: ¿Qué significa `---`?

```Markdown
Encabezado - recuerdas qué nivel es esto? NO HAGAS ESTO
---------
```

### Añade un espacio a los encabezados

Prefiere el espaciado después del # y rodea los encabezados con líneas en blanco (antes y después).

```Markdown
...texto antes.

# Enzabezado 1

Texto después...
```

## Listas

### Utiliza la numeración perezosa para listas largas (_lazy numbering_)

Markdown es lo suficientemente inteligente como para producir listas enumeradas correctamente en formato HTML. Para listas largas que puedan cambiar, especialmente si tienes listas anidadas, utiliza la llamada numeración perezosa (lazy numbering):

```Markdown
1.  Foo.
1.  Bar.
    1. Foofoo.
    1. Barbar.
1.  Baz.
```

Sin embargo, si la lista es pequeña y no crees que cambie, utiliza una listas bien enumeradas, porque se ve mejor en código:

```Markdown
1.  Foo.
2.  Bar.
3.  Baz.
```

## Espaciado de listas anidadas

```Markdown
1.  Aquí hay 2 espacios luego de una lista enumerada.
    Hay 4 espacios al continuar el texo en otra línea
2.  De nuevo hay 2 espacios.

*   3 espacios luego de una viñeta.
    4 espacios al continuar el texto en la siguiente línea.
    1.  2 espacios luego de una lista enumerada.
        8 espacios para continuar el texto de una lista anidada en otra línea.
    2.  Esto luce bien.
*   3 espacios luego de una viñeta.
```

Lo siguiente funciona perfectamente, pero se ve muy desordenado.

```Markdown
- Un espacio
sin ninguna sangría para el texto que continúa en una siguiente línea.
    1. Sangría irregular... NO HAGAS ESTO.
```

Incluso cuando no hay anidamiento, utilizar 4 espacios de sangría hace que la estructura del documento sea consistente para el texto que sigue a la siguiente línea:

```Markdown
-   Foo,
    continuación.

1.  2 espacios
    y sangría de 4 espacios.
2.  De nuevo 2 espacios.
```

## Código

### En línea

Las `comillas invertidas` designan código en línea y convierten todo su contenido de forma literal. Es decir, aparecerán exactamente como fueron escritos, sin ninguna interpretación especial de Markdown.

Úsalas para pequeñas citas de código y nombre de variables:

```Markdown
Querrás ejecutar `mi_super_guay_script.sh arg1`.

Presta atención al campo `foo_bar_whammy` de esa tabla.
```

### Bloques de código

Para citas de código más largas que una sola línea, usa bloques de código:
````Markdown
```python
def Foo(self, bar):
    self.bar = bar
```
````

### Declara el lenguaje
Es buena práctica declarar explícitamente el lenguaje para evitar ambigüedades.

#### Escapa las nuevas líneas

Como la mayoría de los fragmentos de código destinados para la línea de comandos, son hechos para ser copiados y pegados directamente en un terminal, es recomendado escapar cualquier nueva línea. Usa una sola barra invertida al final de la línea:

````Markdown
```shell
bazel run :target -- --flag --foo=valorsupersupersuperlargo \
--bar=otrovalorsupersupersupersupersupersupersuperlargo
```
````

#### Anida bloques de código dentro de listas

Si necesitas un bloque de código dentro de una lista, asegúrate de utilizar 4 espacios de sangría para no romper la lista:

```Markdown
- Viñeta.

    ```c++
    int foo;
    ```

- Siguiente viñeta.
```

## Enlaces

Enlaces largos, hacen que un archivo de Markdown sea difícil de leer y romper el límite de 80 caracteres por línea. Cuando sea posible, acorta tus enlaces.

### Utiliza títulos de enlaces informativos

La sintaxis de enlace de Markdown te permite establecer un título de enlace, al que igual que HTML. Úsalo sabiamente.

Utilizar títulos como “enlace” o “aquí” no dice nada al lector cuando lee rápidamente tu documento y es una pérdida de espacio:

```Markdown
Consulta la guía de estilos para más información: [enlace](guía_de_estilos.md).
O consulta la guía de estilos [aquí](guía_de_estilos.md)
NO HAGAS ESTO
```

En su lugar, escribe la oración naturalmente y luego vuelve atrás y envuelve la frase más apropiada con el enlace:

```Markdown
Consulta la [guía de estilos](guia_de_estilos.md) para más información.
O echa un vistazo a la [guía de estilos](guía_de_estilos.md)
```

## Imágenes

Utiliza imágenes con moderación y favorece capturas de pantalla simples. Esta guía está diseñada en torno a la idea de que el texto simple ayuda a los usuarios a comunicarse mucho más rápidamente, con menos distracción para los lectores y menos pérdida de tiempo para los autores. Sin embargo, muchas veces es muy útil mostrar lo que queremos decir.

### Sintaxis

Similar a los enlaces pero comienzan con ! para denotar una referencia de imagen:

```Markdown
![diffy the kung fu review cuckoo](http://commondatastorage.googleapis.com/gerrit-static/diffy-w200.png)
```

Para las imágenes, el texto entre corchetes se incluirá como texto alternativo (*alt text*) para lectores de pantalla.

Las URL de imagen bien formadas que comienzan con https:// y http:// se usarán tal como están escritas para el atributo <img src="...">. Las URL mal formadas se reemplazarán con una referencia de datos rotos: para evitar que los navegadores intenten cargar un destino incorrecto.

Los enlaces relativos y absolutos a archivos de imagen dentro del repositorio Git (como ../images/banner.png) se resuelven durante el renderizado mediante la inserción de la codificación base64 de la imagen utilizando un URI de datos. Solo se admiten los formatos de imagen PNG (.png), JPEG (.jpg o .jpeg), GIF (.gif) y WebP (*.webp) cuando se hacen referencia desde el repositorio Git.

## Favorece Markdown sobre HTML

Por favor, favorece la sintaxis estándar de Markdown siempre que sea posible y evita los "hacks" de HTML. Si no puedes lograr lo que deseas, reconsidera si realmente lo necesitas. Excepto para tablas grandes, Markdown cubre casi todas las necesidades.

Cada fragmento en HTML o Javascript reduce la legibilidad y portabilidad. Esto, a su vez, limita la utilidad de las integraciones con otras herramientas, que pueden presentar el código como texto simple.