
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


#### 2.1.3. `<button>` o `<input type="submit">`

Aunque ambos pueden enviar un formulario, `<button>` ofrece una mayor flexibilidad para construir interfaces modernas.

| `<button>` | `<input type="submit">` |
|------------|-------------------------|
| Permite incluir HTML interno. | Solo admite texto. |
| Puede contener iconos, imágenes y otros elementos. | No admite contenido HTML. |
| Mayor flexibilidad para aplicar estilos. | Personalización más limitada. |
| Recomendado en aplicaciones modernas. | Adecuado para casos muy simples. |

**Ejemplo**

```html
<button type="submit">
  <svg aria-hidden="true">
    ...
  </svg>

  Guardar cambios
</button>
```
