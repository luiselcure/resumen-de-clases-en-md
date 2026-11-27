# Catálogo de productos con el DOM

Práctica con el DOM. Un solo proyecto crece en cinco etapas: selección de elementos, creación de cards, clases, modo oscuro y NodeList a array.

## Etapa 1. Estructura y selección de elementos

El proyecto tiene tres archivos: `index.html`, `styles.css` y `script.js`. En esta etapa el script solo busca elementos de la página y los guarda en variables. Todo lo que se haga después parte de esas referencias.

### Métodos de selección

| Método | Devuelve |
|--------|----------|
| `getElementById("id")` | El elemento con ese id, o `null` si no existe. |
| `querySelector("selector")` | El primer elemento que coincide con el selector CSS. |
| `querySelectorAll("selector")` | Una NodeList con todos los elementos que coinciden. |
| `getElementsByClassName("clase")` | Una HTMLCollection con los elementos de esa clase. |

### Punto de partida

Los archivos del proyecto

El HTML tiene el título, un subtítulo y el contenedor vacío donde se van a mostrar las cards. Los estilos de las cards ya están en el CSS.

**index.html**
```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Catálogo de productos</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <h1 id="titulo">Catálogo de productos</h1>
  <p class="subtitulo">Productos disponibles</p>

  <div id="contenedor-productos"></div>

  <script src="script.js"></script>
</body>
</html>
```

**styles.css**
```css
body {
  font-family: Arial, sans-serif;
  background: #f4f6f8;
  color: #1b2733;
  margin: 0;
  padding: 24px;
}

h1 {
  margin: 0 0 4px;
}

.subtitulo {
  color: #566878;
  margin: 0 0 24px;
}

#contenedor-productos {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
}

.card {
  width: 210px;
  background: #ffffff;
  border: 1px solid #cfd8df;
  border-radius: 8px;
  padding: 16px;
}

.card h3 {
  margin: 0 0 8px;
}

.card p {
  margin: 4px 0;
}

.categoria {
  color: #566878;
  font-size: 13px;
}
```

### Seleccionar elementos

getElementById, querySelector y querySelectorAll

- `getElementById` busca por id. Se escribe solo el nombre, sin `#`.
- `querySelector` y `querySelectorAll` reciben un selector CSS: `#id`, `.clase` o una etiqueta.
- `querySelector` devuelve un solo elemento. `querySelectorAll` devuelve una NodeList.

```javascript
const tituloPagina = document.getElementById("titulo");
const contenedor = document.getElementById("contenedor-productos");
const subtitulo = document.querySelector(".subtitulo");

const textos = document.querySelectorAll("h1, p");

console.log(tituloPagina.textContent);
console.log(contenedor.id);
console.log(subtitulo.textContent);
console.log(textos.length);
```

**Salida en la consola:**
```
Catálogo de productos
contenedor-productos
Productos disponibles
2
```

La constante `contenedor` se usa en las etapas siguientes.

---

## Etapa 2. Crear las cards con createElement

Un elemento nuevo se crea en memoria con `createElement` y no aparece en la página hasta que se inserta con `appendChild`. El orden siempre es el mismo: crear, completar el contenido e insertar.

### Crear e insertar un elemento

createElement, textContent y appendChild

```javascript
const parrafo = document.createElement("p");
parrafo.textContent = "Hola";
contenedor.appendChild(parrafo);

console.log(contenedor.innerHTML);
console.log(contenedor.children.length);
```

**Salida en la consola:**
```
<p>Hola</p>
1
```

Ese párrafo de prueba sirve para ver los tres pasos. En el proyecto, cada card se arma con la misma secuencia.

### textContent frente a innerHTML

Texto plano o HTML

- `textContent` coloca el texto tal como está, sin interpretar etiquetas.
- `innerHTML` interpreta las etiquetas y crea los elementos. Con texto escrito por usuarios es riesgoso (ataques XSS), por eso las cards usan `textContent`.

```javascript
const prueba = document.createElement("div");

prueba.textContent = "<b>Hola</b>";
console.log(prueba.innerHTML);
console.log(prueba.children.length);

prueba.innerHTML = "<b>Hola</b>";
console.log(prueba.textContent);
console.log(prueba.children.length);
```

**Salida en la consola:**
```
<b>Hola</b>
0
Hola
1
```

