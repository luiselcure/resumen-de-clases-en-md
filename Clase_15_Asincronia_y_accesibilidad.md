# Asincronía, errores y accesibilidad

Front-End · Clase 15 · TechShop

Los datos de la tienda llegan desde una API y tardan en llegar. Hoy se aprende a esperarlos, a manejar los fallos y a completar el carrito. Al final se revisa que el sitio pueda usarse con teclado y lector de pantalla.

## Recorrido de los datos

1. **API** (bloques 1 a 4)
2. **Pantalla** (bloques 3 y 4)
3. **localStorage** (clase anterior)
4. **Carrito** (bloque 5)

---

## Bloque 1. Código síncrono y asincrónico

Objetivo: entender por qué un valor que tarda en llegar no puede guardarse con una asignación común.

### Código síncrono

**Definición:** En el código **síncrono**, cada línea se ejecuta cuando terminó la anterior, en el orden en que está escrita.

```javascript
console.log("A");
console.log("B");
console.log("C");
```

**Consola (inmediato):**
```
A
B
C
```

### Código asincrónico con setTimeout

**Definición:** Una tarea **asincrónica** se inicia, pero su resultado llega más tarde. Mientras tanto, JavaScript no espera: continúa con la línea siguiente. `setTimeout(función, milisegundos)` ejecuta la función recibida cuando pasó ese tiempo. 1000 milisegundos equivalen a 1 segundo.

Se intenta guardar en una variable un valor que se calcula después de 1 segundo:

```javascript
let precio;

setTimeout(() => {
  precio = 100;
}, 1000);

console.log(precio);
```

**Consola (inmediato):**
```
undefined
```

**Qué ocurre, paso a paso:**

1. `let precio;` crea la variable sin valor.
2. `setTimeout` programa la función para dentro de 1 segundo y **continúa**.
3. `console.log(precio)` se ejecuta enseguida. La asignación todavía no ocurrió, por eso muestra `undefined`.
4. Pasado 1 segundo, se ejecuta la función y `precio` recibe el valor 100.

Para comprobarlo, escribir `precio` en la consola después de esperar un segundo:

**Consola (1 s después):**
```
100
```

**Tener en cuenta:** El problema no es el valor sino el momento. Escribir `console.log(precio)` antes de que llegue el dato siempre muestra `undefined`. Lo mismo ocurre con los datos de una API. La pregunta que resuelve el bloque 2: ¿cómo ejecutar código justo cuando el dato ya llegó?

---

## Bloque 2. Promesas

Objetivo: crear y usar promesas con `then`, `catch` y `finally`, y encadenarlas.

### Qué es una promesa y cómo se crea

**Definición:** Una **promesa** es un objeto de JavaScript que representa un resultado que todavía no está disponible. En cada momento está en uno de tres estados:

| Estado | Significado |
|--------|-------------|
| `pending` (pendiente) | La operación todavía está en curso. |
| `fulfilled` (resuelta) | La operación terminó bien y la promesa tiene un valor. |
| `rejected` (rechazada) | La operación falló y la promesa tiene un error. |

Se crea con `new Promise`. Recibe una función que, a su vez, recibe dos funciones: `resolve` y `reject`.

- `resolve(valor)` pasa la promesa a resuelta, con ese valor.
- `reject(error)` pasa la promesa a rechazada, con ese error.

El ejemplo del bloque 1, ahora como promesa:

```javascript
const esperarPrecio = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve(100);
  }, 1000);
});

console.log(esperarPrecio);
```

**Consola (inmediato):**
```
Promise {<pending>}
```

Después de 1 segundo, escribir `esperarPrecio` en la consola:

**Consola (1 s después):**
```
Promise {<fulfilled>: 100}
```

### then: usar el valor cuando llega

**Definición:** `.then(función)` ejecuta la función cuando la promesa se resuelve. La función recibe el valor de la promesa.

