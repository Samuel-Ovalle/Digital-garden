# 01 · HTML

> **Serie:** Digital Garden de HTML
> <br>**Modulo:** 01-Fundamentos
> <br>**Objetivo:** Comprender la estructura, semántica básica y controles nativos de HTML para construir documentos web sólidos y accesibles.
> <br>**Autor:** Samuel Felipe Ovalle Rodriguez 

---

## Tabla de Contenido

- [01 · HTML](#01--html)
  - [Tabla de Contenido](#tabla-de-contenido)
  - [¿Qué es HTML?](#qué-es-html)
    - [¿Qué hace HTML?](#qué-hace-html)
    - [El navegador como intérprete](#el-navegador-como-intérprete)
  - [Conceptos Iniciales](#conceptos-iniciales)
    - [El navegador: de bytes a pantalla](#el-navegador-de-bytes-a-pantalla)
    - [El DOM: Document Object Model](#el-dom-document-object-model)
      - [¿Qué representa el DOM?](#qué-representa-el-dom)
    - [Elementos en bloque vs elementos inline y anidamiento](#elementos-en-bloque-vs-elementos-inline-y-anidamiento)
    - [El flujo normal del documento](#el-flujo-normal-del-documento)
    - [Anatomía de las Etiquetas HTML](#anatomía-de-las-etiquetas-html)
      - [**Etiquetas contenedoras y vacías**](#etiquetas-contenedoras-y-vacías)
      - [**Estructura básica de una etiqueta**](#estructura-básica-de-una-etiqueta)
      - [**Los atributos**](#los-atributos)
      - [**Tipos de atributos**](#tipos-de-atributos)
      - [**Atributos Globales**](#atributos-globales)
      - [**`data-*`**](#data-)
    - [Atributos y el DOM](#atributos-y-el-dom)
  - [Anatomía del archivo](#anatomía-del-archivo)
    - [Estructura de un documento HTML](#estructura-de-un-documento-html)
  - [Metadatos y configuración del archivo](#metadatos-y-configuración-del-archivo)
    - [Que es `<head>`?](#que-es-head)
    - [La anatomía completa del `<head>`](#la-anatomía-completa-del-head)
    - [Herramientas para verificar el head en producción](#herramientas-para-verificar-el-head-en-producción)
  - [Texto y Semántica](#texto-y-semántica)
    - [Encabezados](#encabezados)
    - [Contenedores y Texto](#contenedores-y-texto)
    - [Listas](#listas)
    - [Semántica de Texto](#semántica-de-texto)
    - [Navegación](#navegación)
  - [Multimedia y Formularios](#multimedia-y-formularios)
    - [`<img>`: Imágenes](#img-imágenes)
      - [**Atributos Principales**](#atributos-principales)
      - [**ejemplos de imágenes:**](#ejemplos-de-imágenes)
    - [`<picture>`: imágenes responsivas y art direction](#picture-imágenes-responsivas-y-art-direction)
      - [**Estructura básica**](#estructura-básica)
      - [**Optimización por formato**](#optimización-por-formato)
      - [**Art Direction**](#art-direction)
    - [Diferencia entre `<picture>` y `srcset`](#diferencia-entre-picture-y-srcset)
      - [**`srcset`**:](#srcset)
      - [**`<picture>`**:](#picture)
    - [`<video>`: Video HTML5](#video-video-html5)
      - [**Atributos principales de `<video>`**](#atributos-principales-de-video)
      - [**Múltiples formatos**:](#múltiples-formatos)
    - [Subtítulos y accesibilidad](#subtítulos-y-accesibilidad)
      - [**Tipos de pistas**](#tipos-de-pistas)
      - [**Beneficios**](#beneficios)
    - [`<audio>`: Reproducción de Audio](#audio-reproducción-de-audio)
      - [**Atributos principales de `<audio>`**](#atributos-principales-de-audio)
    - [Formularios HTML](#formularios-html)
      - [**¿Cómo funciona un formulario?**](#cómo-funciona-un-formulario)
      - [**Anatomía de un formulario**](#anatomía-de-un-formulario)
      - [**Atributos principales del formulario**](#atributos-principales-del-formulario)
    - [`<fieldset>` y `<legend>`](#fieldset-y-legend)
    - [Inputs](#inputs)
      - [**Anatomía de un input**](#anatomía-de-un-input)
      - [**Atributos principales de un input**](#atributos-principales-de-un-input)
      - [**`<label>`: Etiquetas descriptivas**](#label-etiquetas-descriptivas)
    - [Control de un formulario](#control-de-un-formulario)

---

## ¿Qué es HTML?

**HTML** (HyperText Markup Language)
: Es el **lenguaje de marcado estándar** para crear páginas web. No es un lenguaje de programación: no tiene lógica, variables ni condiciones. Su función es **describir la estructura y el contenido** de una página.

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

## Conceptos Iniciales

Este punto cubre los fundamentos conceptuales que todo desarrollador debe tener claros antes de escribir HTML serio: cómo el navegador procesa un documento, qué es el DOM, la diferencia entre elementos en bloque e inline, y cómo funciona el flujo normal del documento.

### El navegador: de bytes a pantalla

Cuando escribes HTML, lo que realmente estás haciendo es darle instrucciones a un motor de renderizado. Entender ese proceso cambia cómo escribes código.

```
[HTML Crudo] → [Parsing] → [DOM] ──┐
                                   ├─→ [Render Tree] → [Layout] → [Paint]
[CSS] → [CSSOM] ───────────────────┘
```

---

### El DOM: Document Object Model

**El DOM es la representación estructurada del documento HTML**

El **DOM (Document Object Model)** es un modelo de objetos que el navegador genera en memoria a partir del código HTML recibido. Su función es transformar un documento de texto en una estructura jerárquica que pueda ser interpretada, manipulada y actualizada dinámicamente por el navegador y por JavaScript.

#### ¿Qué representa el DOM?

El DOM organiza el documento como un **árbol de nodos** donde cada parte del contenido se convierte en un objeto relacionado con otros objetos:

- El documento completo es el nodo raíz (`Document`).
- Cada etiqueta HTML es un nodo de tipo **Elemento** (`Element`).
- El contenido textual es un nodo de tipo **Texto** (`Text`).
- Los comentarios son nodos de tipo **Comentario** (`Comment`).
- Los atributos forman parte de los elementos y son accesibles como propiedades del objeto correspondiente.

```text
Document
└── html
    ├── head
    │   └── title
    │       └── "Mi página"  ← nodo de texto
    └── body
        ├── h1
        │   └── "Hola"
        └── p
            ├── "Un párrafo con "
            ├── strong
            │   └── "texto importante"
            └── "."
```

---

### Elementos en bloque vs elementos inline y anidamiento

Esta es la distinción más fundamental del flujo normal del documento.

1. **ELEMENTOS EN BLOQUE**
   - Ocupan todo el ancho disponible
   - Empiezan en línea nueva
   - Pueden contener bloques e inline
   - Forman la estructura del documento

```text
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│                                       Elemento 1                                         │
└──────────────────────────────────────────────────────────────────────────────────────────┘
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│                                       Elemento 2                                         │
└──────────────────────────────────────────────────────────────────────────────────────────┘
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│                                       Elemento 3                                         │
└──────────────────────────────────────────────────────────────────────────────────────────┘
```

2. **ELEMENTOS INLINE**
   - Solo ocupan el espacio de su contenido
   - Fluyen dentro del texto, no rompen la línea
   - Solo deben contener contenido inline
   - Formatean partes del contenido

```text
┌────────────┐┌────────────┐┌────────────┐┌────────────┐
│ Elemento 1 ││ Elemento 2 ││ Elemento 3 ││ Elemento 4 │
└────────────┘└────────────┘└────────────┘└────────────┘
```

> [!WARNING]
> **Regalas de anidamiento**
> - ❌ Incorrecto: bloque dentro de inline
> - ❌ Incorrecto: p dentro de p
> - ✅ Correcto: inline dentro de bloque
> - ✅ Correcto: bloque dentro de bloque

### El flujo normal del documento

El flujo normal es el **comportamiento por defecto**: los elementos se apilan **verticalmente si son bloqu**e, o fluyen **horizontalmente si son inline**, de arriba a abajo, de izquierda a derecha (en idiomas LTR).
<br>El flujo normal es el estado base. **CSS puede editarlo** (float, position: absolute, flexbox, grid), pero siempre parte de ahí.

### Anatomía de las Etiquetas HTML

Las etiquetas HTML (*HyperText Markup Language*) son los bloques fundamentales con los que se construye la estructura semántica de una página web. Cada etiqueta representa un tipo específico de contenido o comportamiento que el navegador interpreta para construir el DOM (*Document Object Model*).


#### **Etiquetas contenedoras y vacías**

1. **Elementos contenedores**
<br>Poseen apertura y cierre porque pueden contener otros nodos.

```html
<div>
  <p>Contenido</p>
</div>
```

2. **Elementos vacíos (Void Elements)**
<br> No admiten contenido interno y por lo tanto no tienen etiqueta de cierre.

```html
<img src="foto.jpg" alt="Paisaje">
<br>
<hr>
<input type="text">
<meta charset="UTF-8">
```

---

#### **Estructura básica de una etiqueta**

La mayoría de los elementos HTML están formados por:

```html
<etiqueta atributo="valor">contenido</etiqueta>
```

Descomposición:

| Parte              | Descripción                                          |
| ------------------ | ---------------------------------------------------- |
| `<etiqueta>`       | Etiqueta de apertura                                 |
| `atributo="valor"` | Atributo que añade información adicional al elemento |
| `contenido`        | Contenido del elemento                               |
| `</etiqueta>`      | Etiqueta de cierre                                   |

---

#### **Los atributos**

Los atributos proporcionan información adicional sobre un elemento.
<br>Un elemento puede tener múltiples atributos:

```html
<img src="logo.png" alt="Logo de la empresa">
```

En este ejemplo:

* `src` indica la ubicación del recurso.
* `alt` proporciona una descripción alternativa para accesibilidad.

---

#### **Tipos de atributos**

1. **Atributos con valor**
<br>Requieren un valor explícito.

```html
<a href="/productos">Productos</a>
<input type="text">
```

---

2. **Atributos booleanos**
<br>Su sola presencia activa una característica.

```html
<input disabled>
<input disabled="">
<input disabled="disabled">
```

Todos producen exactamente el mismo resultado.

Algunos atributos booleanos frecuentes:

| Atributo   | Función                   |
| ---------- | ------------------------- |
| `disabled` | Deshabilita interacción   |
| `required` | Campo obligatorio         |
| `checked`  | Marca una opción          |
| `readonly` | Solo lectura              |
| `autoplay` | Reproduce automáticamente |
| `hidden`   | Oculta el elemento        |

---

#### **Atributos Globales**

Los atributos globales pueden utilizarse prácticamente en cualquier elemento HTML.


| Atributo          | Propósito                                               | Ejemplo                   |
| ----------------- | ------------------------------------------------------- | ------------------------- |
| `id`              | Identificador único dentro del documento                | `id="header"`             |
| `class`           | Agrupación de elementos para CSS o JS                   | `class="card activa"`     |
| `title`           | Información adicional mostrada como tooltip             | `title="Más información"` |
| `hidden`          | Oculta el elemento visualmente                          | `hidden`                  |
| `lang`            | Define el idioma del contenido                          | `lang="es"`               |
| `dir`             | Dirección del texto                                     | `dir="rtl"`               |
| `tabindex`        | Controla el orden de navegación por teclado             | `tabindex="0"`            |
| `contenteditable` | Permite editar el contenido desde el navegador          | `contenteditable`         |
| `draggable`       | Permite arrastrar el elemento                           | `draggable="true"`        |
| `spellcheck`      | Activa o desactiva corrección ortográfica               | `spellcheck="true"`       |
| `translate`       | Indica si el contenido puede traducirse automáticamente | `translate="no"`          |
| `style`           | Define estilos CSS en línea                             | `style="color:red"`       |

---

#### **`data-*`**

HTML permite almacenar información personalizada mediante atributos `data-*`.

```html
<button
  data-producto-id="42"
  data-precio="19900"
>
  Comprar
</button>
```

Estos atributos son válidos según el estándar HTML y están diseñados específicamente para intercambiar datos entre HTML y JavaScript.
<br>El navegador transforma automáticamente:

```text
data-producto-id
↓
productoId

data-precio
↓
precio
```

Este proceso se conoce como conversión de **kebab-case** a **camelCase**.

```javascript
const boton = document.querySelector("button");

console.log(boton.dataset.productoId);
console.log(boton.dataset.precio);
```

Resultado:

```javascript
"42"
"19900"
```

---

### Atributos y el DOM

Cuando el navegador analiza el HTML, cada atributo se convierte en una propiedad accesible desde el DOM.

HTML:

```html
<input id="correo" value="usuario@email.com">
```

JavaScript:

```javascript
const input = document.querySelector("#correo");

console.log(input.id);
console.log(input.value);
```

Los atributos funcionan como la configuración inicial del elemento, mientras que las propiedades del DOM representan su estado actual durante la ejecución.

Por esta razón, modificar una propiedad desde JavaScript no siempre implica modificar el atributo original del HTML.

> Una etiqueta HTML define la naturaleza semántica de un elemento, mientras que los atributos proporcionan información adicional que modifica su comportamiento, accesibilidad, apariencia o interacción. Durante el proceso de análisis del documento, el navegador transforma estas etiquetas y atributos en objetos del DOM que pueden ser manipulados dinámicamente mediante JavaScript.

---

> [!Warning]
> Un error es asumir que HTML inválido no funciona. El navegador es extremadamente tolerante
> <br><br> HTML inválido que el navegador igual renderiza:
> `<p>Párrafo sin cerrar`
> <br> El navegador lo interpreta como:
> `<p>Párrafo sin cerrar</p>`
> <br><br> La regla es escribir HTML válido no porque el navegador lo exija, sino porque el comportamiento de reparación varía entre navegadores, complica el debugging, y el HTML semántico correcto es la base del SEO y la accesibilidad.

## Anatomía del archivo

Todo documento HTML válido tiene la siguiente estructura mínima:

| Línea | Qué hace |
|---|---|
| `<!DOCTYPE html>` | Le indica al navegador que el documento usa HTML5. Siempre va primero. |
| `<html lang="es">` | Elemento raíz. Contiene todo el documento. `lang` indica el idioma. |
| `<head>` | Sección de metadatos. No se muestra en pantalla. |
| `<meta charset="UTF-8">` | Define la codificación de caracteres (permite tildes, ñ, etc.). |
| `<meta name="viewport" ...>` | Hace la página adaptable a dispositivos móviles. |
| `<title>` | Título de la pestaña del navegador. |
| `<body>` | Todo lo que se muestra en pantalla va aquí. |

### Estructura de un documento HTML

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

---

## Metadatos y configuración del archivo

Hay cuatro categorías principales de metadatos:

1. Configuración del documento — charset, viewport, compatibilidad

2. Identidad y SEO — título, descripción, keywords, autor

3. Redes sociales — Open Graph, Twitter Cards

4. Recursos externos — CSS, favicon, fuentes, preloads

---

### Que es `<head>`?

El `<head>` es la sección invisible del documento. El navegador la procesa antes de renderizar cualquier cosa. Todo lo que va ahí son instrucciones para el navegador, motores de búsqueda y redes sociales, no contenido para el usuario.

### La anatomía completa del `<head>`

**BLOQUE 1: CONFIGURACIÓN ESENCIAL**
<br>Siempre primero — el charset debe ir en los primeros 1024 bytes del archivo

| Linea                                                                  | Qué hace                                                         |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------- |
| `<meta charset="UTF-8">`                                               | Codificación de caracteres                                       |
| `<meta http-equiv="X-UA-Compatible" content="IE=edge">`                | Compatibilidad con IE (legacy).<br>Ya no es necesario en proyectos modernos pero lo verás en codebases viejos |
| `<meta name="viewport" content="width=device-width, initial-scale=1">` | Viewport: fundamental para responsive design <ul><li>`width=device-width` → ancho = ancho del dispositivo</li><li>`initial-scale=1` → sin zoom inicial</li><li>(NO uses user-scalable=no — rompe accesibilidad)</li><ul>|

``` html
<head>
  <!-- ══════════════════════════════════════
      BLOQUE 1: CONFIGURACIÓN ESENCIAL
  ══════════════════════════════════════ -->
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1">
</head>
```

**BLOQUE 2: IDENTIDAD Y SEO**

| Linea                                                         | Qué es                                                                       |
| ------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `<title></title>`                                             | **Título:** aparece en la pestaña del navegador y es el factor SEO más importante del head.<br>**Longitud ideal:** 50–60 caracteres |
| `<meta name="description" content="Contenido">`               | **Descripción:** snippet en resultados de búsqueda. No afecta ranking directamente pero sí el CTR.<br>**Longitud ideal:** 150–160 caracteres|
| `<meta name="keywords" content="palabras, clave">`            | **Keywords:** Google ya no las usa, pero Bing y algunos motores menores sí las consideran |
| `<meta name="author" content="Samuel Ovalle">`                | **Autor del documento**                                                      |
| `<meta name="robots" content="index, follow">`                | **Robots:** controla indexación y seguimiento de links <ul><li>`index/noindex` → incluir o excluir de resultados</li><li>`follow/nofollow` → seguir o ignorar los links</li></ul>|
| `<link rel="canonical" href="https://misitio.com/guia-html">` | **Canonical:** dice cuál es la URL "oficial" del contenido.<br>Previene duplicados cuando hay múltiples URLs para el mismo contenido |

``` html
<head>
  <!-- ══════════════════════════════════════
      BLOQUE 2: IDENTIDAD Y SEO
  ══════════════════════════════════════ -->
  <title>Guía de HTML | Aprende desde cero hasta senior</title>
  <meta name="description" content="Aprende HTML desde los fundamentos hasta conceptos avanzados. Guía completa con ejemplos prácticos y proyectos reales.">
  <meta name="keywords" content="html, tutoriales, desarrollo web, front-end">
  <meta name="author" content="Samuel García">
  <meta name="robots" content="index, follow">
  <link rel="canonical" href="https://misitio.com/guia-html">
</head>
```

**BLOQUE 3: OPEN GRAPH (Facebook, LinkedIn, WhatsApp, Slack, etc.)**
<br>Controla cómo se ve el link al compartirlo

| Linea                                                                   | Qué es                                                             |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------ |
| `<meta property="og:type" content="website">`                           | Define el tipo de contenido compartido (sitio web, artículo, video, etc.). |
| `<meta property="og:title" content="Guía de HTML De cero a senior">`    | Título mostrado al compartir la página en redes sociales.          |
| `<meta property="og:description" content="Descripción">`                | Descripción breve del contenido para vistas previas sociales.      |
| `<meta property="og:image" content="https://misitio.com/og-image.jpg">` | Imagen destacada utilizada en la tarjeta de vista previa.          |
| `<meta property="og:url" content="https://misitio.com/guia-html">`      | URL canónica de la página compartida.                              |
| `<meta property="og:locale" content="es_CO">`                           | Idioma y región principal del contenido.                           |
| `<meta property="og:site_name" content="Mi Sitio Web">`                 | Nombre del sitio web que publica el contenido                      |

``` html
<head>
  <!-- ══════════════════════════════════════
      BLOQUE 3: OPEN GRAPH 
  ══════════════════════════════════════ -->
  <meta property="og:type"        content="website">
  <meta property="og:title"       content="Guía de HTML | De cero a senior">
  <meta property="og:description" content="Aprende HTML con ejemplos prácticos y proyectos reales.">
  <meta property="og:image"       content="https://misitio.com/og-image.jpg">
  <meta property="og:url"         content="https://misitio.com/guia-html">
  <meta property="og:locale"      content="es_CO">
  <meta property="og:site_name"   content="Mi Sitio Web">
</head>
```

**BLOQUE 4: TWITTER CARDS**
<br>(Funciona también en X/Twitter)

| Linea                                                                         | Qué es                                                   |
| ----------------------------------------------------------------------------- | -------------------------------------------------------- |
| `<meta name="twitter:card" content="summary_large_image">`                    | Define el formato de la tarjeta mostrada en X (Twitter). |
| `<meta name="twitter:site" content="@mi_usuario">`                            | Usuario oficial asociado al sitio web.                   |
| `<meta name="twitter:title" content="Guía de HTML De cero a senior">`         | Título mostrado en la tarjeta compartida.                |
| `<meta name="twitter:description" content="Descripción">`                     | Resumen breve del contenido compartido.                  |
| `<meta name="twitter:image" content="https://misitio.com/twitter-image.jpg">` | Imagen destacada utilizada en la vista previa.           |

``` html
<head>
  <!-- ══════════════════════════════════════
      BLOQUE 4: TWITTER CARDS
  ══════════════════════════════════════ -->
  <meta name="twitter:card"        content="summary_large_image">
  <meta name="twitter:site"        content="@mi_usuario">
  <meta name="twitter:title"       content="Guía de HTML | De cero a senior">
  <meta name="twitter:description" content="Aprende HTML con ejemplos prácticos y proyectos reales.">
  <meta name="twitter:image"       content="https://misitio.com/twitter-image.jpg">
</head>
```

**BLOQUE 5: ÍCONOS Y RECURSOS**

| Linea                                                                                        | Qué es                                        |
| -------------------------------------------------------------------------------------------- | --------------------------------------------- |
| `<link rel="icon" href="/favicon.svg" type="image/svg+xml">`                                 | **Define:** el favicon mostrado en pestañas y marcadores.<br>**Favicon moderno:** SVG (escala perfecto en cualquier tamaño) |
| `<link rel="icon" href="/favicon.ico" sizes="any">`                                          | Favicon alternativo compatible con múltiples tamaños.<br>Fallback para navegadores que no soporten SVG |
| `<link rel="apple-touch-icon" href="/apple-touch-icon.png">`                                 | Ícono para iPhone/iPad al agregar a pantalla de inicio |
| `<link rel="manifest" href="/manifest.webmanifest">`                                         | Vincula el manifiesto de una PWA (Progressive Web Apps) |
| `<meta name="theme-color" content="#6366f1">`                                              | Color del tema en móviles (barra del navegador en Android) |
| `<link rel="preconnect" href="https://fonts.googleapis.com">`                                | **Preconnect:** establece conexión anticipada a dominios de terceros.<br>Acelera la carga de fuentes, CDNs, APIs externas |
| `<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>`                       | Preconecta recursos externos que requieren credenciales CORS. |
| `<link rel="preload" href="/fonts/mi-fuente.woff2" as="font" type="font/woff2" crossorigin>` | **Preload:** carga anticipada de recursos críticos, (fuente, imagen hero, script crítico).<br>Solo para recursos que el navegador NO descubriría pronto solo |
| `<link rel="stylesheet" href="/styles/main.css">`                                            | CSS principal — siempre en el <head>, nunca al final del body |

``` html
<head>
  <!-- ══════════════════════════════════════
      BLOQUE 5: ÍCONOS Y RECURSOS
  ══════════════════════════════════════ -->
  <link rel="icon" href="/favicon.svg" type="image/svg+xml">
  <link rel="icon" href="/favicon.ico" sizes="any">
  <link rel="apple-touch-icon" href="/apple-touch-icon.png">
  <link rel="manifest" href="/manifest.webmanifest">
  <meta name="theme-color" content="#6366f1">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link rel="preload" href="/fonts/mi-fuente.woff2" as="font" type="font/woff2" crossorigin>
  <link rel="stylesheet" href="/styles/main.css">
</head>
```

> [!NOTE]
> **Reglas no escritas** 
> - **Configuración esencial:** charset · viewport · X-UA-Compatible
> - **Identidad y SEO:** title · description · robots · canonical
> - **Redes sociales:** Open Graph · Twitter Cards
> - **Íconos y PWA:** favicon · apple-touch-icon · manifest
> - **Recursos y rendimiento:** preload · preconnect · CSS · fonts

> [!WARNING]
> **Errores comunes**
> 1. Olvidar el canonical en sitios con múltiples URLs:<br>Si tu página existe en https://misitio.com/pagina y también en https://misitio.com/pagina?ref=newsletter, Google ve dos páginas distintas y divide el peso SEO. El canonical le dice cuál es la versión oficial.
> 2. Open Graph sin imagen o con imagen del tamaño incorrecto:<br>WhatsApp, Slack y LinkedIn no van a mostrar preview si no hay og:image, o si la imagen es menor a 200×200px. El tamaño estándar es 1200×630px.
> 3. `<title>` genérico o duplicado:<br>El error más común en proyectos grandes: todas las páginas con `<title>Mi Sitio Web</title>` Cada página necesita un título único y descriptivo.

### Herramientas para verificar el head en producción
* **Facebook Sharing Debugger** → developers.facebook.com/tools/debug — valida Open Graph
* **Twitter Card Validator** → cards-dev.twitter.com/validator — valida Twitter Cards
* **Google Rich Results Test** → search.google.com/test/rich-results — valida SEO estructurado
* **Lighthouse (DevTools de Chrome)** → audita viewport, descripción, title y rendimiento del head

---

## Texto y Semántica

El HTML semántico no es opcional — es la base del SEO, la accesibilidad y la mantenibilidad.

¿Quiero agrupar contenido?
<br>
  → ¿Tiene significado semántico? → Busca el elemento correcto
<br>
  → ¿No hay elemento que aplique? → `<div>` (bloque) o `<span>` (inline)

### Encabezados

Los encabezados (`<h1>` a `<h6>`) no son tamaños de fuente. Son jerarquía documental — le dicen al navegador, a los lectores de pantalla y a Google cómo está estructurado el contenido.

| Encabezado | Función                              |
| ---------- | ------------------------------------ |
| `<h1>`     | Tema principal — solo uno por página |
| `<h2>`     | Sección principal                    |
| `<h3>`     | Sub sección                          |
| `<h4>`     | Sub-sub sección                      |
| `<h5>`     | Detalle específico                   |
| `<h6>`     | Nota secundaria                      |

> [!NOTE]
> **La regla de oro:**<br> la jerarquía de encabezados debe tener sentido si se lee como un índice de libro. Si extraes todos los <h> del documento y no tienen coherencia, el documento está mal estructurado.

> [!WARNING]
> **Errores críticos:**
> - ❌ Saltar niveles — rompe la jerarquía
> - ❌ Usar h1 múltiples veces por razones visuales
> - ❌ Elegir encabezado por tamaño, no por significado
> - ✅ El tamaño se controla con CSS, no con el nivel del encabezado

---

### Contenedores y Texto

Los elementos de contenedor organizan el flujo. Los de texto formatean sin romper la línea.

1. **Contenedores de bloque**

| Etiqueta                                            | Descripción                                                                            |
| --------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `<p>`                                               | Párrafo — la unidad básica de texto                                                    |
| `<div>`                                             | contenedor genérico sin significado semántico.<br>Solo úsalo cuando ningún elemento semántico aplique |
| `<blockquote cite="https://developer.mozilla.org">` | cita de una fuente externa                                                             |
| `<Pre>`                                             | Texto preformateado — preserva espacios y saltos de línea                              |
| `<hr>`                                              | ruptura temática entre secciones (no solo una línea decorativa)                        |

2. **Contenedores de inline**

| Etiqueta | Descripción                                                                                      |
| -------- | ------------------------------------------------------------------------------------------------ |
| `span`   | Contenedor inline genérico sin semántica.<br>Úsalo solo para aplicar estilos a partes del texto. |
| `a`      | Crea enlaces a páginas, archivos o secciones.                                                    |
| `strong` | Indica contenido de gran importancia semántica.                                                  |
| `em`     | Marca texto que requiere énfasis semántico.                                                      |
| `mark`   | Resalta texto relevante dentro del contexto.                                                     |
| `code`   | Representa fragmentos de código o comandos.                                                      |
| `kbd`    | Representa entradas realizadas mediante teclado.                                                 |
| `small`  | Muestra información secundaria o aclaraciones.                                                   |
| `sub`    | Presenta texto en posición de subíndice.                                                         |
| `sup`    | Presenta texto en posición de superíndice.                                                       |
| `time`   | Representa fechas, horas o duraciones.                                                           |
| `abbr`   | Define abreviaturas o acrónimos con significado.                                                 |

---

### Listas

Las listas son más importantes de lo que parecen. Los menús de navegación, los pasos de un proceso, las características de un producto — todo eso son listas semánticamente.

¿Quiero mostrar una lista?
  - ¿El orden importa?              → `<ol>`
  - ¿El orden no importa?           → `<ul>`
  - ¿Son pares término/valor?       → `<dl>` / `<dt>` / `<dd>`

1. **`<ul>`:** lista desordenada — el orden no importa
2. **`<ol>`:** lista ordenada — el orden SÍ importa
   - `<ol start="5">`: empieza a contar desde 5
   - `<ol reversed>`: cuenta hacia atrás: 3, 2, 1
   - `<ol type="A">`: letras: A, B, C...
3. **<dl>:** lista de definiciones — pares término/descripción
   - `<dt>`: Término
   - `<dd>`: Descripción — Un término puede tener múltiples definiciones

**Listas anidadas**

``` html
<ul>
  <li>Frontend
    <ul>
      <li>HTML</li>
      <li>CSS</li>
      <li>JavaScript</li>
    </ul>
  </li>
  <li>Backend
    <ul>
      <li>PHP</li>
      <li>Node.js</li>
    </ul>
  </li>
</ul>
```

---

### Semántica de Texto

Hay muchos elementos que parecen sinónimos pero tienen significados distintos; estas etiquetas son contenedores inline

¿Quiero mostrar texto importante?
  - ¿Es urgente o crítico?          → `<strong>`
  - ¿Es énfasis que cambia sentido? → `<em>`
  - ¿Es resaltado contextual?       → `<mark>`
  - ¿Es tipográfico/convencional?   →  `<b>` o `<i>`

| Semántico (preferido)                                 | Presentacional (evitar)                    |
| ----------------------------------------------------- | ------------------------------------------ |
| `<strong>` — <strong> importancia semántica </strong> | `<b>` — <b> solo negrita visual </b>       |
| `<em>` — <em> énfasis semántico </em>                 | `<i>` — <i> cursiva tipográfica </i>       |
| `<del>` — <del> contenido eliminado </del>            | `<ins>` — <ins> contenido insertado </ins> |
| `<mark>` — <mark> texto resaltado </mark>             | `<abbr>` — <abbr> abreviatura <abbr>       |

* Texto complementario
  - `<small>`: <small> letra pequeña legal o secundaria </small>
  - `<sup>`: superíndices <sup>2</sup>
  - `<sub>`: subíndices <sub>1</sub>

* Texto técnico
  - `<code>`: <code> fragmento de código </code>
  - `<kbd>`: <kbd> entrada del teclado </kbd>
  - `<samp>`: <samp> salida de un programa </samp>
  - `<var>`: <var> variable matemática o de programación </var>

---

### Navegación

Los enlaces son la base de la web. Pero hay mucho más que href:

``` html
<a href="https://developer.mozilla.org"
   target="_blank"
   rel="noopener noreferrer"
   title="Documentación oficial de MDN">
  MDN Web Docs
</a>
```

**Tipos de href**
1. URL absoluta

``` html
<a href="https://misitio.com/pagina">Enlace externo</a>
```

2. URL relativa

``` html
<a href="/pagina">Desde la raíz del sitio</a>
<a href="./pagina">Relativa al directorio actual</a>
<a href="../pagina">Directorio padre</a>
```

3. Ancla: salta a un id en la misma página o de otra página

``` html
<!-- Ancla en la misma página -->
<a href="#seccion-contacto">Ir a contacto</a>
<section id="seccion-contacto">...</section>

<!-- Ancla en otra página -->
<a href="/about#equipo">Ver el equipo</a>
```

4. Descarga: fuerza la descarga del archivo

``` html
<a href="/archivos/guia.pdf" download>Descargar guía</a>
<a href="/archivos/guia.pdf" download="guia-html-2025.pdf">Descargar guía</a>
```

**ATRIBUTO rel — controla la relación entre documentos**

| Valor `rel`  | Descripción breve                                     |
| ------------ | ----------------------------------------------------- |
| `noopener`   | Evita que la página destino acceda a `window.opener`. |
| `noreferrer` | Oculta la URL de origen al abrir el enlace.           |
| `nofollow`   | Indica a buscadores que no sigan el enlace.           |
| `sponsored`  | Identifica enlaces publicitarios o patrocinados.      |
| `ugc`        | Marca enlaces creados por usuarios.                   |
| `next`       | Señala el recurso siguiente en una secuencia.         |
| `prev`       | Señala el recurso anterior en una secuencia.          |


- **`target="_blank"`**: abre en pestaña nueva.

> [!WARNING]
> SIEMPRE acompañar target="_blank" con rel="noopener noreferrer"

## Multimedia y Formularios

Este punto cubre las dos áreas donde HTML tiene más potencia nativa: multimedia y formularios. Los formularios bien hechos son accesibles, validados y usables sin JavaScript.

> Los elementos multimedia modernos (`<picture>`, `<video>` y `<audio>`) permiten adaptar el contenido a las capacidades del navegador y del dispositivo. Utilizados correctamente, mejoran el rendimiento, reducen el consumo de datos, aumentan la accesibilidad y ofrecen una experiencia de usuario significativamente superior.

### `<img>`: Imágenes
``` html
<img
  src="/img/foto-400.jpg"
  srcset="
    /img/foto-400.jpg  400w,
    /img/foto-800.jpg  800w,
    /img/foto-1200.jpg 1200w
  "

  sizes="
    (max-width: 600px)  100vw,
    (max-width: 1000px) 50vw,
    800px
  "

  alt="Desarrolladora escribiendo código en un portátil"
  width="800"
  height="600"
  loading="lazy"
  decoding="async"

>
```

#### **Atributos Principales**

| Atributo           | Descripción breve                                          |
| ------------------ | ---------------------------------------------------------- |
| `src`              | URL de la imagen principal mostrada por defecto.           |
| `srcset`           | Lista de versiones de imagen para distintos tamaños.       |
| `sizes`            | Indica el espacio visual que ocupará la imagen.            |
| `alt`              | Texto alternativo para accesibilidad y carga fallida.      |
| `width`            | Define el ancho intrínseco de la imagen.                   |
| `height`           | Define la altura intrínseca de la imagen.                  |
| `loading="lazy"`   | Retrasa la carga hasta que la imagen sea necesaria.        |
| `decoding="async"` | Permite decodificar la imagen sin bloquear el renderizado. |

#### **ejemplos de imágenes:**
1. Imagen decorativa: alt vacío — el lector de pantalla la salta
  ``` html
  <img src="/img/separador-decorativo.svg" alt="">
  ```

2. Imagen informativa: alt describe lo que comunica la imagen
  ``` html
  <img src="/img/grafico-ventas.png"
      alt="Gráfico de barras: ventas Q3 subieron 40% vs Q2">
  ```

3. Imagen funcional (dentro de un enlace o botón): alt describe la acción
  ``` html
  <a href="/">
    <img src="/img/logo.svg" alt="Página de inicio de Mi Sitio">
  </a>
  ```

### `<picture>`: imágenes responsivas y art direction

El elemento `<picture>` actúa como un contenedor para múltiples versiones de una misma imagen. Permite que el navegador seleccione automáticamente el recurso más adecuado según:

* Formato soportado por el navegador.
* Resolución de pantalla.
* Tamaño del viewport.
* Densidad de píxeles del dispositivo.
* Condiciones definidas mediante media queries.

A diferencia de `<img>`, `<picture>` no muestra una imagen por sí mismo; delega la selección a los elementos `<source>` contenidos en su interior.

#### **Estructura básica**

```html
<picture>
  <source srcset="imagen.avif" type="image/avif">
  <source srcset="imagen.webp" type="image/webp">

  <img
    src="imagen.jpg"
    alt="Descripción de la imagen"
  >
</picture>
```

El navegador evalúa cada `<source>` de arriba hacia abajo:

1. Comprueba si soporta el formato indicado.
2. Si es compatible, utiliza ese recurso.
3. Si no encuentra ninguno compatible, utiliza la imagen definida en `<img>`.

---

#### **Optimización por formato**

Una práctica moderna consiste en servir formatos más eficientes antes de recurrir a formatos tradicionales.

```html
<picture>
  <source
    srcset="/img/hero.avif"
    type="image/avif"
  >

  <source
    srcset="/img/hero.webp"
    type="image/webp"
  >

  <img
    src="/img/hero.jpg"
    alt="Vista aérea de Bogotá al amanecer"
    width="1200"
    height="630"
  >
</picture>
```

**Flujo de selección**

```text
¿Soporta AVIF?
│
├─ Sí → usa AVIF
│
└─ No
    │
    ├─ ¿Soporta WebP?
    │
    ├─ Sí → usa WebP
    │
    └─ No → usa JPEG
```

**Orden recomendado de formatos**

| Formato | Características                                    |
| ------- | -------------------------------------------------- |
| AVIF    | Mejor compresión y calidad actuales                |
| WebP    | Excelente compatibilidad moderna                   |
| JPEG    | Compatible con prácticamente todos los navegadores |
| PNG     | Adecuado para imágenes con transparencia           |

---

#### **Art Direction**

El concepto de Art Direction consiste en servir imágenes visualmente distintas según el contexto.
<br>No se trata únicamente de reducir el tamaño del archivo, sino de mostrar una composición diferente.

Supongamos una fotografía panorámica:

```text
┌──────────────────────────────┐
│ Persona | Oficina | Ciudad   │
└──────────────────────────────┘
```

Si simplemente se reduce para móvil, el sujeto principal puede quedar demasiado pequeño.

Con *Art Direction* se puede usar una versión recortada:

```text
┌───────────┐
│ Persona   │
└───────────┘
```

Esto mejora:

1. Legibilidad visual.
2. Experiencia de usuario.
3. Conversión en páginas comerciales.
4. Velocidad de carga.

Ejemplo:

```html
<picture>
  <!-- Imagen panorámica para escritorio -->
  <source
    media="(min-width: 800px)"
    srcset="/img/hero-wide.webp"
  >

  <!-- Imagen vertical para móvil -->
  <source
    media="(max-width: 799px)"
    srcset="/img/hero-mobile.webp"
  >

  <img
    src="/img/hero-wide.jpg"
    alt="Equipo de trabajo en reunión"
  >
</picture>
```

### Diferencia entre `<picture>` y `srcset`

Muchos desarrolladores confunden ambos mecanismos.

#### **`srcset`**:
<br>Sirve para ofrecer la misma imagen en distintas resoluciones.

```html
<img
  src="foto-400.jpg"
  srcset="
    foto-400.jpg 400w,
    foto-800.jpg 800w,
    foto-1200.jpg 1200w
  "
  sizes="
    (max-width: 600px) 100vw,
    (max-width: 1000px) 50vw,
    800px
  "
  alt="Paisaje"
>
```

El contenido visual es el mismo.

Solo cambia la resolución.

#### **`<picture>`**:
<br>Permite cambiar completamente la imagen.

```html
<picture>
  <source media="(min-width: 768px)"
          srcset="banner-escritorio.jpg">

  <source media="(max-width: 767px)"
          srcset="banner-movil.jpg">

  <img src="banner.jpg" alt="Banner principal">
</picture>
```

El contenido visual puede ser distinto.

---

### `<video>`: Video HTML5

El elemento `<video>` permite reproducir contenido audiovisual sin necesidad de complementos externos.

```html
<video
  width="1280"
  height="720"
  controls
  poster="/img/thumbnail.jpg"
  preload="metadata"
  playsinline
>
  <source src="/video/demo.webm" type="video/webm">
  <source src="/video/demo.mp4"  type="video/mp4">

  <p>
    Tu navegador no soporta video HTML5.
    <a href="/video/demo.mp4">
      Descarga el video
    </a>
  </p>
</video>
```

#### **Atributos principales de `<video>`**
| Atributo      | Función                                                                                                                     |
| ------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `controls`    | Muestra controles nativos                                                                                                   |
| `autoplay`    | Reproduce automáticamente                                                                                                   |
| `muted`       | Inicia sin sonido                                                                                                           |
| `loop`        | Repite continuamente                                                                                                        |
| `poster`      | Imagen previa a la reproducción                                                                                             |
| `preload`     | Define qué debe descargarse inicialmente<ol><li>`metadata` → videos normales</li><li>`none` → videos pesados o poco usados</li><li>`auto` → solo cuando sea realmente necesario</li><ol>      |
| `playsinline` | Evita pantalla completa automática en móviles                                                                               |
| `width`       | Anchura del video                                                                                                           |
| `height`      | Altura del video                                                                                                            |

---

#### **Múltiples formatos**:
<br>Al igual que `<picture>`, el navegador evalúa cada `<source>` hasta encontrar uno compatible.

| Formato     | Compatibilidad                         |
| ----------- | -------------------------------------- |
| MP4 (H.264) | Compatibilidad prácticamente universal |
| WebM        | Excelente compresión y calidad         |
| Ogg         | Compatibilidad limitada                |

---

### Subtítulos y accesibilidad

El elemento `<track>` añade pistas de texto sincronizadas.

```html
<track
  kind="subtitles"
  src="/subtitulos/demo-es.vtt"
  srclang="es"
  label="Español"
  default
>
```
#### **Tipos de pistas**
| Valor          | Función                                             |
| -------------- | --------------------------------------------------- |
| `subtitles`    | Traducciones y subtítulos                           |
| `captions`     | Subtítulos con sonidos y contexto                   |
| `descriptions` | Descripciones para usuarios con discapacidad visual |
| `chapters`     | Navegación por capítulos                            |
| `metadata`     | Información para scripts                            |

#### **Beneficios**
1. Accesibilidad para personas con discapacidad auditiva.
2. Consumo de contenido sin sonido.
3. Internacionalización.
4. Mejor comprensión del contenido.

---

### `<audio>`: Reproducción de Audio

El elemento `<audio>` funciona de manera muy similar a `<video>`, pero está diseñado exclusivamente para contenido sonoro.

```html
<audio controls preload="metadata">
  <source src="/audio/podcast.mp3" type="audio/mpeg">
  <source src="/audio/podcast.ogg" type="audio/ogg">

  <p>
    Tu navegador no soporta audio HTML5.
  </p>
</audio>
```

#### **Atributos principales de `<audio>`**
| Atributo   | Función                           |
| ---------- | --------------------------------- |
| `controls` | Muestra controles de reproducción |
| `autoplay` | Reproduce automáticamente         |
| `muted`    | Silencia el audio                 |
| `loop`     | Reproduce en bucle                |
| `preload`  | Controla la descarga inicial      |

---

### Formularios HTML

Los formularios son el mecanismo principal de interacción usuario→servidor. Un formulario bien construido funciona incluso sin JavaScript.

Un formulario puede enviar datos a:
* Un servidor backend (PHP, Node.js, Python, Java, etc.).
* Una API REST.
* Un servicio externo.
* Un script JavaScript ejecutado en el navegador.

> Un formulario HTML no es simplemente una colección de campos. Es un mecanismo de serialización y envío de datos que conecta la interfaz de usuario con un servidor mediante el protocolo HTTP. Comprender la relación entre `form`, `name`, `method`, `action` y `enctype` es fundamental para entender cómo fluye la información desde el navegador hasta una aplicación web.

---

#### **¿Cómo funciona un formulario?**

Cuando el usuario pulsa un botón de envío (`submit`):

1. El navegador recopila todos los controles del formulario que poseen atributo `name`.
2. Convierte esos datos a un formato determinado por `enctype`.
3. Construye una petición HTTP.
4. Envía la petición a la URL definida en `action`.
5. El servidor recibe y procesa los datos.

```text
Usuario -> Formulario HTML -> Datos serializados -> Petición HTTP -> Servidor / API -> Respuesta
```

---

#### **Anatomía de un formulario**

```html
<form
  action="/procesar-contacto"
  method="POST"
  enctype="application/x-www-form-urlencoded"
  novalidate
>

  <fieldset>
    <legend>Información de contacto</legend>

    <div class="campo">
      <label for="nombre">Nombre completo</label>

      <input
        type="text"
        id="nombre"
        name="nombre"
        autocomplete="name"
        required
      >
    </div>

    <div class="campo">
      <label for="email">Correo electrónico</label>

      <input
        type="email"
        id="email"
        name="email"
        autocomplete="email"
        required
      >
    </div>

    <div class="campo">
      <label for="mensaje">Mensaje</label>

      <textarea
        id="mensaje"
        name="mensaje"
        rows="5"
        maxlength="1000"
        required
      ></textarea>
    </div>

  </fieldset>

  <button type="submit">
    Enviar mensaje
  </button>

  <button type="reset">
    Limpiar
  </button>

</form>
```

---

#### **Atributos principales del formulario**

El elemento `<form>` actúa como contenedor principal de todos los controles interactivos.

| Atributo                                      | Descripción breve                                                                           |
| --------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `action`                                      | URL que recibirá los datos enviados por el formulario.                                      |
| `method`                                      | Método HTTP utilizado para enviar los datos.<ol><li>**GET:** Los datos se agregan a la URL.</li><li>**POST:** Los datos se envían en el cuerpo de la petición HTTP.</li></ol>               |
| `enctype="application/x-www-form-urlencoded"` | Define el formato de codificación de los datos.                                             |
| `enctype="multipart/form-data"`               | Permite enviar archivos en formularios.                                                     |
| `application/x-www-form-urlencoded`           | Codificación predeterminada para formularios sin archivos.                                  |
| `multipart/form-data`                         | Permite enviar archivos junto con otros datos.                                              |
| `text/plain`                                  | Envía datos como texto plano sin codificación especial.                                     |
| `novalidate`                                  | Desactiva la validación automática del navegador.                                           |

---

### `<fieldset>` y `<legend>`

Permiten agrupar campos relacionados semánticamente.

```html
<fieldset>

  <legend>
    Información personal
  </legend>

  ...

</fieldset>
```

Resultado conceptual:

```text
┌──────────────────────┐
│ Información personal │
├──────────────────────┤
│ Nombre               │
│ Correo               │
│ Teléfono             │
└──────────────────────┘
```

Son especialmente importantes para:

1. Accesibilidad.
2. Formularios extensos.
3. Grupos de radios y checkboxes.

---

### Inputs

HTML5 introdujo tipos de input especializados que activan teclados específicos en móvil y validación nativa en el navegador.

> [!WARNING]
> **La regla del label:** todo input debe tener un label asociado. Siempre. Sin excepción. Es accesibilidad, usabilidad y SEO al mismo tiempo.

---

#### **Anatomía de un input**

```html
<input
  id="nombre"
  name="nombre"
  value="Samuel"
>
```

#### **Atributos principales de un input**

| Atributo | Descripción breve                                                          |
| -------- | -------------------------------------------------------------------------- |
| `id`     | Identificador único para CSS, JavaScript y etiquetas `label`.              |
| `name`   | Nombre de la variable enviada al servidor.<br>Sin name el dato no se envía |
| `value`  | Valor actual que será enviado con el formulario.                           |

---

#### **`<label>`: Etiquetas descriptivas**

Cada campo debe tener una descripción asociada.

```html
<label for="email">
  Correo electrónico
</label>

<input
  id="email"
  name="email"
  type="email"
>
```

Relación:

```text
label[for]
      │
      ▼
input[id]
```

Beneficios:

1. Accesibilidad.
2. Mejor experiencia de usuario.
3. Área de clic ampliada.

---

### Control de un formulario

1. **Control de los datos de un input**

| Elemento / inputs               | Descripción breve                                 |
| ------------------------------- | ------------------------------------------------- |
| `input type="text"`             | Campo para introducir texto libre.                |
| `input type="email"`            | Campo para direcciones de correo electrónico.     |
| `input type="password"`         | Campo que oculta los caracteres escritos.         |
| `input type="number"`           | Campo para valores numéricos.                     |
| `min`                           | Valor mínimo permitido en la entrada.             |
| `max`                           | Valor máximo permitido en la entrada.             |
| `select`                        | Lista desplegable de opciones seleccionables.     |
| `option`                        | Opción individual dentro de un `select`.          |
| `value`                         | Valor enviado al seleccionar una opción.          |
| `input type="checkbox"`         | Casilla para activar o desactivar opciones.       |
| `input type="radio"`            | Permite seleccionar una única opción de un grupo. |
| `input type="file"`             | Permite seleccionar archivos del dispositivo.     |
| `name`                          | Identifica el dato enviado al servidor.           |

1. **Control de acciones de un botón**

| Elemento / botones              | Descripción breve                                 |
| ------------------------------- | ------------------------------------------------- |
| `button`                        | Elemento interactivo que ejecuta una acción.      |
| `button type="submit"`          | Envía los datos del formulario.                   |
| `button type="reset"`           | Restaura los valores iniciales del formulario.    |
| `button type="button"`          | Botón sin comportamiento predeterminado.          |

---