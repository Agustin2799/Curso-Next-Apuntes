## Integración de Websockets en Next.js

### Configuración del Servidor con Socket.io

Crea un endpoint en la carpeta "api" para inicializar Socket.io. Por ejemplo, en el archivo "pages/api/socket.js":

```javascript
import { Server } from "socket.io";

export default function handler(req, res) {
    if (!res.socket.server.io) {
        console.log("Iniciando servidor Socket.io");
        const io = new Server(res.socket.server, {
            path: '/api/socket'
        });
        io.on("connection", (socket) => {
            console.log("Cliente conectado:", socket.id);

            socket.on("mensaje", (data) => {
                console.log("Mensaje recibido:", data);
                socket.emit("respuesta", { mensaje: "Mensaje recibido" });
            });
        });
        res.socket.server.io = io;
    }
    res.end();
}
```

### Ejemplo de Uso en el Cliente

En una página de Next.js, utiliza el cliente de Socket.io para conectarte y comunicarte con el servidor. Por ejemplo, en "pages/index.js":

```javascript
import { useEffect } from "react";
import io from "socket.io-client";

export default function Home() {
    useEffect(() => {
        const socket = io({
            path: '/api/socket'
        });

        socket.on("connect", () => {
            console.log("Conectado a Socket.io:", socket.id);
            socket.emit("mensaje", { texto: "Hola, servidor!" });
        });

        socket.on("respuesta", (data) => {
            console.log("Respuesta del servidor:", data);
        });

        return () => socket.disconnect();
    }, []);

    return (
        <div>
            <h1>Integración de Websockets en Next.js</h1>
            <p>Abre la consola para ver los mensajes en tiempo real.</p>
        </div>
    );
}
```

Estos ejemplos muestran cómo se puede integrar Socket.io en Next.js para lograr comunicación en tiempo real entre cliente y servidor.