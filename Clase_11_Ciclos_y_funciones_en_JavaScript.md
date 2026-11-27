# Ciclos y funciones en JavaScript

Material de apoyo para explicar la clase. Cada tema es un desplegable con la explicación, el código de ejemplo y lo que muestra la consola.

## 1. Ciclos (~30 min)

Un ciclo repite un bloque de código mientras se cumpla una condición. En los ejemplos se combina con `if / else` para decidir qué hacer en cada vuelta.

### Tipos de ciclos

| Ciclo | Cuándo usarlo |
|-------|---------------|
| `for` | Se conoce de antemano la cantidad de repeticiones. |
| `while` | Se repite hasta que algo cambie. Puede no ejecutarse ninguna vez. |
| `do...while` | Igual que while, pero se ejecuta al menos una vez. |
| `for...of` | Recorrer los elementos de un array. |
| `for...in` | Recorrer las propiedades (claves) de un objeto. |

### for

Repetir una cantidad conocida de veces (esencial)

Tiene tres partes separadas por punto y coma:
- inicio: `let i = 1` crea el contador.
- condición: `i <= 5` el ciclo continúa mientras sea verdadera.
- actualización: `i++` suma 1 al terminar cada vuelta.

```javascript
for (let i = 1; i <= 5; i++) {
  console.log("Vuelta " + i);
}
```

**Salida en la consola:**
```
Vuelta 1
Vuelta 2
Vuelta 3
Vuelta 4
Vuelta 5
```

**Patrón contador:** una variable fuera del ciclo que aumenta según una condición. `i % 2` devuelve el resto de dividir por 2.

```javascript
let pares = 0;
let impares = 0;

for (let i = 1; i <= 10; i++) {
  if (i % 2 === 0) {
    pares++;
  } else {
    impares++;
  }
}

console.log("Pares:", pares);
console.log("Impares:", impares);
```

**Salida en la consola:**
```
Pares: 5
Impares: 5
```

### while

Repetir hasta que la condición deje de cumplirse

Se usa cuando no se sabe cuántas vueltas habrá.
- La condición se evalúa antes de cada vuelta; si es falsa desde el inicio, el bloque no se ejecuta nunca.
- Algo dentro del bloque debe modificar la condición. Si no, el ciclo es infinito y la página se bloquea.

```javascript
let saldo = 100;
let meses = 0;

while (saldo < 1000) {
  saldo = saldo * 2;
  meses++;
}

console.log("Meses necesarios:", meses);
console.log("Saldo final:", saldo);
```

**Salida en la consola:**
```
Meses necesarios: 4
Saldo final: 1600
```

### do...while

Igual que while, pero se ejecuta al menos una vez

La condición se evalúa al final de cada vuelta. Aunque sea falsa desde el principio, el bloque se ejecuta una vez.

```javascript
let n = 10;

do {
  console.log("Se ejecuta una vez, aunque n no sea menor que 5");
} while (n < 5);
```

**Salida en la consola:**
```
Se ejecuta una vez, aunque n no sea menor que 5
```

### break y continue

Saltar una vuelta o cortar el ciclo

`continue` salta a la siguiente vuelta. `break` termina el ciclo por completo.

```javascript
for (let i = 1; i <= 10; i++) {
  if (i === 3) continue;  // salta la vuelta 3
  if (i === 6) break;     // corta el ciclo en 6
  console.log(i);
}
```

**Salida en la consola:**
```
1
2
4
5
```

### Recorrer arrays

for y for...of

Un array se recorre con `for` usando el índice, o con `for...of`, que entrega directamente cada elemento.

```javascript
const frutas = ["manzana", "banana", "pera"];

// for clásico: se accede por índice
for (let i = 0; i < frutas.length; i++) {
  console.log(i, frutas[i]);
}

// for...of: se obtiene cada elemento directamente
for (const fruta of frutas) {
  console.log(fruta);
}
```

**Salida en la consola:**
```
0 manzana
1 banana
2 pera
manzana
banana
pera
```

**Patrón acumulador:** una variable que va acumulando un resultado durante el ciclo. Aquí, la suma y el promedio.

```javascript
const notas = [7, 4, 9, 5, 10];
let suma = 0;

for (const nota of notas) {
  suma += nota;   // equivale a suma = suma + nota
}

console.log("Suma:", suma);
console.log("Promedio:", suma / notas.length);
```

**Salida en la consola:**
```
Suma: 35
Promedio: 7
```

**Array de objetos:** cada elemento es un objeto y se accede a sus datos con punto.

