# Catálogo de productos con eventos y storage

Clase 13. El catálogo de la clase 12 suma botones, un buscador y filtros (eventos), recuerda datos entre visitas (localStorage) y recuerda datos mientras dura la pestaña (sessionStorage). Cada tema tiene el código, su resultado y una prueba en vivo.

## Etapa 1. Eventos

Hasta ahora el script dibujaba el catálogo una sola vez. Un evento permite que la página reaccione cuando el usuario hace algo. Se escribe con `addEventListener(evento, función)`: el primer dato es el nombre del evento y el segundo, la función que se ejecuta cuando ese evento ocurre.

### Eventos principales

| Evento | Cuándo ocurre |
|--------|---------------|
| `click` | Se hace clic sobre el elemento. |
| `input` | El valor de un campo cambia, con cada tecla escrita. |
| `change` | El valor queda confirmado: en un select al elegir una opción, en un campo de texto al salir de él. |
| `submit` | Se envía un formulario. |
| `DOMContentLoaded` | El HTML terminó de cargarse y ya se puede usar el DOM. |

### Botón Agregar en cada card

addEventListener con click

Dentro de `crearCard` se crea un botón y se le asigna un evento `click`. La función se ejecuta cada vez que alguien presiona el botón, no antes. Como cada card crea su propio botón dentro de `crearCard(producto)`, cada botón queda asociado al producto de su card.

```javascript
function crearCard(producto) {
    const card = document.createElement("div");
    card.className = "card";

    // ... nombre, categoria, precio y descripcion como en la clase 12

    const boton = document.createElement("button");
    boton.textContent = "Agregar";

    boton.addEventListener("click", () => {
        console.log("Agregado: " + producto.titulo);
    });

    card.appendChild(boton);
    return card;
}
```

**Consola al presionar Agregar en el teclado:**
```
Agregado: Teclado mecánico
```

### El objeto event

e.type y e.target

El navegador le entrega a la función un objeto con información sobre lo que pasó. Por convención se llama `e` o `event`. Dos propiedades son las más usadas:

- `e.type`: el nombre del evento, por ejemplo `"click"`.
- `e.target`: el elemento sobre el que ocurrió el evento.

```javascript
boton.addEventListener("click", (e) => {
    console.log(e.type);
    console.log(e.target.tagName);
    console.log(e.target.textContent);
    console.log(producto.titulo);
});
```

**Consola al presionar Agregar en el mouse:**
```
click
BUTTON
Agregar
Mouse inalámbrico
```

### Buscador con el evento input

Filtrar mientras se escribe

El catálogo se dibuja desde una función `dibujar(lista)`, que vacía el contenedor y crea una card por cada producto de la lista recibida. El buscador llama a esa función con una lista filtrada cada vez que cambia el texto.

**index.html**
```html
<input type="text" id="buscador" placeholder="Buscar producto">
<div id="contenedor-productos"></div>
```

**script.js**
```javascript
const buscador = document.getElementById("buscador");

function dibujar(lista) {
    contenedor.innerHTML = "";
    lista.forEach(producto => {
        contenedor.appendChild(crearCard(producto));
    });
}

buscador.addEventListener("input", () => {
    const texto = buscador.value.toLowerCase();

    const filtrados = catalogo.filter(producto => {
        return producto.titulo.toLowerCase().includes(texto);
    });

    dibujar(filtrados);
});

dibujar(catalogo);
```

`toLowerCase()` se usa en los dos lados para que la búsqueda no distinga mayúsculas de minúsculas. Se escribe `mouse` y aparecen dos productos.

### Filtro con el evento change

Un select de categorías y la diferencia con input

Un `<select>` dispara `change` cuando se elige una opción. Su `value` es el atributo `value` de la opción elegida, y se compara con la categoría de cada producto.

**index.html**
```html
<select id="filtro-categoria">
  <option value="todas">Todas</option>
  <option value="periféricos">Periféricos</option>
  <option value="pantallas">Pantallas</option>
  <option value="computadoras">Computadoras</option>
  <option value="accesorios">Accesorios</option>
</select>
```

**script.js**
```javascript
const filtro = document.getElementById("filtro-categoria");

filtro.addEventListener("change", () => {
    const categoria = filtro.value;

    if (categoria === "todas") {
        dibujar(catalogo);
    } else {
        dibujar(catalogo.filter(p => p.categoria === categoria));
    }
});
```

