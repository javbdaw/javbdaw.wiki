En este nuevo vídeo aprenderás más sobre Docker, cómo usarlo y qué ventajas puede tener a nivel de desarrollo, pruebas y entornos de producción.

🚀[Introducción a Docker
](https://www.youtube.com/watch?v=DWQbLJXlSS4)

![Image](https://github.com/user-attachments/assets/46cb27f1-ae4c-4dce-aa84-fb9d90e86662)

## ✨Además veremos cómo manejarnos con:
- Imágenes
- Contenedores
- Dockerfiles
- Comandos del CLI de Docker
- Docker Desktop
- Docker hub

# 🏗Docker: Manejo de Imágenes, Contenedores y Dockerfiles

En este documento, aprenderemos cómo trabajar con Docker y comprenderemos los conceptos fundamentales, incluyendo imágenes, contenedores, Dockerfiles, y comandos esenciales de Docker CLI. También exploraremos Docker Desktop y Docker Hub, y veremos la diferencia entre imágenes y contenedores en Docker de manera práctica. Finalmente, crearemos nuestra propia imagen Docker para un proyecto de Node.js.

## 💻Comandos para Imágenes

- `docker images`: Lista las imágenes disponibles en el entorno local.
- `docker rmi <imagen>`: Elimina una imagen.
- `docker pull <imagen>`: Descarga una imagen sin ejecutarla.

## 🛳Comandos para Contenedores

- `docker container ls`: Lista los contenedores en ejecución.
- `docker container ls -a`: Lista todos los contenedores, incluidos los detenidos.
- `docker ps`: Lista los contenedores en ejecución (similar a `docker container ls`).
- `docker ps -a`: Lista todos los contenedores, incluidos los detenidos.
- `docker create <imagen>`: Crea un contenedor sin ejecutarlo.
- `docker run <imagen>`: Crea y ejecuta un contenedor a partir de una imagen.
- `docker run -it <imagen>`: Inicia un contenedor en modo interactivo con terminal.
- `docker run -it --name <nombre> <imagen>`: Asigna un nombre al contenedor al iniciarlo.
- `docker rm <id|nombre>`: Elimina un contenedor.
- `docker rm <id1> <id2>`: Elimina múltiples contenedores.

## 🐧Trabajando con Contenedores Ubuntu

- `docker run ubuntu`: Descarga y ejecuta un contenedor de Ubuntu.
- `docker run ubuntu:20.04`: Ejecuta un contenedor con una versión específica de Ubuntu.
- `docker run -it ubuntu:20.04`: Inicia un contenedor de Ubuntu en modo interactivo.
- `docker run -it --name ubuntu1 ubuntu:20.04`: Ejecuta y nombra el contenedor "ubuntu1".
- `winpty docker run -it --name ubuntu1 ubuntu:20.04`: Evitar el error "the input device is not a TTY" en Git Bash.
- `exit`: Salir del contenedor.
- `docker ps`: Listar contenedores en ejecución.
- `docker ps -a`: Listar todos los contenedores, incluyendo los detenidos.
- `docker rm ubuntu1`: Eliminar un contenedor.
- `docker start ubuntu1`: Iniciar un contenedor detenido.
- `docker exec -it ubuntu1 /bin/bash`: Acceder a un contenedor en ejecución.
- `docker stop ubuntu1`: Detener un contenedor en ejecución.
- `docker rm ubuntu1 ubuntu2`: Eliminar múltiples contenedores.

## 🐳Crear una Imagen Docker para una Aplicación Node.js

### 🐾Pasos iniciales

```bash
mkdir nodejs-docker-app && cd nodejs-docker-app   # Crear un directorio para la app
npm init -y                                       # Inicializar un proyecto Node.js
touch index.js Dockerfile                         # Crear archivos necesarios
node index.js                                     # Ejecutar la aplicación en local

### Dockerfile (Ejemplo de configuración)
```Dockerfile
# Usar Node.js como base
FROM node:18

# Definir el directorio de trabajo
WORKDIR /home/app

# Copiar archivos del proyecto al contenedor
COPY . .

# Exponer el puerto 3000
EXPOSE 3000

# Instalar dependencias
RUN npm install

# Definir el comando de ejecución
CMD ["npm", "start"]
```

### 🐋Construcción y ejecución de la imagen Docker
- `docker build -t nodeapp .` → Construir la imagen Docker.
- `docker images` → Ver las imágenes creadas.
- `docker run -p 3000:3000 --name my-nodeapp nodeapp` → Ejecutar el contenedor mapeando el puerto 3000.
- `docker run -d -p 3000:3000 --name my-nodeapp nodeapp` → Ejecutar el contenedor en segundo plano (modo detach).
- `docker ps` → Ver los contenedores en ejecución.
- `docker build -t nodeapp .` → Volver a construir la imagen después de realizar cambios en el código.
- `docker stop my-nodeapp` → Detener un contenedor en ejecución.
- `docker rm my-nodeapp` → Eliminar un contenedor de Docker.
```