```javascript
const alumnos = [
  { nombre: "Ana", nota: 8 },
  { nombre: "Luis", nota: 4 },
  { nombre: "Marta", nota: 6 },
];

for (const alumno of alumnos) {
  if (alumno.nota >= 6) {
    console.log(alumno.nombre + ": aprobado");
  } else {
    console.log(alumno.nombre + ": desaprobado");
  }
}
```

**Salida en la consola:**
```
Ana: aprobado
Luis: desaprobado
Marta: aprobado
```

### Recorrer objetos

for...in

Un objeto no tiene índices. Con `for...in`, la variable toma el nombre de cada propiedad y `objeto[clave]` devuelve su valor.

```javascript
const persona = { nombre: "Ana", edad: 30, ciudad: "Buenos Aires" };

for (const clave in persona) {
  console.log(clave + ": " + persona[clave]);
}
```

**Salida en la consola:**
```
nombre: Ana
edad: 30
ciudad: Buenos Aires
```

---

## 2. Funciones, arrow functions y callbacks (~45 min)

Una función es un bloque de código con nombre que se escribe una vez y se ejecuta todas las veces que haga falta. Las arrow functions y los callbacks son la base para los métodos de arrays de la sección siguiente.

### Declarar y llamar

Escribir una función y ejecutarla (esencial)

Declarar una función no la ejecuta. Se ejecuta cada vez que se la llama con su nombre y paréntesis.

```javascript
function saludar() {
  console.log("Hola, bienvenido a la clase");
}

saludar();
saludar();
```

**Salida en la consola:**
```
Hola, bienvenido a la clase
Hola, bienvenido a la clase
```

### Parámetros y return

Recibir datos y devolver un resultado (esencial)

- Parámetros: los nombres que recibe la función al declararla (`a`, `b`).
- Argumentos: los valores que se envían al llamarla (`3`, `4`).
- `return` devuelve un resultado y termina la función.

```javascript
function sumar(a, b) {
  return a + b;
}

const resultado = sumar(3, 4);
console.log(resultado);
console.log(sumar(10, 5));
```

**Salida en la consola:**
```
7
15
```

`console.log` solo muestra un valor en pantalla. `return` entrega el valor para guardarlo o usarlo en otra parte.

```javascript
function mostrarDoble(n) {
  console.log(n * 2);
}

function calcularDoble(n) {
  return n * 2;
}

const a = mostrarDoble(5);   // muestra 10, pero no devuelve nada
const b = calcularDoble(5);  // devuelve 10

console.log("a vale:", a);
console.log("b vale:", b);
```

**Salida en la consola:**
```
10
a vale: undefined
b vale: 10
```

Una función puede combinar condicionales, ciclos y arrays.

```javascript
function contarPares(numeros) {
  let cantidad = 0;
  for (const n of numeros) {
    if (n % 2 === 0) {
      cantidad++;
    }
  }
  return cantidad;
}

console.log(contarPares([1, 2, 3, 4, 5, 6]));
console.log(contarPares([7, 9, 11]));
```

**Salida en la consola:**
```
3
0
```

### Alcance de variables

Dónde existe cada variable

Una variable declarada dentro de una función solo existe dentro de ella.

```javascript
function calcular() {
  const secreto = 42;
  return secreto;
}

console.log(calcular());
console.log(typeof secreto);  // "undefined": no existe fuera de la función
```

**Salida en la consola:**
```
42
undefined
```

### Funciones anónimas

Una función guardada en una variable

En JavaScript una función es un valor: se puede guardar en una variable y, más adelante, pasar a otra función. Una función sin nombre propio se llama anónima.

```javascript
const multiplicar = function (a, b) {
  return a * b;
};

console.log(multiplicar(3, 4));
console.log(typeof multiplicar);
```

**Salida en la consola:**
```
12
function
```

### Arrow functions

Forma abreviada de escribir funciones (esencial)

Se elimina la palabra `function` y se agrega `=>`. Reglas de simplificación:
- Si el cuerpo es una sola expresión, se omiten las llaves y el `return` (return implícito).
- Con un solo parámetro, los paréntesis son opcionales.
- Sin parámetros, los paréntesis son obligatorios.
- Si se usan llaves, el `return` vuelve a ser obligatorio.

```javascript
// 1. Función anónima tradicional
const sumar1 = function (a, b) {
  return a + b;
};

// 2. Arrow function con llaves y return
const sumar2 = (a, b) => {
  return a + b;
};

// 3. Una sola expresión: sin llaves y sin return
const sumar3 = (a, b) => a + b;

// 4. Un solo parámetro: paréntesis opcionales
const duplicar = n => n * 2;

// 5. Sin parámetros: paréntesis obligatorios
const saludar = () => "Hola";

console.log(sumar1(2, 3), sumar2(2, 3), sumar3(2, 3));
console.log(duplicar(5));
console.log(saludar());
```