```javascript
esperarPrecio.then(precio => {
  console.log(precio);
});
```

**Consola (1 s después):**
```
100
```

**Tener en cuenta:** Este es el cambio frente al bloque 1: el código que necesita el valor se escribe **dentro** del `then`, que se ejecuta recién cuando el dato llegó.

### catch y finally: cuando la promesa falla

**Definición:**
- `.catch(función)` se ejecuta si la promesa es rechazada. Recibe el error.
- `.finally(función)` se ejecuta siempre, tanto si la promesa se resolvió como si fue rechazada.

```javascript
const pedido = new Promise((resolve, reject) => {
  setTimeout(() => {
    reject(new Error("No se pudo obtener el precio"));
  }, 1000);
});

pedido
  .then(precio => console.log(precio))
  .catch(error => console.log("Falló:", error.message))
  .finally(() => console.log("Terminó"));
```

**Consola (1 s después):**
```
Falló: No se pudo obtener el precio
Terminó
```

- `new Error("texto")` crea un objeto de error. Su propiedad `message` guarda el texto.
- Como la promesa fue rechazada, el `then` no se ejecuta.

### Encadenar promesas

Cada `.then` devuelve una promesa nueva. El valor que retorna la función es el que recibe el `then` siguiente.

```javascript
esperarPrecio
  .then(precio => precio * 2)
  .then(doble => console.log(doble));
```

**Consola (1 s después):**
```
200
```

**Tener en cuenta:** Si una función de `then` retorna otra promesa, el `then` siguiente espera a que esa promesa se resuelva. Es lo que ocurre con `fetch` en el bloque 3: `response.json()` devuelve una promesa.

---

## Bloque 3. fetch y manejo de errores con then

Objetivo: traer los productos de la API y mostrar un mensaje en pantalla cuando algo falla.

### Qué devuelve fetch

**Definición:** `fetch(url)` pide datos a una dirección de internet y devuelve una promesa. Cuando la respuesta llega, la promesa se resuelve con un objeto `response` que tiene:

- `status`: el código numérico de la respuesta (200, 404, 500…).
- `ok`: `true` si el código está entre 200 y 299.
- `json()`: método que convierte el cuerpo de la respuesta en datos de JavaScript. También devuelve una promesa.

```javascript
fetch("https://fakestoreapi.com/products")
  .then(response => {
    console.log(response.status);
    console.log(response.ok);
    return response.json();
  })
  .then(productos => {
    console.log(productos);
  });
```

**Consola (al llegar la respuesta):**
```
200
true
(20) [{…}, {…}, {…}, …]
```

Hay dos `then` porque `response.json()` es otra promesa, igual que en el encadenamiento del bloque 2.

### El error más común: usar los datos fuera del then

```javascript
let productos;

fetch("https://fakestoreapi.com/products")
  .then(response => response.json())
  .then(data => {
    productos = data;
  });

console.log(productos);
```

**Consola (inmediato):**
```
undefined
```

Es el mismo caso del `setTimeout`: `console.log` se ejecuta antes de que lleguen los datos. Todo lo que usa los productos va dentro del segundo `then`.

### tienda.js con manejo de errores

El código de partida es el de las clases anteriores: dibuja las cards y guarda en `localStorage`.

