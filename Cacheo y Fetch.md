# Uso de Fetch en Next.js 15

En Next.js 15, `fetch` es una herramienta clave para realizar solicitudes HTTP y obtener datos desde APIs externas o internas. A diferencia de versiones anteriores, Next.js 15 introduce mejoras en la forma en que se maneja el `fetch`, especialmente en el contexto de la renderización del lado del servidor (SSR) y la generación estática (SSG).

## ¿Qué son SSR, SSG e ISG?

- **SSR (Server-Side Rendering)**: Es una técnica en la que las páginas se renderizan en el servidor en cada solicitud. Esto significa que el HTML completo se genera en el servidor y se envía al cliente, lo que puede mejorar el SEO y la experiencia del usuario al proporcionar contenido completamente renderizado desde el inicio.

- **SSG (Static Site Generation)**: Es un método en el que las páginas se generan de forma estática en el momento de la construcción (build time). Estas páginas se sirven como archivos HTML estáticos, lo que resulta en tiempos de carga más rápidos y una mejor escalabilidad. SSG es ideal para contenido que no cambia con frecuencia.

- **ISG (Incremental Static Generation)**: Es una extensión de SSG que permite revalidar y actualizar páginas estáticas de manera incremental. Con ISG, puedes definir un intervalo de tiempo para que las páginas estáticas se regeneren automáticamente en el servidor sin necesidad de reconstruir toda la aplicación.

### Diferencias entre SSR, SSG e ISG

La principal diferencia entre estas técnicas radica en el momento y la frecuencia con la que se genera o actualiza el HTML:

- **SSR**: El HTML se genera dinámicamente en el servidor cada vez que un usuario realiza una solicitud.
- **SSG**: El HTML se genera una vez durante el proceso de construcción y se reutiliza para todas las solicitudes posteriores.
- **ISG**: El HTML se genera inicialmente durante la construcción, pero puede ser revalidado y actualizado de manera incremental según un intervalo de tiempo definido.

### ¿Cómo se distinguen en Next.js?

En Next.js, puedes distinguir entre SSR, SSG e ISG según la función que utilices para obtener datos:

- **SSR**: Se implementa usando la función `getServerSideProps`. Esta función se ejecuta en el servidor en cada solicitud.
- **SSG**: Se implementa usando la función `getStaticProps`. Esta función se ejecuta en el momento de la construcción y genera páginas estáticas.
- **ISG**: También se implementa usando `getStaticProps`, pero con la opción `revalidate`. Esto permite definir un intervalo de tiempo (en segundos) para que las páginas estáticas se regeneren automáticamente en el servidor.

Ejemplo de ISG:
```javascript
export async function getStaticProps() {
    const res = await fetch("https://api.example.com/data");
    const data = await res.json();

    return {
        props: {
            data,
        },
        revalidate: 60, // Revalida cada 60 segundos
    };
}
```

Con ISG, puedes combinar los beneficios de SSG (rendimiento y escalabilidad) con la capacidad de mantener los datos actualizados sin necesidad de reconstruir toda la aplicación.

## ¿Qué es `fetch`?

`fetch` es una función nativa de JavaScript que permite realizar solicitudes HTTP. Es ampliamente utilizada para interactuar con APIs RESTful y obtener datos en formato JSON, aunque también puede manejar otros tipos de datos.

1. **Soporte para SSR y SSG**: En Next.js 15, `fetch` se puede usar tanto en el servidor como en el cliente. Esto significa que puedes obtener datos antes de renderizar una página o directamente desde el navegador.

2. **Caché Automática**: Next.js 15 introduce un sistema de caché inteligente para `fetch`. Por defecto, las solicitudes realizadas con `fetch` en el servidor se almacenan en caché para mejorar el rendimiento. Puedes controlar este comportamiento con opciones como `cache` y `revalidate`.

3. **Configuración de Revalidación**: Puedes usar la opción `revalidate` para definir cada cuánto tiempo se debe actualizar la caché. Esto es útil para datos que cambian con frecuencia.

4. **Compatibilidad con Edge Runtime**: `fetch` es compatible con el entorno de ejecución en el borde (Edge Runtime), lo que permite realizar solicitudes rápidas y eficientes desde ubicaciones cercanas al usuario.

## Opciones de Caché en `fetch`

Next.js 15 ofrece varias opciones para controlar el comportamiento de la caché al usar `fetch`. Estas opciones permiten optimizar el rendimiento y definir cómo y cuándo se deben reutilizar o actualizar los datos obtenidos. A continuación, se describen las principales opciones:

### 1. `cache`
La opción `cache` permite especificar si la solicitud debe ser almacenada en caché o no. Los valores posibles son:

- **`force-cache`**: Fuerza el uso de la caché para todas las solicitudes. Si los datos ya están en la caché, se reutilizan sin realizar una nueva solicitud.
- **`no-store`**: Desactiva completamente la caché. Cada solicitud se realiza directamente al servidor, asegurando que los datos sean siempre los más recientes.

### 2. `revalidate`
La opción `revalidate` define el tiempo (en segundos) después del cual la caché debe ser invalidada y los datos deben ser actualizados. Esto es útil para datos que cambian con frecuencia pero no necesitan ser actualizados en tiempo real.

Ejemplo:
```javascript
fetch("https://api.example.com/data", {
    next: { revalidate: 60 }, // Revalida cada 60 segundos
});
```

### 3. `tags`
La opción `tags` permite etiquetar las solicitudes de `fetch` para invalidar la caché de manera específica. Esto es útil cuando necesitas controlar la invalidación de caché basada en eventos o cambios en los datos.

Ejemplo:
```javascript
fetch("https://api.example.com/data", {
    next: { tags: ["user-data"] },
});
```

### 4. `stale-while-revalidate`
Aunque no es una opción directa de `fetch`, este comportamiento se puede implementar para servir datos almacenados en caché mientras se realiza una solicitud en segundo plano para actualizar los datos. Esto mejora la experiencia del usuario al reducir los tiempos de espera.

### 5. `headers`
Puedes usar encabezados HTTP específicos para controlar el comportamiento de la caché, como `Cache-Control`. Por ejemplo:
```javascript
fetch("https://api.example.com/data", {
    headers: {
        "Cache-Control": "max-age=3600", // Los datos se almacenan en caché durante 1 hora
    },
});
```

### 6. Combinación de Opciones
Puedes combinar varias opciones para personalizar completamente el comportamiento de la caché según tus necesidades. Por ejemplo:
```javascript
fetch("https://api.example.com/data", {
    next: { revalidate: 30, tags: ["product-data"] },
    cache: "force-cache",
});
```

Estas opciones te permiten aprovechar al máximo el sistema de caché de Next.js 15, optimizando el rendimiento y asegurando que los datos sean actualizados de manera eficiente.
## Ejemplo Básico de Uso

A continuación, un ejemplo de cómo usar `fetch` en una página de Next.js 15:

```javascript
// filepath: pages/index.js
export async function getStaticProps() {
  const res = await fetch("https://api.example.com/data", {
    next: { revalidate: 10 }, // Revalida cada 10 segundos
  });
  const data = await res.json();

  return {
    props: {
      data,
    },
  };
}

export default function Home({ data }) {
  return (
    <div>
      <h1>Datos desde la API</h1>
      <pre>{JSON.stringify(data, null, 2)}</pre>
    </div>
  );
}
```