**Salida en la consola:**
```
5 5 5
10
Hola
```

### Callbacks

Una función que se pasa como argumento a otra (esencial)

- Un callback es una función que se envía como argumento a otra función.
- La función que lo recibe decide cuándo y con qué datos ejecutarlo.
- Los métodos de arrays (`forEach`, `map`, `filter`...) y los eventos del DOM (`addEventListener`) funcionan con callbacks.

```javascript
function operar(a, b, operacion) {
  return operacion(a, b);
}

// Cada llamada envía una arrow function distinta como callback
console.log(operar(6, 3, (x, y) => x + y));
console.log(operar(6, 3, (x, y) => x * y));
console.log(operar(6, 3, (x, y) => x - y));
```

**Salida en la consola:**
```
9
18
3
```

Así funciona un método como `forEach` por dentro: recorre y ejecuta el callback con cada elemento.

```javascript
function repetir(veces, accion) {
  for (let i = 1; i <= veces; i++) {
    accion(i);
  }
}

repetir(3, (numero) => {
  console.log("Ejecución número " + numero);
});
```

**Salida en la consola:**
```
Ejecución número 1
Ejecución número 2
Ejecución número 3
```

Otro callback habitual: `setTimeout` ejecuta la función después de un tiempo (en milisegundos).

```javascript
console.log("Inicio");

setTimeout(() => {
  console.log("Esto se ejecuta 2 segundos después");
}, 2000);

console.log("Fin");

// Orden de salida: "Inicio", "Fin" y, 2 segundos después, el mensaje del callback
```

---

## 3. Métodos de arrays con callbacks (~45 min)

Son métodos propios de los arrays que reciben un callback y lo ejecutan con cada elemento. Reemplazan a la mayoría de los ciclos al trabajar con listas, y son la base para mostrar listas en el DOM y para procesar datos que llegan de una API.

| Método | Devuelve | Se usa para |
|--------|----------|-------------|
| `forEach` | nada (undefined) | Ejecutar una acción con cada elemento. |
| `map` | un nuevo array del mismo largo | Transformar cada elemento. |
| `filter` | un nuevo array con los que cumplen | Seleccionar elementos. |
| `find` | el primer elemento que cumple | Buscar un elemento. |
| `some / every` | true o false | Verificar si alguno o todos cumplen. |
| `reduce` | un único valor | Acumular un resultado (sumas, totales). |
| `sort` | el mismo array, ordenado | Ordenar con un criterio. |

### forEach

Ejecutar una acción con cada elemento (esencial)

- El callback recibe cada elemento y, opcionalmente, su índice.
- No devuelve nada: sirve para ejecutar acciones (mostrar, agregar eventos), no para construir un nuevo array.
- No admite `break` ni `continue`; para cortar antes, usar `for` o `for...of`.

```javascript
const notas = [7, 4, 9, 5, 10];

notas.forEach((nota, indice) => {
  console.log("Nota " + (indice + 1) + ": " + nota);
});
```

**Salida en la consola:**
```
Nota 1: 7
Nota 2: 4
Nota 3: 9
Nota 4: 5
Nota 5: 10
```

```javascript
const alumnos = [
  { nombre: "Ana", nota: 8 },
  { nombre: "Luis", nota: 4 },
  { nombre: "Marta", nota: 6 },
];

alumnos.forEach(alumno => {
  console.log(alumno.nombre + " obtuvo " + alumno.nota);
});
```

**Salida en la consola:**
```
Ana obtuvo 8
Luis obtuvo 4
Marta obtuvo 6
```

### map

Transformar cada elemento en otro (esencial)

Devuelve un nuevo array con el resultado del callback para cada elemento. El array original no se modifica.

```javascript
const precios = [1000, 2500, 4000];

const conDescuento = precios.map(precio => precio - 200);

console.log(conDescuento);
console.log(precios);  // el original no cambia
```

**Salida en la consola:**
```
[ 800, 2300, 3800 ]
[ 1000, 2500, 4000 ]
```

Con objetos, `map` permite extraer un dato o crear objetos nuevos. Si el callback devuelve un objeto con arrow function, el objeto va entre paréntesis.