**Código de partida de tienda.js**
```javascript
let productosGlobales = [];

function crearCardProducto(producto) {
  const titulo = producto.title.substring(0, 20) + "...";
  return `
    <div class="producto">
      <img src="${producto.image}" alt="${producto.title}">
      <div class="producto-descripcion">
        <span>${producto.category}</span>
        <h5>${titulo}</h5>
        <h4>$${producto.price.toFixed(2)}</h4>
      </div>
      <a id="btn-agregar-${producto.id}" class="carrito">
        <i class="fal fa-shopping-cart"></i> Agregar
      </a>
    </div>
  `;
}

function dibujarProductos(productos) {
  const contenedor = document.querySelector(".productos-container");
  contenedor.innerHTML = productos.map(p => crearCardProducto(p)).join("");
  adjuntarEventos();
}

function adjuntarEventos() {
  productosGlobales.forEach(producto => {
    const boton = document.getElementById(`btn-agregar-${producto.id}`);
    boton.addEventListener("click", () => {
      agregarAlCarrito(producto);
    });
  });
}

function agregarAlCarrito(producto) {
  let carrito = JSON.parse(localStorage.getItem("carritoDeCompras")) || [];

  const indice = carrito.findIndex(item => item.id === producto.id);

  if (indice !== -1) {
    carrito[indice].cantidad++;
  } else {
    carrito.push({
      id: producto.id,
      title: producto.title,
      price: producto.price,
      image: producto.image,
      cantidad: 1
    });
  }

  localStorage.setItem("carritoDeCompras", JSON.stringify(carrito));
  alert(`"${producto.title}" agregado al carrito`);
}
```

**Paso 1 · Estilo para el estado de carga**
```css
.productos-container.cargando {
  opacity: 0.5;
}
```

**Paso 2 · La petición completa**
```javascript
const API_URL = "https://fakestoreapi.com/products";
const contenedor = document.querySelector(".productos-container");

contenedor.classList.add("cargando");
contenedor.innerHTML = "<p>Cargando productos...</p>";

fetch(API_URL)
  .then(response => {
    if (!response.ok) {
      throw new Error("Error del servidor: " + response.status);
    }
    return response.json();
  })
  .then(productos => {
    productosGlobales = productos;
    dibujarProductos(productosGlobales);
  })
  .catch(error => {
    console.error(error);
    contenedor.innerHTML = "<p>No se pudieron cargar los productos. Intente nuevamente.</p>";
  })
  .finally(() => {
    contenedor.classList.remove("cargando");
  });
```

**Qué hace cada parte:**
- `classList.add("cargando")` y el mensaje se muestran mientras se espera la respuesta.
- `if (!response.ok)` detecta respuestas con error del servidor. `throw new Error(...)` interrumpe el `then` y el flujo salta al `catch`.
- `.catch` muestra el mensaje al usuario en la propia página, en lugar de `alert()`.
- `.finally` quita la clase `cargando` tanto si salió bien como si falló. Sin él, la tienda quedaría con la opacidad reducida después de un error.

### Provocar los dos tipos de falla

Para comprobar que el manejo de errores funciona, se cambia `API_URL` y se recarga la página.

| Caso | ¿Hay respuesta? | Promesa de fetch | Dónde se detecta |
|------|-----------------|------------------|------------------|
| Ruta que no existe (error 404) o fallo del servidor (500) | Sí | Resuelta | `response.ok` y `throw` |
| Sin conexión o dominio que no existe | No | Rechazada | `.catch` directamente |

**Tener en cuenta:** `fetch` solo rechaza la promesa cuando no obtiene ninguna respuesta. Un error 404 sí es una respuesta, así que la promesa se resuelve. Por eso es necesario revisar `response.ok`.

**Falla 1 · Ruta inexistente**
```javascript
const API_URL = "https://fakestoreapi.com/productos";
```

**Consola (al llegar la respuesta):**
```
Error: Error del servidor: 404
```

En pantalla aparece el mensaje de error. El código exacto depende de la respuesta de la API; lo que importa es que `response.ok` sea `false`.

**Falla 2 · Dominio inexistente**
```javascript
const API_URL = "https://fakestoreapi.comm/products";
```

**Consola (sin respuesta):**
```
TypeError: Failed to fetch
```

También se puede simular con DevTools: pestaña **Network**, opción **Offline**, y recargar. Al terminar, volver a la URL correcta.

**Comprobar:**
- [ ] Con la URL correcta se ven las cards y la tienda recupera su opacidad normal.
- [ ] Con la ruta inexistente aparece el mensaje de error en pantalla.
- [ ] Con el dominio inexistente aparece el mismo mensaje y la opacidad vuelve a la normal.

