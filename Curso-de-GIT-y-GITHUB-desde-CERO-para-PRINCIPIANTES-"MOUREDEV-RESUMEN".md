# Curso de GIT y GITHUB desde CERO para PRINCIPIANTES

Git y GitHub son dos herramientas fundamentales en el mundo del desarrollo de software. Este es un curso desde cero creado para aprender a trabajar con ellas y así mejorar como programadores.

- 🚀Curso: [YouTube - Git y GitHub - MoureDev](https://www.youtube.com/watch?v=3GymExBkKjE)
- 🚀Tutorial: [YouTube - Configurar Terminal Windows - HolaMundo](https://www.youtube.com/watch?v=6SGIFVJ5Izs&list=PLKbhNGhepcZz9UrLvJA4TpQz9DZ5w3jYL)

![Image](https://github.com/user-attachments/assets/f74d687e-c86e-450e-b39d-d88f658cc28f)

### Apuntes de Git y GitHub 🚀

## 1. ¿Por qué usar Git y GitHub? 🤔

### ✅ Control de versiones y seguridad

- Mantiene tu código ordenado y a salvo de errores.

- Facilita la colaboración entre programadores.

### ✅ Popularidad y uso extendido

- Git: Usado por el 93% de los desarrolladores.

- GitHub: Plataforma de código más popular, utilizada por el 90% de las grandes empresas.

### ✅ Trabajo en equipo sin caos

- Permite coordinarse sin sobreescribir cambios.

- Olvídate de proyecto_final_v2_definitivo_ahora_sí.zip. 😆

## 2. Diferencias clave entre Git y GitHub 🔍

- Git: Control de versiones en tu PC.

- GitHub: Servicio en la nube para alojar repositorios y colaborar.

## 3. Instalación y configuración de Git 🛠️

## 🖥 Instalación según tu sistema operativo:

- Windows:`winget install git` o descarga desde [git-scm.com](https://git-scm.com/).

- macOS: `brew install git`.

- Linux:` sudo apt install git `o `sudo yum install git`.

## 🔧 Configuración inicial

## Configurar usuario
```
git config --global user.name "Tu Nombre"
git config --global user.email "tuemail@example.com"
```

## Verificar configuración
`git config --global --list`

## 4. Comandos básicos de Git ⚡

```
git --version       # Ver versión de Git
git init           # Crear repositorio
git clone <URL>    # Clonar un repositorio
git status         # Estado del repo
git add .          # Añadir cambios
git commit -m "Mensaje"  # Guardar cambios
git diff           # Ver diferencias entre cambios
git log            # Historial de commits
git show           # Mostrar detalles de un commit
```

##🚀 Alias para comandos rápidos

```
git config --global alias.tree "log --graph --decorate --all --oneline"
git tree  # Muestra el historial visualmente
```

## 5. Revertir cambios en Git 🔄

```
git checkout <archivo>   # Deshacer cambios en un archivo
git restore <archivo>    # Alternativa moderna a checkout
git reset --soft HEAD~1  # Borrar último commit pero mantener cambios
git reset --hard HEAD~1  # Borrar commit y cambios
git revert <commit>      # Revertir un commit sin borrar historial
git reflog               # Recuperar commits eliminados
```

## 6. Trabajo con ramas 🌿

```
git branch              # Ver ramas disponibles
git branch login        # Crear nueva rama
git switch login        # Cambiar a la rama login
git checkout -b login   # Crear y cambiar a una nueva rama
git merge login         # Fusionar rama login con main
git branch -d login     # Eliminar la rama login
git branch -D login     # Forzar eliminación de la rama
```

## 7. Subir código a GitHub 📤

```
git remote add origin <URL>  # Conectar repo local con GitHub
git push -u origin main      # Subir cambios y establecer upstream
git pull origin main         # Obtener cambios de GitHub
git fetch origin             # Obtener cambios sin fusionar
git rebase origin/main       # Aplicar cambios de la rama remota en la local
```

## 8. Guardar cambios temporales con Git Stash 🏗️

```
git stash           # Guardar cambios sin hacer commit
git stash list      # Ver lista de cambios guardados
git stash apply     # Aplicar el último stash sin borrarlo
git stash pop       # Aplicar y borrar el último stash
git stash drop      # Eliminar un stash específico
```

## 9. Uso de Git Flow para gestión de ramas 🚀

```
git flow init           # Inicializar Git Flow en el proyecto
git flow feature start <nombre>  # Crear una nueva rama de feature
git flow feature finish <nombre> # Finalizar y fusionar la feature
git flow release start <versión> # Crear una rama de release
git flow release finish <versión> # Finalizar y fusionar la release
git flow hotfix start <nombre>  # Crear una hotfix
git flow hotfix finish <nombre> # Finalizar y fusionar la hotfix
```

## 10. Herramientas gráficas para Git 🎨

- GitHub Desktop: Interfaz sencilla.

- GitKraken: Visual atractivo y potente.

- Visual Studio Code: Integración directa con Git.

## 11. Recursos para aprender Git 📚

Sitio oficial: [git-scm.com](https://git-scm.com/)

Libro "Pro Git" (gratis en línea).

Plataformas interactivas: GitHub Learning Lab, Codecademy.