```javascript
const alumnos = [
  { nombre: "Ana", nota: 8 },
  { nombre: "Luis", nota: 4 },
  { nombre: "Marta", nota: 6 },
];

// Extraer un solo dato
const nombres = alumnos.map(alumno => alumno.nombre);
console.log(nombres);

// Crear un objeto nuevo por cada elemento
const conEstado = alumnos.map(alumno => ({
  nombre: alumno.nombre,
  aprobado: alumno.nota >= 6
}));
console.log(conEstado);
```

**Salida en la consola:**
```
[ 'Ana', 'Luis', 'Marta' ]
[
  { nombre: 'Ana', aprobado: true },
  { nombre: 'Luis', aprobado: false },
  { nombre: 'Marta', aprobado: true }
]
```

### filter

Seleccionar los elementos que cumplen una condición (esencial)

El callback devuelve true o false. El resultado es un nuevo array solo con los elementos para los que devolvió true.

```javascript
const notas = [7, 4, 9, 5, 10];

const aprobadas = notas.filter(nota => nota >= 6);

console.log(aprobadas);
console.log(aprobadas.length);
```

**Salida en la consola:**
```
[ 7, 9, 10 ]
3
```

```javascript
const libros = [
  { id: 1, titulo: "El Aleph", autor: "Borges", precio: 8000 },
  { id: 2, titulo: "Rayuela", autor: "Cortázar", precio: 12000 },
  { id: 3, titulo: "Ficciones", autor: "Borges", precio: 9000 },
];

const deBorges = libros.filter(libro => libro.autor === "Borges");
console.log(deBorges);

const economicos = libros.filter(libro => libro.precio < 10000);
console.log(economicos.length);
```

**Salida en la consola:**
```
[
  { id: 1, titulo: 'El Aleph', autor: 'Borges', precio: 8000 },
  { id: 3, titulo: 'Ficciones', autor: 'Borges', precio: 9000 }
]
2
```

### find y findIndex

Buscar un elemento (si alcanza el tiempo)

`find` devuelve el primer elemento que cumple la condición, o `undefined` si ninguno cumple. `findIndex` devuelve su posición, o -1.

```javascript
const libros = [
  { id: 1, titulo: "El Aleph", autor: "Borges", precio: 8000 },
  { id: 2, titulo: "Rayuela", autor: "Cortázar", precio: 12000 },
  { id: 3, titulo: "Ficciones", autor: "Borges", precio: 9000 },
];

const rayuela = libros.find(libro => libro.id === 2);
console.log(rayuela);

const noExiste = libros.find(libro => libro.id === 99);
console.log(noExiste);

console.log(libros.findIndex(libro => libro.id === 3));
```

**Salida en la consola:**
```
{ id: 2, titulo: 'Rayuela', autor: 'Cortázar', precio: 12000 }
undefined
2
```

### some, every e includes

Verificar condiciones (si alcanza el tiempo)

- `some`: devuelve true si al menos un elemento cumple.
- `every`: devuelve true si todos cumplen.
- `includes`: indica si el array contiene un valor exacto (no recibe callback).

```javascript
const notas = [7, 4, 9, 5, 10];

console.log(notas.some(n => n < 5));    // ¿alguna menor que 5?
console.log(notas.every(n => n >= 4));  // ¿todas mayores o iguales a 4?
console.log(notas.every(n => n >= 6));  // ¿todas mayores o iguales a 6?
console.log(notas.includes(9));         // ¿contiene el 9?
```

**Salida en la consola:**
```
true
true
false
true
```

### reduce

Acumular un resultado único (esencial)

El callback recibe el acumulador (`total`) y el elemento actual. Lo que devuelve en cada vuelta pasa a ser el nuevo acumulador. El segundo argumento de `reduce` (`0`) es el valor inicial.

```javascript
const notas = [7, 4, 9, 5, 10];

// Mostrar cómo avanza el acumulador en cada vuelta
notas.reduce((total, nota) => {
  console.log("total:", total, "nota:", nota);
  return total + nota;
}, 0);
```

**Salida en la consola:**
```
total: 0 nota: 7
total: 7 nota: 4
total: 11 nota: 9
total: 20 nota: 5
total: 25 nota: 10
```

```javascript
const notas = [7, 4, 9, 5, 10];
const suma = notas.reduce((total, nota) => total + nota, 0);
console.log("Suma:", suma);
console.log("Promedio:", suma / notas.length);

const libros = [
  { id: 1, titulo: "El Aleph", autor: "Borges", precio: 8000 },
  { id: 2, titulo: "Rayuela", autor: "Cortázar", precio: 12000 },
  { id: 3, titulo: "Ficciones", autor: "Borges", precio: 9000 },
];
const totalLibros = libros.reduce((acum, libro) => acum + libro.precio, 0);
console.log("Total:", totalLibros);
```