---

## Bloque 4. async/await

Objetivo: escribir la misma petición de forma lineal y manejar los errores con `try/catch/finally`.

### Qué hacen async y await

**Definición:**
- `async` se escribe antes de `function`. La función pasa a devolver siempre una promesa y permite usar `await` en su interior.
- `await` delante de una promesa pausa **esa función** hasta que la promesa se resuelve, y devuelve su valor. El resto del programa no se bloquea.

Con la promesa `esperarPrecio` del bloque 2:

**Con then (Bloque 2)**
```javascript
esperarPrecio.then(precio => {
  console.log(precio);
});
```

**Con await (Ahora)**
```javascript
async function mostrarPrecio() {
  const precio = await esperarPrecio;
  console.log(precio);
}

mostrarPrecio();
```

**Consola (1 s después):**
```
100
```

**Tener en cuenta:** `await` solo se puede usar dentro de una función `async`. Declarar la función no la ejecuta: hay que llamarla.

### Equivalencias con then

| Con then | Con async/await |
|----------|-----------------|
| `fetch(URL).then(response => ...)` | `const response = await fetch(URL);` |
| `.then(response => response.json())` | `const productos = await response.json();` |
| `.catch(error => ...)` | `catch (error) { ... }` |
| `.finally(() => ...)` | `finally { ... }` |

### tienda.js con async/await

Se reemplaza la cadena de `then` del bloque 3 por una función. Las funciones `dibujarProductos`, `adjuntarEventos` y `agregarAlCarrito` no cambian.

```javascript
const API_URL = "https://fakestoreapi.com/products";
const contenedor = document.querySelector(".productos-container");

async function cargarProductos() {
  contenedor.classList.add("cargando");
  contenedor.innerHTML = "<p>Cargando productos...</p>";

  try {
    const response = await fetch(API_URL);

    if (!response.ok) {
      throw new Error("Error del servidor: " + response.status);
    }

    const productos = await response.json();
    productosGlobales = productos;
    dibujarProductos(productosGlobales);
  } catch (error) {
    console.error(error);
    contenedor.innerHTML = "<p>No se pudieron cargar los productos. Intente nuevamente.</p>";
  } finally {
    contenedor.classList.remove("cargando");
  }
}

cargarProductos();
```

**Cómo funciona try / catch / finally:**
- `try`: el código que puede fallar.
- `catch (error)`: se ejecuta si algo dentro de `try` lanza un error. Con `await`, una promesa rechazada se convierte en un error que llega acá.
- `finally`: se ejecuta siempre, igual que `.finally` en el bloque 3.

Las dos fallas del bloque 3 (ruta inexistente y dominio inexistente) producen exactamente el mismo resultado en pantalla y en la consola. Conviene repetirlas para verificarlo.

**Comprobar:**
- [ ] Con la URL correcta se ven las cards.
- [ ] Con la ruta inexistente aparece el mensaje de error.
- [ ] Con el dominio inexistente aparece el mismo mensaje y la opacidad vuelve a la normal.

---

## Bloque 5. carrito.js

Objetivo: leer el carrito guardado en `localStorage` y mostrarlo con eliminar, cambio de cantidad y total.

### Punto de partida: los datos guardados

`agregarAlCarrito` guarda el carrito como texto con la clave `carritoDeCompras`. Se puede ver en DevTools, pestaña **Application**, sección **Local Storage**.

```javascript
localStorage.getItem("carritoDeCompras");
```

**Consola (con un producto agregado):**
```
'[{"id":3,"title":"Mens Cotton Jacket","price":55.99,"image":"https://fakestoreapi.com/img/…","cantidad":2}]'
```

El HTML de `carrito.html` necesita dos elementos que el script va a usar: una tabla con `id="tabla_carrito"` y uno o más elementos con `class="total"` para mostrar el total.

