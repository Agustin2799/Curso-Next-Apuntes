# 🧠 Diferencia entre Local Storage, Session Storage y Cookies

En el desarrollo web, existen varios mecanismos para almacenar datos del lado del cliente. Los más comunes son **Local Storage**, **Session Storage** y **Cookies**. Aunque todos permiten guardar información en el navegador, tienen diferencias clave en duración, alcance, tamaño y seguridad.

---

## 🔹 Local Storage

**Descripción:**  
Es un almacenamiento persistente en el navegador. Los datos guardados ahí permanecen incluso después de cerrar la pestaña o el navegador, y solo se eliminan manualmente o desde el código.

**Características principales:**
- Persistente en el tiempo.
- Capacidad alta (alrededor de 5 a 10 MB).
- No se envía al servidor en cada request.
- Solo es accesible desde el lado del cliente (JavaScript).

**Uso recomendado:**  
Ideal para guardar configuraciones del usuario, datos de estado que deben sobrevivir entre sesiones o información que no sea sensible.

---

## 🔹 Session Storage

**Descripción:**  
Almacena datos solo durante la sesión de la pestaña activa. Una vez que se cierra esa pestaña, los datos se eliminan automáticamente.

**Características principales:**
- Temporal: desaparece al cerrar la pestaña.
- Capacidad similar a Local Storage.
- No se comparte entre pestañas del mismo sitio.
- Solo accesible desde el lado del cliente.

**Uso recomendado:**  
Útil para información temporal, como formularios en progreso, estados intermedios o datos que no deben persistir después de cerrar la pestaña.

---

## 🔹 Cookies

**Descripción:**  
Son pequeñas piezas de información que el navegador almacena y que **pueden ser accedidas tanto por el cliente como por el servidor**. Se envían automáticamente con cada solicitud HTTP al servidor, lo que las hace ideales para manejar sesiones autenticadas.

**Características principales:**
- Capacidad limitada (aproximadamente 4 KB).
- Pueden configurarse con expiración, restricciones de acceso (`HttpOnly`, `Secure`, `SameSite`, etc.).
- Se comparten con el servidor automáticamente si se configuran correctamente.
- Pueden ser visibles desde el cliente (excepto si son `HttpOnly`).

**Uso recomendado:**  
Son la opción más segura y estándar para manejar autenticación, identificación de sesiones y otras necesidades que requieran intercambio de información entre cliente y servidor.

---

## ✅ ¿Cuál elegir?

- Usá **Local Storage** para guardar datos que deben persistir entre sesiones y no necesitan enviarse al servidor.
- Usá **Session Storage** para información temporal que debe desaparecer al cerrar la pestaña.
- Usá **Cookies** para datos pequeños que deben enviarse al servidor automáticamente, especialmente para autenticación o sesiones.

---

## ⚠️ Consideraciones de seguridad

- No almacenes datos sensibles como contraseñas o tokens en Local o Session Storage.
- Para sesiones seguras, se recomienda el uso de Cookies con las banderas `HttpOnly`, `Secure` y `SameSite=Strict`.
- Protegé siempre tu aplicación contra ataques como XSS (cross-site scripting) y CSRF (cross-site request forgery).