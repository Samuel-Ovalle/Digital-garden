<link rel="stylesheet" href="../global-style.css">

<header id="titleModule">02 · HTML</header>

> **Serie:** Digital Garden de HTML
> <br>**Modulo:** 02 - Semántica textual y SEO base
> <br>**Objetivo:** Comprender la estructura, semántica básica y controles nativos de HTML para construir documentos web sólidos y accesibles.
> <br>**Autor:** Samuel Felipe Ovalle Rodriguez 

---

**Tabla de Contenido**

- [1. HTML Semántico](#1-html-semántico)
  - [1.1. Estructura Semántica de un documento](#11-estructura-semántica-de-un-documento)
    - [1.1.1. `<header>`: Cabecera Introductoria de una Sección](#111-header-cabecera-introductoria-de-una-sección)
    - [1.1.2. `<nav>`: Secciones de Navegación](#112-nav-secciones-de-navegación)
    - [1.1.3. `<main>`: Contenido Principal del Documento](#113-main-contenido-principal-del-documento)
    - [1.1.4. `<footer>`: Información de Cierre de una Sección](#114-footer-información-de-cierre-de-una-sección)
  - [1.2. Contenido Principal `<article>` y `<section>`](#12-contenido-principal-article-y-section)
    - [1.2.1. `<article>`: Contenido Independiente y Autocontenido](#121-article-contenido-independiente-y-autocontenido)
      - [1.2.1.1. Accesibilidad y Navegación](#1211-accesibilidad-y-navegación)
      - [1.2.1.2. Anidado de artículos](#1212-anidado-de-artículos)
      - [1.2.1.3. Relación con RSS y agregadores](#1213-relación-con-rss-y-agregadores)
    - [1.2.2. `<section>`: Agrupación Temática de Contenido](#122-section-agrupación-temática-de-contenido)
      - [1.2.2.1. El encabezado es fundamental](#1221-el-encabezado-es-fundamental)
      - [1.2.2.2. `<section>` o `<div>`](#1222-section-o-div)
    - [1.2.3. Diferencia entre `<article>` y `<section>`](#123-diferencia-entre-article-y-section)
      - [1.2.3.1 Diagrama de usos](#1231-diagrama-de-usos)
  - [1.3. Elementos Complementarios](#13-elementos-complementarios)
    - [1.3.1. `<aside>`: Contenido Complementario o Tangencial](#131-aside-contenido-complementario-o-tangencial)
      - [1.3.1.1. Funcionalidad y usabilidad](#1311-funcionalidad-y-usabilidad)
      - [1.3.1.2. Accesibilidad y precauciones](#1312-accesibilidad-y-precauciones)
    - [1.3.2. `<figure>` y `<figcaption>`: Contenido Referenceable y Leyendas](#132-figure-y-figcaption-contenido-referenceable-y-leyendas)
      - [1.3.2.1. Usabilidad](#1321-usabilidad)
      - [1.3.2.2. `<figcaption>`](#1322-figcaption)
        - [1.3.2.2.1 Diferencia conceptual `alt` y `<figcaption>`](#13221-diferencia-conceptual-alt-y-figcaption)
  - [1.4. Texto y Semántica](#14-texto-y-semántica)
    - [1.4.1. Encabezados](#141-encabezados)
    - [1.4.2. Contenedores y Texto](#142-contenedores-y-texto)
      - [1.4.2.1. Contenedores de bloque](#1421-contenedores-de-bloque)
      - [1.4.2.2. Contenedores en linea](#1422-contenedores-en-linea)
    - [1.4.3. Texto destacado](#143-texto-destacado)
      - [1.4.3.1. Texto editado](#1431-texto-editado)
      - [1.4.3.2. Texto complementario](#1432-texto-complementario)
      - [1.4.3.3. Texto técnico](#1433-texto-técnico)
    - [1.4.4. Listas](#144-listas)
      - [1.4.4.1. Listas anidadas](#1441-listas-anidadas)
- [2. Bases de la accesibilidad web](#2-bases-de-la-accesibilidad-web)
  - [2.1. Accesibilidad - Usabilidad - Inclusive Design](#21-accesibilidad---usabilidad---inclusive-design)
  - [2.2. Consecuencias de ignorar la accesibilidad](#22-consecuencias-de-ignorar-la-accesibilidad)
    - [2.2.1. Costo legal](#221-costo-legal)
    - [2.2.2. Costo de negocio](#222-costo-de-negocio)
    - [2.2.3. Costo técnico](#223-costo-técnico)
  - [2.3. Categorías funcionales de accesibilidad](#23-categorías-funcionales-de-accesibilidad)
  - [2.4. Limitaciones clave para construir Software](#24-limitaciones-clave-para-construir-software)
    - [2.4.1. Limitaciones temporales](#241-limitaciones-temporales)
    - [2.4.2. Limitaciones Situacionales](#242-limitaciones-situacionales)
    - [2.4.3. Limitaciones ambiental](#243-limitaciones-ambiental)
  - [2.5. Marco normativo y estándares](#25-marco-normativo-y-estándares)
    - [2.5.1. Estándares vs. regulaciones](#251-estándares-vs-regulaciones)
    - [2.5.2. WCAG como estándar de referencia](#252-wcag-como-estándar-de-referencia)
      - [2.5.2.1. Los cuatro principios fundamentales (POUR)](#2521-los-cuatro-principios-fundamentales-pour)
        - [2.5.2.1.1. P — Perceivable (Perceptible)](#25211-p--perceivable-perceptible)
        - [2.5.2.1.2. O — Operable (Operable)](#25212-o--operable-operable)
        - [2.5.2.1.3. U — Understandable (Comprensible)](#25213-u--understandable-comprensible)
        - [2.5.2.1.4. R — Robust (Robusto)](#25214-r--robust-robusto)
      - [2.5.2.2. Los niveles de conformidad](#2522-los-niveles-de-conformidad)
        - [2.5.2.2.1 Nivel A](#25221-nivel-a)
        - [2.5.2.2.2 Nivel AA](#25222-nivel-aa)
        - [2.5.2.2.3 Nivel AAA](#25223-nivel-aaa)
  - [2.6. Del HTML al Accessibility Tree](#26-del-html-al-accessibility-tree)
    - [2.6.1. Por qué el HTML semántico resuelve la mayor parte del trabajo](#261-por-qué-el-html-semántico-resuelve-la-mayor-parte-del-trabajo)
      - [2.6.1.1. La semántica reduce la complejidad](#2611-la-semántica-reduce-la-complejidad)
    - [2.6.2. Del DOM al árbol utilizado por las tecnologías asistivas](#262-del-dom-al-árbol-utilizado-por-las-tecnologías-asistivas)
      - [2.6.2.1. ¿Qué es el Accessibility Tree?](#2621-qué-es-el-accessibility-tree)
      - [2.6.2.2. No todo el DOM llega al Accessibility Tree](#2622-no-todo-el-dom-llega-al-accessibility-tree)
    - [2.6.3. Introducción a `aria-label`, `aria-labelledby` y `aria-describedby`](#263-introducción-a-aria-label-aria-labelledby-y-aria-describedby)
      - [2.6.3.1. `aria-label`](#2631-aria-label)
      - [2.6.3.2. `aria-labelledby`](#2632-aria-labelledby)
      - [2.6.3.3. `aria-describedby`](#2633-aria-describedby)
  - [2.7. Navegación por teclado como primer test de accesibilidad](#27-navegación-por-teclado-como-primer-test-de-accesibilidad)

---

# 1. HTML Semántico

Antes de HTML5 (pre-2014), los desarrolladores construían todo con `<div>`.
<br>Esto funciona visualmente, pero es semánticamente ciego: un `<div>` no comunica ningún significado. Un lector de pantalla, un motor de búsqueda, o incluso otro desarrollador leyendo el código no tienen forma de saber qué es cada cosa sin leer el id o class.

```html
<div id="header">...</div>
<div class="main-content">...</div>
<div id="footer">...</div>
```

El HTML semántico no es opcional — es la base del SEO, la accesibilidad y la mantenibilidad.

```text
¿Quiero agrupar contenido?
│
├── Sí
│   │
│   └── ¿Tiene significado semántico?
│      │
│      ├── Sí → Usa el elemento semántico adecuado
│      │         (section, article, nav, header, main, etc.)
│      │
│      └── No → ¿Es un elemento de bloque?
│                │
│                ├── Sí → <div>
│                └── No → <span>
│   
│   
│
└── No → No necesitas un contenedor adicional.
```

---

## 1.1. Estructura Semántica de un documento

HTML5 introdujo elementos que describen su propósito, no solo su apariencia.

| Etiqueta | Descripción breve                                 |
| -------- | ------------------------------------------------- |
| `body`   | Contiene todo el contenido visible del documento. |
| `header` | Cabecera introductoria de una página o sección.   |
| `nav`    | Agrupa enlaces de navegación relacionados.        |
| `main`   | Contenido principal y único de la página.         |
| `footer` | Pie informativo de una página o sección.          |

---
### 1.1.1. `<header>`: Cabecera Introductoria de una Sección

El elemento `<header>` representa el contenido introductorio o de presentación de su elemento padre, suele contener información introductoria relacionada con el contenido que le sigue.

* Títulos
* Subtítulos
* Metadatos
* Fechas de publicación
* Información del autor
* Navegación relacionada
* Logotipos o elementos de identidad

Una idea errónea muy extendida es pensar que `<header>` significa "la cabecera del sitio web". En realidad, su significado semántico es mucho más amplio: identifica la introducción de una página completa o de una sección específica del documento; La semántica de `<header>` depende completamente del elemento que lo contiene.

Por esta razón, una página puede contener múltiples elementos `<header>` perfectamente válidos.

```html
<body>
  <header>
    <h1>Mi Blog</h1>
    <nav>...</nav>
  </header>

  <main>
    <article>

      <header>
        <h2>Título del artículo</h2>
        <p>Por Samuel — 19 junio 2026</p>
      </header>

      <p>Contenido del artículo...</p>
    </article>
  </main>
</body>
```

> [!WARNING] Advertencia
> Un `<header>` NO puede contener `<main>`, ni otro `<header>`, ni `<footer>` (excepto el caso de footer anidado dentro de un sectioning content, que veremos en 1.5).

---

### 1.1.2. `<nav>`: Secciones de Navegación

El elemento `<nav>` representa una sección de la página cuyo propósito principal es proporcionar enlaces de navegación importantes; Su objetivo no es agrupar cualquier conjunto de enlaces, sino identificar bloques de navegación que ayudan al usuario a desplazarse entre las principales áreas del sitio o del documento.

**Casos de uso:**
1. Navegación principal del sitio
2. Migas de pan (Breadcrumbs)
3. Índice de contenidos
4. Navegación entre páginas

**Casos donde NO usar:**
1. Enlaces legales del footer
2. Enlaces dentro de un artículo
3. Botones de redes sociales

```html
<nav>
  <a href="/">Inicio</a>
  <a href="/blog">Blog</a>
  <a href="/contacto">Contacto</a>
</nav>
```

Cuando existen múltiples elementos `<nav>` en una misma página, cada uno debería tener una descripción clara, Un lector de pantalla detecta su función mediante el `aria-label`

```html
<nav aria-label="Navegación principal">
  ...
</nav>

<nav aria-label="Migas de pan">
  ...
</nav>

<nav aria-label="Paginación">
  ...
</nav>
```

> [!TIP] Pregúntate antes de usar `nav`:
> ¿Un usuario querría acceder directamente a este bloque para orientarse o desplazarse por el sitio?

---

### 1.1.3. `<main>`: Contenido Principal del Documento

El elemento `<main>` representa el contenido principal y dominante de una página web. Su propósito es identificar de forma explícita la parte del documento que constituye el objetivo principal de la visita del usuario.

Todo aquello que sea **único para una página** concreta debe encontrarse dentro de `<main>`, mientras que **los elementos repetidos entre páginas** (cabeceras, navegación principal, barras laterales globales o pies de página) **deben permanecer fuera de él**.

Contiene el **contenido principal del documento**:

* Artículos
* Productos
* Resultados de búsqueda
* Contenido educativo
* Formularios principales
* Publicaciones de blog
* Información específica de una página

```html
<body>

  <header>
    <!-- Logo, buscador, navegación principal -->
  </header>

  <nav>
    <!-- Menú principal -->
  </nav>

  <main>
    <h1>Contenido único de esta página</h1>

    <p>
      Este contenido cambia según la sección
      que visite el usuario.
    </p>
  </main>

  <footer>
    <!-- Información legal y enlaces globales -->
  </footer>

</body>
```

Uno de los motivos más importantes para utilizar correctamente `<main>` es la **accesibilidad**:
<br>Los usuarios que utilizan lectores de pantalla suelen navegar mediante regiones semánticas en lugar de hacerlo visualmente.

Cuando una página posee un `<main>` correctamente definido, el lector de pantalla puede ofrecer comandos como:

```text
- Saltar al contenido principal

- Ir a la región principal
```

Esto permite evitar la navegación repetitiva por:

* Cabeceras
* Menús
* Barras laterales
* Elementos decorativos

Sin `<main>`, el usuario puede verse obligado a recorrer decenas de elementos antes de llegar al contenido que realmente busca.

> [!IMPORTANT] Reglas
> 1. Si al eliminar un bloque el usuario sigue entendiendo el propósito de la página, probablemente ese bloque pertenece a `<main>`, si un bloque aparece exactamente igual en todas las páginas, probablemente no pertenece a `<main>`.
> 2. Debe existir como máximo un `<main>` visible, un documento HTML no debe contener múltiples regiones principales visibles simultáneamente.

---

### 1.1.4. `<footer>`: Información de Cierre de una Sección

El elemento `<footer>` representa el contenido de cierre o información complementaria relacionada con su elemento padre.

Generalmente incluye:

* Autoría
* Fechas de publicación o actualización
* Etiquetas (tags)
* Categorías
* Enlaces relacionados
* Información legal
* Copyright
* Referencias adicionales

Al igual que ocurre con `<header>`, uno de los errores más frecuentes es pensar que `<footer>` existe únicamente para representar el pie global del sitio web. En realidad, su significado es relativo al contexto en el que aparece, por esta razón, **una página puede contener múltiples elementos `<footer>`**, cada uno asociado a una sección diferente del documento.

```html
<body> 
   <main>
      ...
   </main>
   <footer>
      <p> © 2026 Mi Sitio Web </p>
   </footer>
</body>
```

> [!NOTE] Interpretación de un `footer`
> La interpretación de un <footer> depende completamente de dónde se encuentre. Su significado cambia según el contexto.

---

## 1.2. Contenido Principal `<article>` y `<section>`

### 1.2.1. `<article>`: Contenido Independiente y Autocontenido

El elemento `<article>` representa una unidad de contenido independiente, completa y potencialmente reutilizable fuera del contexto de la página donde se encuentra.

Un contenido independiente es aquel que:

1. Tiene un propósito propio.
2. Puede entenderse sin depender excesivamente del contenido circundante.
3. Podría distribuirse individualmente.
4. Podría aparecer en un feed RSS.
5. Podría compartirse mediante una URL propia.
6. Mantiene sentido semántico fuera de la página original.

Si el contenido pudiera extraerse de la página y publicarse por separado sin perder su significado, probablemente debería ser un `<article>`, comprender cuándo utilizar correctamente este elemento y cuándo optar por alternativas como `<section>` o `<div>` es fundamental para una correcta semántica del documento

**Casos típicos de uso:**

* Entrada de blog
* Noticia
* Publicación en redes sociales
* Producto de una tienda
* Comentario de usuario

**Casos donde NO deberías usar `<article>`:**

* Contenedores de diseño
* Agrupaciones puramente visuales
* Secciones internas dependientes

```html
<article>

  <header>

    <h2>
      Cómo funciona el Event Loop en JavaScript
    </h2>

    <p>
      Por Samuel · 19 de junio de 2026
    </p>

  </header>

  <p>
    El Event Loop es el mecanismo que permite a
    JavaScript gestionar operaciones asíncronas...
  </p>

  <footer>

    <p>
      Etiquetas: JavaScript, Async
    </p>

  </footer>

</article>
```

Si este contenido se copiara a:

* Un agregador de noticias.
* Un blog externo.
* Un feed RSS.
* Una newsletter.

seguiría siendo perfectamente comprensible.

#### 1.2.1.1. Accesibilidad y Navegación

Los lectores de pantalla utilizan la semántica de `<article>` para identificar bloques de contenido autocontenidos.

Esto permite:

* Navegar entre artículos.
* Identificar publicaciones individuales.
* Comprender mejor la estructura de documentos extensos.

En aplicaciones con múltiples publicaciones:

```text
<main>
  |
  |-> <article>
  |
  |-> <article>
  |
  |-> <article>
```

cada publicación constituye una unidad semántica claramente diferenciada.

#### 1.2.1.2. Anidado de artículos

Un detalle poco conocido es que `<article>` puede contener otros `<article>`.

Esto es extremadamente común en aplicaciones reales.

Estructura conceptual:

```text
Artículo principal
│
├── Contenido
│
└── Comentarios
     │
     ├── Artículo (comentario 1)
     │
     └── Artículo (comentario 2)
```

Cada comentario es una unidad independiente dentro de otra unidad independiente.

#### 1.2.1.3. Relación con RSS y agregadores

Históricamente, `<article>` fue diseñado pensando en contenido que pudiera distribuirse automáticamente.

Estructura conceptual:

```text
Blog
 │
 ├── RSS
 │
 ├── Google News
 │
 ├── Agregadores
 │
 └── Redes sociales
```

Cada elemento distribuido suele corresponder conceptualmente a un `<article>`.

---

### 1.2.2. `<section>`: Agrupación Temática de Contenido

El elemento `<section>` representa una agrupación temática de contenido dentro de un documento, su propósito es **dividir un contenido más grande en partes lógicas y relacionadas entre sí**. A diferencia de `<article>`, una sección normalmente no tiene significado completo por sí sola; **depende del contexto que la contiene**.

Piensa en un libro: Un libro completo podría compararse con un `<article>`, cada capítulo del libro podría compararse con una `<section>`.

Ningún capítulo representa necesariamente la obra completa, cada uno forma parte de una estructura mayor.

```text
Libro
│
├── Introducción
│
├── Capítulo 1
│
├── Capítulo 2
│
└── Capítulo 3
```

**Casos típicos de uso:**

* Capítulos de una guía
* Bloques de preguntas frecuentes
* Secciones de una landing page
* Apartados de documentación técnica

```html
<article>

  <h2>
    Guía completa de CSS Grid
  </h2>

  <section>

    <h3>
      Introducción
    </h3>

    <p>
      CSS Grid es un sistema de layout...
    </p>

  </section>

</article>
```

#### 1.2.2.1. El encabezado es fundamental

Utiliza `<section>` cuando necesites organizar contenido relacionado bajo un mismo tema, generalmente identificado mediante un encabezado propio.

Una sección debería tener normalmente un encabezado que identifique claramente el tema que agrupa, esto debido a que sección sin encabezado suele ser una señal de alerta para los motores de búsqueda.

El encabezado permite que:

* Los usuarios entiendan la finalidad de la sección.
* Los lectores de pantalla identifiquen la región.
* El documento tenga una estructura lógica.

#### 1.2.2.2. `<section>` o `<div>`

Muchos desarrolladores utilizan `<section>` como reemplazo de `<div>`.

Si el único objetivo es:

* Flexbox.
* Grid.
* Márgenes.
* Espaciado.
* Diseño visual.

Entonces debes utilizar `<div>`, pero si el contenido tiene significado contextual deberías utilizar `<section>`.

---

### 1.2.3. Diferencia entre `<article>` y `<section>`

| Contenedor | Que es? | Implementación |
| --- | --- | --- |
| `<article>` | Representa contenido independiente. | Puede implementarse por separado. |
| `<section>` | Representa una agrupación temática dentro de un contexto mayor. | La sección depende del documento que la contiene.<br>Normalmente no tendría sentido publicarla aisladamente. |

#### 1.2.3.1 Diagrama de usos

Cuando tengas dudas de cuando usar cada uno, toma como base en el siguiente diagrama:

```text
Si extraigo este contenido y lo publico por separado, ¿sigue teniendo sentido completo?
│
├── Sí → <article>
│
└── No
      │
      └── ¿Agrupa contenido temáticamente relacionado
          y posee su propio encabezado?
            │
            ├── Sí → <section>
            │
            └── No → <div>
```

---

## 1.3. Elementos Complementarios

Estos elementos resuelven un problema específico: contenido que acompaña al contenido principal pero no es el foco central. Se usa para evitar el abuso de `<div>` en casos donde existe una etiqueta semánticamente más precisa.

--- 

### 1.3.1. `<aside>`: Contenido Complementario o Tangencial

El elemento `<aside>` representa contenido relacionado indirectamente con el contenido principal que lo rodea, pero no es necesario para comprenderlo; **Puede eliminarse sin afectar significativamente la comprensión del contenido principal**.

**Casos típicos de uso:**

* Artículos relacionados
* Información histórica
* Datos curiosos
* Biografía del autor
* Glosarios o referencias
* Nota complementaria dentro de una sección
* Sidebar del documento

El contenido adicional pertenece a un `<aside>`, el cual aporta:

* Contexto adicional.
* Información complementaria.
* Referencias relacionadas.
* Notas al margen.
* Contenido secundario.

```html
<article>

  <h2>
    Historia de JavaScript
  </h2>

  <p>
    JavaScript fue creado por Brendan Eich en 1995...
  </p>

  <aside>

    <p>
      Dato curioso:
      JavaScript fue desarrollado en tan solo 10 días.
    </p>

  </aside>

  <p>
    Posteriormente fue estandarizado por ECMA...
  </p>

</article>
```

#### 1.3.1.1. Funcionalidad y usabilidad

**Relación con el contexto padre**

| Contenido Padre | Relación                                |
| --------------- | --------------------------------------- |
| `<body>`        | Complementa a toda la página. (Sidebar) |
| `<article>`     | Complementa únicamente al artículo.     |
| `<section>`     | Complementa únicamente a esa sección.   |

Antes de utilizar `<aside>`, pregúntate:

```text
¿Este contenido es una nota al margen
o información complementaria?

│
├── Sí → <aside>
│
└── No
      │
      ├── ¿Es navegación? → <nav>
      │
      ├── ¿Es contenido principal? → <section> o <article>
      │
      └── ¿Es solo interfaz o maquetación? → <div>
```

**Diferencia entre `<aside>` y `<section>`**

| Contenedor | Función                                                                                       |
| ---------- | --------------------------------------------------------------------------------------------- |
| `<aside>`  | Es complementaria. <br> Eliminarla no afecta significativamente la comprensión del contenido. |
| `<section>`| Forma parte del flujo principal del contenido. <br> Eliminarla rompe el contenido principal.  |

#### 1.3.1.2. Accesibilidad y precauciones

Cuando un `<aside>` tiene suficiente relevancia estructural, las tecnologías asistivas suelen exponerlo como una región complementaria (*complementary landmark*). Los lectores de pantalla pueden ofrecer acceso rápido a esta región.

Por ello es recomendable proporcionar un nombre accesible cuando existan múltiples bloques complementarios.

Ejemplo:

```html
<aside aria-label="Glosario">
<aside aria-label="Contenido relacionado">
<aside aria-label="Sobre el autor">
```

> [!CAUTION] Errores comunes
> 1. **Confundirlo con una barra lateral visual:** La posición **visual** no determina la semántica.
> 2. **Usarlo para publicidad:** No necesariamente es correcto, si la publicidad no tiene relación temática con el contenido principal, no aporta significado semántico.<br>Normalmente basta con un `<div>`
> 3. **Usarlo para filtros de una tienda:** Los filtros son una herramienta funcional de interfaz; Semánticamente suelen formar parte de la interfaz de búsqueda o navegación, no de un `<aside>`.
> 4. **Usarlo para navegación:** si la finalidad es navegar, es mucho más apropiado semánticamente usar `<nav>`

---

### 1.3.2. `<figure>` y `<figcaption>`: Contenido Referenceable y Leyendas

El elemento `<figure>` representa una unidad de contenido autocontenida que forma parte del documento, pero que puede desplazarse, reutilizarse o referenciarse desde otras partes del contenido sin perder su significado.

En documentos técnicos, académicos y científicos es común encontrar elementos que son referenciados desde el texto principal.

```text
- Como se observa en la Figura 1...
- La Tabla 3 muestra los resultados obtenidos...
```

**Casos típicos de uso:**

* código fuente
* tabla
* video
* cita extensa

Si el contenido puede considerarse una entidad independiente que podría moverse a otra ubicación del documento sin alterar significativamente la comprensión del texto principal, probablemente deba utilizarse `<figure>`.

**Frecuentemente contiene:**

* Imágenes
* Diagramas
* Gráficos
* Tablas
* Fragmentos de código
* Videos
* Citas extensas
* Ilustraciones

```html
<figure>

  <img
    src="grafico-ventas.png"
    alt="Gráfico de barras mostrando ventas trimestrales de 2026 con Q2 como el trimestre de mayor crecimiento"
  >

  <figcaption>
    Fig. 1 — Ventas trimestrales 2026.
    El pico en Q2 coincide con el lanzamiento
    del producto principal.
  </figcaption>

</figure>
```

**Resultado conceptual:**

```text
┌─────────────────────────┐
│        Imagen           │
└─────────────────────────┘

Fig. 1 — Ventas trimestrales 2026...
```

La imagen y su descripción forman una única unidad semántica.

#### 1.3.2.1. Usabilidad

Antes de usar `<figure>`, pregúntate:

```text
¿Este contenido es una unidad
independiente y referenciable?

│
├── Sí → <figure>
│
└── No
      │
      ├── ¿Es una imagen normal? → <img>
      │
      ├── ¿Es decoración? → CSS o img decorativa
      │
      └── ¿Es parte de la interfaz? → elemento normal
```

> [!TIP]
> `<figure>` No está limitado a imágenes, el estándar HTML permite cualquier contenido autocontenido.

#### 1.3.2.2. `<figcaption>`

El elemento `<figcaption>` representa la **leyenda o descripción** asociada a una figura, aporta contexto editorial, no describe necesariamente la imagen, está dirigido a todos los lectores.

Es equivalente al pie descriptivo que aparece bajo:

* Fotografías periodísticas.
* Gráficos estadísticos.
* Tablas académicas.
* Diagramas técnicos.

```html
<figcaption>
  Mi gato Tom interrumpiendo mi trabajo,
  como cada tarde.
</figcaption>
```

Esta no debe quedar intercalada arbitrariamente entre los elementos de la figura, por lo que **Regla estructural** es, si existe un `<figcaption>`, debe ser:

* El primer hijo de `<figure>`.
* El último hijo de `<figure>`.

**¿Cuándo NO usar `<figure>`?**

* Imagen puramente decorativa
* Iconos de interfaz
* Imágenes insertadas dentro de un texto sin necesidad de referencia

##### 1.3.2.2.1 Diferencia conceptual `alt` y `<figcaption>`

| Elemento       | Propósito                                                                               |
| -------------- | --------------------------------------------------------------------------------------- |
| `alt`          | Describir objetivamente lo que se ve <br> Principalmente accesibilidad                  |
| `<figcaption>` | Explicar por qué la figura es relevante <br> Contexto editorial para todos los usuarios |

**`alt`**

Describe objetivamente el contenido visual, está dirigido principalmente a:

* Lectores de pantalla.
* Usuarios que no pueden ver la imagen.
* Situaciones donde la imagen no carga.

Ejemplo:

```html
<img
  src="cat.jpg"
  alt="Gato naranja durmiendo sobre un teclado"
/>
```

**`<figcaption>`**

No describe necesariamente la imagen, Añade significado contextual.

```html
<figcaption> 
  Mi gato Tom interrumpiendo mi trabajo, 
  como cada tarde. 
</figcaption>
```

> [!CAUTION] Error frecuente
> Intentar reemplazar el atributo `alt` con `figcaption`: La leyenda no sustituye la descripción accesible, cumplen funciones diferentes.

---

## 1.4. Texto y Semántica

Las etiquetas de texto semánticas describen la función e importancia del contenido, más allá de su apariencia visual.

Su uso mejora la accesibilidad, facilita la interpretación del documento y aporta una estructura clara y significativa.

Hay muchos elementos que parecen sinónimos pero tienen significados distintos; estas etiquetas son contenedores inline

### 1.4.1. Encabezados

Los encabezados (`<h1>` a `<h6>`) no son tamaños de fuente. Son jerarquía documental, le dicen al navegador, a los lectores de pantalla y a Google cómo está estructurado el contenido.

| Encabezado | Función                              |
| ---------- | ------------------------------------ |
| `<h1>`     | Tema principal — solo uno por página |
| `<h2>`     | Sección principal                    |
| `<h3>`     | Sub sección                          |
| `<h4>`     | Sub-sub sección                      |
| `<h5>`     | Detalle específico                   |
| `<h6>`     | Nota secundaria                      |

> [!NOTE] Regla de encabezados
> La jerarquía de encabezados debe tener sentido si se lee como un índice de libro. Si extraes todos los `<h>` del documento y no tienen coherencia, el documento está mal estructurado.

> [!CAUTION] Errores críticos
> - ❌ Saltar niveles — rompe la jerarquía
> - ❌ Usar `<h1>` múltiples veces por razones visuales
> - ❌ Elegir encabezado por tamaño, no por significado
> - ✅ El tamaño se controla con CSS, no con el nivel del encabezado

---

### 1.4.2. Contenedores y Texto

Los elementos de contenedor organizan el flujo. Los de texto formatean sin romper la línea.

#### 1.4.2.1. Contenedores de bloque

| Etiqueta                                            | Descripción                                                     |
| --------------------------------------------------- | --------------------------------------------------------------- |
| `<p>`                                               | Párrafo — la unidad básica de texto                             |
| `<div>`                                             | contenedor genérico sin significado semántico.<br>Solo úsalo cuando ningún elemento semántico aplique |
| `<blockquote cite="https://developer.mozilla.org">` | cita de una fuente externa                                      |
| `<Pre>`                                             | Texto preformateado — preserva espacios y saltos de línea       |
| `<hr>`                                              | ruptura temática entre secciones (no solo una línea decorativa) |

#### 1.4.2.2. Contenedores en linea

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

### 1.4.3. Texto destacado

La mayoría de las etiquetas de texto no cambian únicamente la apariencia visual; describen el significado del contenido para navegadores, motores de búsqueda y tecnologías de asistencia.

```text
¿Quiero destacar texto?
│
├── ¿Es importante o crítico?
│   └── <strong>
│
├── ¿Quiero dar énfasis al significado?
│   └── <em>
│
├── ¿Quiero resaltar información relevante?
│   └── <mark>
│
└── ¿Solo quiero un efecto tipográfico?
    ├── <b>
    └── <i>
```

| Etiqueta   | Cuándo utilizarla                                                                      |
| ---------- | -------------------------------------------------------------------------------------- |
| `<strong>` | Importancia o urgencia.                                                                |
| `<em>`     | Énfasis que cambia el sentido de la oración.                                           |
| `<mark>`   | Resaltado por relevancia o contexto.                                                   |
| `<b>`      | Solo resaltar visualmente, sin significado semántico.                                  |
| `<i>`      | Texto con una convención tipográfica (idiomas, términos técnicos, pensamientos, etc.). |

#### 1.4.3.1. Texto editado

| Etiqueta | Uso                  |
| -------- | -------------------- |
| `<del>`  | Contenido eliminado. |
| `<ins>`  | Contenido agregado.  |

#### 1.4.3.2. Texto complementario

| Etiqueta  | Uso                                     |
| --------- | --------------------------------------- |
| `<small>` | Notas legales o información secundaria. |
| `<abbr>`  | Abreviaturas y acrónimos.               |
| `<sup>`   | Superíndices.                           |
| `<sub>`   | Subíndices.                             |

#### 1.4.3.3. Texto técnico

| Etiqueta | Uso                                      |
| -------- | ---------------------------------------- |
| `<code>` | Fragmentos de código.                    |
| `<kbd>`  | Entrada del teclado.                     |
| `<samp>` | Salida de un programa.                   |
| `<var>`  | Variables matemáticas o de programación. |

---

### 1.4.4. Listas

Las listas son más importantes de lo que parecen. Los menús de navegación, los pasos de un proceso, las características de un producto — todo eso son listas semánticamente.

```text
¿Quiero mostrar contenido?
│
├── Sí
│   │
│   └── ¿El orden de los elementos importa?
│      │
│      ├── Sí → <ol>
│      │
│      └── No → ¿Son pares término/valor?
│                │
│                ├── Sí → <dl>
│                │         ├── <dt> (término)
│                │         └── <dd> (descripción)
│                │
│                └── No → <ul>
│
└── No → No necesitas una lista.
```

| Etiqueta | Función                                           |
| -------- | ------------------------------------------------- |
| `<ul>`   | lista desordenada — el orden no importa.          |
| `<ol>`   | lista ordenada — el orden SÍ importa.<br>`<ol start="5">`: inicia la numeración desde un valor específico.<br>`<ol reversed>`: muestra la numeración en orden descendente.<br>`<ol type="A">`: cambia el tipo de numeración (A, a, I, i, etc.).              |
| `<dl>`   | lista de definiciones — pares término/descripción.<br>`<dt>`: término.<br>`<dd>`: descripción del término.<br>Un `<dt>` puede tener uno o varios `<dd>` asociados. |

#### 1.4.4.1. Listas anidadas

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

# 2. Bases de la accesibilidad web

**Accesibilidad web** (a11y, por las 11 letras entre la "a" y la "y" de accessibility) es la práctica de **diseñar y construir** sitios y aplicaciones web que puedan ser **percibidos**, **entendidos**, **navegados** e **interactuados** por el **mayor rango posible de personas**, incluyendo aquellas con discapacidades permanentes, temporales o situacionales.

Un Software web necesita que la **accesibilidad** se complemente de los conceptos **usabilidad** y **diseño inclusivo**, para poder dar el mejor resultado a los usuarios, Aunque suelen mencionarse como sinónimos, en realidad son diferentes y complementarios dentro del desarrollo de productos digitales.

> [!TIP]
> Muchas de las prácticas que favorecen la accesibilidad también mejoran la calidad general del producto.

## 2.1. Accesibilidad - Usabilidad - Inclusive Design

| Aspecto            | Accesibilidad                                                                     | Usabilidad                        | Diseño Inclusivo                                                                                                        |
| ------------------ | --------------------------------------------------------------------------------- | --------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Pregunta central   | ¿**Puede esta persona usar el producto**, dado su contexto o limitación?          | ¿Es **fácil, eficiente y satisfactorio usar el producto**? | ¿El producto considera la **diversidad humana** desde su diseño inicial?        |
| Población objetivo | Personas con discapacidad o limitación (permanente, temporal o situacional).      | Todos los usuarios.                         | Toda la población, contemplando distintas capacidades, contextos y situaciones. |
| Enfoque            | Propiedad del producto final y su cumplimiento técnico.                           | Calidad de la experiencia de uso.                              | Proceso y filosofía de diseño desde el inicio del proyecto.                     |
| Se mide con        | Estándares como WCAG y criterios de cumplimiento.                                 | Pruebas con usuarios y métricas de éxito, tiempo y errores.          | Investigación con usuarios diversos y evaluación de escenarios de uso.          |
| Objetivo principal | Garantizar que el producto pueda ser utilizado por personas con limitaciones.     | Lograr una interacción eficiente, intuitiva y satisfactoria.        | Crear soluciones que funcionen para la mayor diversidad posible de personas.    |

Estos conceptos actúan como base para el desarrollo de productos digitales, pero para poder ser utilizados, deben tener en cuenta la gran **diversidad de contextos** que pueden tener los usuarios al momento de utilizar el software

## 2.2. Consecuencias de ignorar la accesibilidad

Desde una perspectiva profesional **la accesibilidad**, representa mucho más que una responsabilidad social: constituye un **requisito legal**, una **decisión de negocio** y un factor que influye directamente en la **calidad técnica del software**.

Implementar accesibilidad implica comprender las consecuencias que tiene ignorarla y ser capaz de justificar técnicamente las decisiones tomadas frente a clientes, equipos de producto y responsables del negocio.

Las implicaciones pueden analizarse desde tres perspectivas complementarias:

### 2.2.1. Costo legal

La accesibilidad dejó de ser únicamente una buena práctica de desarrollo. En numerosos países existen normativas que exigen que los productos digitales sean accesibles, especialmente cuando pertenecen al sector público, ofrecen servicios esenciales o comercializan productos y servicios por Internet.

la mayoría de las reclamaciones legales se generar por **errores comunes de implementación:**

- Uso incorrecto del HTML semántico.
- Formularios inaccesibles.
- Ausencia de navegación mediante teclado.
- Gestión incorrecta del foco.
- Componentes personalizados incompatibles con lectores de pantalla.

Por esta razón, los organismos reguladores y las decisiones judiciales evalúan la accesibilidad del producto completo, no la presencia de herramientas superficiales.

### 2.2.2. Costo de negocio

Según estimaciones internacionales, aproximadamente una de cada seis personas en el mundo vive con algún tipo de discapacidad permanente o temporal. Ignorar la accesibilidad significa excluir a un porcentaje significativo de potenciales usuarios y clientes.

Además del alcance del mercado, la accesibilidad suele producir beneficios indirectos sobre otras áreas del producto:

- Mejor posicionamiento en buscadores gracias al uso correcto de HTML semántico.
- Mayor compatibilidad entre dispositivos y navegadores.
- Mejor experiencia de usuario.
- Mayor facilidad para el mantenimiento del código.
- Mejor interoperabilidad con tecnologías asistivas.

### 2.2.3. Costo técnico

La accesibilidad debe considerarse un requisito de arquitectura y no una fase posterior del proyecto; Cuando se ignora durante las primeras etapas del desarrollo, suele requerir la reconstrucción de componentes completos:

- Reemplazar cientos de `<div>` interactivos por `<button>`.
- Rediseñar formularios completos.
- Corregir la navegación mediante teclado.
- Reestructurar la jerarquía semántica del documento.
- Añadir soporte para lectores de pantalla.

Este tipo de modificaciones afectan tanto al código como a las pruebas, la documentación y la experiencia de usuario; Por el contrario, cuando la accesibilidad se integra desde el diseño inicial, la mayoría de estas decisiones consisten simplemente en utilizar los elementos HTML adecuados.

Este principio sigue la misma filosofía que el Shift-Left Testing: cuanto antes se detecta un problema durante el ciclo de desarrollo, menor es el coste de corregirlo.

## 2.3. Categorías funcionales de accesibilidad

Como desarrolladores no debemos imaginar que el usuario siempre puede utilizar de forma perfecta nuestro producto web, pero tampoco podemos ajustar para todos los contextos que se puedan experimentar, por lo que la mejor opción es **agrupar** de forma optima las **situaciones** funcionales que podemos manejar:

| Categoría                  | Ejemplos                                          | Necesidades técnicas                                            |
| -------------------------- | ------------------------------------------------- | --------------------------------------------------- |
| Visual                     | Ceguera, baja visión, daltonismo                  | Lectores de pantalla, alto contraste, zoom, tamaños de fuente adecuados, no depender únicamente del color. |
| Auditiva                   | Sordera total o parcial                           | Subtítulos, transcripciones y alternativas visuales a alertas sonoras.                                    |
| Motora                     | Parkinson, artritis, amputaciones, parálisis      | Navegación por teclado, dispositivos de asistencia, mayor tiempo de interacción y objetivos táctiles amplios. |
| Cognitiva y de aprendizaje | Dislexia, TDAH, autismo, discapacidad intelectual | Lenguaje claro, estructura consistente, pocas distracciones y tiempo suficiente para completar tareas.          |

## 2.4. Limitaciones clave para construir Software

### 2.4.1. Limitaciones temporales

Existen situaciones que pueden afectar prácticamente a cualquier persona; Las **Limitaciones temporales** son condiciones que desaparecerán con el tiempo, durante ese período, el usuario presenta exactamente las mismas necesidades que una persona con una discapacidad permanente equivalente.

- Un brazo enyesado.
- Una cirugía ocular reciente.
- Una lesión en un dedo.

### 2.4.2. Limitaciones Situacionales

Asi mismo existen situaciones que se pueden generar por el contexto que no dependen del usuario: **Limitaciones Situacionales** La persona no tiene ninguna discapacidad, pero durante ese momento, interactúa con el producto como si la tuviera.

- Utilizar el teléfono bajo luz solar intensa.
- Sostener un bebé mientras se usa el móvil.
- Estar en un aeropuerto muy ruidoso.
- Conducir utilizando comandos de voz.

### 2.4.3. Limitaciones ambiental

Y aunque en ocasiones el problema ni siquiera es físico puede ser tecnológico por una **Limitaciones ambiental**; Aunque normalmente se estudian dentro del rendimiento (performance), producen el mismo resultado: El usuario percibe peor el contenido.

- Conexión lenta.
- Dispositivo antiguo.
- Pantalla de baja calidad.
- Batería casi agotada.

## 2.5. Marco normativo y estándares

Con el crecimiento de los servicios digitales, numerosos países han incorporado requisitos de accesibilidad dentro de sus marcos legales, especialmente para plataformas gubernamentales, educación, banca, comercio electrónico y servicios esenciales; Como consecuencia, hoy en día la accesibilidad debe entenderse desde dos perspectivas complementarias:

- La técnica, que describe cómo construir un producto accesible.
- La legal, que determina cuándo esa accesibilidad es obligatoria.

Comprender esta diferencia permite interpretar correctamente las exigencias de un proyecto y evita errores frecuentes, como asumir que instalar un widget de accesibilidad o aprobar una auditoría automática equivale a cumplir la legislación vigente.

### 2.5.1. Estándares vs. regulaciones

Común mente en el desarrollo web se utilizan excreciones como: **"Mi sitio cumple con WCAG."** y **"La ley exige cumplir con WCAG."**; Aunque ambas frases pueden parecer correctas, técnicamente describen conceptos diferentes; **WCAG no es una ley**, es un **estándar técnico**. 

En cambio, leyes como la **ADA** (Estados Unidos), la **Section 508** o la **European Accessibility Act** (EAA) **son regulaciones** que, para definir qué significa "ser accesible", adoptan a **WCAG** como **referencia técnica**.

| Estándar técnico                                  | Regulación o ley                                                               |
| ------------------------------------------------- | ------------------------------------------------------------------------------ |
| 1. Describe cómo construir un producto accesible. | 1. Obliga legalmente a que determinados productos o servicios sean accesibles. |
| 2. Elaborado por organismos técnicos.             | 2. Elaborado por gobiernos o entidades reguladoras.                            |
| 3. No tiene fuerza legal por sí mismo.            | 3. Tiene efectos legales y puede generar sanciones o demandas.                 |
| 4. Evoluciona conforme avanza la tecnología.      | 4. Se actualiza mediante procesos legislativos, normalmente más lentos.        |

Generalmente los **estándares técnicos evolucionan** considerablemente mas **rápido** que las **leyes**, por lo que una ley puede pedir utilizar el estándar WCAG 2.0, cuando la comunidad técnica ya esta utilizando la version 2.2

### 2.5.2. WCAG como estándar de referencia

Las **Web Content Accessibility Guidelines** (WCAG) constituyen el principal **estándar internacional** para el desarrollo de contenido web accesible.

Son publicadas por el **World Wide Web Consortium** (W3C) y describen un **conjunto de criterios verificables** cuyo objetivo es que los sitios web y aplicaciones puedan ser utilizados por la mayor cantidad posible de personas, independientemente de sus capacidades o del contexto en el que acceden al contenido.

Aunque fueron concebidas pensando en usuarios con discapacidad, en la práctica **mejoran la experiencia de cualquier persona** que utilice tecnologías diferentes, conexiones lentas o dispositivos con limitaciones temporales.

WCAG no indica cómo programar una aplicación ni obliga a utilizar un framework específico, estas solo definen resultados que cualquier tecnología debe alcanzar. Ejemplo:

- Una imagen debe ofrecer una alternativa textual.
- Todo componente debe poder utilizarse mediante teclado.
- El contenido debe mantener un contraste suficiente.
- La interfaz debe comportarse de forma predecible.

#### 2.5.2.1. Los cuatro principios fundamentales (POUR)

Toda la estructura de WCAG se organiza alrededor de cuatro principios conocidos mediante el acrónimo POUR.

Los principios POUR se organizan jerárquicamente.

```text
Principios (POUR)
      │
      ▼
Directrices
      │
      ▼
Criterios de éxito
```

Si alguno de estos principios falla, la accesibilidad del sistema se ve comprometida.

##### 2.5.2.1.1. P — Perceivable (Perceptible)

La **información** debe poder **percibirse** mediante uno o **varios sentidos**; **Si un usuario no puede** ver una imagen, **debe existir una alternativa** textual; Si no puede escuchar un vídeo, deben existir subtítulos o transcripciones. Ejemplo:

- Texto alternativo en imágenes.
- Subtítulos para vídeos.
- Contraste suficiente entre texto y fondo.
- Contenido adaptable a diferentes tamaños de pantalla.

> [!IMPORTANT] Pregunta clave:
> ¿Puede el usuario percibir la información?

##### 2.5.2.1.2. O — Operable (Operable)

La interfaz debe poder **utilizarse independientemente del dispositivo** de entrada; No todos los usuarios utilizan un ratón, algunos navegan mediante: **Teclado**, **Comandos de voz**, **Pulsadores adaptados**, **Tecnologías asistivas**.

- Navegación mediante Tab.
- Indicadores visibles de foco.
- Tiempo suficiente para completar tareas.
- Evitar contenido que pueda provocar crisis fotosensibles.

> [!IMPORTANT] Pregunta clave:
> ¿Puede el usuario interactuar con la interfaz?

##### 2.5.2.1.3. U — Understandable (Comprensible)

El **contenido** y el **funcionamiento** de la aplicación deben resultar **previsibles** y **fáciles de entender**.

La accesibilidad no consiste únicamente en que algo funcione, también necesita que el **usuario comprenda qué ocurre**. Ejemplos:

- Formularios con etiquetas claras.
- Mensajes de error comprensibles.
- Navegación consistente.
- Comportamientos predecibles.

> [!IMPORTANT] Pregunta clave:
> ¿Puede el usuario entender lo que está ocurriendo?

##### 2.5.2.1.4. R — Robust (Robusto)

El **contenido** debe poder ser **interpretado** correctamente por diferentes navegadores, dispositivos y tecnologías asistivas, tanto actuales como futuras.

Para ello es fundamental utilizar **HTML semántico** y seguir los **estándares** de la plataforma web. Ejemplos:

- HTML válido.
- Elementos semánticos.
- Atributos ARIA correctamente implementados.
- Compatibilidad con lectores de pantalla.

> [!IMPORTANT] Pregunta clave:
> ¿Puede el contenido ser interpretado correctamente por distintas tecnologías?

#### 2.5.2.2. Los niveles de conformidad

Los **criterios de éxito** son los **requisitos** concretos que pueden **evaluarse** durante una auditoría de accesibilidad; Tomando cada criterio de éxito pertenece a **uno de tres niveles** que se ajustan proporcionalmente entre accesibilidad y viabilidad técnica; Entre mayor el nivel, mayor sera la accesibilidad, pero asi mismo aumentara la complejidad técnica del producto.

##### 2.5.2.2.1 Nivel A

Representa el **nivel mínimo** de **accesibilidad**.

Su objetivo es **eliminar** las **barreras más graves** que **impedirían utilizar** un sitio web.

Un producto que **no cumple** el nivel A presenta **problemas importantes** de accesibilidad.

##### 2.5.2.2.2 Nivel AA

Añade **requisitos** que mejoran significativamente la **experiencia de uso** y **eliminan** la mayoría de las **barreras habituales**.

Incluye aspectos como:

- Contraste adecuado.
- Navegación consistente.
- Formularios más accesibles.
- Mejor adaptación para diferentes dispositivos.

La **mayoría de legislaciones**, contratos públicos y auditorías toman **WCAG nivel AA** como **referencia** porque ofrece un **equilibrio** entre **accesibilidad** y **viabilidad técnica**.

##### 2.5.2.2.3 Nivel AAA

Corresponde al **nivel más exigente**.

Incluye **requisitos muy estrictos** que no siempre pueden aplicarse a todos los tipos de contenido.

Por ejemplo:

- Contrastes aún mayores.
- Lenguaje especialmente simplificado.
- Requisitos adicionales para contenido multimedia.

Por este motivo, **normalmente no se exige** como requisito general para sitios web completos.

## 2.6. Del HTML al Accessibility Tree

Un navegador no entrega directamente el código HTML a las tecnologías asistivas; Antes realiza un proceso de interpretación mediante el cual transforma el documento en diferentes representaciones internas, cada una con un propósito específico.

Entre ellas se encuentra una especialmente importante para la accesibilidad: **El Accessibility Tree (árbol de accesibilidad).**

Comprender cómo se construye este árbol permite entender por qué el HTML semántico tiene un impacto mucho mayor del que aparenta y por qué, en la mayoría de los casos, no es necesario añadir atributos ARIA para obtener una interfaz accesible.

### 2.6.1. Por qué el HTML semántico resuelve la mayor parte del trabajo

La mayor parte de la información que necesita una tecnología asistiva ya se encuentra presente cuando utilizamos correctamente los elementos nativos de HTML. Ejemplo:

```html
<button type="button"> Guardar cambios </button>
```

el navegador ya conoce automáticamente que ese elemento:

- Es interactivo.
- Puede recibir el foco mediante el teclado.
- Responde a Enter y Espacio.
- Puede deshabilitarse mediante disabled.
- Posee el rol semántico de botón.
- Será anunciado como un botón por un lector de pantalla.

Todo esto ocurre sin escribir una sola línea de JavaScript ni un único atributo ARIA.

Pero **¿Qué ocurre cuando reemplazamos un elemento semántico?**

```html
<div onclick="guardar()">Guardar cambios</div>
```

Visualmente ambos elementos pueden parecer idénticos; Sin embargo, desde el punto de vista del navegador representan cosas completamente diferentes. 

- El `<button>` comunica una intención.
- El `<div>` únicamente representa un contenedor genérico.

#### 2.6.1.1. La semántica reduce la complejidad

Existe una idea muy utilizada dentro de la ingeniería del software: `El mejor código es aquel que no necesitas escribir.`

La accesibilidad sigue exactamente ese principio; Cuando se utilizan los **elementos HTML adecuados**, el **navegador** ya **implementa gran parte del comportamiento** esperado por el teclado, los lectores de pantalla y otras tecnologías asistivas.

Esto reduce considerablemente:
- La cantidad de JavaScript.
- La necesidad de atributos adicionales.
- Los errores de accesibilidad.

Por esta razón suele afirmarse que **el HTML semántico resuelve la mayor parte del trabajo de accesibilidad**; Esto porque proporciona una base sólida sobre la que posteriormente pueden añadirse mejoras cuando realmente son necesarias.

### 2.6.2. Del DOM al árbol utilizado por las tecnologías asistivas

Cuando un navegador carga una página web, el código HTML pasa por diferentes procesos de interpretación.

El primero consiste en construir el DOM (Document Object Model), una representación estructurada del documento que utilizan el navegador y JavaScript; Sin embargo, las **tecnologías asistivas no trabajan directamente sobre el DOM**. En su lugar **utilizan otra representación** especializada denominada **Accessibility Tree**.

#### 2.6.2.1. ¿Qué es el Accessibility Tree?

El **Accessibility Tree** es una **estructura interna** generada automáticamente por el navegador que **contiene** únicamente la **información relevante para la accesibilidad**. En este árbol **cada nodo representa un objeto accesible** junto con propiedades como:

- Su función dentro de la interfaz.
- Su nombre accesible.
- Su estado.
- Determinadas relaciones con otros elementos.

Esta **representación permite** que lectores de pantalla, sistemas de control por voz y otras tecnologías asistivas **comprendan la interfaz** sin necesidad de interpretar directamente el HTML.

Interpretación conceptual:

```text
HTML
   │
   ▼
Parser del navegador
   │
   ▼
DOM
   │
   ├────────► Render Tree (representación visual)
   │
   └────────► Accessibility Tree
                    │
                    ▼
         Tecnologías asistivas
```

1. El DOM organiza el documento.
2. El Render Tree determina cómo se dibuja la página.
3. El Accessibility Tree describe cómo debe interpretarse desde el punto de vista de la accesibilidad.

#### 2.6.2.2. No todo el DOM llega al Accessibility Tree

Un aspecto importante es que ambos árboles no contienen exactamente los mismos elementos; El Accessibility Tree elimina aquellos nodos que no aportan información útil para la interacción accesible. Ejemplo:

```css
display: none;
```

**Un elemento oculto** con css **no aparece** en el **árbol de accesibilidad** porque tampoco resulta accesible para el usuario.

Lo mismo ocurre, en muchos casos, con contenido puramente decorativo o elementos explícitamente ocultos para las tecnologías asistivas, por lo tanto, **Estar presente en el DOM no garantiza aparecer en el Accessibility Tree**.

Muchas herramientas de inspección muestran el DOM; Sin embargo, cuando un usuario utiliza un lector de pantalla está interactuando con el Accessibility Tree.

### 2.6.3. Introducción a `aria-label`, `aria-labelledby` y `aria-describedby`

En **ocasiones**, la **información disponible** en HTML **no resulta suficiente** para describir correctamente un elemento de la interfaz.

Para estos casos existen determinados **atributos `ARIA`** que permiten **complementar la información** utilizada por las tecnologías asistivas.

#### 2.6.3.1. `aria-label`

Permite asignar un nombre accesible directamente sobre un elemento, es especialmente útil cuando un control no contiene texto visible.

```html
<button aria-label="Cerrar">
    ✕
</button>
```

Visualmente el botón solo muestra un icono, sin embargo, un lector de pantalla podrá anunciar: "Cerrar, botón."

#### 2.6.3.2. `aria-labelledby`

Permite utilizar el texto de otro elemento como nombre accesible.

```html
<h2 id="titulo-dialogo">
    Confirmar eliminación
</h2>

<button aria-labelledby="titulo-dialogo">
    ✓
</button>
```

En lugar de escribir el texto dentro del atributo, el navegador **toma el contenido del elemento referenciado**, esto **evita duplicar información** y facilita mantener el contenido sincronizado.

#### 2.6.3.3. `aria-describedby`

Mientras que `aria-label` identifica qué es un elemento, `aria-describedby` proporciona **información adicional** que ayuda a **comprenderlo**.

```html
<label for="clave">
    Contraseña
</label>

<p id="ayuda">
    Debe contener al menos ocho caracteres.
</p>

<input
    id="clave"
    aria-describedby="ayuda">
```

Cuando el usuario llegue al campo, la tecnología asistiva podrá anunciar tanto la etiqueta como la descripción asociada.

## 2.7. Navegación por teclado como primer test de accesibilidad