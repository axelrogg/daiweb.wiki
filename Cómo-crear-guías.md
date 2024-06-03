Escribir documentación no es una tarea sencilla. Transmitir un mensaje claro, conciso y visualmente atractivo toma trabajo. Este manual te proporcionará las herramientas básicas para saber cómo añadir un nuevos apartados a nuestra
[guía](https://daiweb.vercel.app/guía).

# Estructura básica

Primero entendamos cómo la daiweb reproduce cada página correspondiente a nuestra guía.

## Markdown y MDX

Markdown es un lenguaje utilizado para formatear texto. Te permite escribir usando sintaxis de texto plano y convertirlo en HTML estructuralmente válido. MDX te permite usar JSX en tu contenido Markdown. Puedes importar componentes, como gráficos interactivos o alertas, y incrustarlos dentro de tu contenido. Esto hace que escribir contenido extenso con componentes sea muy fácil. Es una forma poderosa de añadir interactividad dinámica e insertar componentes de React dentro de tu contenido.

## NextJS y MDX

Para que NextJS sea capaz de procesar archivos `mdx`, es necesario hacer ciertas configuraciones según
[la documentación de NextJS](https://nextjs.org/docs/app/building-your-application/configuring/mdx).
Veamos cómo está configurado la daiweb:

### Dependencias

Lo primero que tenemos que saber es que necesitamos ciertos paquetes que nos permiten configurar, crear y procesar contenido `mdx`:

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

Es esto le dice a NextJS que procese archivos Markdown y MDX (además de los de typescript, por supuesto).

Ahora prestemos atención a las siguientes líneas:

```javascript
const withMdx = nextMDX();  // <--- Nos permite añadir extensiones de MDX en el futuro (más de esto luego)
const nextConfig = withMdx(nextConfigBase);
```

Esto permite poder añadir *plugins* a nuestro intérprete de MDX (no hay ningún *plugin* por ahora, por eso no pasamos ningún argumento a `nextMDX`).

### `mdx-components.tsx`

Para que la daiweb muestre nuestras guías en un formato correcto, el contenido de un archivo MDX debe ser transformado a HTML. El lugar donde se encuentra la información necesaria para modificar el aspecto visual de los elementos HTML que aparecen en las guías se encuentran en el archivo localizado en `src/mdx-components.tsx`.

El esqueleto de este archivo es el siguiente:

```javascript
import type { MDXComponents } from "mdx/types";

export function useMDXComponents(components: MDXComponents): MDXComponents {
    return {
        h1: ({ children }) => (
            <h1 className="mb-4 text-4xl font-bold">{children}</h1>
        ),
        // Más componentes debajo
        ...components,
    };
}
```

Nuestro archivo solo tiene una función, `useMDXComponents`. Esta devuelve un objeto con todas las propiedades, cuyos nombres son iguales a los elementos HTML que se verán en la web. Para saber cómo modificar cada uno de ellos, ver más abajo.

# React en nuestros archivos de MDX

Muchas veces, el texto por sí mismo no es suficiente para transmitir el mensaje que queremos. Esta es la ventaja de MDX. Poder añadir componentes de React directamente en un archivo MDX hace que una guía no tenga ningún tipo de límite en cuanto a su contenido. Sin embargo, esto no quiere decir que deberíamos utilizar tantos componentes como queramos. Mientras más componentes añadimos, más difícil es leer, entender y mantener el contenido de una guía.

Las guías solo deberán tener componentes especialmente creados para ellas. En los siguientes apartados, veremos los diferentes componentes que tenemos a nuestra disposición, cuándo utilizarlos y cómo crear componentes nuevos. Además, tenemos una guía que debería responder a la pregunta "¿debería crear un nuevo componente?".

## Componentes básicos

Definiré un componente básico como todo aquel que se crea por defecto cuando se convierte Markdown a elementos HTML. Estos pueden ser `div`, `p`, `a`, entre otros.

>   [!IMPORTANT]
>   No añadas estos elementos directamente en un archivo .mdx.

Añadir alguno de estos elementos directamente en un archivo .mdx, causará que tu *pull request* sea automáticamente rechazado. Sin excepciones.

Para controlar el aspecto visual sobre estos elementos, deberás modificar la forma en la que NextJS convierte Markdown.

## ¿Cómo personalizar el estilo de un componente HTML?

La estilización de los componentes HTML generados a partir del contenido MDX se encuentra en el archivo `src/mdx-components.tsx`.

```javascript
import type { MDXComponents } from "mdx/types";

export function useMDXComponents(components: MDXComponents): MDXComponents {
    return {
        h1: ({ children }) => (
            <h1 className="mb-4 text-4xl font-bold">{children}</h1>
        ),
        // Más componentes debajo
        ...components,
    };
}
```

Todos los componentes HTML que queremos personalizar deberán ser propiedades del objecto que devuelve la función `useMDXComponents`. Usando TailwindCSS podemos modificar el contenido del _prop_ `className`. Por ejemplo, añade la clase `text-red-600` de la siguiente manera:

```javascript
import type { MDXComponents } from "mdx/types";

export function useMDXComponents(components: MDXComponents): MDXComponents {
    return {
        h1: ({ children }) => (
            <h1 className="mb-4 text-4xl font-bold text-red-600">{children}</h1> // <---- Convierte el color del h1 a rojo.
        ),
        // Más componentes debajo
        ...components,
    };
}
```

¿Notas el resultado? Eso es todo. Así modificamos el estilo de un componente.

>   [!WARNING]
>   Cambiar el aspecto de los componentes HTML es muy sencillo. Sin embargo, esto no debería ser tu primera opción si hay algo que no se ve como quieres. Si crees que algo no luce como deseas con los componentes que tenemos por defecto, quizás hay alguna mejor forma de expresar tus ideas.

## ¿Cómo crear tu propio componente?

Si sientes que los componentes actuales no son suficientes, puedes añadir componentes personalizados. Por ejemplo, nosotros ya utilizamos uno: `Callout`. Para crear uno deberás crear un componente de React, importarlo en tu guía MDX y usarlo donde quieras. Simple.

Si no tienes muy claro cómo crear un componente de React, puedes seguir [guía oficial de React](https://es.react.dev/learn/your-first-component).

>   [!WARNING]
>   Añadir componentes personalizados debe ser tu último recurso. Si no justificas bien la necesidad de crear un nuevo componente, tu _pull request_ será rechazado. Esto es porque todas las guías deben ser minimalistas. Menos caos, más claridad.