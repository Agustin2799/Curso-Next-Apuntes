
# INTRODUCCIÓN A NEXT.JS

# Next.js
Next.js es un framework de desarrollo web basado en React que permite la creación de aplicaciones web modernas y optimizadas. Ofrece características como renderizado del lado del servidor (SSR), generación de sitios estáticos (SSG), enrutamiento automático, soporte para API integradas y optimización de rendimiento. Es ampliamente utilizado para construir aplicaciones rápidas, escalables y con una excelente experiencia de usuario. Está basado en React.js, por esta razón se considera un metaframework

# Temas a tratar en esta sección

## React Server Components
Permiten renderizar componentes en el servidor, mejorando el rendimiento y reduciendo la cantidad de JavaScript enviado al cliente.

## Client Components
Son componentes que se ejecutan exclusivamente en el cliente, ideales para manejar interactividad y estado local.

## TurboPack
Es el nuevo empaquetador de Next.js, diseñado para ser extremadamente rápido y eficiente en el desarrollo y la construcción de aplicaciones.

## Metadata
Permite definir información estructurada sobre una página, como título, descripción y otros datos útiles para SEO y redes sociales.

## Metatags
Son etiquetas HTML que se utilizan para proporcionar metadatos sobre una página web, como palabras clave, descripción y autor.

## Layouts y Layouts anidados
Los layouts permiten definir estructuras comunes para las páginas, mientras que los layouts anidados permiten reutilizar estructuras dentro de otras.

## Tailwind CSS
Es un framework de CSS basado en utilidades que facilita el diseño rápido y consistente de interfaces de usuario.

## Next Link
Un componente de Next.js para manejar enlaces internos, optimizando la navegación y el prefetching de páginas.

## usePathname Hook
Un hook que permite acceder a la ruta actual de la aplicación, útil para lógica basada en rutas.

## Nuevo sistema de rutas de Next.js
Introduce un enfoque basado en el sistema de archivos para definir rutas, con soporte para rutas dinámicas, anidadas y segmentadas.


## SSR (Server-Side Rendering)
Es una técnica en la que las páginas se renderizan en el servidor en cada solicitud del usuario. Esto permite que el contenido esté completamente generado antes de enviarse al cliente, mejorando el SEO y reduciendo el tiempo hasta el primer renderizado. En Next.js, se implementa utilizando la función `getServerSideProps`.

## SSG (Static Site Generation)
Consiste en generar páginas estáticas en el momento de la construcción de la aplicación. Estas páginas se sirven directamente desde un CDN, lo que resulta en tiempos de carga extremadamente rápidos. En Next.js, se utiliza la función `getStaticProps` para implementar esta técnica.

## CSR (Client-Side Rendering)
Es un enfoque en el que el contenido de la página se genera completamente en el cliente mediante JavaScript. Aunque puede ofrecer una experiencia interactiva, puede afectar negativamente al SEO y al tiempo de carga inicial. En Next.js, los componentes que dependen exclusivamente del cliente se renderizan de esta manera.

## ISR (Incremental Static Regeneration)
Permite actualizar páginas estáticas después de la construcción inicial, sin necesidad de reconstruir toda la aplicación. Esto se logra definiendo un intervalo de revalidación en la función `getStaticProps`, lo que combina los beneficios de SSG y SSR.

## DR (Dynamic Rendering)
Es una técnica que adapta el contenido dependiendo del tipo de cliente que realiza la solicitud. Por ejemplo, puede servir contenido estático a los bots de motores de búsqueda y contenido dinámico a los usuarios. Esto mejora el SEO y la experiencia del usuario en tiempo real.
