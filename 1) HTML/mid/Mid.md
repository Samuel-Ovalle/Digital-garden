# 02 · HTML Nivel Medio

> **Serie:** Digital Garden de HTML
> **Nivel:** Intermedio  
> **Prerrequisito:** `Basic.md`  
> **Objetivo:** Dominar semántica avanzada, accesibilidad, formularios complejos, multimedia, rutas, metadatos y patrones de estructura real.

---

## Tabla de Contenido

1. [HTML Semántico avanzado](#1-html-semántico-avanzado)
2. [Accesibilidad (a11y) y ARIA](#2-accesibilidad-a11y-y-aria)
3. [SEO básico desde HTML](#3-seo-básico-desde-html)
4. [Rutas: absolutas, relativas y raíz](#4-rutas-absolutas-relativas-y-raíz)
5. [Metadatos avanzados y Open Graph](#5-metadatos-avanzados-y-open-graph)
6. [Formularios avanzados](#6-formularios-avanzados)
7. [Multimedia: audio y video](#7-multimedia-audio-y-video)
8. [Imágenes responsivas](#8-imágenes-responsivas)
9. [iframes](#9-iframes)
10. [Elementos interactivos nativos](#10-elementos-interactivos-nativos)
11. [Caracteres especiales y entidades HTML](#11-caracteres-especiales-y-entidades-html)
12. [Patrones de estructura real](#12-patrones-de-estructura-real)
13. [Proyecto práctico: Landing page de producto](#13-proyecto-práctico-landing-page-de-producto)

---

## 1. HTML Semántico avanzado

La semántica no es solo usar las etiquetas correctas: es **comunicar significado** al navegador, a los buscadores y a las tecnologías de asistencia.

### Cuándo usar cada etiqueta de sección

```
Página completa
│
├── <header>        → Logo, nombre del sitio, navegación principal
├── <nav>           → Menú de navegación (puede haber más de uno)
├── <main>          → Contenido único y principal de la página
│   ├── <article>   → Contenido autónomo y redistribuible (post, noticia, producto)
│   │   ├── <header>  → Encabezado del artículo (título, autor, fecha)
│   │   ├── <section> → Partes internas del artículo
│   │   └── <footer>  → Pie del artículo (tags, likes, autor)
│   ├── <section>   → Agrupa contenido temáticamente relacionado
│   └── <aside>     → Contenido tangencial (sidebar, anuncios, info relacionada)
└── <footer>        → Copyright, links legales, redes sociales
```

### `<article>` vs `<section>` vs `<div>`

| Etiqueta | Pregunta clave | Usar cuando... |
|---|---|---|
| `<article>` | ¿Tiene sentido publicarlo solo, fuera de contexto? | Post de blog, noticia, tarjeta de producto, comentario |
| `<section>` | ¿Es una parte temática de algo más grande? | Sección "Servicios", "Testimonios", "Características" |
| `<div>` | ¿Solo necesito agruparlo para CSS/JS? | Wrapper de layout, contenedor sin significado propio |

```html
<!-- ✅ Correcto: artículo de blog -->
<article>
  <header>
    <h2>Cómo aprender HTML rápido</h2>
    <p>Por <address><a href="/autores/ana">Ana García</a></address> —
       <time datetime="2024-03-15">15 de marzo, 2024</time>
    </p>
  </header>
  <section>
    <h3>Introducción</h3>
    <p>HTML es el fundamento de la web...</p>
  </section>
  <footer>
    <p>Etiquetas: <a href="/tags/html">HTML</a>, <a href="/tags/web">Web</a></p>
  </footer>
</article>
```

### Etiquetas semánticas menos conocidas

```html
<!-- Información de contacto del autor -->
<address>
  Escríbenos a <a href="mailto:hola@empresa.com">hola@empresa.com</a><br />
  Calle 123 #45-67, Bogotá, Colombia
</address>

<!-- Fecha y hora legibles por máquinas -->
<time datetime="2024-12-25">Navidad 2024</time>
<time datetime="2024-03-15T09:30">15 de marzo a las 9:30 AM</time>

<!-- Abreviación con tooltip -->
<abbr title="HyperText Markup Language">HTML</abbr>

<!-- Término siendo definido -->
<p><dfn>CSS</dfn> es el lenguaje que controla la apariencia visual de las páginas web.</p>

<!-- Texto en otra dirección (árabe, hebreo) -->
<bdi>مرحبا</bdi>

<!-- Forzar dirección de texto -->
<bdo dir="rtl">Este texto va al revés</bdo>

<!-- Texto insertado / eliminado (historial de cambios) -->
<p>El precio es <del>$200.000</del> <ins>$150.000</ins>.</p>

<!-- Resultado de un cálculo -->
<output name="resultado">42</output>

<!-- Barra de progreso -->
<progress value="70" max="100">70%</progress>

<!-- Medidor en un rango conocido -->
<meter value="6" min="0" max="10" low="3" high="8" optimum="9">6 de 10</meter>

<!-- Anotación ruby (pronunciación en idiomas asiáticos) -->
<ruby>
  漢 <rt>かん</rt>
  字 <rt>じ</rt>
</ruby>
```

---

## 2. Accesibilidad (a11y) y ARIA

La accesibilidad garantiza que las personas con discapacidades puedan usar tu sitio. El HTML semántico ya cubre el 80% — ARIA completa el resto.

### Principios base

- **Usa HTML semántico primero.** `<button>` es más accesible que `<div onclick="">`.
- **Todo contenido visual debe tener equivalente textual.**
- **La navegación por teclado debe funcionar completamente.**

### Atributos ARIA esenciales

ARIA (Accessible Rich Internet Applications) añade semántica donde el HTML no alcanza:

```html
<!-- role: define el tipo de elemento cuando la etiqueta no es suficiente -->
<div role="button" tabindex="0">Clic aquí</div>
<!-- Pero siempre prefiere: <button>Clic aquí</button> -->

<!-- aria-label: etiqueta de texto para lectores de pantalla -->
<button aria-label="Cerrar menú">✕</button>

<!-- aria-labelledby: apunta al elemento que sirve de etiqueta -->
<h2 id="titulo-form">Formulario de contacto</h2>
<form aria-labelledby="titulo-form">...</form>

<!-- aria-describedby: descripción adicional -->
<input type="password" aria-describedby="hint-pass" />
<small id="hint-pass">Mínimo 8 caracteres, una mayúscula y un número.</small>

<!-- aria-hidden: ocultar de lectores de pantalla (iconos decorativos) -->
<span aria-hidden="true">🎉</span> ¡Felicitaciones!

<!-- aria-expanded: indica si un elemento está expandido/colapsado -->
<button aria-expanded="false" aria-controls="menu-nav">Menú</button>
<nav id="menu-nav" hidden>...</nav>

<!-- aria-live: anuncia cambios dinámicos -->
<div aria-live="polite" id="mensajes">
  <!-- Los mensajes que aparezcan aquí se anunciarán automáticamente -->
</div>

<!-- aria-current: elemento actual en navegación -->
<nav>
  <a href="/">Inicio</a>
  <a href="/blog" aria-current="page">Blog</a>
  <a href="/contacto">Contacto</a>
</nav>

<!-- aria-required: campo obligatorio -->
<input type="text" aria-required="true" />

<!-- aria-invalid: campo con error -->
<input type="email" aria-invalid="true" aria-describedby="email-error" />
<span id="email-error" role="alert">El correo no tiene un formato válido.</span>
```

### Navegación por teclado

```html
<!-- tabindex="0": incluir en el orden natural del teclado -->
<div tabindex="0" role="button">Focuseable</div>

<!-- tabindex="-1": focuseable por JS pero no por Tab -->
<div tabindex="-1" id="modal">Modal</div>

<!-- tabindex positivo: EVITAR, rompe el orden natural -->
<!-- ❌ <div tabindex="3"> — no usar -->
```

### Skip link (enlace para saltar al contenido)

Es el primer enlace de la página; permite a usuarios de teclado saltar la navegación:

```html
<body>
  <!-- Primer elemento del body -->
  <a href="#contenido-principal" class="skip-link">
    Saltar al contenido principal
  </a>

  <header>...</header>
  <nav>...</nav>

  <main id="contenido-principal">
    <h1>Contenido de la página</h1>
  </main>
</body>
```

> 💡 El skip link suele estar visualmente oculto y solo aparece al enfocar con Tab. Se estiliza con CSS.

### Imágenes y accesibilidad

```html
<!-- Imagen informativa: alt describe el contenido -->
<img src="grafico-ventas.png" alt="Gráfico de ventas del Q3: $450M, un 20% más que Q2" />

<!-- Imagen decorativa: alt vacío (el lector de pantalla la ignora) -->
<img src="separador-decorativo.png" alt="" />

<!-- Imagen con texto: alt debe incluir el texto de la imagen -->
<img src="boton-comprar.png" alt="Comprar ahora" />

<!-- Imagen compleja: describir en texto cercano y referenciar -->
<figure>
  <img src="diagrama-arquitectura.png"
       alt="Diagrama de arquitectura del sistema (descripción detallada abajo)"
       aria-describedby="desc-diagrama" />
  <figcaption id="desc-diagrama">
    El sistema tiene tres capas: presentación (React), lógica de negocio (Node.js)
    y base de datos (PostgreSQL). Las capas se comunican mediante API REST.
  </figcaption>
</figure>
```

---

## 3. SEO básico desde HTML

El SEO (Search Engine Optimization) en HTML comienza por dar señales claras a los motores de búsqueda.

### Metadatos esenciales

```html
<head>
  <!-- Título: lo más importante. 50-60 caracteres -->
  <title>Aprende HTML desde Cero | Guía Completa 2026</title>

  <!-- Descripción: aparece en resultados de búsqueda. 150-160 caracteres -->
  <meta name="description"
        content="Guía completa de HTML para principiantes. Aprende estructura, etiquetas, formularios y más con ejemplos prácticos." />

  <!-- Palabras clave (poco relevante hoy, pero no hace daño) -->
  <meta name="keywords" content="html, aprender html, tutorial html, desarrollo web" />

  <!-- Autor -->
  <meta name="author" content="Juan Pérez" />

  <!-- Robots: controla indexación -->
  <meta name="robots" content="index, follow" />
  <!-- noindex: no indexar | nofollow: no seguir enlaces -->
</head>
```

### Jerarquía de encabezados para SEO

```html
<!-- ✅ Correcto: jerarquía clara y lógica -->
<h1>Guía de HTML para principiantes</h1>     <!-- Tema principal de la página -->
  <h2>¿Qué es HTML?</h2>                     <!-- Sección principal -->
    <h3>Historia de HTML</h3>                 <!-- Subsección -->
    <h3>Versiones de HTML</h3>
  <h2>Estructura básica</h2>
    <h3>El elemento head</h3>
    <h3>El elemento body</h3>

<!-- ❌ Incorrecto: saltar niveles o usar para tamaño visual -->
<h1>Título</h1>
<h3>Subsección</h3>  <!-- Se saltó h2 -->
<h2>Sección</h2>     <!-- Jerarquía invertida -->
```

### URLs canónicas

Evita contenido duplicado indicando la URL principal:

```html
<link rel="canonical" href="https://misitioweb.com/guia-html/" />
```

---

## 4. Rutas: absolutas, relativas y raíz

Entender las rutas es fundamental para enlazar archivos correctamente.

### Estructura de proyecto de ejemplo

```
mi-proyecto/
├── index.html
├── about.html
├── assets/
│   ├── css/
│   │   └── estilos.css
│   ├── js/
│   │   └── app.js
│   └── images/
│       ├── logo.png
│       └── hero.jpg
└── pages/
    ├── servicios.html
    └── contacto.html
```

### Tipos de rutas

```html
<!-- 1. ABSOLUTA: URL completa. Siempre funciona desde cualquier lugar. -->
<img src="https://misitioweb.com/assets/images/logo.png" alt="Logo" />
<a href="https://google.com">Google</a>

<!-- 2. RELATIVA: relativa a la ubicación del archivo actual -->
<!-- Desde index.html: -->
<img src="assets/images/logo.png" alt="Logo" />
<a href="pages/servicios.html">Servicios</a>
<link rel="stylesheet" href="assets/css/estilos.css" />

<!-- Desde pages/servicios.html: -->
<!-- ../ sube un nivel en el árbol de directorios -->
<img src="../assets/images/logo.png" alt="Logo" />
<a href="../index.html">Inicio</a>
<a href="contacto.html">Contacto</a>  <!-- mismo directorio -->

<!-- 3. DESDE RAÍZ: empieza con / — relativa a la raíz del servidor -->
<!-- Funciona igual desde cualquier archivo del proyecto -->
<img src="/assets/images/logo.png" alt="Logo" />
<a href="/pages/servicios.html">Servicios</a>
<link rel="stylesheet" href="/assets/css/estilos.css" />
```

### Resumen comparativo

| Tipo | Ejemplo | Ventaja | Desventaja |
|---|---|---|---|
| Absoluta | `https://web.com/img.jpg` | Siempre funciona | Difícil de cambiar de dominio |
| Relativa | `../assets/img.jpg` | Portátil entre entornos | Cambia según ubicación del archivo |
| Raíz | `/assets/img.jpg` | Consistente en todo el sitio | No funciona abriendo archivos locales directamente |

> 💡 Para proyectos reales en servidor, **la ruta desde raíz (`/`) es la más recomendada** porque no cambia sin importar dónde esté el archivo.

---

## 5. Metadatos avanzados y Open Graph

### Open Graph (para redes sociales)

Controla cómo se ve tu página cuando alguien la comparte en Facebook, WhatsApp, LinkedIn, etc.:

```html
<head>
  <!-- Open Graph básico -->
  <meta property="og:title" content="Aprende HTML desde Cero" />
  <meta property="og:description" content="La guía más completa de HTML en español." />
  <meta property="og:image" content="https://misitioweb.com/assets/og-image.jpg" />
  <meta property="og:url" content="https://misitioweb.com/guia-html/" />
  <meta property="og:type" content="article" />
  <meta property="og:locale" content="es_CO" />
  <meta property="og:site_name" content="Mi Sitio Web" />

  <!-- Twitter Cards -->
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Aprende HTML desde Cero" />
  <meta name="twitter:description" content="La guía más completa de HTML en español." />
  <meta name="twitter:image" content="https://misitioweb.com/assets/og-image.jpg" />
  <meta name="twitter:site" content="@mi_usuario" />
</head>
```

### Favicon

```html
<head>
  <!-- Favicon estándar -->
  <link rel="icon" type="image/x-icon" href="/favicon.ico" />

  <!-- Favicon PNG (mayor resolución) -->
  <link rel="icon" type="image/png" sizes="32x32" href="/favicon-32x32.png" />
  <link rel="icon" type="image/png" sizes="16x16" href="/favicon-16x16.png" />

  <!-- Ícono para móviles Apple -->
  <link rel="apple-touch-icon" sizes="180x180" href="/apple-touch-icon.png" />
</head>
```

### Metadatos para PWA y móviles

```html
<head>
  <!-- Color de la barra del navegador en Android -->
  <meta name="theme-color" content="#2563EB" />

  <!-- No escalar en móviles (no usar zoom automático) -->
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0" />

  <!-- Pantalla completa al guardar en pantalla de inicio (iOS) -->
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />

  <!-- Manifest para PWA -->
  <link rel="manifest" href="/manifest.json" />
</head>
```

### Preconexión y precarga de recursos

Mejoran el rendimiento indicando al navegador qué cargar anticipadamente:

```html
<head>
  <!-- Preconectar a dominios externos (fuentes, APIs) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />

  <!-- Precargar recurso crítico (fuente, imagen hero, CSS) -->
  <link rel="preload" href="/assets/fonts/inter.woff2" as="font" type="font/woff2" crossorigin />
  <link rel="preload" href="/assets/images/hero.jpg" as="image" />

  <!-- Prefetch: cargar en segundo plano para página siguiente -->
  <link rel="prefetch" href="/pages/servicios.html" />
</head>
```

---

## 6. Formularios avanzados

### Validación nativa de HTML5

HTML5 tiene validación sin JavaScript:

```html
<form>
  <!-- required: campo obligatorio -->
  <input type="text" required />

  <!-- minlength / maxlength: longitud del texto -->
  <input type="text" minlength="3" maxlength="50" />

  <!-- min / max: rango numérico o de fecha -->
  <input type="number" min="18" max="99" />
  <input type="date" min="2024-01-01" max="2024-12-31" />

  <!-- pattern: expresión regular personalizada -->
  <input type="text"
         pattern="[A-Za-z]{3,}"
         title="Solo letras, mínimo 3 caracteres" />

  <!-- Código postal colombiano: 6 dígitos -->
  <input type="text"
         pattern="[0-9]{6}"
         title="El código postal debe tener 6 dígitos" />

  <!-- Teléfono colombiano -->
  <input type="tel"
         pattern="[0-9]{10}"
         title="Ingresa 10 dígitos sin espacios ni guiones" />

  <!-- step: incrementos permitidos -->
  <input type="number" min="0" max="100" step="5" />  <!-- 0, 5, 10, 15... -->

  <!-- Deshabilitar validación nativa (cuando validás con JS) -->
  <form novalidate>...</form>
</form>
```

### Tipos de input adicionales

```html
<!-- Selector de color -->
<label for="color">Color favorito:</label>
<input type="color" id="color" name="color" value="#2563EB" />

<!-- Rango / slider -->
<label for="volumen">Volumen: <output id="val">50</output></label>
<input type="range" id="volumen" name="volumen"
       min="0" max="100" value="50"
       oninput="document.getElementById('val').textContent = this.value" />

<!-- Búsqueda -->
<input type="search" placeholder="Buscar..." />

<!-- Mes -->
<input type="month" name="mes" />

<!-- Semana -->
<input type="week" name="semana" />

<!-- Fecha y hora -->
<input type="datetime-local" name="reunion" />

<!-- Subida de archivos -->
<input type="file" accept=".pdf,.docx" />
<input type="file" accept="image/*" multiple />
```

### Datalist (autocompletar con sugerencias)

```html
<label for="ciudad">Ciudad:</label>
<input type="text" id="ciudad" name="ciudad" list="ciudades"
       placeholder="Escribe o selecciona..." />
<datalist id="ciudades">
  <option value="Bogotá">
  <option value="Medellín">
  <option value="Cali">
  <option value="Barranquilla">
  <option value="Cartagena">
  <option value="Bucaramanga">
</datalist>
```

### Select avanzado con grupos

```html
<label for="lenguaje">Lenguaje:</label>
<select id="lenguaje" name="lenguaje" size="1">
  <optgroup label="Frontend">
    <option value="html">HTML</option>
    <option value="css">CSS</option>
    <option value="js">JavaScript</option>
  </optgroup>
  <optgroup label="Backend">
    <option value="node">Node.js</option>
    <option value="python">Python</option>
    <option value="php">PHP</option>
  </optgroup>
</select>

<!-- Selección múltiple -->
<select name="habilidades" multiple size="5">
  <option value="html">HTML</option>
  <option value="css">CSS</option>
  <option value="js" selected>JavaScript</option>
</select>
```

### Organización de formularios con `<fieldset>`

```html
<form>
  <fieldset>
    <legend>Información personal</legend>
    <label for="nombre">Nombre:</label>
    <input type="text" id="nombre" name="nombre" required />

    <label for="email">Email:</label>
    <input type="email" id="email" name="email" required />
  </fieldset>

  <fieldset>
    <legend>Dirección de envío</legend>
    <label for="calle">Dirección:</label>
    <input type="text" id="calle" name="calle" />

    <label for="ciudad">Ciudad:</label>
    <input type="text" id="ciudad" name="ciudad" />
  </fieldset>

  <button type="submit">Confirmar pedido</button>
</form>
```

### Atributos de formulario útiles

```html
<!-- autocomplete: sugiere valores anteriores -->
<input type="email" autocomplete="email" />
<input type="name" autocomplete="name" />
<input type="tel" autocomplete="tel" />

<!-- autofocus: enfoca el campo al cargar la página -->
<input type="search" autofocus placeholder="Buscar..." />

<!-- readonly: visible pero no editable -->
<input type="text" value="ID-00123" readonly />

<!-- disabled: deshabilitado (no se envía con el form) -->
<button type="submit" disabled>Procesar</button>

<!-- form: asocia un input a un form por id (puede estar fuera del form) -->
<form id="mi-form" action="/enviar" method="POST">
  <input type="text" name="nombre" />
</form>
<!-- Este input está fuera del form pero pertenece a él -->
<input type="email" name="email" form="mi-form" />
<button type="submit" form="mi-form">Enviar</button>
```

---

## 7. Multimedia: audio y video

### Video

```html
<!-- Video básico -->
<video width="640" height="360" controls>
  <source src="video.mp4" type="video/mp4" />
  <source src="video.webm" type="video/webm" />
  <!-- Mensaje para navegadores que no soportan video -->
  <p>Tu navegador no soporta video HTML5.
     <a href="video.mp4">Descarga el video aquí.</a>
  </p>
</video>

<!-- Video con todas las opciones -->
<video
  width="1280"
  height="720"
  controls          <!-- muestra controles de reproducción -->
  autoplay          <!-- reproducción automática (requiere muted en Chrome) -->
  muted             <!-- sin sonido al inicio -->
  loop              <!-- repetir al terminar -->
  preload="metadata"  <!-- none | metadata | auto -->
  poster="thumbnail.jpg"  <!-- imagen antes de reproducir -->
  playsinline       <!-- en móvil: reproducir en el lugar, no pantalla completa -->
>
  <source src="video.mp4" type="video/mp4" />
</video>
```

### Audio

```html
<!-- Audio básico -->
<audio controls>
  <source src="podcast.mp3" type="audio/mpeg" />
  <source src="podcast.ogg" type="audio/ogg" />
  Tu navegador no soporta audio HTML5.
</audio>

<!-- Audio con opciones -->
<audio
  controls
  autoplay
  muted
  loop
  preload="none"
>
  <source src="musica.mp3" type="audio/mpeg" />
</audio>
```

### Pistas de texto para video (subtítulos y captions)

```html
<video controls>
  <source src="video.mp4" type="video/mp4" />

  <!-- Subtítulos (solo diálogos) -->
  <track
    kind="subtitles"
    src="subtitulos-es.vtt"
    srclang="es"
    label="Español"
    default
  />
  <track
    kind="subtitles"
    src="subtitulos-en.vtt"
    srclang="en"
    label="English"
  />

  <!-- Captions (diálogos + efectos de sonido, para sordos) -->
  <track kind="captions" src="captions-es.vtt" srclang="es" label="Español (CC)" />

  <!-- Descripción para ciegos -->
  <track kind="descriptions" src="descripcion.vtt" srclang="es" />
</video>
```

### Formatos recomendados

| Tipo | Formato | Soporte |
|---|---|---|
| Video | `.mp4` (H.264) | Universal |
| Video | `.webm` (VP9) | Moderno, mejor compresión |
| Audio | `.mp3` | Universal |
| Audio | `.ogg` | Firefox, Chrome |
| Audio | `.wav` | Sin compresión, alta calidad |

---

## 8. Imágenes responsivas

### `srcset` y `sizes`: imágenes adaptativas

```html
<!-- El navegador elige la imagen más adecuada según el ancho del dispositivo -->
<img
  src="imagen-800.jpg"
  srcset="
    imagen-400.jpg   400w,
    imagen-800.jpg   800w,
    imagen-1200.jpg 1200w,
    imagen-1600.jpg 1600w
  "
  sizes="
    (max-width: 600px) 100vw,
    (max-width: 1200px) 50vw,
    800px
  "
  alt="Descripción de la imagen"
/>
```

**Cómo funciona `sizes`:**
- `(max-width: 600px) 100vw` → en pantallas ≤600px, la imagen ocupa el 100% del viewport
- `(max-width: 1200px) 50vw` → en pantallas ≤1200px, ocupa el 50%
- `800px` → en el resto, ocupa exactamente 800px

### `<picture>`: imágenes según contexto

```html
<!-- Diferentes formatos según soporte del navegador -->
<picture>
  <source srcset="imagen.avif" type="image/avif" />
  <source srcset="imagen.webp" type="image/webp" />
  <img src="imagen.jpg" alt="Descripción" />  <!-- Fallback -->
</picture>

<!-- Diferentes imágenes según tamaño de pantalla (art direction) -->
<picture>
  <!-- Móvil: imagen cuadrada recortada -->
  <source
    media="(max-width: 600px)"
    srcset="imagen-cuadrada-400.jpg 1x, imagen-cuadrada-800.jpg 2x"
  />
  <!-- Tablet -->
  <source
    media="(max-width: 1024px)"
    srcset="imagen-tablet.jpg"
  />
  <!-- Desktop: imagen panorámica -->
  <img src="imagen-panoramica.jpg" alt="Paisaje de montaña" />
</picture>
```

### `<figure>` y `<figcaption>`

```html
<figure>
  <img src="grafico-ventas.png"
       alt="Gráfico de ventas anuales 2020-2024" />
  <figcaption>
    Fig. 1 — Crecimiento de ventas anuales entre 2020 y 2024.
    Fuente: Departamento de ventas.
  </figcaption>
</figure>

<!-- También para código -->
<figure>
  <pre><code>
function saludar(nombre) {
  return `Hola, ${nombre}!`;
}
  </code></pre>
  <figcaption>Ejemplo de función en JavaScript.</figcaption>
</figure>
```

---

## 9. iframes

Los iframes incrustan contenido externo dentro de tu página.

```html
<!-- iframe básico -->
<iframe
  src="https://www.openstreetmap.org/export/embed.html?bbox=-74.1,4.5,-74.0,4.6"
  width="600"
  height="400"
  title="Mapa de Bogotá"
  loading="lazy"
></iframe>

<!-- Video de YouTube incrustado -->
<iframe
  width="560"
  height="315"
  src="https://www.youtube.com/embed/ID_DEL_VIDEO"
  title="Título del video"
  frameborder="0"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
  allowfullscreen
  loading="lazy"
></iframe>
```

### Atributos importantes de `<iframe>`

| Atributo | Descripción |
|---|---|
| `src` | URL del contenido a incrustar |
| `title` | Descripción accesible (obligatorio) |
| `width` / `height` | Dimensiones |
| `loading="lazy"` | Carga diferida |
| `allowfullscreen` | Permite pantalla completa |
| `sandbox` | Restringe permisos del iframe |
| `allow` | Permisos específicos |

### `sandbox`: seguridad en iframes

```html
<!-- Restricciones máximas -->
<iframe src="contenido-externo.html" sandbox></iframe>

<!-- Permitir solo scripts y formularios -->
<iframe src="widget.html"
        sandbox="allow-scripts allow-forms">
</iframe>

<!-- Valores comunes de sandbox -->
<!-- allow-scripts: permite JavaScript -->
<!-- allow-forms: permite enviar formularios -->
<!-- allow-same-origin: acceso al origen -->
<!-- allow-popups: permite ventanas emergentes -->
<!-- allow-top-navigation: permite navegar al contexto padre -->
```

---

## 10. Elementos interactivos nativos

HTML5 tiene elementos interactivos que no necesitan JavaScript para funcionar.

### `<details>` y `<summary>`: acordeón nativo

```html
<details>
  <summary>¿Cuánto tiempo tarda el envío?</summary>
  <p>Los envíos nacionales tardan entre 2 y 5 días hábiles dependiendo de la ciudad.</p>
</details>

<details>
  <summary>¿Puedo devolver un producto?</summary>
  <p>Sí, tienes 30 días para hacer devoluciones sin costo adicional.</p>
</details>

<!-- Abierto por defecto -->
<details open>
  <summary>Información importante</summary>
  <p>Esta sección está visible desde el inicio.</p>
</details>
```

### `<dialog>`: modal nativo

```html
<!-- Modal HTML nativo -->
<dialog id="mi-modal">
  <h2>Confirmar acción</h2>
  <p>¿Estás seguro de que deseas eliminar este elemento?</p>
  <button onclick="document.getElementById('mi-modal').close()">Cancelar</button>
  <button>Eliminar</button>
</dialog>

<!-- Botón para abrir el modal -->
<button onclick="document.getElementById('mi-modal').showModal()">
  Abrir modal
</button>
```

### `<meter>` y `<progress>` avanzados

```html
<!-- Barra de progreso de una tarea -->
<label for="tarea">Completado:</label>
<progress id="tarea" value="65" max="100">65%</progress>

<!-- Medidor con zonas semánticas (bajo/alto/óptimo) -->
<label>Temperatura del servidor:</label>
<meter
  value="72"
  min="0"
  max="100"
  low="30"
  high="80"
  optimum="50"
  title="72°C"
>
  72°C
</meter>
<!-- Verde si value está en optimum, amarillo si bajo/high, rojo si fuera -->
```

---

## 11. Caracteres especiales y entidades HTML

Algunos caracteres tienen significado especial en HTML y deben escaparse:

### Entidades esenciales

| Carácter | Entidad | Descripción |
|---|---|---|
| `<` | `&lt;` | Menor que |
| `>` | `&gt;` | Mayor que |
| `&` | `&amp;` | Ampersand |
| `"` | `&quot;` | Comilla doble |
| `'` | `&apos;` | Comilla simple |
| ` ` | `&nbsp;` | Espacio sin ruptura |
| `©` | `&copy;` | Copyright |
| `®` | `&reg;` | Marca registrada |
| `™` | `&trade;` | Trademark |
| `€` | `&euro;` | Euro |
| `—` | `&mdash;` | Guión largo |
| `–` | `&ndash;` | Guión medio |
| `…` | `&hellip;` | Puntos suspensivos |
| `«` | `&laquo;` | Comilla angular izquierda |
| `»` | `&raquo;` | Comilla angular derecha |
| `★` | `&#9733;` | Estrella sólida |
| `☆` | `&#9734;` | Estrella vacía |

```html
<!-- Uso práctico -->
<p>El precio es de 10 &euro; &mdash; ¡oferta limitada!</p>
<p>&copy; 2024 Mi Empresa. Todos los derechos reservados.</p>
<p>HTML &lt;body&gt; es el contenedor del contenido visible.</p>

<!-- Espacio sin ruptura: evita que dos palabras se separen en líneas distintas -->
<p>Versión&nbsp;2.0</p>
<p>Tel:&nbsp;+57&nbsp;300&nbsp;123&nbsp;4567</p>
```

---

## 12. Patrones de estructura real

### Estructura completa de una página web real

[Ir al proyecto practico](./base_structure.html)

---

### Cómo enlazar CSS y JavaScript

```html
<head>
  <!-- CSS: siempre en el <head> para evitar flash de contenido sin estilos -->
  <link rel="stylesheet" href="/assets/css/estilos.css" />

  <!-- CSS crítico en línea (solo para estilos above-the-fold en páginas de alto rendimiento) -->
  <style>
    /* Solo estilos del contenido visible inmediatamente */
    body { margin: 0; font-family: sans-serif; }
  </style>
</head>
<body>
  <!-- Contenido... -->

  <!-- JavaScript: antes del </body> o con defer/async en el <head> -->

  <!-- defer: descarga en paralelo, ejecuta después del HTML (recomendado) -->
  <script src="/assets/js/app.js" defer></script>

  <!-- async: descarga y ejecuta en paralelo (para scripts independientes) -->
  <script src="/assets/js/analytics.js" async></script>

  <!-- Sin atributo: bloquea el renderizado (evitar, salvo excepciones) -->
  <!-- <script src="critico.js"></script> -->
</body>
```

---

## 13. Proyecto práctico: Landing page de producto

[Ir al proyecto practico](./mid.html)

---

## Checklist de nivel medio

Antes de publicar cualquier página, verifica:

**Semántica**
- [ ] Se usan `<header>`, `<main>`, `<footer>`, `<nav>`, `<article>`, `<section>` correctamente
- [ ] Solo hay un `<h1>` por página
- [ ] La jerarquía de encabezados es lógica y sin saltos

**Accesibilidad**
- [ ] Todas las imágenes tienen `alt` apropiado (descriptivo o vacío si decorativas)
- [ ] Todos los `<input>` tienen `<label>` asociado con `for`/`id`
- [ ] Los videos tienen `<track>` con subtítulos o captions
- [ ] Hay un skip link al inicio de la página
- [ ] Los iframes tienen atributo `title`
- [ ] El contraste de colores es suficiente (verificar con herramientas)

**SEO y metadatos**
- [ ] `<title>` único y descriptivo (50-60 caracteres)
- [ ] `<meta name="description">` presente (150-160 caracteres)
- [ ] Etiqueta `<html lang="...">` correcta
- [ ] Open Graph tags para redes sociales
- [ ] URL canónica definida

**Rendimiento**
- [ ] Imágenes tienen `width` y `height` definidos
- [ ] Imágenes fuera de pantalla inicial tienen `loading="lazy"`
- [ ] Scripts usan `defer` o `async`
- [ ] Se usa `<picture>` con formatos modernos (WebP/AVIF)

---

> **Siguiente archivo:** `Master.md`  
> Se cubrirá: data attributes, microdata y Schema.org, Web Components, plantillas HTML (`<template>`), formularios con validación avanzada, patrones de rendimiento, y preparación para trabajar con frameworks.