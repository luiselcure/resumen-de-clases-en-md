# Consumo de API REST con fetch

Clase 14. Qué es una API REST, cómo trabaja JavaScript sin esperar respuestas (asincronía), cómo pedir datos con `fetch()`, cómo manejar errores y cómo dibujar las cards del catálogo con template literals. Cada tema tiene el código, su resultado y, cuando corresponde, una prueba en vivo.

## Etapa 1. API REST y JSON

Hasta ahora los productos estaban escritos en el propio código, en el array del catálogo. Con una API, esos datos viven en un servidor y la página los pide cuando los necesita.

### Qué es una API REST

Una URL que entrega datos

Una API es un conjunto de URLs a las que una aplicación puede hacer pedidos para obtener o enviar datos. REST es la forma de organizar esos pedidos sobre HTTP: cada URL representa un recurso, por ejemplo `/products`, y el método HTTP indica qué se quiere hacer. En esta clase solo se usa `GET`, que pide datos.

- **Comunicación estructurada:** dos sistemas intercambian información de forma eficiente, en un formato acordado.
- **Obtención de datos:** la aplicación obtiene y envía datos a un servidor.
- **Experiencias dinámicas:** el contenido se actualiza sin recargar la página.

### Áreas y ejemplos de APIs

| Área | Ejemplos | Qué ofrece la API |
|------|----------|-------------------|
| Redes sociales | Facebook, Twitter, Instagram | Acceso a perfiles y publicaciones. |
| E-commerce | Amazon, eBay | Integrar productos en tiendas externas. |
| Mapas | Google Maps, OpenStreetMap | Información geográfica en tiempo real. |
| Pagos y autenticación | PayPal, Stripe, MercadoPago | Gestionar pagos. |
| Entretenimiento | Spotify, YouTube | Integrar contenido musical o audiovisual. |

### JSON frente a XML

El formato en que las APIs devuelven los datos

Los mismos datos se pueden escribir en XML o en JSON. Hoy casi todas las APIs usan JSON.

**datos.xml**
```xml
<producto>
  <titulo>Mochila</titulo>
  <precio>109.95</precio>
</producto>
```

**datos.json**
```json
{ "titulo": "Mochila", "precio": 109.95 }
```

- **Ligereza:** JSON es más liviano, lo que permite transferencias más rápidas.
- **Compatibilidad:** su sintaxis es la de un objeto de JavaScript, así que se convierte directamente en uno.
- **Legibilidad:** es menos verboso, el código queda más claro.

Esa conversión es la misma que se usó con `JSON.parse` en `localStorage`: el texto JSON pasa a ser un objeto con el que se trabaja con la notación de punto.

```javascript
const texto = '{"titulo":"Mochila","precio":109.95}';
const producto = JSON.parse(texto);

console.log(producto.titulo);
console.log(producto.precio);
```

**Resultado en la consola:**
```
Mochila
109.95
```

### La respuesta de fakestoreapi

Qué devuelve la URL que se usa en la clase

`https://fakestoreapi.com/products` es un sitio que simula una API REST de una tienda. Al pedir esa URL devuelve un array de objetos, uno por producto. Este es uno de ellos, con algunos de sus campos:

```json
{
  "id": 1,
  "title": "Fjallraven - Foldsack No. 1 Backpack, Fits 15 Laptops",
  "price": 109.95,
  "category": "men's clothing",
  "image": "https://fakestoreapi.com/img/..."
}
```

Cada producto trae además otros campos, como `description` y `rating`. Los que se usan hoy para dibujar las cards son `title`, `price` e `image`, los mismos nombres que ya tiene el proyecto.

---

## Etapa 2. Asincronía

Una tarea asíncrona es la que tarda en terminar, como pedir datos a un servidor. JavaScript no se queda esperando: sigue ejecutando el resto del código y retoma la tarea cuando el resultado llega.

### El orden de ejecución

