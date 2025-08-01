# Rutas y Métodos de Renderizado en Next.js

En este archivo se explican los distintos tipos de rutas y cómo responde la aplicación según el método de renderizado que utiliza:

## Tabla de Rutas

Cada línea representa una ruta con detalles sobre el tamaño del archivo y el tamaño del JavaScript inicial cargado:

```
Route (app)                                 Size  First Load JS  
┌ ○ /                                      145 B         101 kB  
├ ○ /_not-found                            145 B         101 kB  
├ ƒ /[...notfound]                         145 B         101 kB  
├ ○ /dashboard/counter                     488 B         102 kB  
├ ○ /dashboard/main                        145 B         101 kB  
├ ƒ /dashboard/pockemon/[id]               172 B         107 kB  
└ ○ /dashboard/pockemons                   185 B         110 kB  
+ First Load JS shared by all             101 kB  
    ├ chunks/4bd1b696-1897831b3bbea01c.js  53.2 kB  
    ├ chunks/684-4cd1fd324f9ce5d1.js       45.9 kB  
    └ other shared chunks (total)          1.99 kB  
```

### Símbolos en la Tabla

- **○ (Static)**: Indica que la ruta se prerenderiza como contenido estático, usando [Static Site Generation (SSG)](https://nextjs.org/docs/basic-features/pages#static-generation-recommended).
- **ƒ (Dynamic)**: Marca rutas que se renderizan a demanda en el servidor, usando [Server-Side Rendering (SSR)](https://nextjs.org/docs/basic-features/pages#server-side-rendering).

## Métodos de Renderizado

### Static Site Generation (SSG)
- Pre-renderiza la página en tiempo de construcción.
- Ideal para contenido que no cambia frecuentemente.
- Mejora el rendimiento al servir archivos estáticos.

### Server-Side Rendering (SSR)
- Renderiza la página en cada solicitud en el servidor.
- Perfecto para contenido dinámico que se actualiza frecuentemente o necesita de datos en tiempo real.

### Incremental Static Generation (ISG)
- Combina lo mejor de SSG y SSR.
- Permite actualizar páginas estáticas de manera incremental conforme se reciben solicitudes.
- Se configura con la opción `revalidate` en Next.js, permitiendo mantener el contenido actualizado sin rehacer completamente la compilación.
- El objetivo principal de este mecanismo, es adelantarnos a las posibles solicitudes de nuestros usuarios y tener generadas de antemano las posibles páginas que ellos van a solicitar.

Esta explicación detalla cómo cada ruta es gestionada, dependiendo de si se requiere un rendimiento óptimo con contenido estático o una actualización dinámica del contenido en tiempo real.