# 01 · HTML

> **Serie:** Digital Garden de HTML
> **Modulo:** 01
> **Objetivo:** 

---

## Tabla de Contenido

1. [¿Qué es HTML?](#qué-es-html)
   1.1 [¿Qué hace HTML?](#qué-hace-html)
   1.2 [El navegador como intérprete](#el-navegador-como-intérprete)
1. [Anatomía del Archivo](#anatomía-del-archivo)
   2.1 [Estructura Base](#estructura-de-un-documento-html)
   2.2 [Metadatos y Configuración](#metadatos-y-configuración-del-archivo)
   2.3 [Conceptos Iniciales](#conceptos-iniciales)
2. [Texto y Semántica](#texto-y-semántica)
   3.1 [Encabezados](#encabezados)
   3.2 [Contenedores y Texto](#contenedores-y-texto)
   3.3 [Listas](#listas)
   3.4 [Semántica de Texto](#semántica-de-texto)
   3.5 [Navegación](#navegación)
3. [Medios y Formularios](#medios-y-formularios)
   4.1 [Multimedia](#multimedia)
   4.2 [Formularios Base](#base-de-los-formularios)
   4.3 [Inputs HTML5](#inputs)
   4.4 [Controles de Formulario](#control-de-un-formulario)

---

## ¿Qué es HTML?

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

### Metadatos y configuración del archivo

### Conceptos Iniciales

## Texto y Semántica

### Encabezados

### Contenedores y Texto

### Listas

### Semántica de Texto

### Navegación

## Medios y Formularios

### Multimedia

### Base de los formularios

### Inputs

### Control de un formulario