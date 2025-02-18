🚀[Aprende Docker ahora! curso completo gratis desde cero!
](https://www.youtube.com/watch?v=4Dko5W96WHg9)

![Image](https://github.com/user-attachments/assets/b244c5a8-afcc-4b31-adca-872dc40ef7f3)

# 📦 Guía de Comandos Docker

## 🚀 Comandos Básicos

### 📌 Imágenes

#### Listar imágenes disponibles

`docker images`

Muestra un listado de las imágenes en el sistema.

#### Descargar imágenes

`docker pull node:latest` → Descarga la última versión de Node.js  
`docker pull node:18` → Descarga Node.js v18  
`docker pull node:16` → Descarga Node.js v16  
`docker pull mysql` → Descarga MySQL (puede dar error)  
`docker pull --platform linux/x86_64 mysql` → Solución si da error  

#### Eliminar imágenes

`docker image rm node:18`  
`docker image rm node:16`  
`docker image rm mysql`  
`docker image rm node`  

## 📌 Contenedores

#### Crear contenedores

`docker create mongo` → Crea un contenedor con MongoDB  
`docker container create mongo` → Equivalente al anterior  
`docker create --name monguito mongo` → Crea un contenedor con el nombre 'monguito' usando la imagen MongoDB  

#### Iniciar y detener contenedores

`docker start <id>` → Inicia el contenedor por ID  
`docker stop <id>` → Detiene el contenedor por ID  
`docker start monguito` → Inicia el contenedor 'monguito'  
`docker stop monguito` → Detiene el contenedor 'monguito'
#### Listar contenedores

`docker ps` → Muestra los contenedores en ejecución  
`docker ps -a` → Muestra todos los contenedores, incluidos los detenidos  

#### Eliminar contenedores

`docker rm stoic_braker` → Elimina el contenedor 'stoic_braker'  

## 📌 Logs y Seguimiento

`docker logs monguito` → Muestra los logs del contenedor 'monguito'  
`docker logs --follow monguito` → Muestra los logs en tiempo real (Ctrl+C para salir)  

## 📌 Docker Run

El comando `docker run`:
- Busca la imagen (si no existe, la descarga).
- Crea un contenedor.
- Lo inicia automáticamente.

Ejemplos:

`docker run -d mongo` → Inicia un contenedor MongoDB en segundo plano  
`docker run --name monguito -p 27017:27017 -d mongo` → Crea y ejecuta un contenedor llamado 'monguito' con el puerto 27017 mapeado  

## 📌 Redes en Docker

#### Listar redes

`docker network ls` → Muestra todas las redes configuradas en Docker  

#### Crear y eliminar redes

`docker network create mired` → Crea una red personalizada  
`docker network rm mired` → Elimina la red 'mired'  

## 📌 Dockerfile y Construcción de Imágenes

### 📝 ¿Qué es un Dockerfile?
Un `Dockerfile` es un archivo que contiene instrucciones para crear una imagen Docker personalizada.

### 📌 Estructura de un Dockerfile

```dockerfile
# Imagen base
FROM node:18

# Directorio de trabajo
WORKDIR /app

# Copiar archivos
COPY . .

# Instalar dependencias
RUN npm install

# Exponer puerto
EXPOSE 3000

# Comando de inicio
CMD ["npm", "start"]
```

Este `Dockerfile` crea una imagen basada en Node.js, instala las dependencias y expone el puerto 3000.

### 🛠 Construir y ejecutar una imagen personalizada

`docker build -t miapp:1 .` → Crea una imagen llamada 'miapp' con la etiqueta 1  
`docker create -p 27017:27017 --name monguito --network mired miapp:1` → Crea un contenedor basado en la imagen creada  
`docker start monguito` → Inicia el contenedor 'monguito'  

## 📌 Docker Compose

### 📌 ¿Qué es Docker Compose?
Docker Compose permite definir y administrar múltiples contenedores con un solo archivo YAML.

### 📌 Estructura de un `docker-compose.yaml`

```yaml
version: '3.8'
services:
  app:
    image: miapp:1
    ports:
      - "3000:3000"
    depends_on:
      - db
  db:
    image: mysql:latest
    environment:
      MYSQL_ROOT_PASSWORD: example
```

Aquí, `app` depende de `db` (MySQL), asegurando que se inicie después de la base de datos.

### 📌 ¿Qué es la propiedad `volumes`?
Los volúmenes permiten persistir datos incluso si el contenedor se reinicia.

Ejemplo de uso:

```yaml
version: '3.8'
services:
  db:
    image: mysql:latest
    volumes:
      - db_data:/var/lib/mysql
volumes:
  db_data:
```

Aquí, `db_data` almacena los datos de MySQL para evitar pérdidas en reinicios.

### 📌 Comandos Docker Compose

`docker compose up` → Inicia los servicios definidos en el archivo  
`docker ps -a` → Verifica los contenedores creados  
`docker compose down` → Detiene y elimina los contenedores  

#### Usar un archivo `docker-compose` alternativo

`docker compose -f <nombre-del-archivo>.yaml up` → Especifica otro archivo para levantar los servicios  

---














