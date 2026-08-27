<link rel="stylesheet" href="../global-style.css">

<header id="titleModule">03 · HTML</header>

> **Serie:** Digital Garden de HTML
> <br>**Modulo:** 03 - Elementos principales de contenido y Formularios
> <br>**Objetivo:** 
> <br>**Autor:** Samuel Felipe Ovalle Rodriguez 

---

Tabla de Contenido

- [1. Multimedia](#1-multimedia)
  - [1.1. Imágenes](#11-imágenes)
    - [1.1.1. `<img>`](#111-img)
      - [1.1.1.1. Uso correcto del atributo `alt`](#1111-uso-correcto-del-atributo-alt)
      - [1.1.1.2. Carga y rendimiento](#1112-carga-y-rendimiento)
      - [1.1.1.3. Imágenes adaptables con `srcset` y `sizes`](#1113-imágenes-adaptables-con-srcset-y-sizes)
    - [1.1.2. `<picture>`](#112-picture)
      - [1.1.2.1. Optimización mediante formatos](#1121-optimización-mediante-formatos)
      - [1.1.2.2. Art Direction](#1122-art-direction)
      - [1.1.2.3. Diferencia entre `srcset` y `<picture>`](#1123-diferencia-entre-srcset-y-picture)
    - [1.1.3. `<svg>`](#113-svg)
      - [1.1.3.1. Accesibilidad](#1131-accesibilidad)
      - [1.1.3.2. ¿Cuándo utilizar `<svg>`?](#1132-cuándo-utilizar-svg)
    - [1.1.4. `<canvas>`](#114-canvas)
      - [1.1.4.1. Accesibilidad](#1141-accesibilidad)
      - [1.1.4.2. Casos de uso](#1142-casos-de-uso)
      - [1.1.4.3. Diferencia entre `<svg>` y `<canvas>`](#1143-diferencia-entre-svg-y-canvas)
  - [1.2. Videos](#12-videos)
    - [1.2.1. `<video>`](#121-video)
      - [1.2.1.1. Carga y rendimiento](#1211-carga-y-rendimiento)
      - [1.2.1.2. Compatibilidad mediante múltiples formatos](#1212-compatibilidad-mediante-múltiples-formatos)
      - [1.2.1.3. Reproducción automática](#1213-reproducción-automática)
    - [1.2.2. `<track>`](#122-track)
      - [1.2.2.1. Tipos de pistas](#1221-tipos-de-pistas)
      - [1.2.2.2. Múltiples pistas](#1222-múltiples-pistas)
      - [1.2.2.3. Accesibilidad](#1223-accesibilidad)
    - [1.2.3. `<iframe>`](#123-iframe)
      - [1.2.3.1. Accesibilidad](#1231-accesibilidad)
      - [1.2.3.2. Carga y rendimiento](#1232-carga-y-rendimiento)
      - [1.2.3.3. Permisos mediante `allow`](#1233-permisos-mediante-allow)
  - [1.3. `<audio>`](#13-audio)
      - [1.3.1. Compatibilidad mediante múltiples formatos](#131-compatibilidad-mediante-múltiples-formatos)
      - [1.3.2. Carga y rendimiento](#132-carga-y-rendimiento)
      - [1.3.3. Reproducción automática](#133-reproducción-automática)
- [2. Elementos interactivos](#2-elementos-interactivos)
  - [2.1. Controles de Acción: `<button>`](#21-controles-de-acción-button)
    - [2.1.1 Ventajas de utilizar `<button>`](#211-ventajas-de-utilizar-button)
    - [2.1.2. El atributo `type`](#212-el-atributo-type)
  - [2.2. Controles de Navegación: `<a>`](#22-controles-de-navegación-a)
    - [2.2.1. El atributo `href`](#221-el-atributo-href)
    - [2.2.2. El atributo `rel`](#222-el-atributo-rel)
    - [2.2.3. Descarga de archivos](#223-descarga-de-archivos)
  - [2.3. Controles de Divulgación: `<details>` y `<summary>`](#23-controles-de-divulgación-details-y-summary)
    - [2.3.1 SEO de `<details>` y `<summary>`](#231-seo-de-details-y-summary)
      - [2.3.1.1. Navegación por teclado](#2311-navegación-por-teclado)
      - [2.3.1.2. Estado expandido](#2312-estado-expandido)
      - [2.3.1.3. Anuncios para lectores de pantalla](#2313-anuncios-para-lectores-de-pantalla)
      - [2.3.1.4. Ventajas frente a una implementación personalizada](#2314-ventajas-frente-a-una-implementación-personalizada)
    - [2.3.2 Personalización visual](#232-personalización-visual)
    - [2.3.3 Acciones mediante JavaScript](#233-acciones-mediante-javascript)
    - [2.3.4. acordeón exclusivo con `name`](#234-acordeón-exclusivo-con-name)
    - [2.3.5. Usabilidad](#235-usabilidad)
  - [2.4. Controles de Diálogo: `<dialog>`](#24-controles-de-diálogo-dialog)
    - [2.4.1. Apertura del diálogo](#241-apertura-del-diálogo)
    - [2.4.2. `show()` o `showModal()`](#242-show-o-showmodal)
    - [2.4.3. Personalización del fondo](#243-personalización-del-fondo)
  - [2.5. Interactivos por Atributo](#25-interactivos-por-atributo)
    - [2.5.1. `contenteditable`](#251-contenteditable)
    - [2.5.2. `tabindex`](#252-tabindex)
    - [2.5.3. `draggable`](#253-draggable)
- [3. Formularios](#3-formularios)

---

# 1. Multimedia

Los elementos multimedia permiten integrar imágenes, audio y video de forma nativa en HTML. Su uso correcto mejora la accesibilidad, el rendimiento y la experiencia de navegación del usuario.

## 1.1. Imágenes

Las imágenes enriquecen el contenido visual de una página, pero requieren una implementación adecuada. HTML proporciona elementos y atributos que favorecen la accesibilidad, optimización y correcta interpretación del contenido.

### 1.1.1. `<img>`

El elemento `<img>` permite insertar imágenes dentro de un documento HTML. Es un **elemento vacío**, por lo que no necesita etiqueta de cierre.

Su función principal es **mostrar contenido visual**, pero su implementación correcta requiere **considerar accesibilidad, rendimiento y adaptación a diferentes dispositivos**.

**Atributos esenciales**

| Atributo | Función                                                                 |
| -------- | ----------------------------------------------------------------------- |
| `src`    | Ruta o URL del archivo de imagen que será mostrado.                     |
| `alt`    | Descripción alternativa para accesibilidad o cuando la imagen no carga. |
| `width`  | Define el ancho intrínseco de la imagen.                                |
| `height` | Define la altura intrínseca de la imagen.                               |

**Sintaxis básica**

```html
<img 
   src="/img/foto.jpg"
   alt="Desarrolladora escribiendo código en un portátil"
   width="800"
   height="600"
>
```

#### 1.1.1.1. Uso correcto del atributo `alt`

El atributo `alt` no describe siempre la imagen literalmente; describe su propósito dentro del contenido.

| Uso de la Imagen | Descripción | Ejemplo |
| ---------------- | ----------- | ------- |
| **Decorativa**   | No aporta información y debe ser ignorada por lectores de pantalla. | `alt=""` |
| **Informativa**  | Comunica información necesaria para comprender el contenido. | `alt="Gráfico de barras: las ventas del tercer trimestre aumentaron 40% respecto al segundo trimestre"` |
| **Funcional**    | Cuando la imagen realiza una acción, el texto alternativo debe describir esa acción. | `alt="Ir a la página de inicio"` |

#### 1.1.1.2. Carga y rendimiento

Para mejorar la velocidad de carga, HTML permite controlar cómo se procesa la imagen.

```html
<img
  src="/img/foto.jpg"
  alt="Desarrolladora escribiendo código"
  loading="lazy"
  decoding="async"
>
```

| Atributo           | Función                                                           |
| ------------------ | ----------------------------------------------------------------- |
| `loading="lazy"`   | Retrasa la carga hasta que la imagen se aproxima al área visible. |
| `decoding="async"` | Permite procesar la imagen sin bloquear la renderización inicial. |

> [!NOTE] Tip de rendimiento y SEO
> Definir dimensiones ayuda al navegador a reservar espacio antes de cargar la imagen, evitando cambios inesperados en el diseño.

#### 1.1.1.3. Imágenes adaptables con `srcset` y `sizes`

Cuando una página se visualiza en diferentes dispositivos, no siempre es eficiente enviar la misma imagen. `srcset` permite proporcionar varias versiones y el navegador selecciona la más adecuada.

| Atributo | Función                                                             |
| -------- | ------------------------------------------------------------------- |
| `srcset` | Define diferentes versiones de la imagen según resolución o tamaño. |
| `sizes`  | Indica cuánto espacio ocupará la imagen dentro del diseño.          |

```html
<img
  src="/img/foto-400.jpg"
  srcset="
    /img/foto-400.jpg 400w,
    /img/foto-800.jpg 800w,
    /img/foto-1200.jpg 1200w
  "
  sizes="
    (max-width: 600px) 100vw,
    (max-width: 1000px) 50vw,
    800px
  "
  alt="Desarrolladora escribiendo código"
>
```

---

### 1.1.2. `<picture>`

El elemento `<picture>` permite proporcionar múltiples versiones de una misma imagen para que el navegador seleccione automáticamente la más adecuada según el dispositivo, el formato soportado o las condiciones definidas.

A diferencia de `<img>`, `<picture>` **no muestra una imagen por sí mismo**; actúa como un contenedor de elementos `<source>`, mientras que la **imagen de respaldo** siempre se define mediante `<img>`.

**Elementos principales**

| Elemento    | Función                                                         |
| ----------- | --------------------------------------------------------------- |
| `<picture>` | Contenedor de las diferentes versiones de una imagen.           |
| `<source>`  | Define una imagen alternativa según formato o condiciones.      |
| `<img>`     | Imagen de respaldo utilizada cuando ningún `<source>` coincide. |

**Sintaxis básica**

```html
<picture>
  <source srcset="imagen.avif" type="image/avif">
  <source srcset="imagen.webp" type="image/webp">

  <img
    src="imagen.jpg"
    alt="Descripción de la imagen"
    loading="lazy"
    width="1200"
    height="800"
  >
</picture>
```

> [!NOTE] Nota de Funcionamiento
> El navegador evalúa los elementos `<source>` de arriba hacia abajo y utiliza el primero que sea compatible. Si ninguno coincide, mostrará la imagen definida en `<img>`.

> [!CAUTION] Error común
> Si no se agrega un `<img>` dentro de `<picture>` la imagen no se mostrara en absoluto

#### 1.1.2.1. Optimización mediante formatos

Una práctica recomendada consiste en ofrecer primero los formatos más modernos y eficientes, manteniendo una imagen de respaldo compatible con navegadores antiguos.

| Formato  | Uso recomendado                                    |
| -------- | -------------------------------------------------- |
| **AVIF** | Mayor compresión y calidad.                        |
| **WebP** | Excelente compatibilidad y buen rendimiento.       |
| **JPEG** | Compatibilidad prácticamente universal.            |
| **PNG**  | Imágenes con transparencia o gráficos sin pérdida. |

**Proceso de selección**

```text
¿Soporta AVIF?
│
├── Sí → Utiliza AVIF
│
└── No
    │
    ├── ¿Soporta WebP?
    │
    ├── Sí → Utiliza WebP
    │
    └── No → Utiliza JPEG
```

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

#### 1.1.2.2. Art Direction

En ocasiones no basta con reducir el tamaño de una imagen; también es necesario cambiar su composición para adaptarla al espacio disponible, este enfoque se conoce como **Art Direction**, y consiste en mostrar imágenes diferentes según el dispositivo o el tamaño de la pantalla.

Por ejemplo, una fotografía panorámica puede funcionar correctamente en escritorio:

```text
┌──────────────────────────────┐
│ Persona | Oficina | Ciudad   │
└──────────────────────────────┘
```

Sin embargo, en un teléfono el sujeto principal podría perder protagonismo.

Para mejorar la legibilidad, puede utilizarse una versión recortada:

```text
┌───────────┐
│ Persona   │
└───────────┘
```

```html
<picture>
  <source
    media="(min-width: 800px)"
    srcset="/img/hero-wide.webp"
  >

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

> [!TIP]
> Utiliza **Art Direction** cuando cambie la composición de la imagen, no únicamente su tamaño.

#### 1.1.2.3. Diferencia entre `srcset` y `<picture>`

Aunque ambos permiten servir imágenes adaptables, resuelven problemas distintos.

| `srcset`                         | `<picture>`                                     |
| -------------------------------- | ----------------------------------------------- |
| Mantiene la misma imagen.        | Puede cambiar completamente la imagen.          |
| Cambia únicamente la resolución. | Cambia el contenido visual, el formato o ambos. |
| Se utiliza con `<img>`.          | Actúa como contenedor de varios `<source>`.     |

**Utiliza `srcset` cuando...**

- La imagen es la misma.
- Solo necesitas diferentes resoluciones.
- Quieres optimizar el tamaño del archivo.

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

**Utiliza `<picture>` cuando...**

- La imagen cambia según el dispositivo.
- Necesitas servir diferentes formatos.
- Debes aplicar Art Direction.

```html
<picture>
  <source
    media="(min-width:768px)"
    srcset="banner-escritorio.jpg"
  >

  <source
    media="(max-width:767px)"
    srcset="banner-movil.jpg"
  >

  <img
    src="banner.jpg"
    alt="Banner principal"
  >
</picture>
```

---

### 1.1.3. `<svg>`

El elemento `<svg>` permite incrustar gráficos vectoriales directamente dentro del documento HTML. A diferencia de `<img>`, el contenido del gráfico forma parte del DOM, por lo que **puede manipularse mediante HTML, CSS y JavaScript**.

Los gráficos SVG son ideales para iconos, logotipos, ilustraciones simples y diagramas, ya que mantienen su calidad independientemente del tamaño al que se visualicen.

> [!NOTE] Diferencia de uso
> Un archivo SVG también puede mostrarse mediante `<img>`. Sin embargo, al utilizar `<svg>` directamente en el HTML se obtiene acceso a cada uno de sus elementos para aplicar estilos, animaciones o interactividad.

**Elementos principales**

| Elemento  | Función                                                             |
| --------- | ------------------------------------------------------------------- |
| `<svg>`   | Contenedor principal del gráfico vectorial.                         |
| `<title>` | Proporciona un nombre accesible para lectores de pantalla.          |
| `viewBox` | Define el sistema de coordenadas y permite el escalado del gráfico. |

**Sintaxis básica**

```html
<svg
   xmlns="http://www.w3.org/2000/svg"
   viewBox="0 0 100 100"
   role="img"
   aria-labelledby="titulo-svg"
>

   <title id="titulo-svg">
   Ícono de advertencia
   </title>

   <polygon
   points="50,10 90,90 10,90"
   fill="orange"
   />

</svg>
```

**Ventajas de `<svg>`**

Al formar parte del documento HTML, los gráficos SVG ofrecen capacidades que una imagen tradicional no posee.

| Ventaja                | Descripción                                                                              |
| ---------------------- | ---------------------------------------------------------------------------------------- |
| Escalable              | Mantiene la calidad sin importar el tamaño.                                              |
| Estilizable            | Sus elementos pueden modificarse mediante CSS.                                           |
| Animable               | Permite animaciones con CSS o JavaScript.                                                |
| Accesible              | Puede describirse mediante `<title>` y atributos ARIA.                                   |
| Sin descarga adicional | El gráfico forma parte del documento HTML y no requiere una petición HTTP independiente. |

#### 1.1.3.1. Accesibilidad

Al igual que una imagen, un gráfico SVG debe proporcionar una descripción cuando comunica información.

La forma recomendada consiste en utilizar un elemento `<title>` asociado mediante `aria-labelledby`.

```html
<svg
  role="img"
  aria-labelledby="logo"
>
  <title id="logo">
    Logotipo de la empresa
  </title>

  ...
</svg>
```

> [!TIP]
> Si el SVG es únicamente decorativo, puede ocultarse a las tecnologías de asistencia mediante `aria-hidden="true"`.

#### 1.1.3.2. ¿Cuándo utilizar `<svg>`?

Utiliza SVG cuando el contenido sea un gráfico vectorial que necesite mantenerse nítido o requiera estilos, animaciones o interacción.

**Ejemplos comunes**

- Iconos.
- Logotipos.
- Diagramas.
- Ilustraciones simples.
- Gráficos vectoriales.

Evita utilizar SVG para fotografías o imágenes con gran cantidad de detalles, ya que formatos como JPEG, WebP o AVIF ofrecen un mejor rendimiento.

---

### 1.1.4. `<canvas>`

El elemento `<canvas>` proporciona un área de dibujo dentro del documento HTML. A diferencia de `<img>` o `<svg>`, no contiene un gráfico por sí mismo; su contenido se genera dinámicamente mediante JavaScript.

Es especialmente útil para crear gráficos estadísticos, videojuegos, simulaciones, editores de imágenes y visualizaciones interactivas.

> [!IMPORTANT] Regla de funcionamiento
> Sin JavaScript, un `<canvas>` permanece vacío. Todo el contenido visible debe dibujarse mediante la API de Canvas.

**Atributos principales**

| Atributo | Función |
| -------- | ------- |
| `width` | Define el ancho del área de dibujo. |
| `height` | Define la altura del área de dibujo. |
| `role="img"` | Indica que el canvas representa una imagen para tecnologías de asistencia. |
| `aria-label` | Proporciona una descripción accesible del contenido generado. |

**Sintaxis básica**

```html
<canvas
   id="grafico"
   width="400"
   height="200"
   role="img"
   aria-label="Gráfico de ventas del segundo trimestre de 2026"
>
```

#### 1.1.4.1. Accesibilidad

Como el contenido de un `<canvas>` se genera mediante JavaScript, los lectores de pantalla no pueden interpretarlo automáticamente.

Por este motivo, es recomendable proporcionar una descripción mediante atributos ARIA y un contenido alternativo dentro del propio elemento.

```html
<canvas
  role="img"
  aria-label="Gráfico de ventas del segundo trimestre"
>

  <p>
    Las ventas aumentaron un 34 % respecto al trimestre anterior.
  </p>

</canvas>
```

> [!TIP]
> Si el gráfico contiene información importante, procura ofrecer también los datos en formato textual o mediante una tabla accesible.

#### 1.1.4.2. Casos de uso

Utiliza `<canvas>` cuando el contenido deba generarse o modificarse dinámicamente mediante JavaScript.

**Ejemplos comunes**

- Gráficos estadísticos.
- Videojuegos 2D.
- Simulaciones.
- Editores de imágenes.
- Firmas digitales.
- Visualizaciones de datos.

#### 1.1.4.3. Diferencia entre `<svg>` y `<canvas>`

Aunque ambos permiten crear gráficos, su funcionamiento es completamente diferente.

| `<svg>`                                       | `<canvas>`                                                     |
| --------------------------------------------- | -------------------------------------------------------------- |
| Gráficos vectoriales.                         | Dibujo mediante píxeles.                                       |
| Cada elemento forma parte del DOM.            | El dibujo no forma parte del DOM.                              |
| Fácil de estilizar con CSS.                   | Requiere JavaScript para modificar el contenido.               |
| Ideal para iconos, diagramas e ilustraciones. | Ideal para gráficos dinámicos, juegos y animaciones complejas. |
| Escalable sin pérdida de calidad.             | Puede perder calidad al ampliarse.                             |

---

## 1.2. Videos

### 1.2.1. `<video>`

El elemento `<video>` permite reproducir contenido audiovisual directamente desde HTML, sin depender de complementos externos como Flash.

Además de mostrar videos, proporciona controles nativos, soporte para múltiples formatos y opciones para optimizar la carga y la experiencia del usuario.

**Atributos principales**

| Atributo      | Función                                                           |
| ------------- | ----------------------------------------------------------------- |
| `controls`    | Muestra los controles nativos de reproducción.                    |
| `autoplay`    | Intenta iniciar la reproducción automáticamente.                  |
| `muted`       | Reproduce el video sin sonido.                                    |
| `loop`        | Reinicia el video automáticamente al finalizar.                   |
| `poster`      | Imagen mostrada antes de iniciar la reproducción.                 |
| `preload`     | Indica qué información debe cargarse inicialmente.                |
| `playsinline` | Evita abrir el video a pantalla completa en dispositivos móviles. |
| `width`       | Define el ancho del reproductor.                                  |
| `height`      | Define la altura del reproductor.                                 |

**Sintaxis básica**

```html
<video
  width="1280"
  height="720"
  controls
  poster="/img/thumbnail.jpg"
  preload="metadata"
  playsinline
>

  <source
    src="/video/demo.webm"
    type="video/webm"
  >

  <source
    src="/video/demo.mp4"
    type="video/mp4"
  >

  <p>
    Tu navegador no soporta video HTML5.
    <a href="/video/demo.mp4">
      Descargar video
    </a>
  </p>

</video>
```

#### 1.2.1.1. Carga y rendimiento

El atributo `preload` permite indicar al navegador cuánta información del video debería descargarse antes de que el usuario interactúe con él.

| Valor      | Uso recomendado                                        |
| ---------- | ------------------------------------------------------ |
| `metadata` | Descarga únicamente la información básica del video.   |
| `none`     | No descarga el video hasta que el usuario lo solicite. |
| `auto`     | Permite al navegador decidir cuánto contenido cargar.  |

> [!NOTE] Nota de funcionamiento
> `preload` es una sugerencia para el navegador. Dependiendo del dispositivo o la conexión, este puede decidir ignorar el valor especificado.

#### 1.2.1.2. Compatibilidad mediante múltiples formatos

Al igual que ocurre con `<picture>`, el navegador evalúa cada elemento `<source>` de arriba hacia abajo hasta encontrar un formato compatible.

```html
<video controls>

  <source
    src="/video/demo.webm"
    type="video/webm"
  >

  <source
    src="/video/demo.mp4"
    type="video/mp4"
  >

</video>
```

**Proceso de selección**

```text
¿Soporta WebM?
│
├── Sí → Utiliza WebM
│
└── No
    │
    ├── ¿Soporta MP4?
    │
    ├── Sí → Utiliza MP4
    │
    └── No → Muestra el contenido alternativo
```

| Formato         | Características                         |
| --------------- | --------------------------------------- |
| **WebM**        | Excelente compresión y buena calidad.   |
| **MP4 (H.264)** | Compatibilidad prácticamente universal. |
| **Ogg**         | Compatibilidad limitada.                |

#### 1.2.1.3. Reproducción automática

Aunque HTML permite utilizar el atributo `autoplay`, los navegadores modernos suelen bloquear la reproducción automática cuando el video contiene sonido.

Por este motivo, normalmente `autoplay` se utiliza junto con `muted`.

```html
<video
  autoplay
  muted
  loop
  playsinline
>
  ...
</video>
```

> [!TIP]
> Evita utilizar `autoplay` cuando no aporte valor a la experiencia del usuario. Los videos que comienzan a reproducirse automáticamente pueden afectar el rendimiento y resultar molestos para algunos usuarios.

---

### 1.2.2. `<track>`

El elemento `<track>` permite añadir pistas de texto sincronizadas a elementos `<video>` y `<audio>`. Estas pistas mejoran la accesibilidad al proporcionar subtítulos, descripciones, capítulos y otra información relacionada con el contenido multimedia.

Su formato estándar es **WebVTT (`.vtt`)**, ampliamente soportado por los navegadores modernos.

**Atributos principales**

| Atributo  | Función                                       |
| --------- | --------------------------------------------- |
| `kind`    | Define el tipo de pista de texto.             |
| `src`     | Ruta del archivo WebVTT (`.vtt`).             |
| `srclang` | Idioma de la pista.                           |
| `label`   | Nombre mostrado al usuario en el reproductor. |
| `default` | Selecciona la pista como predeterminada.      |

**Sintaxis básica**

```html
<video controls>

  <source
    src="/video/demo.mp4"
    type="video/mp4"
  >

  <track
    kind="subtitles"
    src="/subtitulos/demo-es.vtt"
    srclang="es"
    label="Español"
    default
  >

</video>
```

#### 1.2.2.1. Tipos de pistas

El atributo `kind` determina el propósito de la pista de texto.

| Valor          | Función                                                                   |
| -------------- | ------------------------------------------------------------------------- |
| `subtitles`    | Traducciones del diálogo a otro idioma.                                   |
| `captions`     | Subtítulos que incluyen diálogos, sonidos y contexto.                     |
| `descriptions` | Descripciones del contenido visual para personas con discapacidad visual. |
| `chapters`     | Divide el contenido en capítulos navegables.                              |
| `metadata`     | Información utilizada por aplicaciones o scripts.                         |

#### 1.2.2.2. Múltiples pistas

Es posible incluir varias pistas de texto dentro del mismo elemento `<video>`, permitiendo que el usuario seleccione el idioma o el tipo de información que desea visualizar.

```html
<video controls>

  <source
    src="/video/curso.mp4"
    type="video/mp4"
  >

  <track
    kind="subtitles"
    src="/subtitulos-es.vtt"
    srclang="es"
    label="Español"
    default
  >

  <track
    kind="subtitles"
    src="/subtitulos-en.vtt"
    srclang="en"
    label="English"
  >

  <track
    kind="chapters"
    src="/capitulos.vtt"
    srclang="es"
    label="Capítulos"
  >

</video>
```

#### 1.2.2.3. Accesibilidad

El elemento `<track>` es una de las herramientas más importantes para hacer accesible el contenido multimedia.

Sus beneficios incluyen:

- Facilitar el acceso a personas con discapacidad auditiva.
- Permitir el consumo de contenido sin sonido.
- Ofrecer subtítulos en distintos idiomas.
- Mejorar la comprensión y navegación del contenido mediante capítulos.

> [!TIP]
> Si el contenido incluye diálogo, incorpora al menos una pista de subtítulos o *captions*. Es una práctica recomendada de accesibilidad y mejora la experiencia de todos los usuarios.

---

### 1.2.3. `<iframe>`

El elemento `<iframe>` permite incrustar otro documento HTML dentro de la página actual. Uno de sus usos más frecuentes es integrar videos alojados en plataformas externas como YouTube o Vimeo.

A diferencia del elemento `<video>`, el contenido multimedia no forma parte del sitio web, sino que se reproduce desde un servicio externo.

**Atributos principales**

| Atributo          | Función                                                    |
| ----------------- | ---------------------------------------------------------- |
| `src`             | URL del contenido que se desea incrustar.                  |
| `title`           | Describe el contenido para tecnologías de asistencia.      |
| `width`           | Define el ancho del iframe.                                |
| `height`          | Define la altura del iframe.                               |
| `allow`           | Especifica los permisos otorgados al contenido incrustado. |
| `allowfullscreen` | Permite visualizar el contenido en pantalla completa.      |
| `loading="lazy"`  | Retrasa la carga del iframe hasta que sea necesario.       |

**Sintaxis básica**

```html
<iframe
   width="560"
   height="315"
   src="https://www.youtube.com/embed/ID_DEL_VIDEO"
   title="Conferencia sobre HTML semántico"
   allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope"
   allowfullscreen
   loading="lazy"
></iframe>
```

#### 1.2.3.1. Accesibilidad

El atributo `title` proporciona una descripción del contenido incrustado y permite que los lectores de pantalla informen correctamente qué representa el iframe.

```html
<iframe
  src="https://www.youtube.com/embed/ID_DEL_VIDEO"
  title="Tutorial de HTML semántico"
></iframe>
```

> [!TIP]
> Utiliza un `title` descriptivo que indique el contenido del video, evitando textos genéricos como "Video" o "YouTube".

#### 1.2.3.2. Carga y rendimiento

Un iframe de plataformas como YouTube puede descargar múltiples recursos (JavaScript, hojas de estilo, imágenes y otros archivos) desde el momento en que se carga la página, permitiendo evitar el alojar estos recursos en el servidor.

Por este motivo, se recomienda utilizar `loading="lazy"` siempre que el contenido no sea visible inmediatamente.

```html
<iframe
  src="https://www.youtube.com/embed/ID_DEL_VIDEO"
  loading="lazy"
  title="Tutorial HTML"
></iframe>
```

> [!NOTE]
> La carga diferida reduce el consumo de recursos y mejora el rendimiento inicial de la página.

#### 1.2.3.3. Permisos mediante `allow`

El atributo `allow` define las capacidades que tendrá el contenido incrustado.

```html
<iframe
  src="https://www.youtube.com/embed/ID_DEL_VIDEO"
  allow="autoplay; encrypted-media"
></iframe>
```

Algunos permisos habituales son:

| Permiso           | Función                                        |
| ----------------- | ---------------------------------------------- |
| `autoplay`        | Permite la reproducción automática.            |
| `encrypted-media` | Habilita contenido multimedia protegido.       |
| `clipboard-write` | Permite copiar información al portapapeles.    |
| `gyroscope`       | Permite acceder al giroscopio del dispositivo. |
| `accelerometer`   | Permite acceder al acelerómetro.               |

> [!WARNING]
> Concede únicamente los permisos que realmente necesite el contenido incrustado. Evita copiar el código generado por plataformas externas sin revisar los permisos incluidos.

## 1.3. `<audio>`

El elemento `<audio>` permite reproducir contenido sonoro directamente desde HTML, sin necesidad de complementos externos.

Su funcionamiento es muy similar al elemento `<video>`, compartiendo la mayoría de sus atributos y el uso de múltiples formatos mediante elementos `<source>`.

**Atributos principales**

| Atributo   | Función                                               |
| ---------- | ----------------------------------------------------- |
| `controls` | Muestra los controles nativos de reproducción.        |
| `autoplay` | Intenta iniciar la reproducción automáticamente.      |
| `muted`    | Reproduce el audio sin sonido.                        |
| `loop`     | Reinicia la reproducción al finalizar.                |
| `preload`  | Indica qué información debe descargarse inicialmente. |

**Sintaxis básica**

```html
<audio controls preload="metadata">

  <source
    src="/audio/podcast.mp3"
    type="audio/mpeg"
  >

  <source
    src="/audio/podcast.ogg"
    type="audio/ogg"
  >

  <p>
    Tu navegador no soporta audio HTML5.
  </p>

</audio>
```

#### 1.3.1. Compatibilidad mediante múltiples formatos

Al igual que el elemento `<video>`, el navegador evalúa cada elemento `<source>` de arriba hacia abajo hasta encontrar un formato compatible.

```html
<audio controls>

  <source
    src="/audio/podcast.ogg"
    type="audio/ogg"
  >

  <source
    src="/audio/podcast.mp3"
    type="audio/mpeg"
  >

</audio>
```

**Proceso de selección**

```text
¿Soporta OGG?
│
├── Sí → Utiliza OGG
│
└── No
    │
    ├── ¿Soporta MP3?
    │
    ├── Sí → Utiliza MP3
    │
    └── No → Muestra el contenido alternativo
```

| Formato | Características                              |
| ------- | -------------------------------------------- |
| **MP3** | Compatibilidad prácticamente universal.      |
| **OGG** | Formato abierto con buena compresión.        |
| **WAV** | Alta calidad, pero archivos de mayor tamaño. |

#### 1.3.2. Carga y rendimiento

El atributo `preload` funciona de la misma manera que en `<video>`, indicando al navegador cuánta información debería descargarse antes de que el usuario reproduzca el contenido.

| Valor      | Uso recomendado                                          |
| ---------- | -------------------------------------------------------- |
| `metadata` | Descarga únicamente la información básica del archivo.   |
| `none`     | Espera a que el usuario inicie la reproducción.          |
| `auto`     | Permite al navegador decidir cuánto contenido descargar. |

> [!NOTE]
> `preload` es una sugerencia para el navegador y puede ser ignorada según las condiciones del dispositivo o la conexión.

#### 1.3.3. Reproducción automática

Al igual que ocurre con `<video>`, los navegadores modernos suelen bloquear la reproducción automática de contenido con sonido.

Por este motivo, `autoplay` normalmente se utiliza junto con `muted`.

```html
<audio
  autoplay
  muted
  loop
>
  ...
</audio>
```

> [!TIP]
> Evita utilizar `autoplay` cuando no sea indispensable, ya que puede afectar negativamente la experiencia del usuario.

---

# 2. Elementos interactivos

Uno de los principios fundamentales del desarrollo web moderno es aprovechar los elementos interactivos que HTML proporciona de forma nativa.

Estos elementos no solo representan correctamente la intención del desarrollador desde un punto de vista semántico, sino que además incorporan comportamiento, accesibilidad y compatibilidad entre navegadores sin necesidad de implementaciones adicionales.

HTML ya tiene elementos interactivos nativos con comportamiento, accesibilidad y semántica incorporados. El error más costoso es ignorarlos y reinventarlos con <div> y JavaScript.

## 2.1. Controles de Acción: `<button>`

El elemento `<button>` representa una acción que el usuario puede ejecutar sobre la página actual. A diferencia de un enlace (`<a>`), un botón **no cambia la ubicación del documento**, sino que desencadena una **acción dentro de la interfaz**.

Utiliza un botón cuando la acción **no implique navegar a otra página**.

1. Enviar un formulario.
2. Abrir o cerrar un modal.
3. Mostrar un menú desplegable.
4. Ejecutar una búsqueda.
5. Añadir un producto al carrito.
6. Eliminar un elemento.
7. Iniciar una descarga mediante JavaScript.

> [!TIP]
> Si al hacer clic cambia la URL o se navega hacia otro recurso, normalmente debe utilizarse un `<a>`. Si únicamente ocurre una acción dentro de la página, lo apropiado es utilizar un `<button>`.

**Atributos principales**

| Atributo   | Función                                             |
| ---------- | --------------------------------------------------- |
| `type`     | Define el comportamiento del botón.                 |
| `disabled` | Deshabilita temporalmente el botón.                 |
| `name`     | Nombre enviado junto con un formulario.             |
| `value`    | Valor asociado al botón en el envío del formulario. |

**Sintaxis básica**

```html
<button type="button">
  Abrir modal
</button>
```

### 2.1.1 Ventajas de utilizar `<button>`

Los botones nativos incorporan numerosas funcionalidades sin necesidad de JavaScript adicional.

1. Navegación mediante **Tab**.
2. Activación con **Enter**.
3. Activación con **Espacio**.
4. Rol accesible `button`.
5. Soporte para el estado `disabled`.
6. Estados `:focus` y `:focus-visible`.
7. Integración con formularios.
8. Compatibilidad con tecnologías de asistencia.

> [!TIP]
> Evita utilizar elementos como `<div>` o `<span>` para crear botones interactivos. `<button>` ya incorpora toda la semántica y accesibilidad necesarias.

### 2.1.2. El atributo `type`

Cuando un botón se encuentra dentro de un formulario y no se especifica el atributo `type`, el navegador asume automáticamente como `submit`:

```html
<button type="submit">
  Guardar
</button>
```

Esto puede provocar envíos accidentales del formulario.

Por este motivo, se recomienda indicar siempre el tipo del botón.

| Type     | Función                                          |
| -------- | ------------------------------------------------ |
| `button` | Ejecuta una acción mediante JavaScript.          |
| `submit` | Envía el formulario.                             |
| `reset`  | Restablece los valores iniciales del formulario. |

> [!WARNING]
> El tipo `reset` es poco habitual en aplicaciones modernas, ya que puede eliminar accidentalmente la información introducida por el usuario.

---

## 2.2. Controles de Navegación: `<a>`

El elemento `<a>` representa un hipervínculo que permite trasladar al usuario hacia otro recurso o ubicación.

Puede utilizarse para navegar entre páginas, desplazarse dentro del mismo documento, descargar archivos o abrir aplicaciones como el cliente de correo o el teléfono del dispositivo.

> [!NOTE]
> La finalidad de un enlace es cambiar el contexto del usuario, ya sea mediante una nueva URL, una sección del documento o un recurso diferente.

**Atributos principales**

| Atributo   | Función                                                    |
| ---------- | ---------------------------------------------------------- |
| `href`     | Especifica el destino del enlace.                          |
| `target`   | Define dónde se abrirá el recurso.                         |
| `rel`      | Indica la relación entre el documento actual y el destino. |
| `download` | Solicita la descarga del recurso en lugar de abrirlo.      |
| `title`    | Proporciona información adicional sobre el enlace.         |

**Sintaxis básica**

```html
<a
  href="https://developer.mozilla.org"
  target="_blank"
  rel="noopener noreferrer"
  title="Documentación oficial de MDN"
>
  MDN Web Docs
</a>
```

### 2.2.1. El atributo `href`

El atributo `href` determina el recurso al que se dirigirá el usuario.

| Tipo de navegación        | Ejemplo                                 |
| ------------------------- | --------------------------------------- |
| Entre páginas             | `href="/contacto"`                      |
| Dentro de la misma página | `href="#precios"`                       |
| Sitio web externo         | `href="https://developer.mozilla.org/"` |
| Correo electrónico        | `href="mailto:correo@ejemplo.com"`      |
| Número telefónico         | `href="tel:+573001234567"`              |
| Descarga de un archivo    | `href="/archivos/guia.pdf" download`    |

[Navegación a profundidad]()

### 2.2.2. El atributo `rel`

El atributo `rel` describe la relación entre el documento actual y el recurso enlazado.

| Valor        | Función                                                      |
| ------------ | ------------------------------------------------------------ |
| `noopener`   | Evita que la página destino pueda acceder a `window.opener`. |
| `noreferrer` | Impide enviar la URL de origen al sitio de destino.          |
| `nofollow`   | Indica a los motores de búsqueda que no sigan el enlace.     |
| `sponsored`  | Identifica enlaces publicitarios o patrocinados.             |
| `ugc`        | Marca contenido generado por usuarios.                       |
| `next`       | Indica el siguiente recurso de una secuencia.                |
| `prev`       | Indica el recurso anterior de una secuencia.                 |

> [!IMPORTANT] Regla de seguridad
> Cuando un enlace externo utilice `target="_blank"`, es recomendable acompañarlo de `rel="noopener noreferrer"` para mejorar la seguridad y privacidad.

### 2.2.3. Descarga de archivos

El atributo `download` solicita al navegador descargar el recurso en lugar de abrirlo, siendo posible sugerir un nombre para el archivo descargado dándole un valor al atributo.

```html
<a
  href="/archivos/guia.pdf"
  download="Guia_HTML.pdf"
>
  Descargar guía
</a>
```

---

## 2.3. Controles de Divulgación: `<details>` y `<summary>`

Los elementos `<details>` y `<summary>` forman un **widget de divulgación nativo** (*disclosure widget*) que permite mostrar u ocultar contenido sin necesidad de JavaScript.

Representan una de las mejores demostraciones de la filosofía de HTML moderno: **Utilizar elementos semánticos nativos siempre que sea posible** antes de implementar soluciones personalizadas con JavaScript.

El navegador gestiona automáticamente:

* Apertura y cierre.
* Interacción mediante teclado.
* Estados de accesibilidad.
* Indicadores visuales.
* Gestión del foco.

Su caso de uso principal consiste en ocultar contenido secundario que el usuario puede revelar bajo demanda.

```html
<details>

  <summary>
    ¿Qué métodos de pago aceptan?
  </summary>

  <p>
    Aceptamos tarjetas de crédito,
    débito, PayPal y transferencia bancaria.
  </p>

</details>
```

**Comportamiento:**

```text
▶ ¿Qué métodos de pago aceptan?

(Clic)

▼ ¿Qué métodos de pago aceptan?

Aceptamos tarjetas de crédito...
```

| Elemento    | Que es?                                                        | Contiene                                              |
| ----------- | -------------------------------------------------------------- | ----------------------------------------------------- |
| `<details>` | Es el contenedor expandible                                    | El encabezado interactivo <br> El contenido ocultable |
| `<summary>` | Es el encabezado interactivo que controla la apertura y cierre | función para expandir o colapsar el contenido         |

**Cuándo NO usar `<details>`**

* **Navegación principal:** Para navegación existen patrones más apropiados.
* **Modales:** Los modales requieren gestión de foco y otras características específicas.
* **Tabs:** Las pestañas representan otro patrón de interfaz distinto.
* **Contenido crítico:** Si el usuario necesita ver la información inmediatamente para comprender la página, probablemente no debería estar oculto.

> [!IMPORTANT] Regla importante
> El elemento `<summary>` debe ser el primer hijo de `<details>`, El comportamiento deja de ser válido y puede generar resultados inconsistentes **si no se cumple esta regla**.

### 2.3.1 SEO de `<details>` y `<summary>`

El contenido dentro de `<details>` sigue formando parte del DOM, los motores de búsqueda modernos pueden procesarlo normalmente; Por ello es una alternativa muy superior a muchos sistemas de acordeón construidos con JavaScript que ocultan contenido hasta que una aplicación termina de renderizar.

Una de las principales ventajas de `<details>` es que incluye accesibilidad integrada que el navegador gestiona automáticamente:

#### 2.3.1.1. Navegación por teclado

El usuario puede utilizar el teclado para acceder al contenido:

```text
      "Tab"        → "Enter" o "Espacio"
Enfocar el resumen → Abri o cerrar el contenido
```

#### 2.3.1.2. Estado expandido

El navegador mantiene internamente según corresponda:

```html
aria-expanded="true"

aria-expanded="false"
```

No es necesario implementarlo manualmente.

#### 2.3.1.3. Anuncios para lectores de pantalla

Las tecnologías asistidas anuncian correctamente, dependiendo del estado actual:

```text
Colapsado

Expandido
```

#### 2.3.1.4. Ventajas frente a una implementación personalizada

Muchos desarrolladores crean algo similar a esto:

```html
<div class="faq-question">
```

```javascript
element.addEventListener(...)
```

Esto suele generar problemas de:

* Foco incorrecto.
* Navegación por teclado rota.
* Estados ARIA inconsistentes.
* Experiencia deficiente en lectores de pantalla.

Con `<details>` todo esto viene resuelto por el navegador.

### 2.3.2 Personalización visual

El navegador dibuja automáticamente un marcador según el estado:

```text
▶

▼
```

Puede personalizarse mediante CSS.

```css
summary {
  cursor: pointer;
}
```

Ocultar marcador nativo:

```css
summary {
  list-style: none;
}

summary::-webkit-details-marker {
  display: none;
}
```

Sin embargo, debe hacerse con cautela para no degradar la accesibilidad.

### 2.3.3 Acciones mediante JavaScript

El estado se controla mediante el atributo `<details open>` siendo un valor booleano, el cual controla si el contenido aparece desplegado inicialmente:

```javascript
const details = document.querySelector('details');

details.open = true;
details.open = false;

console.log(details.open); //consultar valor
```

Cada vez que cambia el estado de apertura cambia se dispara un evento `toggle`.

```javascript
details.addEventListener('toggle', () => {
  ...
});
```
Es útil para:

* Analítica.
* Persistencia de estado.
* Carga diferida de contenido.

### 2.3.4. acordeón exclusivo con `name`

Una de las incorporaciones más interesantes del estándar HTML moderno es el atributo `name`, permite crear grupos donde solo un `<details>` puede permanecer abierto simultáneamente.

```html
<details name="faq-group">
  ...
</details>

<details name="faq-group">
  ...
</details>

<details name="faq-group">
  ...
</details>
```

Comportamiento:

```text
Abres pregunta 1
        ↓
Abres pregunta 2
        ↓
Pregunta 1 se cierra automáticamente
```

* Sin JavaScript.
* Sin ARIA adicional.
* Sin lógica personalizada.

### 2.3.5. Usabilidad

Antes de usar `<details>`, pregúntate:

```text
¿Existe contenido secundario
que el usuario puede mostrar
cuando lo necesite?

│
├── Sí → <details>
│
└── No
      │
      ├── ¿Es navegación? → <nav>
      │
      ├── ¿Es una pestaña? → Tabs
      │
      ├── ¿Es un modal? → dialog
      │
      └── ¿Debe verse siempre? → HTML normal
```

---

## 2.4. Controles de Diálogo: `<dialog>`

El elemento `<dialog>` representa una ventana de diálogo interactiva, puede utilizarse como un diálogo convencional o como un **modal**, dependiendo de cómo se abra mediante JavaScript.

**Casos de uso:**

1. Solicitar información
2. Confirmar acciones
3. Mostrar contenido temporal al usuario

Al utilizar un diálogo nativo, el navegador proporciona automáticamente numerosas funcionalidades de accesibilidad e interacción.

- Fondo modal (`::backdrop`).
- Gestión automática del foco.
- Retención del foco dentro del modal (*focus trap*).
- Cierre mediante la tecla **Escape**.
- Rol accesible `dialog`.
- Compatibilidad con tecnologías de asistencia.
- Restauración del foco al elemento que abrió el diálogo.

> [!NOTE]
> Implementar correctamente todas estas características con un `<div>` suele requerir una cantidad considerable de código JavaScript, por lo que los navegadores modernos implementan de forma nativa gran parte del comportamiento necesario para un diálogo accesible, evitando recrear esta funcionalidad desde cero.

**Atributos principales**

| Atributo | Función                                    |
| -------- | ------------------------------------------ |
| `open`   | Mantiene el diálogo visible desde el HTML. |

**Sintaxis básica**

```html
<dialog id="confirmacion">

  <h2>
    ¿Confirmar acción?
  </h2>

  <p>
    Esta operación no puede deshacerse.
  </p>

  <button type="button">
    Confirmar
  </button>

  <button type="button">
    Cancelar
  </button>

</dialog>
```

### 2.4.1. Apertura del diálogo

Un diálogo puede abrirse de tres maneras.

| Método        | Comportamiento                                                                    | Rol implícito                  |
| ------------- | --------------------------------------------------------------------------------- | ------------------------------ |
| `show()`      | Abre un diálogo no modal.                                                         | `dialog`                       |
| `showModal()` | Abre un modal que bloquea la interacción con el resto de la página.               | `dialog` + `aria-modal="true"` |
| `open`        | Mantiene el diálogo abierto desde el HTML, con comportamiento similar a `show()`. | `dialog`                       |

```javascript
dialog.show();

dialog.showModal();

dialog.close();
```

> [!NOTE]
> En la mayoría de aplicaciones modernas se utiliza `showModal()`, ya que crea un modal completo con gestión automática del foco y bloqueo de la interacción exterior.

### 2.4.2. `show()` o `showModal()`

Ambos métodos abren el mismo elemento, pero su comportamiento es diferente.

| `show()`                                           | `showModal()`                                              |
| -------------------------------------------------- | ---------------------------------------------------------- |
| El resto de la página continúa siendo interactivo. | Bloquea la interacción con el documento.                   |
| No muestra fondo modal.                            | Muestra un fondo modal (`::backdrop`).                     |
| No retiene el foco dentro del diálogo.             | Mantiene el foco dentro del modal.                         |
| Adecuado para paneles flotantes.                   | Recomendado para confirmaciones y formularios importantes. |

### 2.4.3. Personalización del fondo

Cuando un diálogo modal se abre mediante `showModal()`, el navegador genera automáticamente un fondo que puede personalizarse mediante el pseudo-elemento `::backdrop`.

```css
dialog::backdrop {
  background: rgba(0, 0, 0, .5);
  backdrop-filter: blur(4px);
}
```

Esto permite destacar el contenido del diálogo mientras el resto de la página permanece visualmente atenuado.

## 2.5. Interactivos por Atributo

Algunos elementos HTML no son interactivos por naturaleza, pero pueden adquirir capacidades adicionales mediante atributos globales.

Estos atributos permiten editar contenido, recibir el foco del teclado o participar en operaciones de arrastrar y soltar, sin cambiar el significado semántico del elemento.

> [!NOTE]
> Estos atributos **añaden comportamiento**, pero **no convierten un elemento en otro distinto**. Por ejemplo, un `<div tabindex="0">` sigue siendo un `<div>`, no un botón.

### 2.5.1. `contenteditable`

El atributo `contenteditable` permite que el contenido de un elemento pueda modificarse directamente desde el navegador.

```html
<div contenteditable="true">
  Este texto puede editarse.
</div>

<p contenteditable="true">
  También este párrafo.
</p>
```

| Valor | Función |
| ------ | ------- |
| `true` | Permite editar el contenido. |
| `false` | Impide la edición. |

> [!TIP]
> `contenteditable` solo hace editable el contenido. No guarda los cambios automáticamente; para ello sigue siendo necesario utilizar JavaScript o enviar la información mediante un formulario.

### 2.5.2. `tabindex`

El atributo `tabindex` controla si un elemento puede recibir el foco mediante el teclado y el orden en que participa durante la navegación con la tecla **Tab**.

```html
<div tabindex="0">
  Puede recibir el foco mediante Tab.
</div>

<div tabindex="-1">
  Solo puede recibir el foco mediante JavaScript.
</div>
```

| Valor | Comportamiento |
| ------ | -------------- |
| `0` | Participa en el orden natural de navegación. |
| `-1` | Solo puede recibir el foco mediante `element.focus()`. |
| `1` o superior | Define un orden manual de navegación. |

> [!WARNING]
> Evita utilizar valores positivos (`1`, `2`, `3`, ...). Alteran el orden natural del teclado y dificultan la navegación para los usuarios.

### 2.5.3. `draggable`

El atributo `draggable` permite indicar que un elemento puede arrastrarse mediante la funcionalidad nativa de **Drag and Drop**.

```html
<div draggable="true">
  Arrastra este elemento.
</div>
```

| Valor | Función |
| ------ | ------- |
| `true` | Permite arrastrar el elemento. |
| `false` | Impide que el elemento pueda arrastrarse. |

> [!NOTE]
> `draggable` únicamente habilita la posibilidad de arrastrar un elemento. Para controlar el comportamiento durante el arrastre es necesario utilizar los eventos de la API **Drag and Drop** de JavaScript.

---

# 3. Formularios

