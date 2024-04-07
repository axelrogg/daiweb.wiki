Escribir documentación no es una tarea sencilla. Transmitir un mensaje claro, conciso y visualmente atractivo toma trabajo. Esta guía te proporcionará las herramientas básicas para saber cómo añadir un nuevos apartados a nuestra
[página de documentación](https://daiweb.vercel.app/docs).

>   [!IMPORTANT]
>   Esta guía trata sobre cómo escribir documentación que aparece en la página de la DAI, no la documentación interna de este repositorio.

# Estructura

Primero entendamos cómo la daiweb reproduce cada página correspondiente a la documentación.

## Markdown y MDX

Markdown es un lenguaje utilizado para formatear texto. Te permite escribir usando sintaxis de texto plano y convertirlo en HTML estructuralmente válido. MDX te permite usar JSX en tu contenido Markdown. Puedes importar componentes, como gráficos interactivos o alertas, y incrustarlos dentro de tu contenido. Esto hace que escribir contenido extenso con componentes sea muy fácil. Es una forma poderosa de añadir interactividad dinámica e incrustar componentes de React dentro de tu contenido.

Afortunadamente, NextJS admite tanto contenido MDX local dentro de tu aplicación como archivos MDX remotos que se obtienen dinámicamente de un servidor. En el contexto de la documentación en la daiweb, los archivos `.mdx` se encuentran en el repositorio. Es decir, no tenemos que comunicarnos con ningún servidor para acceder a su contenido.

## NextJS y MDX

Para que NextJS sea capaz de procesar archivos `mdx`, es necesario hacer ciertas configuraciones según
[su propia guía](https://nextjs.org/docs/app/building-your-application/configuring/mdx).
Veamos cómo está configurado la daiweb:

### Dependencias

Lo primero que tenemos que saber, es que necesitamos ciertos paquetes que nos permiten configurar, crear y procesar contenido `mdx`:

   -   `@next/mdx`
   -   `@mdx-js/loader`
   -   `@mdx-js/react`
   -   `@types/mdx`

### `next.config.mjs`

Si vemos el archivo `next.config.mjs`, podemos ver que hay unas cuantas líneas cuyo propósito es configurar NextJS para empezar a utilizar `.mdx`:

```javascript
const nextConfigBase = {
    // configuraciones previas...
    pageExtensions: ["md", "mdx", "tsx", "ts"],     // <------ Nota el "md" y el "mdx"
    // resto de nuestra configuración...
};
// resto del archivo...
```

Es esto le dice a NextJS interpretar archivos Markdown y MDX (además de los de typescript, por supuesto).

Ahora prestemos atención a las siguientes líneas:

```javascript
const withMdx = nextMDX();  // <--- Nos permite poder añadir extensiones en el futuro 
const nextConfig = withMdx(nextConfigBase);
```

Esto permite poder añadir *plugins* a nuestro intérprete de MDX (no hay ningún *plugin* por ahora, por eso pasamos ningún argumento a `nextMDX`).

## React en nuestros archivos de MDX

Muchas veces, el texto por sí mismo no es suficiente para transmitir el mensaje que queremos. Esta es la ventaja de MDX. Poder añadir componentes de React directamente en un archivo MDX hace que la documentación no tenga ningún tipo de límite en cuanto a su contenido. Sin embargo, esto no quiere decir que deberíamos utilizar tantos componentes como queramos. Mientras más componentes añadimos a nuestros archivos de documentación, más difícil es leer, entender y mantener su contenido.

Por eso, la documentación solo debería tener componentes especialmente creados para ella. En los siguientes apartados, veremos los diferentes componentes que tenemos a nuestra disposición, cuándo utilizarlos y cómo crear componentes nuevos. Además tenemos una guía que debería responder a la pregunta "¿debería crear un nuevo componente?".

### Componentes básicos

Definiré un componente básico como todo aquel que se crea por defecto cuando se convierte Markdown a elementos HTML. Estos pueden ser `div`, `p`, `a`, entre otros.

>   [!IMPORTANT]
>   No añadas estos elementos directamente en un archivo .mdx.

Añadir alguno de estos elementos directamente en un archivo .mdx, causará que tu *pull request* sea automáticamente rechazado. Sin excepciones.

Para controlar el aspecto visual sobre estos elementos, deberás modificar la forma en la que NextJS convierte Markdown.

### Componentes personalizados

### ¿Cómo crear tu propio componente?