El carrito repite el patrón de la tienda: **leer datos → generar HTML → insertarlo → conectar eventos**. Cambia el origen: `localStorage` en lugar de la API.

### Paso 1 · Dibujar la tabla y el total

```javascript
document.addEventListener("DOMContentLoaded", () => {
  cargarProductosCarrito();
});

function cargarProductosCarrito() {
  const carrito = JSON.parse(localStorage.getItem("carritoDeCompras")) || [];
  const tabla = document.querySelector("#tabla_carrito");
  tabla.innerHTML = "";

  let subtotal = 0;

  if (carrito.length === 0) {
    tabla.innerHTML = `
      <tr>
        <td colspan="6" style="text-align: center; padding: 20px;">
          Tu carrito está vacío. <a href="tienda.html">Ir a la tienda</a>
        </td>
      </tr>`;
  } else {
    carrito.forEach(producto => {
      tabla.innerHTML += crearFilaProducto(producto);
      subtotal += producto.price * producto.cantidad;
    });
  }

  actualizarTotal(subtotal);
  adjuntarEventosFila();
}

function crearFilaProducto(producto) {
  const subtotalProducto = (producto.price * producto.cantidad).toFixed(2);
  const titulo = producto.title.substring(0, 20) + "...";
  return `
    <tr>
      <td>
        <button class="remove-btn" data-id="${producto.id}">
          <i class="far fa-times-circle"></i>
        </button>
      </td>
      <td><img src="${producto.image}" alt="${producto.title}" style="height:80px; width:auto; object-fit:contain;"></td>
      <td>${titulo}</td>
      <td>$${producto.price.toFixed(2)}</td>
      <td>
        <input type="number" value="${producto.cantidad}" min="1" class="cantidad-producto" data-id="${producto.id}">
      </td>
      <td>$${subtotalProducto}</td>
    </tr>
  `;
}

function actualizarTotal(subtotal) {
  document.querySelectorAll(".total").forEach(el => {
    el.textContent = `$${subtotal.toFixed(2)}`;
  });
}

function adjuntarEventosFila() {
  // se completa en los pasos 2 y 3
}
```

**Qué hace cada parte:**
- `DOMContentLoaded` espera a que el HTML esté cargado antes de buscar elementos.
- `subtotal` empieza en 0 y en cada vuelta del `forEach` suma `precio × cantidad`.
- `data-id` guarda el id del producto en el propio botón o campo, para saber sobre cuál se actuó.
- `adjuntarEventosFila` queda vacía por ahora, para probar la tabla sin errores.

**Comprobar:**
- [ ] Se agregan dos o tres productos desde la tienda y el carrito muestra las filas y el total.

### Paso 2 · Eliminar un producto

Se escribe dentro de `adjuntarEventosFila`:

```javascript
function adjuntarEventosFila() {
  document.querySelectorAll(".remove-btn").forEach(boton => {
    boton.addEventListener("click", () => {
      let carrito = JSON.parse(localStorage.getItem("carritoDeCompras")) || [];
      const id = boton.dataset.id;

      carrito = carrito.filter(item => String(item.id) !== String(id));

      localStorage.setItem("carritoDeCompras", JSON.stringify(carrito));
      cargarProductosCarrito();
    });
  });

  // el evento de cantidad se agrega en el paso 3
}
```

- `filter` devuelve un arreglo nuevo con los elementos que cumplen la condición. Aquí, todos menos el eliminado.
- `dataset.id` siempre es texto, pero el `id` que viene de la API es un número. Por eso se comparan con `String(...)`. Sin esa conversión, el producto nunca se elimina.
- `cargarProductosCarrito()` vuelve a dibujar la tabla con el carrito actualizado.

### Paso 3 · Cambiar la cantidad y recalcular totales

