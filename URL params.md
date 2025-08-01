# Guía: Uso de URL Params y SearchParams en Next.js 15

En esta guía aprenderás cómo trabajar con URL Params y SearchParams en Next.js 15, aprovechando las nuevas características del framework.

## 1. ¿Qué son los URL Params y SearchParams?
- **URL Params**: Son segmentos de la URL que se utilizan para identificar recursos específicos. Ejemplo: `/productos/[id]`.
- **SearchParams, también QueryParams**: Son pares clave-valor que se pasan en la query string de la URL. Ejemplo: `?categoria=ropa&color=azul`.

---

## 2. Uso de URL Params en Next.js 15

### a. Configuración de rutas dinámicas
1. Crea un archivo en la carpeta `app` con el formato `[param].js` o `[param]/page.js`.  
    Ejemplo:  
    ```
    app/productos/[id]/page.js
    ```

2. Accede al parámetro dinámico en el componente utilizando el hook `useParams`:
    ```javascript
    import { useParams } from 'next/navigation';

    export default function ProductoPage() {
         const { id } = useParams();

         return <h1>Producto ID: {id}</h1>;
    }
    ```

---

## 3. Uso de SearchParams en Next.js 15

### a. Acceso a SearchParams
1. Utiliza el hook `useSearchParams` para leer los parámetros de búsqueda:
    ```javascript
    import { useSearchParams } from 'next/navigation';

    export default function Productos() {
         const searchParams = useSearchParams();
         const categoria = searchParams.get('categoria');
         const color = searchParams.get('color');

         return (
              <div>
                    <h1>Productos</h1>
                    <p>Categoría: {categoria}</p>
                    <p>Color: {color}</p>
              </div>
         );
    }
    ```

### b. Generar URLs con SearchParams
2. Usa el objeto `URLSearchParams` para construir URLs dinámicamente:
    ```javascript
    const params = new URLSearchParams({ categoria: 'ropa', color: 'azul' });
    const url = `/productos?${params.toString()}`;
    ```

---

## 4. Ejemplo completo: Combinando URL Params y SearchParams

Archivo: `app/productos/[id]/page.js`
```javascript
import { useParams, useSearchParams } from 'next/navigation';

export default function ProductoDetalle() {
     const { id } = useParams();
     const searchParams = useSearchParams();
     const categoria = searchParams.get('categoria');

     return (
          <div>
                <h1>Detalle del Producto</h1>
                <p>ID: {id}</p>
                <p>Categoría: {categoria}</p>
          </div>
     );
}
```

---

## 5. Buenas prácticas
- Valida siempre los parámetros antes de usarlos.
- Usa `encodeURIComponent` para evitar problemas con caracteres especiales en SearchParams.
- Aprovecha el sistema de rutas de Next.js para mantener tu aplicación organizada.

---

¡Con esto ya puedes trabajar con URL Params y SearchParams en Next.js 15!  