**Salida en la consola:**
```
Suma: 35
Promedio: 7
Total: 29000
```

### sort

Ordenar con un criterio (si alcanza el tiempo)

- Por defecto ordena como texto, lo que da resultados incorrectos con números.
- Para números se usa un callback comparador: `(a, b) => a - b` (ascendente) o `(a, b) => b - a` (descendente).
- `sort` modifica el array original. Para conservarlo, se ordena una copia con `[...array]`.

```javascript
const numeros = [10, 2, 33, 4];

console.log([...numeros].sort());                // como texto: no sirve para números
console.log([...numeros].sort((a, b) => a - b)); // ascendente
console.log([...numeros].sort((a, b) => b - a)); // descendente

const libros = [
  { id: 1, titulo: "El Aleph", autor: "Borges", precio: 8000 },
  { id: 2, titulo: "Rayuela", autor: "Cortázar", precio: 12000 },
  { id: 3, titulo: "Ficciones", autor: "Borges", precio: 9000 },
];

// Objetos por precio, de menor a mayor
const porPrecio = [...libros].sort((a, b) => a.precio - b.precio);
console.log(porPrecio.map(libro => libro.titulo));

// Texto: localeCompare respeta tildes y la ñ
const titulos = libros.map(libro => libro.titulo);
console.log(titulos.sort((a, b) => a.localeCompare(b)));
```

**Salida en la consola:**
```
[ 10, 2, 33, 4 ]
[ 2, 4, 10, 33 ]
[ 33, 10, 4, 2 ]
[ 'El Aleph', 'Ficciones', 'Rayuela' ]
[ 'El Aleph', 'Ficciones', 'Rayuela' ]
```

### Encadenar métodos

Combinar filter, map y reduce (esencial)

`filter` y `map` devuelven arrays, por lo que se puede llamar a otro método sobre su resultado. Cada paso hace una sola tarea.

```javascript
const libros = [
  { id: 1, titulo: "El Aleph", autor: "Borges", precio: 8000 },
  { id: 2, titulo: "Rayuela", autor: "Cortázar", precio: 12000 },
  { id: 3, titulo: "Ficciones", autor: "Borges", precio: 9000 },
];

// Títulos de los libros de Borges
const titulosBorges = libros
  .filter(libro => libro.autor === "Borges")
  .map(libro => libro.titulo);
console.log(titulosBorges);

// Total de los libros que cuestan menos de 12000
const total = libros
  .filter(libro => libro.precio < 12000)
  .map(libro => libro.precio)
  .reduce((acum, precio) => acum + precio, 0);
console.log(total);
```

**Salida en la consola:**
```
[ 'El Aleph', 'Ficciones' ]
17000
```

### Uso en el DOM

map, forEach y filter con elementos de la página (esencial)

- `map` + `join("")`: genera el HTML de una lista. `map` devuelve un array y `innerHTML` necesita un texto, por eso `join` los une.
- `forEach`: agrega eventos a varios elementos a la vez.
- `filter`: muestra solo los elementos que coinciden con lo que escribe el usuario.
- `querySelectorAll` devuelve una NodeList: admite `forEach`, pero no `map` ni `filter`. Para usarlos se convierte con `Array.from(...)`.

```javascript
const libros = [
  { id: 1, titulo: "El Aleph", autor: "Borges", precio: 8000 },
  { id: 2, titulo: "Rayuela", autor: "Cortázar", precio: 12000 },
  { id: 3, titulo: "Ficciones", autor: "Borges", precio: 9000 },
];

const lista = document.querySelector("#lista");
const buscador = document.querySelector("#buscador");

// map genera una lista de HTML y join la une en un solo texto
function mostrar(arrayLibros) {
  lista.innerHTML = arrayLibros
    .map(libro => `<li>${libro.titulo} - $${libro.precio} <button class="comprar">Comprar</button></li>`)
    .join("");

  // forEach asigna un evento a cada botón recién creado
  document.querySelectorAll(".comprar").forEach(boton => {
    boton.addEventListener("click", () => {
      console.log("Producto agregado");
    });
  });
}

mostrar(libros);

// filter muestra solo los libros que coinciden con lo escrito
buscador.addEventListener("input", () => {
  const texto = buscador.value.toLowerCase();
  const filtrados = libros.filter(libro => libro.titulo.toLowerCase().includes(texto));
  mostrar(filtrados);
});

// NodeList no tiene map: se convierte a array primero
const items = Array.from(document.querySelectorAll("li"));
const textos = items.map(li => li.textContent);
```