Diferencia entre los dos eventos: en el campo de texto de abajo, `input` se dispara con cada tecla y `change` solo al salir del campo o presionar Enter.

---

## Etapa 2. localStorage

Las variables de JavaScript desaparecen al recargar la página. `localStorage` guarda datos en el navegador del usuario y siguen ahí aunque se cierre y se vuelva a abrir, incluso días después. Guarda pares clave/valor, y el valor siempre es texto.

### Métodos de localStorage

| Método | Qué hace |
|--------|----------|
| `setItem(clave, valor)` | Guarda un valor. Si la clave existe, lo reemplaza. |
| `getItem(clave)` | Devuelve el valor guardado, o `null` si la clave no existe. |
| `removeItem(clave)` | Borra una clave. |
| `clear()` | Borra todo lo guardado por el sitio. |

### Guardar y leer un dato

setItem, getItem y removeItem

Primero se prueban los métodos con un dato simple. Una clave que no existe devuelve `null`, no un error.

```javascript
localStorage.setItem("usuario", "Ana");

console.log(localStorage.getItem("usuario"));
console.log(localStorage.getItem("otraClave"));

localStorage.removeItem("usuario");
console.log(localStorage.getItem("usuario"));
```

**Resultado en la consola:**
```
Ana
null
null
```

### Guardar un array de objetos

JSON.stringify y JSON.parse

El catálogo es un array de objetos, pero `localStorage` solo guarda texto. Si se guarda el array directamente, JavaScript lo convierte en el texto `[object Object]` y los datos se pierden. La solución son dos funciones:

- `JSON.stringify(dato)`: convierte un array u objeto en texto, para guardarlo.
- `JSON.parse(texto)`: convierte ese texto otra vez en array u objeto, para usarlo.

```javascript
const carrito = [{ titulo: "Mouse inalámbrico", precio: 18000 }];

// Incorrecto: se guarda el texto "[object Object]"
localStorage.setItem("carrito", carrito);
console.log(localStorage.getItem("carrito"));

// Correcto: se convierte a texto antes de guardar
localStorage.setItem("carrito", JSON.stringify(carrito));
console.log(localStorage.getItem("carrito"));

// Al leer, se convierte otra vez en array
const guardado = JSON.parse(localStorage.getItem("carrito"));
console.log(guardado[0].titulo);
```

**Resultado en la consola:**
```
[object Object]
[{"titulo":"Mouse inalámbrico","precio":18000}]
Mouse inalámbrico
```

La primera vez que se usa una clave, `getItem` devuelve `null` y `JSON.parse(null)` da `null`. Por eso se lee siempre con `|| []`, que usa un array vacío cuando todavía no hay nada guardado.

```javascript
const carrito = JSON.parse(localStorage.getItem("carrito")) || [];
```

### Carrito que sobrevive a la recarga

Agregar productos y guardarlos en localStorage

El botón Agregar de la etapa 1 ahora guarda el producto en un array dentro de `localStorage`. Se separan dos funciones para no repetir el `JSON.parse` y el `JSON.stringify` en cada lugar. Al final del script se llama a `actualizarContador()` para que, al abrir la página, el número ya refleje lo guardado.

```javascript
const contador = document.getElementById("contador");
const vaciar = document.getElementById("vaciar");

function obtenerCarrito() {
    return JSON.parse(localStorage.getItem("carrito")) || [];
}

function guardarCarrito(carrito) {
    localStorage.setItem("carrito", JSON.stringify(carrito));
}

function actualizarContador() {
    contador.textContent = obtenerCarrito().length;
}

function agregarAlCarrito(producto) {
    const carrito = obtenerCarrito();
    carrito.push(producto);
    guardarCarrito(carrito);
    actualizarContador();
}

vaciar.addEventListener("click", () => {
    localStorage.removeItem("carrito");
    actualizarContador();
});

actualizarContador();
```

Para comprobar la persistencia: agregar productos, recargar la página y ver que el contador conserva su valor.

### Modo oscuro que se recuerda

Reemplazar let modoOscuro = false de la clase 12

En la clase 12 la variable `modoOscuro` empezaba siempre en `false`. Ahora el valor inicial se lee de `localStorage`, y cada clic en el botón lo vuelve a guardar. Hay un detalle importante: `getItem` devuelve el texto `"true"`, no el booleano `true`, por eso se compara con `=== "true"`.