Se agrega dentro de `adjuntarEventosFila`, y se crea `recalcularTotales`, que actualiza solo las celdas de subtotal y el total sin volver a dibujar la tabla:

```javascript
// dentro de adjuntarEventosFila
document.querySelectorAll(".cantidad-producto").forEach(input => {
  input.addEventListener("change", () => {
    const carrito = JSON.parse(localStorage.getItem("carritoDeCompras")) || [];
    const id = input.dataset.id;
    const nuevaCantidad = Math.max(1, parseInt(input.value) || 1);

    const producto = carrito.find(item => String(item.id) === String(id));
    if (producto) {
      producto.cantidad = nuevaCantidad;
      localStorage.setItem("carritoDeCompras", JSON.stringify(carrito));
      input.value = nuevaCantidad;
      recalcularTotales();
    }
  });
});

function recalcularTotales() {
  const carrito = JSON.parse(localStorage.getItem("carritoDeCompras")) || [];
  let subtotal = 0;

  document.querySelectorAll("#tabla_carrito tr").forEach(fila => {
    const input = fila.querySelector(".cantidad-producto");
    if (input) {
      const producto = carrito.find(item => String(item.id) === String(input.dataset.id));
      if (producto) {
        const subtotalFila = (producto.price * producto.cantidad).toFixed(2);
        fila.cells[5].textContent = `$${subtotalFila}`;
        subtotal += producto.price * producto.cantidad;
      }
    }
  });

  actualizarTotal(subtotal);
}
```

- `change` se dispara cuando el usuario termina de editar el campo.
- `parseInt(input.value) || 1` evita `NaN` si el campo queda vacío. `Math.max(1, ...)` impide cantidades menores a 1.
- `find` devuelve el objeto del carrito. Al modificarlo y guardar el arreglo completo, el cambio queda guardado.
- `fila.cells[5]` es la sexta celda de la fila: el subtotal.

**Comprobar:**
- [ ] Al eliminar un producto desaparece la fila y el total se actualiza.
- [ ] Al cambiar una cantidad se actualizan el subtotal de la fila y el total.
- [ ] Al recargar la página, el carrito se mantiene.
- [ ] Al eliminar todos los productos aparece el mensaje de carrito vacío.

---

## Bloque 6. Accesibilidad y SEO en TechShop

Objetivo: corregir en el proyecto los puntos que impiden usarlo con teclado o lector de pantalla y mejorar cómo lo interpretan los buscadores.

### Qué se revisa y por qué

**Definiciones:**
- **Accesibilidad:** lograr que el sitio pueda usarse sin mouse (solo con teclado) y con tecnologías de apoyo.
- **Lector de pantalla:** programa que lee en voz alta el contenido de la página y anuncia cada elemento por su nombre.
- **Nombre accesible:** el texto con el que un lector de pantalla identifica un botón o un campo. Si no tiene texto visible, no tiene nombre.
- **SEO:** ajustes en el HTML para que los buscadores entiendan de qué trata cada página.

Las correcciones se aplican sobre el código que ya se escribió en las clases anteriores.

### Idioma y estructura de la página

**Idioma:** El atributo `lang` le indica al lector de pantalla con qué pronunciación leer el texto. Si dice `en`, un texto en español se lee con acento inglés.

**Antes:**
```html
<html lang="en">
```

**Después:**
```html
<html lang="es">
```

**Etiquetas semánticas y encabezados:**
- Usar `header`, `nav`, `main`, `section` y `footer` en lugar de `div` genéricos. El lector de pantalla permite saltar entre ellos.
- Un solo `h1` por página, con el tema principal.
- Los encabezados siguen un orden jerárquico (`h1`, `h2`, `h3`) sin saltar niveles. Las cards usan `h5` y `h4` para el tamaño visual; conviene pasarlas a `h3` y ajustar el tamaño en `tienda.css`.

### Navegación por teclado

