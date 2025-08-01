# Introducción a Endpoints y Solicitudes HTTP en Next.js

En Next.js, la integración de endpoints en la carpeta "api" permite una comunicación directa entre la aplicación y el backend. En este documento, se presentan ejemplos prácticos de cómo consumir y definir endpoints utilizando solicitudes HTTP (GET y POST) mediante la función fetch del navegador.

Estos conceptos te ayudarán a estructurar tus aplicaciones de manera organizada y escalable, aprovechando las ventajas que ofrece la nueva arquitectura de Next.js.


## Consumiendo Endpoints de la API en Next.js

### Ejemplo de uso del método GET
```javascript
async function obtenerContador() {
    try {
        const respuesta = await fetch('/api/counter');
        const data = await respuesta.json();
        console.log("Contador actual:", data.contador);
    } catch (error) {
        console.error("Error al obtener contador:", error);
    }
}

obtenerContador();
```

### Ejemplo de uso del método POST
```javascript
async function incrementarContador() {
    try {
        const respuesta = await fetch('/api/counter', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json'
            },
            body: JSON.stringify({ incremento: 1 })
        });
        const data = await respuesta.json();
        console.log("Nuevo valor del contador:", data.contador);
    } catch (error) {
        console.error("Error al incrementar contador:", error);
    }
}

incrementarContador();
```

Estos ejemplos muestran cómo se pueden consumir los endpoints creados en la carpeta "api" utilizando la función fetch del navegador para realizar solicitudes HTTP.

## Creación de Endpoints y Solicitudes HTTP en Next.js

Para crear endpoints y realizar solicitudes HTTP en Next.js, se recomienda crear una carpeta "api" dentro del directorio "app", manteniendo así una estructura organizada y escalable en el proyecto.

### Ejemplo de Estructura de Carpetas

Para implementar un contador, se puede utilizar la siguiente estructura:

```
app/
 └── api/
    └── counter/
        └── route.ts
```

### Definición del Archivo route.ts

El archivo "app/api/counter/route.ts" contendrá la definición de los endpoints y los métodos HTTP correspondientes (GET, POST, PUT, DELETE, etc.). En versiones anteriores de Next.js se utilizaba un archivo "route.js", pero con Next 13 esta gestión ha cambiado, permitiendo el uso de archivos TypeScript y ofreciendo mayor flexibilidad.

A continuación, se muestra un ejemplo de código:

```typescript
import { NextResponse } from 'next/server';

// Ejemplo de manejo del método GET
export async function GET(request: Request) {
  // Lógica para obtener el estado actual del contador (valor de ejemplo)
  const contador = 10; 
  return NextResponse.json({ contador });
}

// Ejemplo de manejo del método POST
export async function POST(request: Request) {
  // Lógica para incrementar el contador
  // Se podría procesar el body de la solicitud para mayor dinamismo
  const nuevoContador = 11; // Valor de ejemplo, se debería implementar la lógica real
  return NextResponse.json({ contador: nuevoContador });
}

// Puedes agregar más métodos como PUT, DELETE, etc., según las necesidades de la API.
```

### Consideraciones Importantes

- Con Next 13 es posible ubicar el archivo "route.ts" en cualquier parte del directorio "app". Sin embargo, si el directorio que contiene "route.ts" también posee un archivo "page.jsx" o "page.tsx", Next.js no procesará "route.ts" como endpoint, lo que podría generar conflictos en la definición de rutas.
- Es esencial planificar cuidadosamente la estructura de carpetas para garantizar que cada endpoint se comporte según lo esperado.
- Esta arquitectura permite segmentar las funcionalidades de la API, facilitando la adaptación de la aplicación a necesidades específicas y promoviendo una organización modular y escalable del proyecto.

