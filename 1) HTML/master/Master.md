# 03 · HTML Avanzado

> **Serie:** Digital Garden de HTML  
> **Nivel:** Avanzado  
> **Prerrequisito:** `Mid.md`  
> **Objetivo:** Dominar los aspectos más profundos de HTML: datos estructurados, Web Components, rendimiento, seguridad, patrones arquitectónicos y preparación para frameworks modernos.

---

## Tabla de Contenido

1. [Data attributes (`data-*`)](#1-data-attributes-data-)
2. [Microdata y Schema.org](#2-microdata-y-schemaorg)
3. [JSON-LD: datos estructurados modernos](#3-json-ld-datos-estructurados-modernos)
4. [El elemento `<template>` y `<slot>`](#4-el-elemento-template-y-slot)
5. [Web Components](#5-web-components)
6. [APIs del navegador conectadas al HTML](#6-apis-del-navegador-conectadas-al-html)
7. [Rendimiento avanzado](#7-rendimiento-avanzado)
8. [Seguridad en HTML](#8-seguridad-en-html)
9. [Internacionalización (i18n)](#9-internacionalización-i18n)
10. [HTML y CSS: puntos de integración clave](#10-html-y-css-puntos-de-integración-clave)
11. [HTML y JavaScript: el DOM en profundidad](#11-html-y-javascript-el-dom-en-profundidad)
12. [Patrones arquitectónicos de HTML](#12-patrones-arquitectónicos-de-html)
13. [HTML en el ecosistema moderno](#13-html-en-el-ecosistema-moderno)
14. [Proyecto final: Sistema de componentes HTML puro](#14-proyecto-final-sistema-de-componentes-html-puro)
15. [Checklist de nivel avanzado](#15-checklist-de-nivel-avanzado)

---

## 1. Data attributes (`data-*`)

Los atributos `data-*` permiten almacenar información personalizada en elementos HTML sin afectar la presentación ni el comportamiento nativo del navegador.

### Sintaxis

```html
<!-- Cualquier nombre después de "data-" es válido -->
<article
  data-id="542"
  data-categoria="tecnologia"
  data-autor="ana-garcia"
  data-publicado="2024-03-15"
  data-vistas="1240"
>
  <h2>Título del artículo</h2>
</article>

<!-- Producto en un e-commerce -->
<div
  class="producto"
  data-product-id="PRD-001"
  data-precio="129900"
  data-moneda="COP"
  data-stock="15"
  data-categoria="electronica"
>
  <h3>Auriculares Inalámbricos</h3>
</div>
```

### Reglas de nomenclatura

```html
<!-- ✅ Válido: letras minúsculas, guiones -->
<div data-user-id="123" data-is-active="true"></div>

<!-- ❌ Inválido: mayúsculas, espacios, caracteres especiales -->
<!-- <div data-userId="123">    → no uses camelCase en HTML -->
<!-- <div data-user id="123">  → sin espacios -->
<!-- <div data-1id="123">      → no empieces con número -->
```

### Acceso desde JavaScript

```javascript
const producto = document.querySelector('.producto');

// Leer con dataset (guiones se convierten a camelCase)
const id       = producto.dataset.productId;   // "PRD-001"
const precio   = producto.dataset.precio;      // "129900"
const stock    = Number(producto.dataset.stock); // 15 (convertir tipo si es necesario)

// Escribir
producto.dataset.stock = "14";

// Eliminar
delete producto.dataset.categoria;

// Leer con getAttribute (nombre exacto con guiones)
const moneda = producto.getAttribute('data-moneda'); // "COP"
```

### Uso con CSS

```css
/* Estilizar según valor del data attribute */
[data-is-active="true"] {
  border: 2px solid green;
}

[data-categoria="electronica"] {
  background-color: #EFF6FF;
}

/* Mostrar contenido dinámico con ::before o ::after */
[data-stock]::after {
  content: " (" attr(data-stock) " disponibles)";
  font-size: 0.85em;
  color: #666;
}
```

### Patrones de uso comunes

```html
<!-- Estado de un componente -->
<nav data-state="collapsed">...</nav>

<!-- Configuración de un widget -->
<div
  class="carousel"
  data-autoplay="true"
  data-interval="3000"
  data-loop="true"
>...</div>

<!-- Endpoint de una petición AJAX -->
<section
  class="carga-dinamica"
  data-url="/api/noticias"
  data-pagina="1"
  data-limite="10"
>...</section>

<!-- Parámetros de animación -->
<div
  class="animar"
  data-animacion="fadeIn"
  data-duracion="600"
  data-retraso="200"
>...</div>
```

---

## 2. Microdata y Schema.org

El microdata añade semántica legible por máquinas directamente en el HTML, ayudando a los motores de búsqueda a entender el contenido y mostrar **rich snippets** (resultados enriquecidos).

### Atributos de microdata

| Atributo | Función |
|---|---|
| `itemscope` | Declara que el elemento contiene un ítem |
| `itemtype` | URL del tipo de Schema.org |
| `itemprop` | Nombre de la propiedad |
| `itemid` | Identificador único del ítem |

### Persona / Autor

```html
<div itemscope itemtype="https://schema.org/Person">
  <img
    itemprop="image"
    src="ana-garcia.jpg"
    alt="Ana García"
  />
  <h1 itemprop="name">Ana García</h1>
  <p itemprop="jobTitle">Desarrolladora Frontend Senior</p>
  <p itemprop="worksFor" itemscope itemtype="https://schema.org/Organization">
    <span itemprop="name">Tech Colombia</span>
  </p>
  <a itemprop="email" href="mailto:ana@tech.co">ana@tech.co</a>
  <a itemprop="url" href="https://anagarcia.dev">anagarcia.dev</a>
</div>
```

### Artículo / Post de blog

```html
<article itemscope itemtype="https://schema.org/Article">
  <h1 itemprop="headline">Cómo aprender HTML en 30 días</h1>

  <div itemprop="author" itemscope itemtype="https://schema.org/Person">
    <span itemprop="name">Ana García</span>
  </div>

  <time itemprop="datePublished" datetime="2024-03-15">15 de marzo, 2024</time>
  <time itemprop="dateModified" datetime="2024-04-01">1 de abril, 2024</time>

  <img
    itemprop="image"
    src="html-30-dias.jpg"
    alt="Guía HTML 30 días"
  />

  <div itemprop="articleBody">
    <p>El HTML es el lenguaje base de la web...</p>
  </div>

  <meta itemprop="wordCount" content="2500" />
</article>
```

### Producto

```html
<div itemscope itemtype="https://schema.org/Product">
  <h1 itemprop="name">Auriculares Pro X1</h1>

  <img
    itemprop="image"
    src="auriculares-pro-x1.jpg"
    alt="Auriculares Pro X1"
  />

  <p itemprop="description">
    Auriculares inalámbricos con cancelación activa de ruido y 30 horas de batería.
  </p>

  <div itemprop="brand" itemscope itemtype="https://schema.org/Brand">
    <meta itemprop="name" content="SoundTech" />
  </div>

  <meta itemprop="sku" content="ST-PRX1-BLK" />

  <!-- Oferta de precio -->
  <div itemprop="offers" itemscope itemtype="https://schema.org/Offer">
    <span itemprop="priceCurrency" content="COP">COP</span>
    <span itemprop="price" content="459900">$459.900</span>
    <meta itemprop="availability" content="https://schema.org/InStock" />
    <meta itemprop="priceValidUntil" content="2024-12-31" />
  </div>

  <!-- Calificaciones -->
  <div itemprop="aggregateRating" itemscope itemtype="https://schema.org/AggregateRating">
    <span itemprop="ratingValue">4.7</span>/
    <span itemprop="bestRating">5</span>
    (<span itemprop="reviewCount">238</span> reseñas)
  </div>
</div>
```

### Breadcrumb (migas de pan)

```html
<nav aria-label="Ruta de navegación">
  <ol itemscope itemtype="https://schema.org/BreadcrumbList">
    <li
      itemprop="itemListElement"
      itemscope
      itemtype="https://schema.org/ListItem"
    >
      <a itemprop="item" href="/">
        <span itemprop="name">Inicio</span>
      </a>
      <meta itemprop="position" content="1" />
    </li>
    <li
      itemprop="itemListElement"
      itemscope
      itemtype="https://schema.org/ListItem"
    >
      <a itemprop="item" href="/categoria/tecnologia/">
        <span itemprop="name">Tecnología</span>
      </a>
      <meta itemprop="position" content="2" />
    </li>
    <li
      itemprop="itemListElement"
      itemscope
      itemtype="https://schema.org/ListItem"
    >
      <span itemprop="name">Auriculares Pro X1</span>
      <meta itemprop="position" content="3" />
    </li>
  </ol>
</nav>
```

---

## 3. JSON-LD: datos estructurados modernos

JSON-LD es el **método recomendado por Google** para datos estructurados. Va en un `<script>` en el `<head>` y no mezcla datos con HTML.

### Ventajas sobre Microdata

- No contamina el HTML con atributos extra
- Más fácil de mantener y actualizar
- Puede describir entidades que no están visualmente en la página
- Google lo prefiere explícitamente

### Artículo

```html
<head>
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "Article",
    "headline": "Cómo aprender HTML en 30 días",
    "description": "Guía completa paso a paso para aprender HTML desde cero.",
    "image": "https://misitioweb.com/og-html.jpg",
    "author": {
      "@type": "Person",
      "name": "Ana García",
      "url": "https://anagarcia.dev"
    },
    "publisher": {
      "@type": "Organization",
      "name": "DevBlog Colombia",
      "logo": {
        "@type": "ImageObject",
        "url": "https://devblog.co/logo.png"
      }
    },
    "datePublished": "2024-03-15",
    "dateModified": "2024-04-01",
    "mainEntityOfPage": {
      "@type": "WebPage",
      "@id": "https://devblog.co/html-30-dias/"
    }
  }
  </script>
</head>
```

### Organización / Empresa

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Tech Colombia SAS",
  "url": "https://techcolombia.co",
  "logo": "https://techcolombia.co/logo.png",
  "contactPoint": {
    "@type": "ContactPoint",
    "telephone": "+57-1-234-5678",
    "contactType": "Servicio al cliente",
    "availableLanguage": "Spanish"
  },
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "Calle 123 #45-67",
    "addressLocality": "Bogotá",
    "addressRegion": "Cundinamarca",
    "postalCode": "110111",
    "addressCountry": "CO"
  },
  "sameAs": [
    "https://www.linkedin.com/company/techcolombia",
    "https://twitter.com/techcolombia"
  ]
}
</script>
```

### FAQ (genera rich snippet de preguntas)

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "¿Cuánto tiempo tarda aprender HTML?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Con dedicación de 1-2 horas diarias, los fundamentos se dominan en 2-4 semanas."
      }
    },
    {
      "@type": "Question",
      "name": "¿Necesito saber programar para aprender HTML?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. HTML no es un lenguaje de programación, es un lenguaje de marcado. No requiere conocimientos previos."
      }
    }
  ]
}
</script>
```

### Evento

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Event",
  "name": "Workshop: HTML y Accesibilidad Web",
  "startDate": "2024-06-15T09:00-05:00",
  "endDate": "2024-06-15T17:00-05:00",
  "eventStatus": "https://schema.org/EventScheduled",
  "eventAttendanceMode": "https://schema.org/OnlineEventAttendanceMode",
  "location": {
    "@type": "VirtualLocation",
    "url": "https://evento.techcolombia.co"
  },
  "organizer": {
    "@type": "Organization",
    "name": "Tech Colombia",
    "url": "https://techcolombia.co"
  },
  "offers": {
    "@type": "Offer",
    "price": "0",
    "priceCurrency": "COP",
    "availability": "https://schema.org/InStock",
    "url": "https://evento.techcolombia.co/registro"
  }
}
</script>
```

---

## 4. El elemento `<template>` y `<slot>`

### `<template>`: fragmentos HTML inactivos

El contenido dentro de `<template>` **no se renderiza, no se ejecuta y no se aplican estilos** hasta que se activa con JavaScript.

```html
<!-- La plantilla existe en el DOM pero no se muestra -->
<template id="tarjeta-usuario">
  <article class="tarjeta">
    <img src="" alt="" class="avatar" />
    <div class="info">
      <h3 class="nombre"></h3>
      <p class="rol"></p>
      <a class="perfil" href="">Ver perfil</a>
    </div>
  </article>
</template>

<!-- Contenedor donde se insertarán las tarjetas -->
<section id="equipo"></section>
```

```javascript
// Clonar y poblar la plantilla con datos
const usuarios = [
  { id: 1, nombre: "Ana García",    rol: "Frontend",  avatar: "ana.jpg" },
  { id: 2, nombre: "Carlos López",  rol: "Backend",   avatar: "carlos.jpg" },
  { id: 3, nombre: "María Torres",  rol: "Diseñadora", avatar: "maria.jpg" }
];

const plantilla = document.getElementById('tarjeta-usuario');
const contenedor = document.getElementById('equipo');

usuarios.forEach(usuario => {
  // Clonar el contenido de la plantilla (true = clonar hijos)
  const clon = plantilla.content.cloneNode(true);

  // Poblar con datos
  clon.querySelector('.avatar').src = usuario.avatar;
  clon.querySelector('.avatar').alt = `Foto de ${usuario.nombre}`;
  clon.querySelector('.nombre').textContent = usuario.nombre;
  clon.querySelector('.rol').textContent = usuario.rol;
  clon.querySelector('.perfil').href = `/equipo/${usuario.id}`;

  contenedor.appendChild(clon);
});
```

### `<slot>`: placeholders en Web Components

Los `<slot>` definen espacios en plantillas de Web Components donde el usuario puede insertar contenido personalizado:

```html
<!-- Definición del Web Component -->
<template id="tarjeta-template">
  <style>
    .tarjeta { border: 1px solid #e2e8f0; border-radius: 8px; padding: 1rem; }
    .titulo  { font-size: 1.25rem; font-weight: bold; }
    .cuerpo  { color: #64748b; margin-top: 0.5rem; }
    .footer  { margin-top: 1rem; font-size: 0.875rem; }
  </style>
  <div class="tarjeta">
    <div class="titulo">
      <slot name="titulo">Título por defecto</slot>
    </div>
    <div class="cuerpo">
      <slot name="contenido">Sin contenido.</slot>
    </div>
    <div class="footer">
      <slot name="accion"></slot>
    </div>
  </div>
</template>

<!-- Uso del componente -->
<mi-tarjeta>
  <span slot="titulo">Oferta especial del mes</span>
  <p slot="contenido">Obtén 40% de descuento en todos nuestros planes este junio.</p>
  <a slot="accion" href="/precios">Ver planes →</a>
</mi-tarjeta>
```

---

## 5. Web Components

Los Web Components son un conjunto de APIs nativas del navegador para crear **elementos HTML personalizados y reutilizables** sin frameworks.

Se componen de tres tecnologías:
1. **Custom Elements** — define nuevas etiquetas HTML
2. **Shadow DOM** — encapsula estilos y estructura
3. **HTML Templates** — fragmentos reutilizables (`<template>`)

### Custom Element básico

```javascript
// Definir el elemento personalizado
class ContadorBoton extends HTMLElement {

  // Llamado cuando el elemento es creado
  constructor() {
    super(); // siempre primero
    this._contador = 0;
  }

  // Llamado cuando el elemento se inserta en el DOM
  connectedCallback() {
    this.render();
    this.querySelector('button').addEventListener('click', () => {
      this._contador++;
      this.render();
    });
  }

  // Llamado cuando el elemento se elimina del DOM
  disconnectedCallback() {
    // Limpiar event listeners, timers, etc.
  }

  // Atributos a observar para cambios
  static get observedAttributes() {
    return ['inicial', 'paso'];
  }

  // Llamado cuando un atributo observado cambia
  attributeChangedCallback(nombre, valorAnterior, valorNuevo) {
    if (nombre === 'inicial') {
      this._contador = Number(valorNuevo);
      this.render();
    }
  }

  render() {
    const paso = Number(this.getAttribute('paso') || 1);
    this.innerHTML = `
      <button>+${paso}</button>
      <output>${this._contador}</output>
    `;
  }
}

// Registrar: nombre-con-guion es obligatorio para Custom Elements
customElements.define('contador-boton', ContadorBoton);
```

```html
<!-- Usar como cualquier elemento HTML nativo -->
<contador-boton inicial="0" paso="5"></contador-boton>
<contador-boton inicial="100" paso="10"></contador-boton>
```

### Web Component con Shadow DOM

Shadow DOM encapsula los estilos para que no afecten ni sean afectados por el CSS global:

```javascript
class TarjetaPerfil extends HTMLElement {
  constructor() {
    super();
    // Crear el Shadow DOM (modo 'open' permite acceso externo con JS)
    this._shadow = this.attachShadow({ mode: 'open' });
  }

  connectedCallback() {
    const nombre = this.getAttribute('nombre') || 'Usuario';
    const rol    = this.getAttribute('rol')    || '';
    const avatar = this.getAttribute('avatar') || '';

    // Los estilos aquí son completamente aislados
    this._shadow.innerHTML = `
      <style>
        :host {
          display: block;
          font-family: system-ui, sans-serif;
        }
        .tarjeta {
          display: flex;
          align-items: center;
          gap: 1rem;
          padding: 1rem;
          border: 1px solid #e2e8f0;
          border-radius: 12px;
          background: white;
        }
        .avatar {
          width: 56px;
          height: 56px;
          border-radius: 50%;
          object-fit: cover;
        }
        .nombre { font-weight: 600; margin: 0; }
        .rol    { color: #64748b; margin: 0.25rem 0 0; font-size: 0.875rem; }

        /* :host-context permite estilizar según contexto externo */
        :host-context(.tema-oscuro) .tarjeta {
          background: #1e293b;
          border-color: #334155;
          color: white;
        }

        /* ::slotted estiliza el contenido proyectado por slots */
        ::slotted(a) {
          color: #2563EB;
          font-size: 0.875rem;
        }
      </style>

      <div class="tarjeta">
        <img class="avatar" src="${avatar}" alt="Foto de ${nombre}" />
        <div>
          <p class="nombre">${nombre}</p>
          <p class="rol">${rol}</p>
          <slot></slot>
        </div>
      </div>
    `;
  }

  static get observedAttributes() {
    return ['nombre', 'rol', 'avatar'];
  }

  attributeChangedCallback() {
    if (this._shadow.innerHTML) this.connectedCallback();
  }
}

customElements.define('tarjeta-perfil', TarjetaPerfil);
```

```html
<tarjeta-perfil
  nombre="Ana García"
  rol="Frontend Developer"
  avatar="ana.jpg"
>
  <a href="/perfil/ana">Ver perfil completo</a>
</tarjeta-perfil>
```

### Herencia de elementos existentes (Customized Built-ins)

```javascript
// Extender un elemento existente
class BotonCargando extends HTMLButtonElement {
  connectedCallback() {
    this.addEventListener('click', () => {
      this.setAttribute('disabled', '');
      this.textContent = 'Cargando...';
    });
  }
}

customElements.define('boton-cargando', BotonCargando, { extends: 'button' });
```

```html
<!-- Usar con is= -->
<button is="boton-cargando" type="submit">Enviar</button>
```

---

## 6. APIs del navegador conectadas al HTML

### Intersection Observer: carga diferida y animaciones

```html
<!-- Imágenes con carga diferida personalizada -->
<img
  class="lazy"
  data-src="imagen-grande.jpg"
  src="placeholder-tiny.jpg"
  alt="Descripción"
  width="800"
  height="500"
/>

<section class="animar-al-entrar" data-animacion="slideUp">
  <h2>Contenido que aparece con animación</h2>
</section>
```

```javascript
// Carga diferida de imágenes
const observadorImagenes = new IntersectionObserver((entradas) => {
  entradas.forEach(entrada => {
    if (entrada.isIntersecting) {
      const img = entrada.target;
      img.src = img.dataset.src;
      img.classList.remove('lazy');
      observadorImagenes.unobserve(img);
    }
  });
}, { rootMargin: '200px' }); // Cargar 200px antes de entrar a la vista

document.querySelectorAll('img.lazy').forEach(img => {
  observadorImagenes.observe(img);
});

// Animaciones al hacer scroll
const observadorAnimaciones = new IntersectionObserver((entradas) => {
  entradas.forEach(entrada => {
    if (entrada.isIntersecting) {
      entrada.target.classList.add('visible');
    }
  });
}, { threshold: 0.1 });

document.querySelectorAll('.animar-al-entrar').forEach(el => {
  observadorAnimaciones.observe(el);
});
```

### `contenteditable`: contenido editable

```html
<!-- Hace cualquier elemento editable -->
<div contenteditable="true" role="textbox" aria-label="Editor de texto">
  <p>Haz clic aquí para editar este texto directamente.</p>
</div>

<!-- Solo lectura (para mostrar pero no permitir selección) -->
<div contenteditable="false">Contenido no editable</div>

<!-- Texto plano únicamente (sin formato) -->
<div contenteditable="plaintext-only" role="textbox">
  Sin formato HTML
</div>
```

### `draggable`: arrastrar y soltar

```html
<!-- Elementos arrastrables -->
<ul id="lista-tareas">
  <li draggable="true" data-id="1">Diseñar wireframes</li>
  <li draggable="true" data-id="2">Desarrollar frontend</li>
  <li draggable="true" data-id="3">Revisar PR</li>
</ul>

<!-- Zona de destino -->
<div id="completadas" aria-label="Tareas completadas">
  Arrastra aquí las tareas completadas
</div>
```

```javascript
let elementoArrastrado = null;

document.querySelectorAll('[draggable="true"]').forEach(item => {
  item.addEventListener('dragstart', (e) => {
    elementoArrastrado = item;
    e.dataTransfer.setData('text/plain', item.dataset.id);
    item.classList.add('arrastrando');
  });

  item.addEventListener('dragend', () => {
    item.classList.remove('arrastrando');
  });
});

const zonaDestino = document.getElementById('completadas');

zonaDestino.addEventListener('dragover', (e) => {
  e.preventDefault(); // necesario para permitir drop
  zonaDestino.classList.add('sobre-zona');
});

zonaDestino.addEventListener('dragleave', () => {
  zonaDestino.classList.remove('sobre-zona');
});

zonaDestino.addEventListener('drop', (e) => {
  e.preventDefault();
  zonaDestino.classList.remove('sobre-zona');
  if (elementoArrastrado) {
    zonaDestino.appendChild(elementoArrastrado);
  }
});
```

### `spellcheck` y `autocorrect`

```html
<!-- Corrector ortográfico (activo por defecto en inputs) -->
<textarea spellcheck="true"></textarea>

<!-- Desactivar (útil para código, contraseñas, URLs) -->
<input type="text" spellcheck="false" />
<textarea spellcheck="false" class="editor-codigo"></textarea>

<!-- Desactivar autocorrección en móviles -->
<input
  type="text"
  autocorrect="off"
  autocapitalize="none"
  autocomplete="off"
  spellcheck="false"
/>
```

---

## 7. Rendimiento avanzado

### Estrategia de carga de recursos

```html
<head>
  <!-- 1. DNS prefetch: resolver DNS anticipadamente -->
  <link rel="dns-prefetch" href="//fonts.googleapis.com" />
  <link rel="dns-prefetch" href="//cdn.ejemplo.com" />

  <!-- 2. Preconnect: establecer conexión TCP + TLS anticipadamente -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />

  <!-- 3. Preload: cargar recurso crítico con alta prioridad -->
  <!-- Fuente usada en above-the-fold -->
  <link
    rel="preload"
    href="/fonts/inter-var.woff2"
    as="font"
    type="font/woff2"
    crossorigin
  />
  <!-- Imagen hero (LCP - Largest Contentful Paint) -->
  <link
    rel="preload"
    href="/images/hero.jpg"
    as="image"
    imagesrcset="/images/hero-400.jpg 400w, /images/hero-800.jpg 800w"
    imagesizes="100vw"
  />

  <!-- 4. Prefetch: cargar en segundo plano para navegación futura -->
  <link rel="prefetch" href="/pagina-siguiente.html" />
  <link rel="prefetch" href="/assets/js/pagina-producto.js" />

  <!-- 5. Prerender: renderizar en segundo plano (Chrome) -->
  <link rel="prerender" href="/checkout/" />
</head>
```

### Atributo `loading` y `fetchpriority`

```html
<!-- Prioridad de carga de imágenes -->

<!-- Imagen hero (above the fold): cargar con alta prioridad -->
<img
  src="hero.jpg"
  alt="Hero"
  loading="eager"
  fetchpriority="high"
  width="1200"
  height="600"
/>

<!-- Imágenes de contenido (below the fold): carga diferida -->
<img
  src="articulo.jpg"
  alt="Artículo"
  loading="lazy"
  fetchpriority="low"
  width="800"
  height="400"
/>

<!-- Siempre incluir width y height para evitar Layout Shift (CLS) -->
```

### Scripts: estrategias de carga

```html
<!-- DEFER: descarga en paralelo, ejecuta en orden después del HTML parseado -->
<!-- ✅ Recomendado para la mayoría de scripts -->
<script src="app.js" defer></script>
<script src="ui-components.js" defer></script>
<!-- Se ejecutan en orden: app.js ANTES que ui-components.js -->

<!-- ASYNC: descarga en paralelo, ejecuta inmediatamente al terminar -->
<!-- ✅ Para scripts independientes (analytics, tracking) -->
<script src="analytics.js" async></script>

<!-- MODULE: defer por defecto, soporte de import/export -->
<script type="module" src="main.js"></script>

<!-- Inline + defer para scripts pequeños críticos -->
<script>
  // Este script inline siempre bloquea (no puede tener defer)
  // Solo úsalo para: detección de tema oscuro, feature detection crítico
  const tema = localStorage.getItem('tema') || 'claro';
  document.documentElement.setAttribute('data-tema', tema);
</script>
```

### Comparación de estrategias de scripts

```
Sin atributo:  |---HTML parsing---|STOP|---script descarga + ejecuta---|CONTINÚA|
defer:         |---HTML parsing + script descarga (paralelo)----------|EJECUTA |
async:         |---HTML parsing---|    |---script descarga---|EJECUTA, CONTINÚA|
module:        = defer (pero con scope de módulo)
```

### `decoding` en imágenes

```html
<!-- sync: bloquea el renderizado hasta decodificar (raramente útil) -->
<img src="critica.jpg" alt="" decoding="sync" />

<!-- async: decodifica en hilo separado (recomendado para imágenes grandes) -->
<img src="grande.jpg" alt="" decoding="async" loading="lazy" />

<!-- auto: el navegador decide (valor por defecto) -->
<img src="normal.jpg" alt="" decoding="auto" />
```

---

## 8. Seguridad en HTML

### Content Security Policy (CSP) desde HTML

```html
<!-- CSP mediante meta tag (menos potente que el header HTTP, pero útil) -->
<meta
  http-equiv="Content-Security-Policy"
  content="
    default-src 'self';
    script-src 'self' https://cdn.ejemplo.com;
    style-src 'self' 'unsafe-inline' https://fonts.googleapis.com;
    font-src 'self' https://fonts.gstatic.com;
    img-src 'self' data: https:;
    connect-src 'self' https://api.misitioweb.com;
    frame-ancestors 'none';
  "
/>
```

### Referrer Policy

Controla qué información de URL se envía en el encabezado `Referer`:

```html
<!-- Para toda la página -->
<meta name="referrer" content="strict-origin-when-cross-origin" />

<!-- Para un enlace específico -->
<a href="https://externo.com" referrerpolicy="no-referrer">Enlace externo</a>

<!-- Valores comunes: -->
<!-- no-referrer: no envía referrer nunca -->
<!-- no-referrer-when-downgrade: no envía de HTTPS a HTTP -->
<!-- strict-origin-when-cross-origin: solo origen en cross-origin -->
<!-- unsafe-url: envía URL completa siempre (inseguro) -->
```

### Formularios seguros

```html
<form
  action="https://misitioweb.com/procesar"
  method="POST"
  autocomplete="off"
  novalidate
>
  <!-- CSRF token (generado por el servidor) -->
  <input type="hidden" name="csrf_token" value="TOKEN_GENERADO_POR_SERVIDOR" />

  <!-- Campos sensibles: desactivar autocompletado del navegador -->
  <input
    type="text"
    name="tarjeta"
    autocomplete="cc-number"
    inputmode="numeric"
    pattern="[0-9\s]{13,19}"
    maxlength="19"
  />

  <!-- Evitar que el navegador guarde contraseñas en campos específicos -->
  <input type="password" name="pin" autocomplete="new-password" />
</form>
```

### `rel` en enlaces externos

```html
<!-- ✅ Siempre usar en target="_blank" -->
<a href="https://externo.com" target="_blank" rel="noopener noreferrer">
  Sitio externo
</a>
<!-- noopener: evita que la página destino acceda a window.opener -->
<!-- noreferrer: no envía referrer + implica noopener -->

<!-- Para links patrocinados o de pago -->
<a href="https://patrocinador.com" rel="sponsored">Patrocinador</a>

<!-- Para contenido generado por usuarios (comentarios, foros) -->
<a href="https://enlace-usuario.com" rel="ugc nofollow">Enlace de usuario</a>

<!-- Para no pasar "link juice" de SEO -->
<a href="https://noindexar.com" rel="nofollow">Sin seguimiento SEO</a>
```

### Sandboxing de contenido externo

```html
<!-- iframe con máximo sandboxing -->
<iframe
  src="https://widget-externo.com"
  sandbox="allow-scripts allow-same-origin"
  allow="camera 'none'; microphone 'none'; geolocation 'none'"
  referrerpolicy="no-referrer"
  loading="lazy"
  title="Widget externo"
></iframe>

<!-- allow: controla permisos de APIs del navegador -->
<!-- Valores: camera, microphone, geolocation, payment, fullscreen, etc. -->
```

---

## 9. Internacionalización (i18n)

### Atributos de idioma

```html
<!-- Idioma de toda la página -->
<html lang="es-CO">  <!-- Español de Colombia -->
<html lang="es">     <!-- Español genérico -->
<html lang="en-US">  <!-- Inglés americano -->
<html lang="pt-BR">  <!-- Portugués brasileño -->

<!-- Fragmentos en otro idioma -->
<p>
  El término en inglés es
  <span lang="en"><em>Accessibility</em></span>,
  que en español significa accesibilidad.
</p>

<!-- Dirección de texto para idiomas RTL (árabe, hebreo) -->
<html lang="ar" dir="rtl">
```

### Caracteres y codificación

```html
<head>
  <!-- UTF-8 soporta todos los idiomas del mundo -->
  <meta charset="UTF-8" />
</head>
<body>
  <!-- Texto en múltiples idiomas sin problemas -->
  <p>Español: ñ, á, é, í, ó, ú, ü, ¡, ¿</p>
  <p>Francés: é, è, ê, ç, à, î</p>
  <p>Árabe: مرحبا بالعالم</p>
  <p>Chino: 你好世界</p>
  <p>Japonés: こんにちは世界</p>
  <p>Emoji: 🌍 🌎 🌏</p>
</body>
```

### `translate` attribute

```html
<!-- Indicar al navegador/herramientas qué NO traducir -->
<p>
  Bienvenido a
  <span translate="no">CodeFlow</span>
  — tu herramienta de gestión de proyectos.
</p>

<!-- Código de programación: no traducir -->
<code translate="no">console.log('Hello World')</code>

<!-- Nombres propios -->
<span translate="no">Ana García</span>
```

### Números, fechas y monedas

```html
<!-- Fechas legibles por máquinas con formato local visible -->
<time datetime="2024-03-15">15 de marzo de 2024</time>
<time datetime="2024-03-15T14:30:00-05:00">15 de marzo, 2:30 PM (Bogotá)</time>

<!-- Para números y monedas, usar JS Intl API con data attributes -->
<span data-valor="459900" data-moneda="COP">
  $459.900
</span>
```

```javascript
// Formatear números según locale
const formatter = new Intl.NumberFormat('es-CO', {
  style: 'currency',
  currency: 'COP',
  minimumFractionDigits: 0
});

document.querySelectorAll('[data-valor][data-moneda]').forEach(el => {
  const valor = Number(el.dataset.valor);
  el.textContent = formatter.format(valor); // "$459.900"
});
```

---

## 10. HTML y CSS: puntos de integración clave

### Pseudo-clases que leen el estado del HTML

```css
/* Estado de formularios */
input:required     { border-left: 3px solid #ef4444; }
input:optional     { border-left: 3px solid #94a3b8; }
input:valid        { border-color: #22c55e; }
input:invalid      { border-color: #ef4444; }
input:placeholder-shown { background: #f8fafc; }
input:focus-visible { outline: 3px solid #2563EB; }

/* Estado de elementos interactivos */
details[open] > summary   { font-weight: bold; }
dialog[open]              { display: flex; }
[disabled]                { opacity: 0.5; cursor: not-allowed; }
[hidden]                  { display: none !important; }
[aria-expanded="true"]    { background: #EFF6FF; }
[aria-current="page"]     { font-weight: bold; color: #2563EB; }

/* Data attributes */
[data-tema="oscuro"]      { background: #0f172a; color: #f8fafc; }
[data-estado="activo"]    { border: 2px solid #22c55e; }

/* :has() — selector de padre (CSS moderno) */
/* Estilizar form si contiene un input inválido */
form:has(input:invalid) .boton-enviar {
  opacity: 0.5;
  pointer-events: none;
}

/* :is() y :where() — simplificar selectores */
:is(h1, h2, h3, h4) { line-height: 1.2; }
:where(article, section) > p { max-width: 65ch; }
```

### Variables CSS definidas desde HTML

```html
<!-- Pasar valores del HTML a CSS via custom properties -->
<div
  class="progreso-circular"
  style="--porcentaje: 75; --color: #2563EB;"
>
  75%
</div>

<div
  class="avatar"
  style="--size: 80px; --bg: url('ana.jpg');"
></div>
```

```css
.progreso-circular {
  background: conic-gradient(
    var(--color) calc(var(--porcentaje) * 1%),
    #e2e8f0 0
  );
}

.avatar {
  width: var(--size, 40px);
  height: var(--size, 40px);
  background-image: var(--bg);
  background-size: cover;
  border-radius: 50%;
}
```

---

## 11. HTML y JavaScript: el DOM en profundidad

### Inserción eficiente de HTML

```javascript
// ❌ Lento: reflow por cada inserción
items.forEach(item => {
  container.innerHTML += `<li>${item}</li>`;
});

// ✅ Rápido: DocumentFragment — no toca el DOM hasta el final
const fragment = document.createDocumentFragment();
items.forEach(item => {
  const li = document.createElement('li');
  li.textContent = item;
  fragment.appendChild(li);
});
container.appendChild(fragment); // Un solo reflow

// ✅ Alternativa: insertAdjacentHTML (no reparsea el contenedor)
container.insertAdjacentHTML('beforeend', `<li>${nuevoItem}</li>`);

// Posiciones de insertAdjacentHTML:
// 'beforebegin' — antes del elemento
// 'afterbegin'  — primer hijo
// 'beforeend'   — último hijo
// 'afterend'    — después del elemento
```

### `innerHTML` vs `textContent` vs `innerText`

```javascript
const el = document.querySelector('p');

// innerHTML: lee/escribe HTML — riesgo de XSS si datos son de usuarios
el.innerHTML = '<strong>Texto</strong>'; // ✅ si el contenido es tuyo
el.innerHTML = usuarioInput;            // ❌ riesgo XSS

// textContent: más rápido, solo texto, no parsea HTML (más seguro)
el.textContent = usuarioInput;          // ✅ seguro para datos de usuarios

// innerText: como textContent pero respeta visibilidad CSS (más lento)
// Úsalo cuando necesites el texto "como se ve"
const textoVisible = el.innerText;
```

### Observar cambios en el DOM: MutationObserver

```javascript
// Observar cambios estructurales en un elemento
const observer = new MutationObserver((mutations) => {
  mutations.forEach(mutation => {
    if (mutation.type === 'childList') {
      console.log('Hijos añadidos:', mutation.addedNodes);
      console.log('Hijos eliminados:', mutation.removedNodes);
    }
    if (mutation.type === 'attributes') {
      console.log(`Atributo "${mutation.attributeName}" cambió`);
    }
  });
});

observer.observe(document.getElementById('lista'), {
  childList: true,   // observar añadir/eliminar hijos
  attributes: true,  // observar cambios de atributos
  subtree: true,     // incluir descendientes
  attributeFilter: ['data-estado', 'class'] // solo estos atributos
});

// Detener cuando ya no sea necesario
observer.disconnect();
```

### ResizeObserver: responder a cambios de tamaño

```javascript
// Responder cuando un elemento cambia de tamaño
const resizeObserver = new ResizeObserver(entries => {
  entries.forEach(entry => {
    const { width, height } = entry.contentRect;
    const el = entry.target;

    // Cambiar comportamiento según tamaño del componente (container queries en JS)
    if (width < 400) {
      el.classList.add('compacto');
    } else {
      el.classList.remove('compacto');
    }
  });
});

resizeObserver.observe(document.getElementById('widget'));
```

---

## 12. Patrones arquitectónicos de HTML

### BEM naming convention para `class`

BEM (Block, Element, Modifier) da estructura predecible a los nombres de clase:

```html
<!-- Block: componente independiente -->
<nav class="nav-principal">

  <!-- Element: parte del bloque, separado con __ -->
  <ul class="nav-principal__lista">
    <li class="nav-principal__item">

      <!-- Modifier: variación del bloque/elemento, separado con -- -->
      <a class="nav-principal__enlace nav-principal__enlace--activo"
         href="/"
         aria-current="page">
        Inicio
      </a>
    </li>
    <li class="nav-principal__item">
      <a class="nav-principal__enlace" href="/servicios">Servicios</a>
    </li>
  </ul>

  <!-- Modifier en el bloque -->
  <button class="nav-principal__boton nav-principal__boton--mobile"
          aria-label="Abrir menú">
    ☰
  </button>
</nav>

<!-- Otro bloque -->
<article class="tarjeta">
  <img class="tarjeta__imagen" src="..." alt="..." />
  <div class="tarjeta__cuerpo">
    <h2 class="tarjeta__titulo">Título</h2>
    <p class="tarjeta__descripcion">Descripción...</p>
  </div>
  <footer class="tarjeta__footer">
    <button class="tarjeta__boton tarjeta__boton--primario">Ver más</button>
    <button class="tarjeta__boton tarjeta__boton--secundario">Guardar</button>
  </footer>
</article>
```

### HTML semántico para estados de aplicación

```html
<!-- Estados visibles mediante atributos nativos y ARIA -->

<!-- Carga -->
<div aria-busy="true" aria-label="Cargando resultados...">
  <p>Cargando...</p>
</div>

<!-- Error -->
<section aria-live="assertive" role="alert">
  <p>Error al cargar los datos. Intenta de nuevo.</p>
</section>

<!-- Vacío -->
<section aria-label="Lista de tareas">
  <!-- Cuando no hay items -->
  <p role="status">No hay tareas pendientes. ¡Excelente trabajo!</p>
</section>

<!-- Formulario con errores de validación -->
<form novalidate>
  <div class="campo" data-estado="error">
    <label for="email">Correo electrónico</label>
    <input
      type="email"
      id="email"
      aria-invalid="true"
      aria-describedby="email-error"
    />
    <span id="email-error" role="alert">
      Ingresa un correo electrónico válido.
    </span>
  </div>
</form>
```

### Patrones de navegación

```html
<!-- Tabs accesibles -->
<div class="tabs">
  <div role="tablist" aria-label="Secciones del producto">
    <button
      role="tab"
      id="tab-descripcion"
      aria-controls="panel-descripcion"
      aria-selected="true"
    >
      Descripción
    </button>
    <button
      role="tab"
      id="tab-especificaciones"
      aria-controls="panel-especificaciones"
      aria-selected="false"
      tabindex="-1"
    >
      Especificaciones
    </button>
    <button
      role="tab"
      id="tab-resenas"
      aria-controls="panel-resenas"
      aria-selected="false"
      tabindex="-1"
    >
      Reseñas
    </button>
  </div>

  <div
    role="tabpanel"
    id="panel-descripcion"
    aria-labelledby="tab-descripcion"
  >
    <p>Descripción del producto...</p>
  </div>

  <div
    role="tabpanel"
    id="panel-especificaciones"
    aria-labelledby="tab-especificaciones"
    hidden
  >
    <p>Especificaciones técnicas...</p>
  </div>

  <div
    role="tabpanel"
    id="panel-resenas"
    aria-labelledby="tab-resenas"
    hidden
  >
    <p>Reseñas de usuarios...</p>
  </div>
</div>
```

---

## 13. HTML en el ecosistema moderno

### HTML en React / JSX

JSX se compila a HTML pero tiene diferencias importantes:

```jsx
// Diferencias entre HTML y JSX

// HTML                          // JSX
// class="btn"                  className="btn"
// for="input"                  htmlFor="input"
// onclick="fn()"               onClick={fn}
// tabindex="0"                 tabIndex={0}
// style="color:red"            style={{ color: 'red' }}
// <input>                      <input /> (siempre cerrar)
// <!-- comentario -->          {/* comentario */}

// En JSX los data-* y aria-* se escriben igual que en HTML
const Componente = () => (
  <button
    data-action="submit"
    aria-label="Enviar formulario"
    aria-disabled={isLoading}
    onClick={handleClick}
  >
    {isLoading ? 'Enviando...' : 'Enviar'}
  </button>
);
```

### HTML y el `<head>` dinámico

Patrones para manejar metadatos dinámicamente:

```html
<!-- Base URL para todos los enlaces relativos de la página -->
<base href="https://misitioweb.com/" />
<!-- Ahora href="pagina.html" apunta a "https://misitioweb.com/pagina.html" -->

<!-- Refrescar la página automáticamente -->
<meta http-equiv="refresh" content="30" />

<!-- Redirigir a otra URL después de N segundos -->
<meta http-equiv="refresh" content="5; url=https://nueva-url.com" />

<!-- Forzar modo de compatibilidad IE (legacy) -->
<meta http-equiv="X-UA-Compatible" content="IE=edge" />
```

### Atributos de formulario para autocompletado inteligente

Usar los valores correctos de `autocomplete` activa el autocompletado del navegador y los gestores de contraseñas:

```html
<form autocomplete="on">
  <!-- Datos personales -->
  <input autocomplete="name"           /> <!-- Nombre completo -->
  <input autocomplete="given-name"     /> <!-- Nombre -->
  <input autocomplete="family-name"    /> <!-- Apellido -->
  <input autocomplete="email"          /> <!-- Correo -->
  <input autocomplete="tel"            /> <!-- Teléfono -->
  <input autocomplete="bday"           /> <!-- Fecha de nacimiento -->

  <!-- Dirección -->
  <input autocomplete="street-address" /> <!-- Calle -->
  <input autocomplete="address-line1"  />
  <input autocomplete="address-line2"  />
  <input autocomplete="address-level2" /> <!-- Ciudad -->
  <input autocomplete="address-level1" /> <!-- Departamento/Estado -->
  <input autocomplete="postal-code"    /> <!-- Código postal -->
  <input autocomplete="country"        /> <!-- País -->

  <!-- Tarjeta de crédito -->
  <input autocomplete="cc-name"        /> <!-- Nombre en tarjeta -->
  <input autocomplete="cc-number"      /> <!-- Número -->
  <input autocomplete="cc-exp"         /> <!-- Vencimiento -->
  <input autocomplete="cc-csc"         /> <!-- CVV -->

  <!-- Autenticación -->
  <input autocomplete="username"       />
  <input autocomplete="current-password" type="password" />
  <input autocomplete="new-password"     type="password" />
  <input autocomplete="one-time-code"    /> <!-- OTP -->
</form>
```

---

## 14. Proyecto final: Sistema de componentes HTML puro

Un sistema de componentes reutilizables implementado con Web Components y `<template>`:

[Ir al proyecto practico](./master.html)

---

## 15. Checklist de nivel avanzado

**Datos estructurados**
- [ ] JSON-LD implementado para el tipo de página (Article, Product, Organization, FAQ…)
- [ ] Validado en [search.google.com/test/rich-results](https://search.google.com/test/rich-results)

**Rendimiento**
- [ ] Imágenes hero tienen `fetchpriority="high"` y `loading="eager"`
- [ ] Imágenes below-the-fold tienen `loading="lazy"` y `decoding="async"`
- [ ] Se usa `<picture>` con formatos modernos (WebP/AVIF) + fallback
- [ ] Fuentes críticas tienen `<link rel="preload">`
- [ ] Scripts usan `defer` o `async` según corresponda
- [ ] `width` y `height` definidos en todas las imágenes (evitar CLS)

**Seguridad**
- [ ] Links `target="_blank"` tienen `rel="noopener noreferrer"`
- [ ] Datos de usuario se insertan con `textContent`, no `innerHTML`
- [ ] iframes externos tienen `sandbox` configurado
- [ ] CSP definida (idealmente en header HTTP, como alternativa en meta tag)
- [ ] Formularios tienen token CSRF si procesan datos sensibles

**Accesibilidad avanzada**
- [ ] Tabs, modales y menús desplegables tienen roles ARIA correctos
- [ ] Mensajes de error en formularios usan `role="alert"` o `aria-live`
- [ ] El foco se maneja correctamente en componentes interactivos (modales, drawers)
- [ ] Se probó con un lector de pantalla (NVDA, VoiceOver, JAWS)

**Internacionalización**
- [ ] `lang` correcto en `<html>` y en fragmentos de otro idioma
- [ ] `translate="no"` en nombres propios y código
- [ ] Fechas usan `<time datetime="">` con formato ISO 8601

**Web Components (si aplica)**
- [ ] Custom Elements tienen nombres con guión
- [ ] `disconnectedCallback` limpia listeners y observers
- [ ] Shadow DOM usa `mode: 'open'` salvo razón específica para `closed`

---

## Cierre de la serie

Esta serie de tres archivos cubre HTML de forma exhaustiva:

| Archivo | Nivel | Temas |
|---|---|---|
| `Basic.md` | Principiante | Estructura, etiquetas básicas, formularios simples, tablas |
| `Mid.md` | Intermedio | Semántica, accesibilidad, SEO, multimedia, rutas, metadatos |
| `Master.md` | Avanzado | Data attributes, Schema.org, JSON-LD, Web Components, rendimiento, seguridad, i18n |

> **El siguiente paso natural** es profundizar en CSS (para darle vida visual a todo este HTML) y JavaScript (para añadir interactividad). El HTML sólido que construiste aquí es la base inamovible sobre la que todo lo demás se sostiene.