La tecla **Tab** recorre los elementos con los que se puede interactuar. El botón "Agregar" de las cards es un `<a>` sin `href`: el teclado no llega a él.

**Antes:**
```html
<a id="btn-agregar-${producto.id}" class="carrito">
  <i class="fal fa-shopping-cart"></i> Agregar
</a>
```

**Después:**
```html
<button type="button" id="btn-agregar-${producto.id}" class="carrito">
  <i class="fal fa-shopping-cart" aria-hidden="true"></i> Agregar
</button>
```

- `<button>` recibe el foco con Tab y se activa con Enter y con la barra espaciadora, sin código adicional.
- Si el botón se ve distinto al `<a>` anterior, en `.carrito` se agregan `border: 0;`, `font: inherit;` y `cursor: pointer;`.
- `aria-hidden="true"` en el ícono hace que el lector de pantalla lo ignore y lea solo "Agregar".

También hay que ver dónde está el foco. Se agrega un estilo visible:

```css
.carrito:focus-visible,
.remove-btn:focus-visible,
.cantidad-producto:focus-visible {
  outline: 3px solid #088178;
  outline-offset: 2px;
}
```

### Nombres accesibles en el carrito

**Botón de eliminar:** Solo contiene un ícono, así que el lector de pantalla no tiene nada para leer. `aria-label` le da el nombre.

**Antes:**
```html
<button class="remove-btn" data-id="${producto.id}">
  <i class="far fa-times-circle"></i>
</button>
```

**Después:**
```html
<button type="button" class="remove-btn" data-id="${producto.id}"
        aria-label="Eliminar ${producto.title} del carrito">
  <i class="far fa-times-circle" aria-hidden="true"></i>
</button>
```

**Campo de cantidad:**

**Antes:**
```html
<input type="number" value="${producto.cantidad}" min="1"
       class="cantidad-producto" data-id="${producto.id}">
```

**Después:**
```html
<input type="number" value="${producto.cantidad}" min="1"
       class="cantidad-producto" data-id="${producto.id}"
       aria-label="Cantidad de ${producto.title}">
```

**Encabezados de la tabla:** `scope="col"` indica que la celda es el encabezado de una columna. El lector de pantalla lo usa para anunciar, en cada celda, a qué columna pertenece.

```html
<thead>
  <tr>
    <th scope="col">Eliminar</th>
    <th scope="col">Imagen</th>
    <th scope="col">Producto</th>
    <th scope="col">Precio</th>
    <th scope="col">Cantidad</th>
    <th scope="col">Subtotal</th>
  </tr>
</thead>
```

**Imágenes y mensajes de error:**
- Las imágenes de productos ya llevan `alt="${producto.title}"`: es lo que el lector de pantalla lee en lugar de la imagen. Una imagen solo decorativa lleva `alt=""`.
- `role="alert"` hace que el lector de pantalla anuncie el mensaje apenas aparece, sin que el usuario lo busque.

**Antes:**
```javascript
contenedor.innerHTML =
  "<p>No se pudieron cargar los productos. Intente nuevamente.</p>";
```

**Después:**
```javascript
contenedor.innerHTML =
  '<p role="alert">No se pudieron cargar los productos. Intente nuevamente.</p>';
```

### SEO básico

**Metaetiquetas en el head:**
```html
<meta name="description" content="TechShop - Tu tienda de tecnología">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>TechShop - Tienda de tecnología</title>
```

**Open Graph (para redes sociales):**
```html
<meta property="og:title" content="TechShop">
<meta property="og:description" content="Tu tienda de tecnología">
<meta property="og:image" content="https://tutienda.com/og-image.jpg">
<meta property="og:type" content="website">
```

**JSON-LD (para productos):**
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org/",
  "@type": "Product",
  "name": "Nombre del producto",
  "image": "https://...",
  "description": "Descripción",
  "offers": {
    "@type": "Offer",
    "price": "99.99",
    "priceCurrency": "USD"
  }
}
</script>
```