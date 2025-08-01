# Pensemos en Hojas

Imagina un árbol. Cada rama principal representa un componente generado por el servidor en Next.js, mientras que las hojas más pequeñas simbolizan los componentes generados del lado del cliente. Estas hojas, aunque pequeñas, son esenciales para dar vida al árbol completo.

En este contexto, los componentes generados del lado del cliente pueden aprovecharse para manejar interactividad y estado local mediante hooks como `useState`. Por ejemplo, puedes usar `useState` para gestionar el estado de una hoja específica sin necesidad de recargar todo el árbol.

Además, la interfaz `metadata` en Next.js permite optimizar y estructurar mejor la información de cada rama del árbol, asegurando que el árbol completo sea eficiente y fácil de navegar. Esto combina lo mejor de ambos mundos: la robustez del renderizado en el servidor y la flexibilidad del cliente.

### Ejemplo en Código

```jsx
// Componente generado del lado del cliente
'use client';

import { useState } from 'react';

export default function HojaInteractiva() {
    const [estado, setEstado] = useState(false);

    return (
        <div>
            <p>Estado actual: {estado ? 'Activo' : 'Inactivo'}</p>
            <button onClick={() => setEstado(!estado)}>
                Cambiar Estado
            </button>
        </div>
    );
}
```

En este ejemplo, el componente `HojaInteractiva` utiliza el hook `useState` para manejar el estado local de una hoja específica. Esto permite que el componente sea interactivo sin necesidad de afectar al resto del árbol.

En resumen, piensa en los componentes del cliente como hojas que añaden dinamismo y en los del servidor como ramas que proporcionan estructura. Juntos, forman un árbol sólido y funcional.