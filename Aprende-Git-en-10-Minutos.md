# Introducción a Git en menos de 10 minutos

## 🛠 Git como sistema de control de versiones

- Permite mantener un histórico de cambios en archivos.
- Evita problemas comunes como versiones desorganizadas de documentos.
- Facilita el trabajo en equipo y la colaboración.

---

## 💻 Instalación y configuración inicial

Configurar nombre y correo electrónico globalmente:

```sh
git config --global user.name "Tu Nombre"
git config --global user.email "tuemail@example.com"
```

---

## 📂 Creación de un repositorio

Crear una carpeta y moverse a ella:

```sh
mkdir mi_proyecto && cd mi_proyecto
```

Inicializar un repositorio en la carpeta:

```sh
git init
```

---

## ✅ Seguimiento de archivos y commits

Ver el estado del repositorio:

```sh
git status
```

Agregar un archivo al seguimiento de Git:

```sh
git add nombre_del_archivo
```

Agregar todos los archivos al seguimiento:

```sh
git add .
```

Crear un commit con mensaje:

```sh
git commit -am "Mensaje del commit"
```

---

## 🚀 Subida del repositorio a GitHub

Agregar un repositorio remoto:

```sh
git remote add origin https://github.com/usuario/repositorio.git
```

Ver los repositorios remotos configurados:

```sh
git remote -v
```

Subir cambios al repositorio remoto:

```sh
git push origin master
```

---

## 🔍 Visualización del historial

Ver historial de commits:

```sh
git log
```

---

## 🔄 Sincronización con el repositorio remoto

Descargar cambios del repositorio remoto:

```sh
git pull origin master
```

---

## 💡 Extras

- Uso de herramientas visuales como **Sourcetree** para visualizar commits y ramas.
- Importancia de buenas prácticas en Git, como:
  - Nombres de commits **descriptivos**.
  - Uso de **ramas** para desarrollo.

---