### Los datos del catálogo

Array de objetos de la clase anterior

Es el array de la clase anterior, con una descripción por producto. Cada card se arma a partir de un objeto.

```javascript
const catalogo = [
  { titulo: "Teclado mecánico", precio: 45000, categoria: "periféricos", descripcion: "Switches rojos" },
  { titulo: "Mouse inalámbrico", precio: 18000, categoria: "periféricos", descripcion: "Sensor de 1600 DPI" },
  { titulo: "Monitor 24 pulgadas", precio: 220000, categoria: "pantallas", descripcion: "Panel IPS Full HD" },
  { titulo: "Webcam HD", precio: 32000, categoria: "periféricos", descripcion: "Resolución 1080p" },
  { titulo: "Notebook 15 pulgadas", precio: 850000, categoria: "computadoras", descripcion: "16 GB de RAM y SSD de 512 GB" },
  { titulo: "Pad mouse", precio: 6000, categoria: "accesorios", descripcion: "Superficie de tela" },
];
```

### Función crearCard

Construye una card a partir de un producto

- `className` asigna la clase `card` al div.
- Cada dato va en su propio elemento, con `textContent`.
- La función devuelve la card sin insertarla en la página.

```javascript
function crearCard(producto) {
  const card = document.createElement("div");
  card.className = "card";

  const nombre = document.createElement("h3");
  nombre.textContent = producto.titulo;

  const categoria = document.createElement("p");
  categoria.className = "categoria";
  categoria.textContent = producto.categoria;

  const precio = document.createElement("p");
  precio.textContent = "$" + producto.precio;

  const descripcion = document.createElement("p");
  descripcion.textContent = producto.descripcion;

  card.appendChild(nombre);
  card.appendChild(categoria);
  card.appendChild(precio);
  card.appendChild(descripcion);

  return card;
}
```

### Mostrar todas las cards

forEach y appendChild

`forEach` recorre el catálogo. Por cada producto se crea la card y se inserta en el contenedor.

```javascript
catalogo.forEach(producto => {
  const card = crearCard(producto);
  contenedor.appendChild(card);
});
```

### Código completo hasta esta etapa

script.js

```javascript
const tituloPagina = document.getElementById("titulo");
const contenedor = document.getElementById("contenedor-productos");
const subtitulo = document.querySelector(".subtitulo");

const catalogo = [
  { titulo: "Teclado mecánico", precio: 45000, categoria: "periféricos", descripcion: "Switches rojos" },
  { titulo: "Mouse inalámbrico", precio: 18000, categoria: "periféricos", descripcion: "Sensor de 1600 DPI" },
  { titulo: "Monitor 24 pulgadas", precio: 220000, categoria: "pantallas", descripcion: "Panel IPS Full HD" },
  { titulo: "Webcam HD", precio: 32000, categoria: "periféricos", descripcion: "Resolución 1080p" },
  { titulo: "Notebook 15 pulgadas", precio: 850000, categoria: "computadoras", descripcion: "16 GB de RAM y SSD de 512 GB" },
  { titulo: "Pad mouse", precio: 6000, categoria: "accesorios", descripcion: "Superficie de tela" },
];

function crearCard(producto) {
  const card = document.createElement("div");
  card.className = "card";

  const nombre = document.createElement("h3");
  nombre.textContent = producto.titulo;

  const categoria = document.createElement("p");
  categoria.className = "categoria";
  categoria.textContent = producto.categoria;

  const precio = document.createElement("p");
  precio.textContent = "$" + producto.precio;

  const descripcion = document.createElement("p");
  descripcion.textContent = producto.descripcion;

  card.appendChild(nombre);
  card.appendChild(categoria);
  card.appendChild(precio);
  card.appendChild(descripcion);

  return card;
}

catalogo.forEach(producto => {
  const card = crearCard(producto);
  contenedor.appendChild(card);
});
```

---

## Etapa 3. Agregar y quitar clases con classList

La propiedad `classList` modifica las clases de un elemento sin reescribir el atributo completo. Los estilos están en el CSS; el JavaScript solo decide qué elementos llevan cada clase.

### Métodos de classList

| Método | Qué hace |
|--------|----------|
| `add("clase")` | Agrega la clase si el elemento no la tiene. |
| `remove("clase")` | Quita la clase. |
| `contains("clase")` | Devuelve `true` o `false`. |
| `toggle("clase")` | La agrega si no está y la quita si está. |

