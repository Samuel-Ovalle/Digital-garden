<link rel="stylesheet" href="../global-style.css">

<header id="titleModule">01 · HTML</header>

> **Serie:** Digital Garden de HTML
> <br>**Modulo:** 01-Fundamentos
> <br>**Objetivo:** Comprender la estructura, semántica básica y controles nativos de HTML para construir documentos web sólidos y accesibles.
> <br>**Autor:** Samuel Felipe Ovalle Rodriguez 

---

**Tabla de Contenido**

- [1. ¿Qué es HTML?](#1-qué-es-html)
  - [1.1 ¿Qué hace HTML?](#11-qué-hace-html)
  - [1.2 El navegador como intérprete](#12-el-navegador-como-intérprete)
- [2. Conceptos Iniciales](#2-conceptos-iniciales)
  - [2.1. El navegador: de bytes a pantalla](#21-el-navegador-de-bytes-a-pantalla)
  - [2.2. El DOM: Document Object Model](#22-el-dom-document-object-model)
    - [2.2.1. ¿Qué representa el DOM?](#221-qué-representa-el-dom)
  - [2.3. Elementos en bloque vs elementos inline y anidamiento](#23-elementos-en-bloque-vs-elementos-inline-y-anidamiento)
    - [2.3.1. Elementos en bloque](#231-elementos-en-bloque)
    - [2.3.2. Elementos en linea](#232-elementos-en-linea)
  - [2.4. El flujo normal del documento](#24-el-flujo-normal-del-documento)
  - [2.5. Navegación](#25-navegación)
    - [2.5.1. Alcance de la navegación](#251-alcance-de-la-navegación)
      - [2.5.1.1. Navegación local o intra-documento](#2511-navegación-local-o-intra-documento)
      - [2.5.1.2. Navegación interna o intra-sitio](#2512-navegación-interna-o-intra-sitio)
      - [2.5.1.3. Navegación externa o inter-sitio](#2513-navegación-externa-o-inter-sitio)
    - [2.5.2. Navegación jerárquica y navegación en malla](#252-navegación-jerárquica-y-navegación-en-malla)
      - [2.5.2.1. Estructura jerárquica](#2521-estructura-jerárquica)
      - [2.5.2.2. Estructura en malla](#2522-estructura-en-malla)
    - [2.5.3. Resolución de direcciones: ¿cómo sabe el navegador a dónde ir?](#253-resolución-de-direcciones-cómo-sabe-el-navegador-a-dónde-ir)
      - [2.5.3.1. Rutas absolutas y relativas](#2531-rutas-absolutas-y-relativas)
      - [2.5.3.2. Base URL y contexto de resolución](#2532-base-url-y-contexto-de-resolución)
      - [2.5.3.3. Fragmentos e identificadores](#2533-fragmentos-e-identificadores)
      - [2.5.3.4. Query string y segmento de ruta](#2534-query-string-y-segmento-de-ruta)
    - [2.5.4. Contexto de navegación: ¿dónde ocurre el cambio?](#254-contexto-de-navegación-dónde-ocurre-el-cambio)
      - [2.5.4.1. Mismo contexto y nuevo contexto](#2541-mismo-contexto-y-nuevo-contexto)
      - [2.5.4.2. Historial de navegación](#2542-historial-de-navegación)
      - [2.5.4.4. Relación entre documentos: el concepto de opener](#2544-relación-entre-documentos-el-concepto-de-opener)
    - [2.5.5. Navegación y rendimiento](#255-navegación-y-rendimiento)
      - [2.5.5.1. ¿Qué puede perderse durante una navegación?](#2551-qué-puede-perderse-durante-una-navegación)
      - [2.5.5.2. Anticipación de navegación](#2552-anticipación-de-navegación)
      - [2.5.5.3. Navegación multipágina y aplicaciones de página única](#2553-navegación-multipágina-y-aplicaciones-de-página-única)
    - [2.5.6. Navegación como estructura de información](#256-navegación-como-estructura-de-información)
      - [2.5.6.1. Enlaces permanentes (permalinks)](#2561-enlaces-permanentes-permalinks)
      - [2.5.6.2. Breadcrumbs como representación de jerarquía](#2562-breadcrumbs-como-representación-de-jerarquía)
      - [2.5.6.3. Paginación](#2563-paginación)
        - [2.5.6.3.1. Paginación frente a scroll infinito](#25631-paginación-frente-a-scroll-infinito)
      - [2.5.6.4. Deep linking](#2564-deep-linking)
        - [2.5.6.4.1. ¿Por qué importa el deep linking?](#25641-por-qué-importa-el-deep-linking)
- [3. Anatomía de las Etiquetas HTML](#3-anatomía-de-las-etiquetas-html)
  - [3.1. Etiquetas contenedoras](#31-etiquetas-contenedoras)
  - [3.2. Etiquetas vacías (Void Elements)](#32-etiquetas-vacías-void-elements)
  - [3.3. Estructura básica de una etiqueta](#33-estructura-básica-de-una-etiqueta)
    - [3.3.1. Los atributos y sus tipos](#331-los-atributos-y-sus-tipos)
      - [3.3.1.1. Atributos con valor](#3311-atributos-con-valor)
      - [3.3.1.2. Atributos booleanos](#3312-atributos-booleanos)
      - [3.3.1.3. Atributos Globales](#3313-atributos-globales)
    - [3.3.2. Atributo `data-*`](#332-atributo-data-)
  - [3.4. Atributos y el DOM](#34-atributos-y-el-dom)
- [4. Anatomía del archivo](#4-anatomía-del-archivo)
  - [4.1. Estructura de un documento HTML](#41-estructura-de-un-documento-html)
  - [4.2. Metadatos y configuración del archivo](#42-metadatos-y-configuración-del-archivo)
    - [4.2.1. ¿Que es `<head>`?](#421-que-es-head)
      - [4.2.1.1. BLOQUE 1: CONFIGURACIÓN ESENCIAL](#4211-bloque-1-configuración-esencial)
      - [4.2.1.2. BLOQUE 2: IDENTIDAD Y SEO](#4212-bloque-2-identidad-y-seo)
      - [4.2.1.3. BLOQUE 3: OPEN GRAPH (Facebook, LinkedIn, WhatsApp, Slack, etc.)](#4213-bloque-3-open-graph-facebook-linkedin-whatsapp-slack-etc)
      - [4.2.1.4. BLOQUE 4: TWITTER CARDS](#4214-bloque-4-twitter-cards)
      - [4.2.1.5. BLOQUE 5: ÍCONOS Y RECURSOS](#4215-bloque-5-íconos-y-recursos)
    - [4.2.2. Herramientas para verificar el head en producción](#422-herramientas-para-verificar-el-head-en-producción)

---

# 1. ¿Qué es HTML?

**HTML (HyperText Markup Language):** Es el **lenguaje de marcado estándar** para crear páginas web; **No es un lenguaje de programación** no tiene lógica, variables ni condiciones. Su función es **describir la estructura y el contenido** de una página.

## 1.1 ¿Qué hace HTML?

- **Define** que parte es un título, un párrafo, una imagen, un enlace.
- Le dice al navegador **cómo organizar** el contenido.
- Es la base sobre la que se aplican estilos (CSS) y comportamiento (JavaScript).

## 1.2 El navegador como intérprete

Cuando abres una página web, el navegador (Chrome, Firefox, Safari, etc.) **lee el archivo HTML** y lo convierte en la interfaz visual que ves. A este proceso se le llama **renderizado**.

```
Archivo .html  →  Navegador lo interpreta  →  Página visual (Render)
```

---

# 2. Conceptos Iniciales

Este punto cubre los fundamentos conceptuales que todo desarrollador debe tener claros antes de escribir HTML serio: cómo el navegador procesa un documento, qué es el DOM, la diferencia entre elementos en bloque e inline, y cómo funciona el flujo normal del documento.

## 2.1. El navegador: de bytes a pantalla

Cuando escribes HTML, lo que realmente estás haciendo es darle instrucciones a un motor de renderizado. Entender ese proceso cambia cómo escribes código.

```text
[HTML Crudo] → [Parsing] → [DOM] ──┐
                                   ├─→ [Render Tree] → [Layout] → [Paint]
[CSS] → [CSSOM] ───────────────────┘
```

---

## 2.2. El DOM: Document Object Model

El DOM es la **representación estructurada del documento HTML**; Es un modelo de objetos que el navegador genera en memoria a partir del código HTML recibido. Su función es transformar un documento de texto en una estructura jerárquica que pueda ser interpretada, manipulada y actualizada dinámicamente por el navegador y por JavaScript.

### 2.2.1. ¿Qué representa el DOM?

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
            └── "..."
```

---

## 2.3. Elementos en bloque vs elementos inline y anidamiento

Esta es la distinción más fundamental del flujo normal del documento.

### 2.3.1. Elementos en bloque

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

### 2.3.2. Elementos en linea

- Solo ocupan el espacio de su contenido
- Fluyen dentro del texto, no rompen la línea
- Solo deben contener contenido inline
- Formatean partes del contenido

```text
┌────────────┐┌────────────┐┌────────────┐┌────────────┐
│ Elemento 1 ││ Elemento 2 ││ Elemento 3 ││ Elemento 4 │
└────────────┘└────────────┘└────────────┘└────────────┘
```

---

## 2.4. El flujo normal del documento

El flujo normal es el **comportamiento por defecto**: los elementos se apilan **verticalmente si son bloqu**e, o fluyen **horizontalmente si son inline**, de arriba a abajo, de izquierda a derecha (en idiomas LTR).
<br>El flujo normal es el estado base. **CSS puede editarlo** (float, position: absolute, flexbox, grid), pero siempre parte de ahí.

> [!IMPORTANT] Regalas de anidamiento
> - ❌ Incorrecto: bloque dentro de inline
> - ❌ Incorrecto: p dentro de p
> - ✅ Correcto: inline dentro de bloque
> - ✅ Correcto: bloque dentro de bloque

---

## 2.5. Navegación

La navegación es uno de los mecanismos fundamentales de la Web. Los enlaces establecen una **relación** entre **documentos**, **recursos** y **estados de una aplicación**.

> [!TIP] Concepto de navegación web
> Navegar en la Web significa **establecer una relación entre recursos** mediante direcciones que el navegador resuelve dentro de determinados contextos, manteniendo un historial y una estructura de información que el usuario puede comprender y reutilizar.

Cuando un **usuario activa un enlace**, el navegador debe resolver varias cuestiones:

1. ¿A qué recurso apunta?
2. ¿El recurso pertenece al mismo documento, al mismo sitio o a otro dominio?
3. ¿Debe reemplazarse el documento actual o abrirse otro contexto?
4. ¿Qué ocurrirá con el historial de navegación?
5. ¿La nueva dirección representa otro recurso o una variación del actual?
6. ¿La navegación corresponde con la estructura de información que el usuario está recorriendo?

Comprender estas relaciones permite utilizar correctamente los mecanismos de navegación de HTML y diseñar estructuras que sean previsibles tanto para el usuario como para el navegador.

La navegación web puede entenderse como la **interacción** de **cinco dimensiones**:

```text
                     NAVEGACIÓN WEB
                           │
       ┌───────────────────┼───────────────────┐
       │                   │                   │
     Alcance           Resolución          Contexto
       │                   │                   │
       ▼                   ▼                   ▼
    Documento          URL relativa         Pestaña
     Sitio             URL absoluta         Ventana
    Externo             Fragmento            iframe
                         Query
       │                   │                   │
       └───────────────────┼───────────────────┘
                           │
                      Historial y
                      rendimiento
                           │
                           ▼
                    Arquitectura de
                      información
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
          Permalinks   Breadcrumbs   Deep links
                           │
                           ▼
                      Paginación
```

### 2.5.1. Alcance de la navegación

No toda navegación tiene el mismo alcance.

Un usuario puede **desplazarse** dentro del **documento actual**, acceder a **otra página** del mismo sitio o **abandonar** completamente el dominio.

Distinguir estos casos permite comprender mejor qué representa cada enlace y qué expectativas genera.

#### 2.5.1.1. Navegación local o intra-documento

La navegación local ocurre cuando el usuario se desplaza dentro del mismo documento. Ejemplo:

```html
<a href="#contacto">Ir al contacto</a>

<section id="contacto">
  <h2>Contacto</h2>
</section>
```

En este caso **no** se **solicita otro documento al servidor**.

El navegador utiliza un **identificador** del documento para localizar una **posición** concreta y desplazar el **viewport** hasta ella.

Esto permite implementar patrones como:

- índices de contenido.
- enlaces "volver arriba".
- navegación entre secciones.
- referencias internas.
- saltos hacia mensajes de error.

#### 2.5.1.2. Navegación interna o intra-sitio

La navegación interna ocurre cuando el **usuario pasa** de un **documento o recurso a otro** dentro del **mismo sitio** o dominio.

```html
<a href="/productos">Productos</a>
<a href="/contacto">Contacto</a>
```

El navegador debe resolver la **nueva URL**, solicitar el recurso correspondiente y actualizar el contexto de navegación.

Esta es la forma tradicional de construir **sitios multipágina**:

```text
/
├── productos
├── servicios
├── blog
└── contacto
```

Cada dirección representa un recurso identificable dentro de la estructura del sitio.

#### 2.5.1.3. Navegación externa o inter-sitio

La navegación externa ocurre cuando el **destino pertenece a otro dominio**.

```html
<a href="https://developer.mozilla.org/">
  Documentación de referencia
</a>
```

La **diferencia** ademas de ser **técnica**, también es de **confianza** y **expectativa**.

El usuario está abandonando el contexto del sitio actual para acceder a otro recurso administrado por una entidad diferente.

Por ello, la interfaz debe **comunicar** adecuadamente cuando un enlace **conduce fuera del sitio**, especialmente cuando el destino implica:

- otro servicio.
- otro proveedor.
- un sistema externo.
- una plataforma de autenticación.
- una aplicación de terceros.

La navegación externa no es necesariamente algo negativo. Lo importante es que el usuario pueda anticipar el cambio de contexto.

---

### 2.5.2. Navegación jerárquica y navegación en malla

La **arquitectura de información** de un sitio puede organizarse de diferentes maneras.

#### 2.5.2.1. Estructura jerárquica

Una estructura jerárquica organiza el contenido mediante **relaciones de padre e hijo**.

```text
Inicio
│
├── Productos
│   ├── Electrónica
│   └── Ropa
│
└── Blog
    ├── HTML
    └── CSS
```

En este contexto tienen sentido elementos como las **breadcrumbs** (migas de pan), porque existe un camino relativamente claro desde el recurso actual hacia sus niveles superiores.

> [!NOTE] breadcrumbs
> Elemento de navegación secundaria en una página web que muestra la ruta exacta y la jerarquía de la sección en la que te encuentras ubicado

#### 2.5.2.2. Estructura en malla

Una estructura en malla establece **múltiples relaciones cruzadas**.

```text
HTML ───── CSS
 │  ╲     ╱ │
 │   JavaScript
 │      │
 └── Accesibilidad
```

Un artículo puede **enlazar directamente** a numerosos **conceptos relacionados** sin que exista necesariamente un único camino jerárquico.

Este modelo es frecuente en:

- wikis
- documentación técnica
- bases de conocimiento
- sistemas de referencias cruzadas.

En una estructura de este tipo, una **breadcrumb tradicional** puede representar de **forma incorrecta** la relación entre los contenidos.

---

### 2.5.3. Resolución de direcciones: ¿cómo sabe el navegador a dónde ir?

Una **URL** no es simplemente un texto que se introduce en el atributo href.

Cuando el navegador encuentra una **dirección**, debe **determinar** qué **recurso representa**.

Para ello utiliza el **contexto actual**, la **base del documento** y las **reglas de resolución** de URLs.

#### 2.5.3.1. Rutas absolutas y relativas

La **diferencia** fundamental entre una **ruta absoluta** y una **relativa** es su dependencia del **contexto**.

Una dirección **absoluta** contiene suficiente información para identificar el recurso independientemente del documento desde el que se utilice.

```text
https://ejemplo.com/productos/index.html
```

Una dirección **relativa** depende de la **ubicación** del documento actual, por lo que la ruta relativa necesita conocer: **"¿Desde qué documento estoy resolviendo esta dirección?"**

```text
../productos/index.html
```

Las rutas **relativas** son **sensibles** a la estructura de carpetas y al **contexto del documento**; Esto tiene consecuencias prácticas durante:

- migraciones;
- reorganización de directorios;
- reutilización de componentes;
- despliegues en diferentes entornos;
- generación de contenido.

>[!CAUTION] Error común
> Una **ruta relativa** puede funcionar perfectamente en una ubicación y dejar de funcionar cuando el documento cambia de posición.

#### 2.5.3.2. Base URL y contexto de resolución

Para resolver una **URL relativa**, el navegador necesita una **referencia**: El navegador utiliza la ubicación del documento actual para determinar el recurso de destino.; De forma simplificada:

```text
Documento actual + Ruta relativa = URL resultante
```

Por ejemplo, si el documento se encuentra en:

`https://ejemplo.com/blog/articulo.html`

y contiene:

```html
<a href="../contacto.html">Contacto</a>
```

Existe además un mecanismo mediante el cual un documento puede establecer explícitamente una base para resolver sus URLs; Conceptualmente, esto significa que:

Una ruta relativa nunca existe de forma aislada; siempre se **interpreta** dentro de un **contexto** de resolución.

#### 2.5.3.3. Fragmentos e identificadores

Un **fragmento** permite dirigirse a una **posición específica** dentro de un recurso, su función es diferente de la navegación hacia otro documento.

El navegador primero identifica el recurso:

`https://ejemplo.com/documentacion`

y después utiliza el **identificador** para **localizar** una **posición** dentro de él; Por eso:

```html
<a href="#formularios">
```

representa una navegación **intra-documento**.

Mientras que:

```html
<a href="/contacto">
```

representa una **navegación** hacia **otro recurso**.

Esta diferencia es importante porque permite comprender que una URL puede **identificar** tanto:

1. Un recurso.
2. Una posición concreta dentro de ese recurso.

#### 2.5.3.4. Query string y segmento de ruta

Las URLs también pueden utilizar **diferentes** partes para **representar información** adicional.

Por ejemplo:

```text
/productos/42

/productos?id=42
```

Pueden representar conceptualmente la misma información, pero utilizan **modelos diferentes**; El **segmento de ruta** suele utilizarse para **identificar el recurso** dentro de una estructura:

`/productos/42`

Mientras que la **query string** suele representar **parámetros**, **filtros** o **variaciones** de una consulta:

`/productos?categoria=ropa&orden=precio`

> [!TIP] Tip de pregunta útil:
> ¿Estoy **identificando** un **recurso concreto** o estoy **modificando** la forma en que se **consulta ese recurso**?

Esta distinción resulta especialmente importante para:

1. SEO.
2. Caché.
3. Enlaces compartibles.
4. Historial.
5. APIs.
6. Arquitectura de información.

> [!WARNING] Uso optimizado
> **No** existe una **regla universal** que obligue a utilizar una u otra, la decisión **depende del modelo** de recursos de la aplicación.

---

### 2.5.4. Contexto de navegación: ¿dónde ocurre el cambio?

Una navegación no solo **determina** qué **documento se carga**, también determina en qué **contexto** se mostrará ese documento.

#### 2.5.4.1. Mismo contexto y nuevo contexto

La navegación puede **reemplazar** el **documento actual** o **crear** un nuevo **contexto** de navegación, como una **nueva pestaña**.

Desde el punto de vista técnico ambas posibilidades existen; Desde UX, sin embargo, no son equivalentes:

1. **Mismo contexto:**

El usuario **abandona la página** actual y continúa en el destino.

```text
Página A
   ↓
Página B
```

El botón Atrás **permite regresar** a A.

2. **Nuevo contexto:**

El destino se **abre en otro contexto** de navegación.

```text
Pestaña 1: Página A

Pestaña 2: Página B
```

Abrir continuamente nuevas pestañas puede dificultar:

1. el seguimiento de la navegación.
2. la gestión de pestañas.
3. el uso mediante teclado.
4. la comprensión de dónde se encuentra el usuario.

> [!WARNING] Analisis del uso
> La **decisión** de cual navegación utilizar debe considerar la **expectativa del usuario**; Abrir un **nuevo contexto** debe responder a una **necesidad de interacción**, **no** convertirse en el **comportamiento predeterminado** de todos los enlaces.

#### 2.5.4.2. Historial de navegación

El navegador mantiene un **historial de los documentos** y **estados de navegación** visitados; De forma conceptual:

```text
[A] → [B] → [C]
             ↑
           actual
```

Cuando el usuario pulsa **Atrás**, espera **regresar** de C a B, si pulsa **Adelante**, espera **avanzar** a C.

Esta **expectativa** constituye una parte **fundamental** de la **experiencia web**.

Por ello, una aplicación que **modifica constantemente** el **comportamiento del historial** puede producir una **experiencia confusa**; Ejemplos de problemas:

1. Impedir inesperadamente volver a la página anterior.
2. Generar múltiples entradas para una sola acción.
3. Eliminar estados que el usuario esperaba conservar.
4. Interceptar el botón Atrás para impedir la navegación.

La gestión del **historial** debe **respetar el modelo mental** que los usuarios ya han desarrollado durante años de utilizar la Web.

#### 2.5.4.4. Relación entre documentos: el concepto de opener

Cuando un documento abre otro contexto, puede existir una relación entre ambos; Conceptualmente:

```text
Documento A
     │
     │ abre
     ▼
Documento B
     │
     └── puede existir una relación con A
```

Esta relación puede tener **implicaciones de seguridad**.

Un **documento abierto** desde otro **puede**, dependiendo del mecanismo utilizado y de las políticas del navegador, **conservar una referencia** hacia el contexto que lo abrió;

Esto es relevante porque **un sitio externo no debería obtener capacidades innecesarias sobre la página de origen**.

>[!WARNING] Idea de uso
> La **prioridad** en **este nivel** no es memorizar atributos, sino **comprender el principio**:
> Abrir otro contexto puede crear una relación entre ambos documentos, y esa relación debe considerarse desde el punto de vista de seguridad.

> Los mecanismos concretos para controlar esta relación se estudiarán cuando se aborden los atributos de navegación de los enlaces.

---

### 2.5.5. Navegación y rendimiento
 
**Navegar** también tiene un **coste técnico**: Cuando el navegador carga un nuevo documento debe realizar nuevamente una serie de operaciones:

```text
Solicitud → Respuesta → HTML → Parsing → DOM → CSS → Renderizado → JavaScript → Interfaz disponible
```  

**No todas** las navegaciones **tienen exactamente este coste**, ya que los navegadores utilizan **caché**, **conexiones reutilizadas** y diferentes **mecanismos de optimización**; Sin embargo, **conceptualmente** una navegación completa implica trabajo adicional.

#### 2.5.5.1. ¿Qué puede perderse durante una navegación?

Cuando se **abandona** un documento pueden **desaparecer determinados estados** que pertenecían a esa página:

1. Posición del scroll.
2. Estado de controles.
3. Contenido temporal.
4. Datos mantenidos únicamente en memoria.
5. Estado de componentes JavaScript.

Esto explica por qué una **navegación** hacia otro documento **no es equivalente** a simplemente cambiar una parte de la interfaz.

#### 2.5.5.2. Anticipación de navegación

Los **navegadores** y las **aplicaciones modernas** pueden intentar realizar trabajo antes de que el usuario lo solicite.

La idea general es:

```text
Usuario probablemente hará clic
             ↓
      navegador anticipa
             ↓
      trabajo adelantado
             ↓
     navegación más rápida
```

Existen diferentes **mecanismos** para **anticipar recursos** y **navegaciones**; Aunque sus comportamientos concretos son diferentes, todos se basan en una idea común:

**Utilizar recursos antes** de que sean **estrictamente necesarios** para **reducir el tiempo percibido** por el usuario.

Pero esta estrategia tiene un **coste**, si el usuario nunca realiza la navegación anticipada, se habrá desperdiciado recursos de:

1. Ancho de banda.
2. Memoria.
3. CPU.
4. Energía.

Por tanto:

```text
Más anticipación → Potencialmente más velocidad = Mayor consumo de recursos
```

El objetivo **no** es **precargar todo**, sino **anticipar aquello cuya probabilidad de uso justifique el coste**.

#### 2.5.5.3. Navegación multipágina y aplicaciones de página única

Existen **dos modelos arquitectónicos** principales para gestionar la navegación; Ambos modelos son válidos y tienen ventajas y costes diferentes.

En un **sitio multipágina** tradicional:

```text
Usuario → Navegador → Nuevo documento → Servidor
```

El **navegador gestiona** directamente la **carga** del nuevo documento.

En una aplicación de **página única (Single Page Application o SPA)**, JavaScript puede interceptar determinadas navegaciones y actualizar la interfaz sin solicitar un documento HTML completamente nuevo; Conceptualmente:

``` text
URL → JavaScript → actualización de interfaz
```

> La **elección** entre ellos pertenece principalmente a la **arquitectura** de aplicaciones y se estudiará posteriormente.

---

### 2.5.6. Navegación como estructura de información

La navegación no solo mueve al usuario, También comunica cómo está organizado el contenido.

Una **buena arquitectura** de navegación permite responder preguntas como:

- ¿Dónde estoy?
- ¿De dónde vengo?
- ¿Qué contenido está relacionado?
- ¿Qué puedo visitar después?
- ¿Cómo puedo regresar?
- ¿Puedo compartir directamente esta página?

Por esta razón, **navegación** y **arquitectura de información** están **estrechamente relacionadas**.

#### 2.5.6.1. Enlaces permanentes (permalinks)

Un permalink es una dirección estable que identifica un recurso a largo plazo. Por ejemplo:

`https://ejemplo.com/blog/html-semantico`

Una URL de este tipo puede:

1. Compartirse.
2. Almacenarse en favoritos.
3. Citarse en documentación.
4. Indexarse en buscadores.
5. Enlazarse desde otros sitios.

Una URL no debería considerarse simplemente una dirección técnica, Puede entenderse como un contrato entre el sitio y la Web:

Si esta **dirección se comparte**, debería **continuar identificando el mismo recurso** durante el **mayor tiempo posible**.

>[!TIP] Buena arquitectura
> Estabilidad de las URLs forma parte de una buena arquitectura web.

>[!WARNING] Problemas al cambiar constantemente URLs
> 1. enlaces rotos.
> 2. pérdida de referencias.
> 3. documentación obsoleta.
> 4. pérdida de tráfico.
> 5. dificultad para citar recursos.

#### 2.5.6.2. Breadcrumbs como representación de jerarquía

Las **breadcrumbs** permiten mostrar la posición del usuario dentro de una estructura jerárquica. Por ejemplo:

```text
Inicio
  › Documentación
      › HTML
          › Formularios
```

Esto tiene sentido si existe realmente una **relación jerárquica** entre esos niveles.

La breadcrumb **no debería inventar una jerarquía** simplemente porque visualmente resulte conveniente; Si un contenido pertenece simultáneamente a múltiples categorías, una única ruta puede representar incorrectamente su posición.

> [!TIP] Breadcrumb correcto
> Una breadcrumb debe reflejar la arquitectura de información real del sitio, no simplemente la ruta que el usuario recorrió para llegar a una página.

#### 2.5.6.3. Paginación

La **paginación** divide un conjunto de contenido en unidades navegables.

```text
← Anterior | 1 | 2 | 3 | 4 | Siguiente →
```

Es especialmente útil cuando existe un **conjunto grande de recursos** que el usuario puede recorrer secuencialmente. Por ejemplo:

1. resultados de búsqueda.
2. catálogos.
3. artículos.
4. registros administrativos.

Su **ventaja principal** es que proporciona **posiciones claras** dentro del conjunto, el usuario puede saber: Página 3 de 20; y **volver directamente** a esa posición.

##### 2.5.6.3.1. Paginación frente a scroll infinito

El scroll infinito elimina explícitamente las fronteras entre páginas y **carga contenido progresivamente**.

Esto puede resultar adecuado para **experiencias centradas en exploración continua**, pero presenta **costes**:

1. dificulta llegar a posiciones concretas.
2. complica compartir una posición exacta.
3. puede afectar al historial.
4. puede dificultar la navegación mediante teclado.
5. puede producir problemas con contenido cargado dinámicamente.

> [!WARNING] Decision de uso
> La elección no debería basarse únicamente en "qué se ve más moderno"; Debe **responder a la naturaleza del contenido** y a la **tarea que el usuario necesita realizar**.

#### 2.5.6.4. Deep linking

Un **deep link** es una **URL que permite acceder directamente a un recurso o estado específico del sitio** sin tener que comenzar desde la página principal. Por ejemplo:

`https://ejemplo.com/productos/42`

permite **acceder directamente al producto 42**.

El usuario **no necesita realizar**:

```text
Inicio → Productos → Categoría → Producto 42
```

Esta capacidad es una de las **características fundamentales de la Web**.

> [!TIP] Tip de uso
> Un **recurso importante** debería poder **identificarse mediante una dirección propia** cuando tenga sentido hacerlo.

##### 2.5.6.4.1. ¿Por qué importa el deep linking?

El utilizar Deep Linking permite:

1. Compartir recursos directamente.
2. Guardar páginas en favoritos.
3. Acceder desde buscadores.
4. Enlazar desde otros sitios.
5. Recuperar posteriormente un recurso específico.

Una arquitectura donde únicamente la página de inicio posee una URL útil **limita una de las capacidades fundamentales de la Web** de poder enlazar directamente cualquier recurso significativo.

---

# 3. Anatomía de las Etiquetas HTML

Las etiquetas HTML (*HyperText Markup Language*) son los bloques fundamentales con los que se construye la estructura semántica de una página web. Cada etiqueta representa un tipo específico de contenido o comportamiento que el navegador interpreta para construir el DOM (*Document Object Model*).

Las etiquetas se dividen en **contenedoras** y **vacías**:

## 3.1. Etiquetas contenedoras

Poseen apertura y cierre porque pueden contener otros nodos.

```html
<div>
  <p>Contenido</p>
</div>
```

## 3.2. Etiquetas vacías (Void Elements)

No admiten contenido interno y por lo tanto no tienen etiqueta de cierre.

```html
<img src="foto.jpg" alt="Paisaje">
<br>
<hr>
<input type="text">
<meta charset="UTF-8">
```

---

## 3.3. Estructura básica de una etiqueta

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

> [!CAUTION] Errores principiantes
> Un error es asumir que HTML inválido no funciona. El navegador es extremadamente tolerante
> <br><br> HTML inválido que el navegador igual renderiza:
> `<p>Párrafo sin cerrar`
> <br> El navegador lo interpreta como:
> `<p>Párrafo sin cerrar</p>`
> <br><br> La regla es escribir HTML válido no porque el navegador lo exija, sino porque el comportamiento de reparación varía entre navegadores, complica el debugging, y el HTML semántico correcto es la base del SEO y la accesibilidad.

---

### 3.3.1. Los atributos y sus tipos

Los atributos proporcionan información adicional sobre un elemento, el cual puede tener múltiples atributos:

```html
<img src="logo.png" alt="Logo de la empresa">
```

En este ejemplo:

* `src` indica la ubicación del recurso.
* `alt` proporciona una descripción alternativa para accesibilidad.

---

#### 3.3.1.1. Atributos con valor

Requieren un valor explícito.

```html
<a href="/productos">Productos</a>
<input type="text">
```

---

#### 3.3.1.2. Atributos booleanos

Su sola presencia activa una característica.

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

#### 3.3.1.3. Atributos Globales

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

### 3.3.2. Atributo `data-*`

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

El navegador transforma automáticamente:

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

## 3.4. Atributos y el DOM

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

# 4. Anatomía del archivo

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

## 4.1. Estructura de un documento HTML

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

## 4.2. Metadatos y configuración del archivo

Hay cuatro categorías principales de metadatos:

1. **Configuración del documento** — charset, viewport, compatibilidad
2. **Identidad y SEO** — título, descripción, keywords, autor
3. **Redes sociales** — Open Graph, Twitter Cards
4. **Recursos externos** — CSS, favicon, fuentes, preloads

---

### 4.2.1. ¿Que es `<head>`?

El `<head>` es la sección invisible del documento. El navegador la procesa antes de renderizar cualquier cosa. Todo lo que va ahí son instrucciones para el navegador, motores de búsqueda y redes sociales, no contenido para el usuario.

Su estructura debe basarse en los siguientes bloques anatómicos:

#### 4.2.1.1. BLOQUE 1: CONFIGURACIÓN ESENCIAL

**Siempre primero** — el charset debe ir en los primeros 1024 bytes del archivo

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

#### 4.2.1.2. BLOQUE 2: IDENTIDAD Y SEO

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

#### 4.2.1.3. BLOQUE 3: OPEN GRAPH (Facebook, LinkedIn, WhatsApp, Slack, etc.)

Controla cómo se ve el link al compartirlo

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

#### 4.2.1.4. BLOQUE 4: TWITTER CARDS

(Funciona también en X/Twitter)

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

#### 4.2.1.5. BLOQUE 5: ÍCONOS Y RECURSOS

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

> [!NOTE] Reglas no escritas 
> - **Configuración esencial:** charset · viewport · X-UA-Compatible
> - **Identidad y SEO:** title · description · robots · canonical
> - **Redes sociales:** Open Graph · Twitter Cards
> - **Íconos y PWA:** favicon · apple-touch-icon · manifest
> - **Recursos y rendimiento:** preload · preconnect · CSS · fonts

> [!CAUTION] Errores comunes
> 1. Olvidar el canonical en sitios con múltiples URLs:<br>Si tu página existe en https://misitio.com/pagina y también en https://misitio.com/pagina?ref=newsletter, Google ve dos páginas distintas y divide el peso SEO. El canonical le dice cuál es la versión oficial.
> 2. Open Graph sin imagen o con imagen del tamaño incorrecto:<br>WhatsApp, Slack y LinkedIn no van a mostrar preview si no hay og:image, o si la imagen es menor a 200×200px. El tamaño estándar es 1200×630px.
> 3. `<title>` genérico o duplicado:<br>El error más común en proyectos grandes: todas las páginas con `<title>Mi Sitio Web</title>` Cada página necesita un título único y descriptivo.

### 4.2.2. Herramientas para verificar el head en producción

* **Facebook Sharing Debugger** → developers.facebook.com/tools/debug — valida Open Graph
* **Twitter Card Validator** → cards-dev.twitter.com/validator — valida Twitter Cards
* **Google Rich Results Test** → search.google.com/test/rich-results — valida SEO estructurado
* **Lighthouse (DevTools de Chrome)** → audita viewport, descripción, title y rendimiento del head

---