Qué pasa con el código que viene después

`setTimeout` funciona como una tarea asíncrona: su función se ejecuta cuando pasa el tiempo indicado, pero el código que sigue no la espera.

```javascript
console.log("1. Inicio");

setTimeout(() => {
  console.log("2. Respuesta del servidor");
}, 2000);

console.log("3. Fin");
```

**Resultado en la consola:**
```
1. Inicio
3. Fin
2. Respuesta del servidor   (aparece 2 segundos después)
```

El orden de salida es 1, 3 y 2. Cuando el código llegó a `console.log("3. Fin")`, la función de `setTimeout` todavía no se había ejecutado.

### Por qué la web necesita asincronía

La página no se congela mientras espera

Un servidor puede responder en décimas de segundo o tardar varios segundos. Si JavaScript esperara cada respuesta sin hacer nada más, el sitio quedaría congelado: no respondería a clics ni al desplazamiento hasta que lleguen los datos.

- Con asincronía, el código sigue ejecutándose mientras la tarea está pendiente.
- Cuando el resultado llega, se ejecuta la función que se dejó preparada.

### Promesas: el resultado que llega después

Qué devuelve fetch y cómo se usa su resultado

`fetch()` no devuelve los datos. Devuelve una promesa: un objeto que representa un resultado que todavía no llegó.

| Estado | Significa |
|--------|-----------|
| Pendiente | La solicitud está en curso. |
| Cumplida | El resultado llegó. |
| Rechazada | Hubo un error. |

Con `.then(función)` se indica qué hacer cuando la promesa se cumple, y con `.catch(función)`, qué hacer cuando se rechaza.

```javascript
const promesa = fetch('https://fakestoreapi.com/products');
console.log(promesa);
```

**Resultado en la consola:**
```
Promise {<pending>}
```

---

## Etapa 3. fetch()

`fetch()` es la función del navegador para hacer solicitudes HTTP. No requiere instalar nada.

### Qué permite hacer fetch

- **Solicitudes HTTP:** realiza solicitudes asíncronas a una API.
- **Experiencia mejorada:** obtiene datos sin recargar la página.
- **Procesamiento de la respuesta:** convierte los datos recibidos en objetos JSON para manejarlos con facilidad.

### Ejemplo básico de fetch()

then, then y catch

```javascript
fetch('https://fakestoreapi.com/products')
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error('Error al obtener datos:', error));
```

**Resultado en la consola:**
```
Un array con un objeto por producto.
```

| Parte | Qué hace |
|-------|----------|
| `fetch(url)` | Hace la petición a la API y devuelve una promesa. |
| `.then(response => response.json())` | Cuando la API responde, convierte los datos a JSON. |
| `.then(data => ...)` | Recibe los datos ya convertidos. Aquí se muestran en la consola. |
| `.catch(error => ...)` | Se ejecuta si hay un error, por ejemplo si la API no responde. |

### Procesar la respuesta en JSON

Por qué hay dos then

`response.json()` convierte el cuerpo de la respuesta, que llega como texto, en un objeto de JavaScript. Esa conversión también es asíncrona y devuelve otra promesa, por eso hay un segundo `.then`: el primero recibe la respuesta y el segundo recibe los datos ya convertidos.

```javascript
fetch('https://fakestoreapi.com/products')
  .then(response => response.json())
  .then(data => {
    // Aquí se procesan los datos obtenidos y se integran en el DOM
  });
```

Dentro del segundo `.then` es donde se dibujan las cards, como se ve en la etapa 5.

---

## Etapa 4. Manejo de errores

Una solicitud puede fallar por dos motivos distintos: el servidor responde con un error, o la comunicación no llega a completarse. En los dos casos el usuario tiene que recibir un mensaje claro.

### Códigos de error HTTP

Errores 400 y errores 500