### add y remove

Agregar y quitar una clase

La primera card se toma con `querySelector` y se le agrega y quita la clase `oferta`. `className` muestra todas las clases del elemento.

```javascript
const primera = document.querySelector(".card");

console.log(primera.className);

primera.classList.add("oferta");
console.log(primera.className);

primera.classList.remove("oferta");
console.log(primera.className);
```

**Salida en la consola:**
```
card
card oferta
card
```

### contains y toggle

Consultar y alternar una clase

```javascript
console.log(primera.classList.contains("oferta"));

primera.classList.toggle("oferta");   // no la tenía: la agrega
console.log(primera.classList.contains("oferta"));

primera.classList.toggle("oferta");   // ya la tenía: la quita
console.log(primera.classList.contains("oferta"));
```

**Salida en la consola:**
```
false
true
false
```

### Destacar los productos de más de $100000

classList.add dentro de crearCard

La clase `destacada` se agrega dentro de `crearCard`, según el precio del producto. Su estilo se escribe en `styles.css`.

```javascript
function crearCard(producto) {
  const card = document.createElement("div");
  card.className = "card";

  const nombre = document.createElement("h3");
  nombre.textContent = producto.titulo;

  const categoria = document.createElement("p");
  categoria.className = "categoria";
  categoria.textContent = producto.categoria;

  const precio = document.createElement("p");
  precio.textContent = "$" + producto.precio;

  const descripcion = document.createElement("p");
  descripcion.textContent = producto.descripcion;

  card.appendChild(nombre);
  card.appendChild(categoria);
  card.appendChild(precio);
  card.appendChild(descripcion);

  // Los productos de más de $100000 se destacan
  if (producto.precio > 100000) {
    card.classList.add("destacada");
  }

  return card;
}
```

**styles.css**
```css
.card.destacada {
  border-color: #0a6c8a;
  box-shadow: 0 0 0 1px #0a6c8a;
}
```

### Código completo hasta esta etapa

script.js

```javascript
const tituloPagina = document.getElementById("titulo");
const contenedor = document.getElementById("contenedor-productos");
const subtitulo = document.querySelector(".subtitulo");

const catalogo = [
  { titulo: "Teclado mecánico", precio: 45000, categoria: "periféricos", descripcion: "Switches rojos" },
  { titulo: "Mouse inalámbrico", precio: 18000, categoria: "periféricos", descripcion: "Sensor de 1600 DPI" },
  { titulo: "Monitor 24 pulgadas", precio: 220000, categoria: "pantallas", descripcion: "Panel IPS Full HD" },
  { titulo: "Webcam HD", precio: 32000, categoria: "periféricos", descripcion: "Resolución 1080p" },
  { titulo: "Notebook 15 pulgadas", precio: 850000, categoria: "computadoras", descripcion: "16 GB de RAM y SSD de 512 GB" },
  { titulo: "Pad mouse", precio: 6000, categoria: "accesorios", descripcion: "Superficie de tela" },
];

function crearCard(producto) {
  const card = document.createElement("div");
  card.className = "card";

  const nombre = document.createElement("h3");
  nombre.textContent = producto.titulo;

  const categoria = document.createElement("p");
  categoria.className = "categoria";
  categoria.textContent = producto.categoria;

  const precio = document.createElement("p");
  precio.textContent = "$" + producto.precio;

  const descripcion = document.createElement("p");
  descripcion.textContent = producto.descripcion;

  card.appendChild(nombre);
  card.appendChild(categoria);
  card.appendChild(precio);
  card.appendChild(descripcion);

  // Los productos de más de $100000 se destacan
  if (producto.precio > 100000) {
    card.classList.add("destacada");
  }

  return card;
}

catalogo.forEach(producto => {
  const card = crearCard(producto);
  contenedor.appendChild(card);
});
```

---

## Etapa 4. Modo oscuro con una clase en el body

Una clase en el `body` cambia el aspecto de toda la página. El CSS define cómo se ve cada elemento cuando el body tiene la clase `oscuro`. Aquí la clase la decide una variable: se cambia su valor en el código y se recarga la página.

### Variable y clase en el body

if / else con classList.add y classList.remove

`document.body` es el elemento body de la página. El bloque va al final de `script.js`.

