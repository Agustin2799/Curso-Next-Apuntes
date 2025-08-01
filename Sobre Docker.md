# ¿Qué es Docker?

Docker es una plataforma de software que permite crear, probar y desplegar aplicaciones rápidamente. Utiliza contenedores, que son entornos ligeros y portátiles que incluyen todo lo necesario para ejecutar una aplicación: código, bibliotecas, dependencias y configuraciones.

## Ventajas de Docker
- **Portabilidad**: Los contenedores funcionan de manera consistente en cualquier entorno, ya sea en desarrollo, pruebas o producción.
- **Eficiencia**: Comparado con las máquinas virtuales, los contenedores son más ligeros y consumen menos recursos.
- **Escalabilidad**: Facilita la creación y gestión de aplicaciones distribuidas y escalables.

Docker es ampliamente utilizado en el desarrollo moderno para garantizar que las aplicaciones sean reproducibles y fáciles de gestionar en diferentes entornos.

## Diferencia entre Imagen y Contenedor en Docker

- **Imagen**: Es una plantilla de solo lectura que contiene las instrucciones necesarias para crear un contenedor. Las imágenes son inmutables y se utilizan como base para ejecutar aplicaciones en Docker.
- **Contenedor**: Es una instancia en ejecución de una imagen. Los contenedores son efímeros y pueden modificarse durante su ejecución, pero esos cambios no afectan a la imagen original.

En resumen, una imagen es el plano o la receta, mientras que un contenedor es la instancia activa basada en esa receta.

## Pasos para Crear una Imagen de tu Proyecto

1. **Crear un archivo `Dockerfile`**  
    En la raíz de tu proyecto, crea un archivo llamado `Dockerfile`. Este archivo contiene las instrucciones para construir la imagen.

2. **Escribir las instrucciones en el `Dockerfile`**  
    Un ejemplo básico de un `Dockerfile` podría ser:
    ```dockerfile
    # Usar una imagen base
    FROM node:14

    # Establecer el directorio de trabajo
    WORKDIR /app

    # Copiar los archivos del proyecto
    COPY . .

    # Instalar las dependencias
    RUN npm install

    # Exponer el puerto en el que corre la aplicación
    EXPOSE 3000

    # Comando para ejecutar la aplicación
    CMD ["npm", "start"]
    ```

    `pero realmente hay que hacerlo como lo indica la documentación en los ejemplos en vercel/examples en github`

3. **Construir la imagen**  
    Ejecuta el siguiente comando en la terminal, en el directorio donde se encuentra el `Dockerfile`:
    ```bash
    docker build -t nombre-de-tu-imagen .
    ```

    - `-t nombre-de-tu-imagen`: Asigna un nombre a la imagen.
    - `.`: Indica que el contexto de construcción es el directorio actual.

4. **Verificar la imagen creada**  
    Usa el siguiente comando para listar las imágenes disponibles:
    ```bash
    docker images
    ```

5. **Ejecutar un contenedor desde la imagen**  
    Una vez creada la imagen, puedes ejecutar un contenedor con:
    ```bash
    docker run -p 3000:3000 nombre-de-tu-imagen
    ```

    - `-p 3000:3000`: Mapea el puerto 3000 del contenedor al puerto 3000 de tu máquina.

Con estos pasos, habrás creado y ejecutado una imagen de tu proyecto utilizando Docker.

Para utilizarlo debemos agregar primero el .dockerignore a nuestro proyecto.