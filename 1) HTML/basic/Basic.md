# 01 · Fundamentos de HTML

> **Serie:** Digital Garden de HTML
> **Nivel:** Principiante  
> **Objetivo:** Comprender qué es HTML, cómo funciona y construir páginas web básicas funcionales.

---

## Tabla de Contenido

1. [¿Qué es HTML?](#1-qué-es-html)
2. [Estructura de un documento HTML](#2-estructura-de-un-documento-html)
3. [Anatomía de un elemento HTML](#3-anatomía-de-un-elemento-html)
4. [Etiquetas esenciales](#4-etiquetas-esenciales)
   - 4.1 [Metadatos y configuración (`<head>`)](#41-metadatos-y-configuración-head)
   - 4.2 [Texto](#42-texto)
   - 4.3 [Listas](#43-listas)
   - 4.4 [Enlaces](#44-enlaces)
   - 4.5 [Imágenes](#45-imágenes)
   - 4.6 [Contenedores](#46-contenedores)
5. [Atributos comunes](#5-atributos-comunes)
6. [Formularios básicos](#6-formularios-básicos)
7. [Tablas](#7-tablas)
8. [Buenas prácticas](#8-buenas-prácticas)
9. [Proyecto práctico: Página personal básica](#9-proyecto-práctico-página-personal-básica)
10. [Referencia rápida de etiquetas](#10-referencia-rápida-de-etiquetas)

---

## 1. ¿Qué es HTML?

**HTML** (HyperText Markup Language) es el **lenguaje de marcado estándar** para crear páginas web. No es un lenguaje de programación: no tiene lógica, variables ni condiciones. Su función es **describir la estructura y el contenido** de una página.

### ¿Qué hace HTML?

- Define que parte es un título, un párrafo, una imagen, un enlace.
- Le dice al navegador **cómo organizar** el contenido.
- Es la base sobre la que se aplican estilos (CSS) y comportamiento (JavaScript).

### El navegador como intérprete

Cuando abres una página web, el navegador (Chrome, Firefox, Safari, etc.) **lee el archivo HTML** y lo convierte en la interfaz visual que ves. A este proceso se le llama **renderizado**.

```
Archivo .html  →  Navegador lo interpreta  →  Página visual
```

---

## 2. Estructura de un documento HTML

Todo documento HTML válido tiene la siguiente estructura mínima:

```html
<!DOCTYPE html>
<html lang="es">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Mi primera página</title>
  </head>
  <body>
    <h1>¡Hola, mundo!</h1>
    <p>Esta es mi primera página web.</p>
  </body>
</html>
```

### Explicación línea por línea

| Línea | Qué hace |
|---|---|
| `<!DOCTYPE html>` | Le indica al navegador que el documento usa HTML5. Siempre va primero. |
| `<html lang="es">` | Elemento raíz. Contiene todo el documento. `lang` indica el idioma. |
| `<head>` | Sección de metadatos. No se muestra en pantalla. |
| `<meta charset="UTF-8">` | Define la codificación de caracteres (permite tildes, ñ, etc.). |
| `<meta name="viewport" ...>` | Hace la página adaptable a dispositivos móviles. |
| `<title>` | Título de la pestaña del navegador. |
| `<body>` | Todo lo que se muestra en pantalla va aquí. |

---

## 3. Anatomía de un elemento HTML

Un **elemento HTML** se compone de:

```
<etiqueta atributo="valor">  contenido  </etiqueta>
   ↑                                        ↑
etiqueta de apertura               etiqueta de cierre
```

### Partes

- **Etiqueta de apertura:** `<p>` — indica dónde empieza el elemento.
- **Contenido:** el texto u otros elementos dentro.
- **Etiqueta de cierre:** `</p>` — indica dónde termina. Lleva `/`.
- **Atributos:** información adicional dentro de la etiqueta de apertura.

### Elementos vacíos (self-closing)

Algunos elementos no tienen contenido ni etiqueta de cierre:

```html
<img src="foto.jpg" alt="Mi foto" />
<br />
<hr />
<input type="text" />
```

### Anidamiento

Los elementos pueden contener otros elementos. Es fundamental respetar el orden de apertura y cierre:

```html
<!-- ✅ Correcto -->
<p>Texto con <strong>negrita</strong> aquí.</p>

<!-- ❌ Incorrecto: etiquetas cruzadas -->
<p>Texto con <strong>negrita</p></strong>
```

---

## 4. Etiquetas esenciales

### 4.1 Metadatos y configuración (`<head>`)

```html
<head>
  <!-- Codificación de caracteres -->
  <meta charset="UTF-8" />

  <!-- Adaptación a móviles -->
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />

  <!-- Descripción para buscadores -->
  <meta name="description" content="Descripción de mi página" />

  <!-- Título de la pestaña -->
  <title>Mi Sitio Web</title>

  <!-- Enlace a hoja de estilos CSS -->
  <link rel="stylesheet" href="estilos.css" />
</head>
```

---

### 4.2 Texto

#### Encabezados

Existen 6 niveles de encabezados. Definen jerarquía de contenido, no tamaño visual.

```html
<h1>Encabezado principal (solo uno por página)</h1>
<h2>Sección</h2>
<h3>Subsección</h3>
<h4>Sub-subsección</h4>
<h5>Nivel 5</h5>
<h6>Nivel 6 (el menos importante)</h6>
```

> ⚠️ **Regla:** solo debe haber **un `<h1>` por página**. Representa el tema principal.

#### Párrafos

```html
<p>Este es un párrafo. El navegador agrega espacio automático arriba y abajo.</p>
<p>Este es otro párrafo separado.</p>
```

#### Formato de texto en línea

```html
<strong>Negrita (importante)</strong>
<em>Cursiva (énfasis)</em>
<u>Subrayado</u>
<s>Tachado</s>
<mark>Resaltado</mark>
<code>codigo_en_linea()</code>
<small>Texto pequeño</small>
<sup>superíndice</sup> y <sub>subíndice</sub>
```

#### Saltos y líneas divisorias

```html
<br />   <!-- Salto de línea -->
<hr />   <!-- Línea horizontal divisoria -->
```

#### Texto preformateado

```html
<pre>
    Este texto
        respeta los espacios
            y saltos de línea exactos.
</pre>
```

#### Citas

```html
<!-- Cita en bloque -->
<blockquote cite="https://fuente.com">
  <p>El conocimiento es poder.</p>
</blockquote>

<!-- Cita en línea -->
<p>Como dijo Einstein: <q>La imaginación es más importante que el conocimiento.</q></p>
```

---

### 4.3 Listas

#### Lista desordenada (viñetas)

```html
<ul>
  <li>Manzanas</li>
  <li>Naranjas</li>
  <li>Peras</li>
</ul>
```

#### Lista ordenada (numerada)

```html
<ol>
  <li>Abrir el editor de código</li>
  <li>Escribir el HTML</li>
  <li>Guardar el archivo</li>
  <li>Abrir en el navegador</li>
</ol>
```

#### Lista de definición

```html
<dl>
  <dt>HTML</dt>
  <dd>Lenguaje de marcado para páginas web.</dd>

  <dt>CSS</dt>
  <dd>Lenguaje para dar estilos a páginas web.</dd>
</dl>
```

#### Listas anidadas

```html
<ul>
  <li>Frutas
    <ul>
      <li>Manzana</li>
      <li>Pera</li>
    </ul>
  </li>
  <li>Verduras
    <ul>
      <li>Zanahoria</li>
      <li>Lechuga</li>
    </ul>
  </li>
</ul>
```

---

### 4.4 Enlaces

El elemento `<a>` (anchor) crea hipervínculos.

```html
<!-- Enlace externo -->
<a href="https://www.google.com">Ir a Google</a>

<!-- Abrir en nueva pestaña -->
<a href="https://www.google.com" target="_blank" rel="noopener noreferrer">
  Abrir Google en nueva pestaña
</a>

<!-- Enlace a sección de la misma página (ancla) -->
<a href="#contacto">Ir a Contacto</a>
<!-- ... más abajo en el documento ... -->
<section id="contacto">
  <h2>Contacto</h2>
</section>

<!-- Enlace a otro archivo local -->
<a href="about.html">Acerca de nosotros</a>

<!-- Enlace de correo electrónico -->
<a href="mailto:correo@ejemplo.com">Escríbeme</a>

<!-- Enlace de teléfono -->
<a href="tel:+573001234567">Llamar</a>
```

> 💡 `rel="noopener noreferrer"` es una buena práctica de seguridad cuando se usa `target="_blank"`.

---

### 4.5 Imágenes

```html
<!-- Imagen básica -->
<img src="foto.jpg" alt="Descripción de la imagen" />

<!-- Con dimensiones -->
<img src="logo.png" alt="Logo de la empresa" width="200" height="100" />

<!-- Imagen con enlace -->
<a href="https://ejemplo.com">
  <img src="banner.jpg" alt="Banner promocional" />
</a>
```

#### Atributos importantes de `<img>`

| Atributo | Obligatorio | Descripción |
|---|---|---|
| `src` | ✅ Sí | Ruta o URL de la imagen |
| `alt` | ✅ Sí | Texto alternativo (accesibilidad y SEO) |
| `width` | No | Ancho en píxeles |
| `height` | No | Alto en píxeles |
| `loading` | No | `lazy` para carga diferida (rendimiento) |

```html
<!-- Carga diferida (recomendado para imágenes fuera de la pantalla inicial) -->
<img src="foto-grande.jpg" alt="Foto" loading="lazy" />
```

---

### 4.6 Contenedores

Los contenedores agrupan otros elementos para organizarlos o aplicarles estilos.

#### `<div>` — Contenedor genérico en bloque

```html
<div>
  <h2>Sección de noticias</h2>
  <p>Contenido de las noticias...</p>
</div>
```

#### `<span>` — Contenedor genérico en línea

```html
<p>El precio es <span style="color: red;">$99.000</span> hoy.</p>
```

#### Etiquetas semánticas (HTML5)

Las etiquetas semánticas describen el **propósito** del contenido, mejorando accesibilidad y SEO:

```html
<header>
  <!-- Encabezado del sitio: logo, navegación principal -->
</header>

<nav>
  <!-- Menú de navegación -->
  <ul>
    <li><a href="/">Inicio</a></li>
    <li><a href="/about">Acerca de</a></li>
  </ul>
</nav>

<main>
  <!-- Contenido principal de la página (solo uno por página) -->

  <article>
    <!-- Contenido independiente: una entrada de blog, noticia, etc. -->
    <h2>Título del artículo</h2>
    <p>Contenido...</p>
  </article>

  <section>
    <!-- Sección temática del contenido -->
    <h2>Nuestros servicios</h2>
  </section>

  <aside>
    <!-- Contenido secundario: barra lateral, publicidad, links relacionados -->
  </aside>
</main>

<footer>
  <!-- Pie de página: copyright, links secundarios, contacto -->
  <p>&copy; 2024 Mi Empresa</p>
</footer>
```

---

## 5. Atributos comunes

Estos atributos pueden usarse en casi cualquier elemento HTML:

| Atributo | Descripción | Ejemplo |
|---|---|---|
| `id` | Identificador único en la página | `<div id="menu">` |
| `class` | Clase(s) para agrupar elementos (usado con CSS) | `<p class="destacado">` |
| `style` | Estilos CSS en línea (evitar en lo posible) | `<p style="color:blue">` |
| `title` | Texto emergente al pasar el cursor | `<a title="Ir a inicio">` |
| `lang` | Idioma del elemento | `<p lang="en">Hello</p>` |
| `hidden` | Oculta el elemento | `<div hidden>` |
| `tabindex` | Orden de navegación con teclado | `<div tabindex="0">` |
| `data-*` | Atributos personalizados de datos | `<div data-id="42">` |

---

## 6. Formularios básicos

Los formularios permiten recopilar información del usuario.

```html
<form action="/enviar" method="POST">

  <!-- Campo de texto -->
  <label for="nombre">Nombre:</label>
  <input type="text" id="nombre" name="nombre" placeholder="Tu nombre" required />

  <!-- Correo electrónico -->
  <label for="email">Correo:</label>
  <input type="email" id="email" name="email" placeholder="correo@ejemplo.com" />

  <!-- Contraseña -->
  <label for="password">Contraseña:</label>
  <input type="password" id="password" name="password" />

  <!-- Número -->
  <label for="edad">Edad:</label>
  <input type="number" id="edad" name="edad" min="1" max="120" />

  <!-- Área de texto -->
  <label for="mensaje">Mensaje:</label>
  <textarea id="mensaje" name="mensaje" rows="5" cols="40"
            placeholder="Escribe tu mensaje aquí..."></textarea>

  <!-- Selección desplegable -->
  <label for="pais">País:</label>
  <select id="pais" name="pais">
    <option value="">-- Selecciona --</option>
    <option value="co">Colombia</option>
    <option value="mx">México</option>
    <option value="es">España</option>
  </select>

  <!-- Casillas de verificación (múltiple selección) -->
  <fieldset>
    <legend>Intereses:</legend>
    <input type="checkbox" id="html" name="intereses" value="html" />
    <label for="html">HTML</label>

    <input type="checkbox" id="css" name="intereses" value="css" />
    <label for="css">CSS</label>
  </fieldset>

  <!-- Botones de opción (selección única) -->
  <fieldset>
    <legend>Género:</legend>
    <input type="radio" id="masc" name="genero" value="masculino" />
    <label for="masc">Masculino</label>

    <input type="radio" id="fem" name="genero" value="femenino" />
    <label for="fem">Femenino</label>
  </fieldset>

  <!-- Botones -->
  <button type="submit">Enviar</button>
  <button type="reset">Limpiar</button>
  <button type="button">Acción personalizada</button>

</form>
```

### Tipos de `<input>` más usados

| Tipo | Descripción |
|---|---|
| `text` | Texto libre |
| `email` | Correo electrónico (valida formato) |
| `password` | Contraseña (oculta caracteres) |
| `number` | Número (permite `min`, `max`, `step`) |
| `tel` | Teléfono |
| `url` | URL (valida formato) |
| `date` | Selector de fecha |
| `checkbox` | Casilla de verificación |
| `radio` | Botón de opción |
| `file` | Subida de archivos |
| `range` | Control deslizante |
| `hidden` | Campo oculto |
| `submit` | Botón de envío |

---

## 7. Tablas

Las tablas se usan para **datos tabulares**, no para maquetar layouts.

```html
<table>
  <!-- Cabecera -->
  <thead>
    <tr>
      <th>Nombre</th>
      <th>Edad</th>
      <th>Ciudad</th>
    </tr>
  </thead>

  <!-- Cuerpo -->
  <tbody>
    <tr>
      <td>Ana García</td>
      <td>28</td>
      <td>Bogotá</td>
    </tr>
    <tr>
      <td>Carlos López</td>
      <td>34</td>
      <td>Medellín</td>
    </tr>
  </tbody>

  <!-- Pie de tabla -->
  <tfoot>
    <tr>
      <td colspan="3">Total: 2 personas</td>
    </tr>
  </tfoot>
</table>
```

### Atributos de tabla

| Atributo | Elemento | Descripción |
|---|---|---|
| `colspan` | `<td>`, `<th>` | Cuántas columnas ocupa la celda |
| `rowspan` | `<td>`, `<th>` | Cuántas filas ocupa la celda |
| `scope` | `<th>` | Indica si el encabezado es de fila o columna (`col` / `row`) |

---

## 8. Buenas prácticas

### ✅ Hacer

- Usar **etiquetas semánticas** (`<header>`, `<main>`, `<footer>`, etc.).
- Siempre incluir `alt` en imágenes.
- Asociar `<label>` con `<input>` usando `for` e `id`.
- Escribir el código con **indentación consistente** (2 o 4 espacios).
- Escribir etiquetas en **minúsculas**.
- Cerrar todas las etiquetas correctamente.
- Validar el HTML en [validator.w3.org](https://validator.w3.org).

### ❌ Evitar

- Usar `<div>` para todo sin considerar etiquetas semánticas.
- Usar estilos en línea (`style=""`) para todo.
- Usar tablas para maquetar el layout de la página.
- Omitir el `<!DOCTYPE html>`.
- Tener más de un `<h1>` por página.
- Omitir el atributo `lang` en `<html>`.

---

## 9. Proyecto práctico: Página personal básica

[Ir al proyecto practico](./basic.html)

---

## 10. Referencia rápida de etiquetas

### Estructura del documento

| Etiqueta | Uso |
|---|---|
| `<!DOCTYPE html>` | Declaración del tipo de documento |
| `<html>` | Elemento raíz |
| `<head>` | Metadatos (no visible) |
| `<body>` | Contenido visible |
| `<title>` | Título de la pestaña |
| `<meta>` | Metadatos varios |
| `<link>` | Enlace a recursos externos |

### Semántica

| Etiqueta | Uso |
|---|---|
| `<header>` | Cabecera de página o sección |
| `<nav>` | Navegación |
| `<main>` | Contenido principal |
| `<section>` | Sección temática |
| `<article>` | Contenido autónomo |
| `<aside>` | Contenido secundario |
| `<footer>` | Pie de página o sección |

### Texto

| Etiqueta | Uso |
|---|---|
| `<h1>`–`<h6>` | Encabezados |
| `<p>` | Párrafo |
| `<strong>` | Texto importante (negrita) |
| `<em>` | Énfasis (cursiva) |
| `<br>` | Salto de línea |
| `<hr>` | Línea divisoria |
| `<blockquote>` | Cita en bloque |
| `<code>` | Código en línea |
| `<pre>` | Texto preformateado |

### Listas

| Etiqueta | Uso |
|---|---|
| `<ul>` | Lista desordenada |
| `<ol>` | Lista ordenada |
| `<li>` | Elemento de lista |
| `<dl>` | Lista de definición |
| `<dt>` | Término a definir |
| `<dd>` | Definición |

### Multimedia

| Etiqueta | Uso |
|---|---|
| `<img>` | Imagen |
| `<a>` | Enlace |

### Formularios

| Etiqueta | Uso |
|---|---|
| `<form>` | Contenedor del formulario |
| `<input>` | Campo de entrada |
| `<label>` | Etiqueta de campo |
| `<textarea>` | Área de texto |
| `<select>` | Lista desplegable |
| `<option>` | Opción de `<select>` |
| `<button>` | Botón |
| `<fieldset>` | Agrupa campos relacionados |
| `<legend>` | Título del `<fieldset>` |

### Tablas

| Etiqueta | Uso |
|---|---|
| `<table>` | Tabla |
| `<thead>` | Cabecera de tabla |
| `<tbody>` | Cuerpo de tabla |
| `<tfoot>` | Pie de tabla |
| `<tr>` | Fila |
| `<th>` | Celda de encabezado |
| `<td>` | Celda de datos |

### Contenedores

| Etiqueta | Uso |
|---|---|
| `<div>` | Bloque genérico |
| `<span>` | En línea genérico |

---

## Recursos para continuar

- 📖 [MDN Web Docs - HTML](https://developer.mozilla.org/es/docs/Web/HTML) — Referencia completa en español
- ✅ [W3C Validator](https://validator.w3.org) — Validar tu HTML
- 🛠️ [VS Code](https://code.visualstudio.com) — Editor de código recomendado
- 🎓 [freeCodeCamp](https://www.freecodecamp.org/espanol) — Ejercicios interactivos gratuitos

---

> **Siguiente archivo:** `mid.md`  
> Se profundizará en HTML semántico, accesibilidad (ARIA), SEO básico y buenas prácticas avanzadas.