| Código | Tipo | Significado |
|--------|------|-------------|
| 200 | Éxito | La solicitud se resolvió correctamente. |
| 401 | Error 400 | No autorizado: faltan permisos. |
| 404 | Error 400 | No encontrado: la URL o el recurso no existe. |
| 500 | Error 500 | Problema interno del servidor. |

- **Errores 400:** problemas con la solicitud, como parámetros incorrectos o falta de permisos.
- **Errores 500:** problemas en el servidor. Son más difíciles de predecir porque ocurren del lado del servidor.

### response.ok y throw

Por qué .catch solo no alcanza

Cuando el servidor responde un 404 o un 500, la respuesta llegó igual: `fetch` considera que la comunicación funcionó y la promesa se cumple. `.catch` solo atrapa errores de comunicación, como no tener conexión. Por eso hay que revisar `response.ok`, que vale `false` cuando el status es 400 o 500.

```javascript
fetch('https://fakestoreapi.com/products')
  .then(response => {
    if (!response.ok) {
      throw new Error(`HTTP error! Status: ${response.status}`);
    }
    return response.json();
  })
  .then(data => {
    // Procesamiento de datos
  })
  .catch(error => {
    console.error('Error en la comunicación con la API:', error);
    // Aquí podrías mostrar un mensaje de error al usuario
  });
```

- Se hace la petición con `fetch`.
- Se revisa `response.ok`. Si es `false`, se lanza un error con `throw new Error(...)` y el flujo pasa al `.catch`.
- Si está bien, se transforma la respuesta con `response.json()`.
- El `.catch` captura cualquier problema: los errores de comunicación y los que se lanzaron con `throw`.

Sin la comprobación de `response.ok`, un 404 seguiría por los `.then` como si todo hubiera salido bien.

---

## Etapa 5. Cards con template literals

Es el mismo catálogo de las clases anteriores, pero los productos ahora llegan de la API. Para dibujarlos se necesita un contenedor en el HTML, un texto con la card de cada producto y `innerHTML` para insertarlos.

**index.html**
```html
<div id="productos-container"></div>
```

### Template literals

Backticks, interpolación y varias líneas

Un template literal se escribe con comillas invertidas (backticks) en lugar de comillas simples o dobles. Permite dos cosas que las comillas comunes no:

- Insertar el valor de una variable o de una expresión con `${...}`, sin concatenar.
- Escribir un texto en varias líneas, lo que resulta cómodo para armar HTML.

```javascript
const nombre = "Mochila";
const precio = 109.95;

// Con concatenación
console.log("Producto: " + nombre + " - $" + precio);

// Con template literal
console.log(`Producto: ${nombre} - $${precio}`);

// Dentro de ${} puede ir cualquier expresión
console.log(`Con 10 de descuento: $${precio - 10}`);
```

**Resultado en la consola:**
```
Producto: Mochila - $109.95
Producto: Mochila - $109.95
Con 10 de descuento: $99.95
```

En `$${precio}` el primer `$` es el símbolo de pesos, que se escribe tal cual, y el segundo abre la interpolación.

### Una card con un producto

El template literal con la estructura de la card

Una card es un texto HTML en el que los datos del producto se insertan con `${...}`. Se asigna a `innerHTML` del contenedor y el navegador lo convierte en elementos.

```javascript
const contenedor = document.getElementById('productos-container');

const producto = { title: "Mochila", price: 109.95, image: "mochila.png" };

contenedor.innerHTML = `
  <article class="card">
    <img src="${producto.image}" alt="${producto.title}">
    <h3>${producto.title}</h3>
    <p>$${producto.price}</p>
  </article>
`;
```

La misma card con `createElement`, como en la clase 12, necesita una línea por cada elemento y por cada propiedad:

```javascript
const card = document.createElement('article');
card.className = 'card';

const img = document.createElement('img');
img.src = producto.image;
img.alt = producto.title;

const titulo = document.createElement('h3');
titulo.textContent = producto.title;

const precio = document.createElement('p');
precio.textContent = '$' + producto.price;

card.appendChild(img);
card.appendChild(titulo);
card.appendChild(precio);
contenedor.appendChild(card);
```