```javascript
let modoOscuro = true;

if (modoOscuro) {
  document.body.classList.add("oscuro");
} else {
  document.body.classList.remove("oscuro");
}
```

**styles.css**
```css
body.oscuro {
  background: #121a22;
  color: #e6edf3;
}

body.oscuro .card {
  background: #1c2833;
  border-color: #2f3f4d;
}

body.oscuro .subtitulo,
body.oscuro .categoria {
  color: #9fb0bf;
}

body.oscuro .card.destacada {
  border-color: #5cc6e4;
  box-shadow: 0 0 0 1px #5cc6e4;
}
```

### Código completo hasta esta etapa

script.js

```javascript
const tituloPagina = document.getElementById("titulo");
const contenedor = document.getElementById("contenedor-productos");
const subtitulo = document.querySelector(".subtitulo");

const catalogo = [
  { titulo: "Teclado mecánico", precio: 45000, categoria: "periféricos", descripcion: "Switches rojos" },
  { titulo: "Mouse inalámbrico", precio: 18000, categoria: "periféricos", descripcion: "Sensor de 1600 DPI" },
  { titulo: "Monitor 24 pulgadas", precio: 220000, categoria: "pantallas", descripcion: "Panel IPS Full HD" },
  { titulo: "Webcam HD", precio: 32000, categoria: "periféricos", descripcion: "Resolución 1080p" },
  { titulo: "Notebook 15 pulgadas", precio: 850000, categoria: "computadoras", descripcion: "16 GB de RAM y SSD de 512 GB" },
  { titulo: "Pad mouse", precio: 6000, categoria: "accesorios", descripcion: "Superficie de tela" },
];

function crearCard(producto) {
  const card = document.createElement("div");
  card.className = "card";

  const nombre = document.createElement("h3");
  nombre.textContent = producto.titulo;

  const categoria = document.createElement("p");
  categoria.className = "categoria";
  categoria.textContent = producto.categoria;

  const precio = document.createElement("p");
  precio.textContent = "$" + producto.precio;

  const descripcion = document.createElement("p");
  descripcion.textContent = producto.descripcion;

  card.appendChild(nombre);
  card.appendChild(categoria);
  card.appendChild(precio);
  card.appendChild(descripcion);

  // Los productos de más de $100000 se destacan
  if (producto.precio > 100000) {
    card.classList.add("destacada");
  }

  return card;
}

catalogo.forEach(producto => {
  const card = crearCard(producto);
  contenedor.appendChild(card);
});

let modoOscuro = true;

if (modoOscuro) {
  document.body.classList.add("oscuro");
} else {
  document.body.classList.remove("oscuro");
}
```

---

## Etapa 5. De NodeList a array

`querySelectorAll` devuelve una NodeList. Tiene `forEach`, pero no `map` ni `filter`. `Array.from` la convierte en un array y permite usar todos los métodos de arrays sobre elementos de la página. En esta etapa se trabaja sobre las cards ya creadas: se eligen las de una categoría, se destacan y se elimina otra.

### De NodeList a array

Array.from

```javascript
const todas = document.querySelectorAll(".card");

console.log(todas.length);
console.log(Array.isArray(todas));
console.log(typeof todas.forEach);
console.log(typeof todas.map);

const arrayTodas = Array.from(todas);

console.log(Array.isArray(arrayTodas));
console.log(typeof arrayTodas.map);
```

**Salida en la consola:**
```
6
false
function
undefined
true
function
```

### Leer un dato de cada card

map con querySelector

- `card.querySelector(".categoria")` busca dentro de cada card, no en toda la página.
- `textContent` devuelve el texto del elemento.
- `map` devuelve un array nuevo con un texto por cada card.

```javascript
const cardsArray = Array.from(document.querySelectorAll(".card"));

const categorias = cardsArray.map(card => {
  return card.querySelector(".categoria").textContent;
});

console.log(categorias);
```

**Salida en la consola:**
```
[
  'periféricos',
  'periféricos',
  'pantallas',
  'periféricos',
  'computadoras',
  'accesorios'
]
```

### Elegir las cards de una categoría

filter

- El callback devuelve `true` si la categoría de la card coincide con la elegida.
- `filter` devuelve un array nuevo solo con esas cards.