```javascript
const botonModo = document.getElementById("boton-modo");

let modoOscuro = localStorage.getItem("modoOscuro") === "true";

function aplicarModo() {
    document.body.classList.toggle("oscuro", modoOscuro);
}

botonModo.addEventListener("click", () => {
    modoOscuro = !modoOscuro;
    localStorage.setItem("modoOscuro", modoOscuro);
    aplicarModo();
});

aplicarModo();
```

En la prueba la clase `oscuro` se aplica al recuadro de la demo, y en el proyecto real se aplica al `body`. Cambiar el modo, recargar la página y comprobar que se mantiene.

---

## Etapa 3. sessionStorage

`sessionStorage` tiene exactamente los mismos métodos que `localStorage`: `setItem`, `getItem`, `removeItem` y `clear`. Lo que cambia es cuánto duran los datos.

| | localStorage | sessionStorage |
|---|---|---|
| Duración | Hasta que se borra a mano o con código. | Hasta que se cierra la pestaña. |
| Alcance | Todas las pestañas del mismo sitio. | Solo la pestaña donde se guardó. |
| Al recargar | Se mantiene. | Se mantiene. |
| Uso típico | Carrito, modo oscuro, datos del usuario. | Filtro actual, borrador de un formulario. |

### Recordar el filtro de categoría

Un dato que solo importa en la visita actual

El filtro elegido en el select no hace falta conservarlo para siempre: si el usuario vuelve otro día, es razonable que vea todo el catálogo. Es un buen caso para `sessionStorage`. Al abrir la página se lee la categoría guardada, se deja el select en esa opción y se dibuja el catálogo filtrado.

```javascript
const filtro = document.getElementById("filtro-categoria");

function filtrarPorCategoria(categoria) {
    if (categoria === "todas") {
        return catalogo;
    }
    return catalogo.filter(p => p.categoria === categoria);
}

// Al abrir la página: se recupera el filtro de la sesión
const guardada = sessionStorage.getItem("categoria") || "todas";
filtro.value = guardada;
dibujar(filtrarPorCategoria(guardada));

// Al cambiar el select: se guarda y se dibuja
filtro.addEventListener("change", () => {
    sessionStorage.setItem("categoria", filtro.value);
    dibujar(filtrarPorCategoria(filtro.value));
});
```

Para ver la diferencia con `localStorage`: elegir una categoría y recargar la página (el filtro se mantiene). Después cerrar la pestaña y abrir la página de nuevo (el filtro vuelve a "Todas"). El carrito de la etapa 2, en cambio, sigue guardado.

### Ver los datos guardados en el navegador

Pestaña Application de las herramientas del desarrollador

Los dos tipos de storage se pueden inspeccionar, editar y borrar desde el navegador. Es la forma más rápida de comprobar si el código guardó lo que se esperaba.

1. Abrir las herramientas del desarrollador con `F12`.
2. Ir a la pestaña `Application` (en Firefox se llama `Storage`).
3. En el panel izquierdo abrir `Local storage` o `Session storage` y elegir la dirección de la página.
4. Se ven las claves y sus valores. Con doble clic se edita un valor y con la tecla `Supr` se borra una fila.

También se puede consultar desde la consola, escribiendo por ejemplo `localStorage.getItem("carrito")`.

---

## Etapa 4. Resumen

Qué dato del catálogo va en cada lugar y por qué.

| Dato | Dónde se guarda | Motivo |
|------|----------------|--------|
| Carrito | `localStorage` | Debe seguir ahí si el usuario vuelve otro día. |
| Modo oscuro | `localStorage` | Es una preferencia que se espera conservar. |
| Filtro de categoría | `sessionStorage` | Solo importa durante la visita actual. |
| Texto del buscador | Ninguno | Se lee del campo cuando hace falta. |

### Errores frecuentes

Qué revisar cuando algo no se guarda o no se lee

- Guardar un array u objeto sin `JSON.stringify`: queda guardado `[object Object]`.
- Leer un array sin `JSON.parse`: se obtiene un texto, no se puede usar `forEach` ni `push`.
- Olvidar el `|| []` en la primera lectura: `push` falla porque el valor es `null`.
- Comparar un booleano guardado con `true`: se guarda como texto, se compara con `"true"`.
- Escribir distinto el nombre de la clave al guardar y al leer (`"carrito"` y `"Carrito"` son claves diferentes).
- Modificar el array leído y no volver a llamar a `setItem`: el cambio queda solo en la variable.