### map para toda la lista

Una card por producto y join('')

Para dibujar todos los productos se usa `map`: recorre el array y devuelve otro array, con un texto de card por cada producto. `innerHTML` espera un solo texto. Si recibe un array, lo convierte en texto separando los elementos con comas, y esas comas aparecen en la página. `join('')` une los textos sin ningún separador.

```javascript
const productos = [
  { title: "Mochila", price: 109.95 },
  { title: "Remera", price: 22.3 },
  { title: "Campera", price: 55.99 }
];

const cards = productos.map(p => `<h3>${p.title}</h3>`);

console.log(cards.length);
console.log(cards.join(''));
console.log(cards.toString());
```

**Resultado en la consola:**
```
3
<h3>Mochila</h3><h3>Remera</h3><h3>Campera</h3>
<h3>Mochila</h3>,<h3>Remera</h3>,<h3>Campera</h3>
```

La última línea muestra lo que haría `innerHTML` si se le pasara el array sin `join`.

### Cards con los datos de la API

fetch, map e innerHTML en una sola cadena

Se junta todo: `fetch` pide los productos, el segundo `.then` recibe el array, `map` arma el texto de cada card y `innerHTML` las inserta en el contenedor.

```javascript
const contenedor = document.getElementById('productos-container');

fetch('https://fakestoreapi.com/products')
  .then(response => response.json())
  .then(productos => {
    contenedor.innerHTML = productos.map(producto => `
      <article class="card">
        <img src="${producto.image}" alt="${producto.title}">
        <h3>${producto.title}</h3>
        <p>$${producto.price}</p>
      </article>
    `).join('');
  });
```

### Con manejo de errores

Un mensaje para el usuario cuando algo falla

Se agrega lo visto en la etapa 4. Si la solicitud falla, el `.catch` reemplaza el contenido del contenedor por un mensaje.

```javascript
fetch('https://fakestoreapi.com/products')
  .then(response => {
    if (!response.ok) {
      throw new Error(`HTTP error! Status: ${response.status}`);
    }
    return response.json();
  })
  .then(productos => {
    contenedor.innerHTML = productos.map(producto => `
      <article class="card">
        <img src="${producto.image}" alt="${producto.title}">
        <h3>${producto.title}</h3>
        <p>$${producto.price}</p>
      </article>
    `).join('');
  })
  .catch(error => {
    console.error('Error en la comunicación con la API:', error);
    contenedor.innerHTML = '<p>No pudimos cargar los productos.</p>';
  });
```

### Errores frecuentes

Qué revisar cuando las cards no se ven bien

- Usar comillas simples o dobles en lugar de backticks: `${producto.title}` aparece como texto literal en la página.
- Olvidar `.join('')`: aparecen comas entre las cards.
- Escribir mal el id del contenedor: `getElementById` devuelve `null` y falla al asignar `innerHTML`.
- Escribir el nombre de un campo distinto al de la API (`producto.titulo` en lugar de `producto.title`): la card muestra `undefined`.

---

## Etapa 6. Resumen

| Tema | Idea principal |
|------|----------------|
| API REST | Una URL que devuelve datos, en general en JSON. |
| Asincronía | El código sigue ejecutándose y el resultado llega después. |
| `fetch()` | Pide datos a una URL y devuelve una promesa. |
| `.then` y `.catch` | Qué hacer cuando la promesa se cumple y cuando se rechaza. |
| `response.ok` | Detecta las respuestas 400 y 500, que `.catch` no atrapa por sí solo. |
| Template literals | Insertan datos en un texto HTML con `${...}`. |
| `map`, `join('')` e `innerHTML` | Arman las cards de toda la lista y las insertan en el contenedor. |