```javascript
const categoriaElegida = "periféricos";

const elegidas = cardsArray.filter(card => {
  return card.querySelector(".categoria").textContent === categoriaElegida;
});

console.log(elegidas.length);
```

**Salida en la consola:**
```
3
```

### Destacar las cards elegidas

forEach y classList.add

Es el código de los pasos anteriores reunido en el proyecto. Al final se recorre el array de cards elegidas y a cada una se le agrega la clase `oferta`. Su estilo se escribe en `styles.css`.

```javascript
const categoriaElegida = "periféricos";
const cards = Array.from(document.querySelectorAll(".card"));

const elegidas = cards.filter(card => {
  return card.querySelector(".categoria").textContent === categoriaElegida;
});

elegidas.forEach(card => {
  card.classList.add("oferta");
});
```

**styles.css**
```css
.card.oferta {
  background: #fff4d6;
  border-color: #e0a526;
}

body.oscuro .card.oferta {
  background: #3a2f12;
  border-color: #e0a526;
}
```

### Eliminar con remove()

Quitar cards del DOM

`remove()` elimina el elemento de la página. Al volver a consultar con `querySelectorAll`, la card ya no aparece. Se eliminan las cards de la categoría "accesorios".

```javascript
const cards = Array.from(document.querySelectorAll(".card"));

const accesorios = cards.filter(card => {
  return card.querySelector(".categoria").textContent === "accesorios";
});

accesorios.forEach(card => {
  card.remove();
});

console.log(document.querySelectorAll(".card").length);
```

**Salida en la consola:**
```
5
```

### Código completo final

script.js

```javascript
const tituloPagina = document.getElementById("titulo");
const contenedor = document.getElementById("contenedor-productos");
const subtitulo = document.querySelector(".subtitulo");

const catalogo = [
  { titulo: "Teclado mecánico", precio: 45000, categoria: "periféricos", descripcion: "Switches rojos" },
  { titulo: "Mouse inalámbrico", precio: 18000, categoria: "periféricos", descripcion: "Sensor de 1600 DPI" },
  { titulo: "Monitor 24 pulgadas", precio: 220000, categoria: "pantallas", descripcion: "Panel IPS Full HD" },
  { titulo: "Webcam HD", precio: 32000, categoria: "periféricos", descripcion: "Resolución 1080p" },
  { titulo: "Notebook 15 pulgadas", precio: 850000, categoria: "computadoras", descripcion: "16 GB de RAM y SSD de 512 GB" },
  { titulo: "Pad mouse", precio: 6000, categoria: "accesorios", descripcion: "Superficie de tela" },
];

function crearCard(producto) {
  const card = document.createElement("div");
  card.className = "card";

  const nombre = document.createElement("h3");
  nombre.textContent = producto.titulo;

  const categoria = document.createElement("p");
  categoria.className = "categoria";
  categoria.textContent = producto.categoria;

  const precio = document.createElement("p");
  precio.textContent = "$" + producto.precio;

  const descripcion = document.createElement("p");
  descripcion.textContent = producto.descripcion;

  card.appendChild(nombre);
  card.appendChild(categoria);
  card.appendChild(precio);
  card.appendChild(descripcion);

  // Los productos de más de $100000 se destacan
  if (producto.precio > 100000) {
    card.classList.add("destacada");
  }

  return card;
}

catalogo.forEach(producto => {
  const card = crearCard(producto);
  contenedor.appendChild(card);
});

let modoOscuro = true;

if (modoOscuro) {
  document.body.classList.add("oscuro");
} else {
  document.body.classList.remove("oscuro");
}

// Etapa 5: De NodeList a array
const cards = Array.from(document.querySelectorAll(".card"));

// Leer categorías
const categorias = cards.map(card => card.querySelector(".categoria").textContent);
console.log("Categorías:", categorias);

// Filtrar periféricos y destacarlos
const categoriaElegida = "periféricos";
const elegidas = cards.filter(card => {
  return card.querySelector(".categoria").textContent === categoriaElegida;
});

elegidas.forEach(card => {
  card.classList.add("oferta");
});

// Eliminar accesorios
const accesorios = cards.filter(card => {
  return card.querySelector(".categoria").textContent === "accesorios";
});

accesorios.forEach(card => {
  card.remove();
});

console.log("Cards restantes:", document.querySelectorAll(".card").length);
```