# 🌐 Fundamentos del Desarrollo Web
🚀[Fundamentos del Desarrollo Web - Bootcamp FullStack](https://www.youtube.com/watch?v=wTpuKOhGfJE&list=PLV8x_i1fqBw0Kn_fBIZTa3wS_VZAqddX7&index=2)
🚀[codecademy](https://www.codecademy.com/) Aprende a programar (Cursos Gratis)


## 📌 ¿Qué es el DOM?

DOM significa **Document Object Model** (Modelo de Objetos del Documento). Es una interfaz de programación que nos permite:

✅ Crear, modificar o eliminar elementos en un documento HTML.
✅ Agregar eventos a los elementos para hacer la página más interactiva.

El DOM representa el documento HTML como un **árbol de nodos**. Cada nodo es un elemento HTML.

### 🌳 Estructura del DOM

Veamos un ejemplo de código HTML para entender mejor la estructura del DOM:

```html
<!DOCTYPE html>
<html lang="es">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Estructura de árbol del DOM</title>
  </head>
  <body>
    <h1>Estructura de árbol del DOM</h1>
    <h2>Aprende sobre el DOM</h2>
  </body>
</html>
```

![Image](https://github.com/user-attachments/assets/dfa85f97-57ba-4098-8e51-7925cd112d03)


🔹 **Nodo raíz**: `<html>`
🔹 **Hijos del nodo raíz**: `<head>` y `<body>`
🔹 **Hijos de `<body>`**: `<h1>` y `<h2>`

Podemos acceder a estos elementos con JavaScript y hacer cambios dinámicamente.

---

## 🖥️ Inspeccionar elementos en el navegador

Los navegadores incluyen herramientas para inspeccionar y modificar elementos en una página. Una de las más útiles es el botón **Inspeccionar**:

📌 **¿Para qué sirve?**

🔍 Nos permite explorar el árbol de elementos del DOM.
🔍 Modificar y agregar nuevos elementos.
🔍 Escuchar eventos en los elementos.
🔍 Analizar las peticiones de la página.

### 🔄 Inspección de Requests (Peticiones)
Cada vez que refrescamos la página, el navegador carga una serie de recursos necesarios para su funcionamiento.

📌 **¿Qué podemos ver en las peticiones?**

✔️ Estado de los recursos cargados (200, 404, etc.).
✔️ Tiempos de carga de cada recurso.
✔️ Tipo de recurso (HTML, CSS, JS, imágenes, etc.).
✔️ Posibilidad de desactivar la caché para ver cambios en tiempo real.

![Image](https://github.com/user-attachments/assets/32977cae-1ed4-46e0-b5c1-2782f79f5102)

🔹 **¿Firefox o Chrome?** → Chrome es recomendado, pero Firefox también tiene herramientas poderosas.

---

## 📜 JSON (JavaScript Object Notation)

**JSON** es un formato ligero para el intercambio de datos. Se basa en la estructura de objetos de JavaScript y se usa ampliamente en aplicaciones web.

Ejemplo:

```json
{
  "nombre": "Juan",
  "edad": 25,
  "ciudad": "Madrid"
}
```

---

## 🧐 Cómo seleccionar elementos en el DOM

Existen diferentes formas de seleccionar elementos en el DOM con JavaScript:

### 🆔 `getElementById()`

Este método selecciona un elemento por su **id**, que debe ser único en el documento.

❌ **Incorrecto:**

```html
<p id="para">Este es mi primer párrafo.</p>
<p id="para">Este es mi segundo párrafo.</p>
```

✅ **Correcto:**

```html
<p id="para1">Este es mi primer párrafo.</p>
<p id="para2">Este es mi segundo párrafo.</p>
```

📌 **Ejemplo en JavaScript:**

```js
const paragraph1 = document.getElementById("para1");
console.log(paragraph1.textContent);
```

### 🔍 `querySelector()`

Permite seleccionar elementos usando selectores CSS.

📌 **Ejemplo:**

```html
<h1>Mis series favoritas</h1>
<ul class="list">
  <li>Breaking Bad</li>
  <li>Stranger Things</li>
  <li>The Witcher</li>
</ul>
```

```js
const h1Element = document.querySelector("h1");
console.log(h1Element.textContent);
```

🔹 **Seleccionar una clase:**

```js
const list = document.querySelector(".list");
console.log(list);
```

🔹 **Seleccionar un id:**

```js
const item = document.querySelector("#miElemento");
console.log(item);
```

### 📋 `querySelectorAll()`

Este método selecciona **todos** los elementos que coincidan con el selector.

📌 **Ejemplo:**

```js
const listItems = document.querySelectorAll("ul > li");
listItems.forEach((item) => console.log(item.textContent));
```

---

## 🎨 Modificación de CSS en tiempo real

Podemos modificar los estilos de una página desde el inspector de elementos sin necesidad de cambiar el código fuente.

📌 **Ejemplo:**

```js
document.querySelector("h1").style.color = "blue";
```

Esto cambiará el color del título `<h1>` a azul en tiempo real.

---

## 🔄 Peticiones al servidor

Cuando visitamos una página, nuestro navegador hace peticiones al servidor para cargar los recursos necesarios.

📌 **Tipos de recursos:**

✔️ HTML → Contenido de la página.
✔️ CSS → Estilos de la página.
✔️ JavaScript → Funcionalidades interactivas.
✔️ Imágenes, videos y otros archivos.

### ⏳ Prioridad de recursos

🔹 **CSS** tiene mayor prioridad que JavaScript, ya que es necesario para el diseño visual.
🔹 `favicon.ico` (icono de la pestaña) no es crítico, pero aún así tiene una alta prioridad de carga.

---

## 📡 Métodos HTTP:
En la web, no solo obtenemos datos (GET), también queremos enviarlos, actualizarlos o eliminarlos. Para ello, existen varios métodos HTTP:

- **GET** 📥: Obtiene datos de un servidor.
- **POST** ✉️: Envía datos al servidor para crear nuevos recursos.
- **PUT** 🔄: Actualiza un recurso existente.
- **DELETE** 🗑️: Elimina un recurso en el servidor.

## 🌊 Prioridades de Carga de Recursos
Los navegadores manejan la carga de recursos en una **cascada de prioridades**, optimizando automáticamente qué se carga primero. Sin embargo, se pueden usar etiquetas HTML para dar pistas al navegador sobre qué es más prioritario:

```html
<link rel="preload" href="estilos.css" as="style">
```

También existen **técnicas asíncronas** para mejorar la carga de la página.

## 📑 Formularios: Enviando Datos al Servidor
Los formularios permiten enviar información al servidor de múltiples maneras. Generalmente, cuando se envía un formulario con **POST**, se hace una petición al servidor para procesar los datos.

```html
<form action="/submit" method="POST">
  <input type="text" name="nombre" placeholder="Tu Nombre">
  <button type="submit">Enviar</button>
</form>
```

## ⚡ AJAX: Peticiones Asíncronas en JavaScript
AJAX (*Asynchronous JavaScript and XML*) permite hacer peticiones al servidor **sin recargar la página**. Esto es útil para guardar o recuperar datos sin interrupciones.

Ejemplo con `fetch`:
```js
fetch('https://api.example.com/datos')
  .then(response => response.json())
  .then(data => console.log(data));
```

## 📡 Códigos de Estado HTTP: ¿Qué significan?
Al hacer peticiones HTTP, el servidor responde con códigos de estado:

- **200 OK** ✅ - Todo salió bien.
- **201 Created** 🆕 - Se creó un nuevo recurso.
- **301 Moved Permanently** 🔄 - El recurso se movió a otra URL.
- **302 Found** 🔃 - Redirección temporal.
- **400 Bad Request** 🚨 - Error en la petición.
- **404 Not Found** ❌ - Recurso no encontrado.
- **500 Internal Server Error** 💥 - Fallo en el servidor.

## 🔄 Interactividad sin recargar la página
Imagina que cada vez que dieras un "like" en una red social, la página se recargara completamente. **Sería una locura**. Por eso, JavaScript permite realizar cambios dinámicos sin necesidad de refrescar la web.

## 🏠 Single Page Applications (SPA)
Las **SPA** son aplicaciones web que **cargan una sola vez** y luego actualizan el contenido dinámicamente sin recargar la página. Esto mejora la experiencia del usuario y la velocidad.

Ejemplo de SPA con JavaScript:
```js
document.getElementById("btn").addEventListener("click", () => {
  document.getElementById("contenido").innerHTML = "Nuevo contenido sin recargar la página";
});
```

## 📝 ¿Qué es Vanilla JavaScript?
Vanilla JavaScript es simplemente **JavaScript puro**, sin librerías ni frameworks. Aunque puede ser tedioso y difícil de mantener, sigue siendo la base de todo desarrollo web.

## 🏗️ jQuery y su caída en popularidad
Hace unos años, **jQuery** era la herramienta estándar para manipular el DOM. Sin embargo, hoy en día se considera **obsoleto** para nuevos proyectos debido a la llegada de frameworks modernos como React, Vue y Angular.

## 🔥 React: El rey del Frontend
React es el framework más popular para crear interfaces de usuario. Fue desarrollado por Facebook (Meta) y su paradigma basado en componentes permite construir aplicaciones escalables y eficientes.

## ⚡ Next.js: React potenciado
Next.js es un framework basado en React que ofrece **renderizado en el servidor (SSR)**, generación de sitios estáticos (SSG) y optimización de rendimiento.

## 🌱 Vue.js y Svelte: Alternativas emergentes
Aunque React domina el mercado, **Vue.js y Svelte** están ganando popularidad por su simplicidad y rendimiento.

## 💻 Node.js: JavaScript en el Backend
Con **Node.js**, podemos usar JavaScript tanto en el frontend como en el backend, agilizando el desarrollo y permitiendo una mayor eficiencia.

---
🚀 **El desarrollo web sigue evolucionando, y nuevas tecnologías siguen apareciendo. ¡Lo importante es adaptarse y aprender continuamente!**


