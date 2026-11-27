# Roadmap — qué sigue

Comisión 26125 · Talento Tech · Front-End JavaScript

El ecosistema Front-End desde donde terminamos hasta donde opera un desarrollador senior.

## Punto de partida — lo que ya saben

- HTML semántico
- CSS
- Flexbox
- Responsive
- Variables CSS
- Pseudo-clases
- JavaScript vanilla
- DOM
- Eventos
- Objetos · Arrays
- map · filter · reduce
- async/await
- fetch · API REST
- localStorage
- Módulos ES6
- Validación de formularios
- Modal · Toast
- Git · GitHub
- Deploy

---

## Nivel 1 — Herramientas y primer framework

### Node.js + npm (Entorno)

Node.js permite ejecutar JavaScript fuera del navegador. npm es el gestor de paquetes que viene con Node — permite instalar librerías, frameworks y herramientas de build con un solo comando. Sin Node.js no se puede usar React, Vue, Angular ni Vite.

**Cuándo lo vas a necesitar:** antes de instalar cualquier framework. Es el primer paso obligatorio.

📖 [Introducción a Node.js](https://nodejs.org/en/learn/getting-started/introduction-to-nodejs)

### Vite (Build)

Herramienta de build moderna que reemplaza abrir el HTML directamente en el navegador. Levanta un servidor de desarrollo con recarga automática, maneja módulos ES6, compila TypeScript y empaqueta el proyecto para producción. Es el estándar actual — viene integrado en los proyectos de React, Vue y Svelte.

**Cuándo lo vas a necesitar:** desde el primer proyecto con un framework. Prácticamente todos los proyectos modernos usan Vite o algo similar.

📖 [Vite — Getting Started](https://vitejs.dev/guide/)

### Figma (Diseño)

La herramienta de diseño UI más usada en la industria. Como desarrollador Front-End no es necesario saber diseñar desde cero, pero sí saber interpretar un diseño de Figma y traducirlo a HTML y CSS con precisión. Los equipos trabajan con diseñadores que entregan mockups en Figma — el dev los convierte en código.

**Cuándo lo vas a necesitar:** en cualquier equipo con un diseñador UX/UI. También es útil para hacer prototipos propios antes de codear.

📖 [Figma para desarrolladores](https://help.figma.com/hc/en-us/categories/360002042553-Figma-design)

### TypeScript (Lenguaje)

TypeScript es JavaScript con tipos estáticos. Permite definir qué tipo de dato espera una función, qué propiedades tiene un objeto y qué devuelve un método. El editor detecta errores antes de ejecutar el código. En equipos profesionales es prácticamente obligatorio — la mayoría de las ofertas laborales lo piden.

**Cuándo lo vas a necesitar:** en cuanto empieces a trabajar en equipo o con proyectos medianos. TypeScript es el estándar de la industria.

📖 [TypeScript en 5 minutos](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html)

### Sass / Tailwind CSS (Estilos)

Sass agrega variables, anidado, mixins y funciones al CSS — hace que las hojas de estilo grandes sean más organizadas y mantenibles. Tailwind CSS es el opuesto: en lugar de escribir CSS propio, se usan clases utilitarias directamente en el HTML. Son los dos enfoques más usados en producción hoy.

**Cuándo lo vas a necesitar:** en proyectos con mucho CSS. Tailwind es especialmente popular en proyectos con React y Next.js.

📖 [Sass Guide](https://sass-lang.com/guide/) · [Tailwind CSS](https://tailwindcss.com/docs/utility-first)

### Framework JavaScript — elegir uno y profundizarlo

Los tres tienen demanda laboral real. No hay una respuesta correcta — depende del mercado local, el tipo de empresa y el proyecto. Lo importante es conocer uno bien antes de saltar al siguiente.

| Framework | Características |
|-----------|-----------------|
| **React** (Más demandado) | Creado por Meta. El más usado globalmente y en Argentina. Enorme ecosistema de librerías. Componentes, props y useState como base. Casi obligatorio para startups y empresas de producto. |
| **Vue.js** (Muy usado en LATAM) | Muy popular en empresas latinoamericanas y agencias. Curva de aprendizaje más suave que React. Composition API similar a los hooks de React. Buena opción si el mercado local lo pide. |
| **Angular** (Corporativo) | Creado por Google. Domina en empresas grandes, bancos y corporaciones. Incluye todo desde el principio: routing, formularios, HTTP client. Más estructurado y opinado que React o Vue. |

📖 [React Docs](https://react.dev/learn) · [Vue.js Guide](https://vuejs.org/guide/introduction) · [Angular Docs](https://angular.dev/overview)

---

## Nivel 2 — Profundizar el framework elegido

### Hooks avanzados / Composition API (Framework)

El siguiente paso después del estado básico. `useEffect` sincroniza el componente con efectos externos (fetch, timers, eventos). `useContext` comparte datos entre componentes sin pasar props manualmente. Los custom hooks encapsulan lógica reutilizable. En Vue, el equivalente es la Composition API.

**Cuándo lo vas a necesitar:** en cuanto el proyecto tenga más de dos o tres componentes que necesiten compartir datos.

📖 [React Hooks reference](https://react.dev/reference/react/hooks) · [Vue Composition API](https://vuejs.org/guide/extras/composition-api-faq)

### Router (Navegación)

Sin un router, una SPA (Single Page Application) tiene una sola vista. React Router, Vue Router o el router de Angular permiten definir rutas — cada URL muestra un componente distinto sin recargar la página. También manejan rutas protegidas (que requieren login) y parámetros en la URL.

**Cuándo lo vas a necesitar:** en cualquier aplicación con más de una vista. Es uno de los primeros temas que aparece al aprender un framework.

📖 [React Router](https://reactrouter.com/start/library/installation) · [Vue Router](https://router.vuejs.org/guide/)

### Estado global (Arquitectura)

Cuando múltiples componentes necesitan acceder y modificar los mismos datos, el estado local ya no alcanza. Zustand (React) y Pinia (Vue) son las opciones modernas más simples. NgRx es el estándar en Angular. Redux sigue siendo muy usado en proyectos grandes con React.

**Cuándo lo vas a necesitar:** en apps con carrito de compras, autenticación o cualquier dato que múltiples componentes necesiten compartir.

📖 [Zustand](https://zustand.docs.pmnd.rs/getting-started/introduction) · [Pinia](https://pinia.vuejs.org/introduction.html)

### TanStack Query / SWR (Datos)

Manejar el ciclo de vida de los datos del servidor — loading, error, caché, revalidación — con `useEffect` y `useState` es tedioso y propenso a bugs. TanStack Query y SWR abstraen todo eso: hacen el fetch, guardan en caché, revalidan automáticamente y sincronizan el estado de la UI con los datos del servidor.

**Cuándo lo vas a necesitar:** en cualquier app que consuma una API con frecuencia. Simplifica enormemente el código de fetching.

📖 [TanStack Query](https://tanstack.com/query/latest/docs/framework/react/overview) · [SWR](https://swr.vercel.app/docs/getting-started)

### Testing (Calidad)

Jest y Vitest para tests unitarios de funciones y componentes. React Testing Library para testear componentes desde la perspectiva del usuario — lo que ve y lo que puede hacer. Playwright para tests end-to-end que simulan un usuario real navegando el sitio completo en un navegador real.

**Cuándo lo vas a necesitar:** en equipos con CI/CD. Los tests corren automáticamente antes de cada deploy para asegurar que nada se rompió.

📖 [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/) · [Playwright](https://playwright.dev/docs/intro)

---

## Nivel 3 — El ecosistema real

### Next.js / Nuxt (Meta-framework)

Next.js (React) y Nuxt (Vue) agregan server-side rendering, generación estática, rutas basadas en archivos y optimizaciones de performance por encima del framework base. Son el estándar actual para proyectos en producción — la mayoría de las empresas que usan React usan Next.js, no React solo.

**Cuándo lo vas a necesitar:** en proyectos que necesitan SEO, carga rápida o integración con bases de datos desde el servidor.

📖 [Next.js Docs](https://nextjs.org/docs) · [Nuxt Docs](https://nuxt.com/docs/getting-started/introduction)

### Segundo framework (Ampliar)

Una vez que dominan un framework, aprender un segundo es mucho más rápido. Los conceptos de componentes, estado, routing y ciclo de vida son los mismos — cambia la sintaxis. Si empezaron con React, Angular abre las puertas a empresas corporativas. Si empezaron con Vue, React amplía las oportunidades globales.

**Cuándo lo vas a necesitar:** cuando quieran ampliar el mercado laboral o cuando el trabajo lo requiera.

📖 [Angular Docs](https://angular.dev/overview) · [Vue.js Guide](https://vuejs.org/guide/introduction)

### React Native / Ionic (Mobile)

React Native permite construir apps móviles para iOS y Android usando React — los mismos conceptos de componentes y estado, pero renderizando elementos nativos en vez de HTML. Ionic es una alternativa agnóstica al framework que funciona con React, Vue o Angular y genera una WebView empaquetada como app.

**Cuándo lo vas a necesitar:** cuando quieran publicar en App Store o Google Play sin aprender Swift o Kotlin desde cero.

📖 [React Native Docs](https://reactnative.dev/docs/getting-started) · [Ionic Docs](https://ionicframework.com/docs)

### CI/CD con GitHub Actions (DevOps)

GitHub Actions automatiza tests y deploy. Cada push a main ejecuta los tests y si pasan, despliega la app automáticamente. Es el flujo real de los equipos — nadie hace deploy a mano. Vercel y Netlify ya tienen integración nativa con GitHub que hace esto con configuración mínima.

**Cuándo lo vas a necesitar:** en cualquier equipo con más de una persona o con releases frecuentes.

📖 [GitHub Actions + Vercel](https://docs.github.com/en/actions/use-cases-and-examples/deploying/deploying-to-vercel)

---

## Nivel 4 — Senior Front-End

### Arquitectura y micro-frontends (Arquitectura)

En aplicaciones muy grandes, un solo repositorio con todo el front se vuelve difícil de mantener. Los micro-frontends dividen la UI en módulos independientes que se despliegan por separado — cada equipo es dueño de su parte. Module Federation (Webpack) es la tecnología más usada para implementarlo.

**Cuándo lo vas a necesitar:** en empresas grandes con múltiples equipos trabajando sobre el mismo producto.

📖 [Martin Fowler — Micro Frontends](https://martinfowler.com/articles/micro-frontends.html)

### Performance avanzada (Optimización)

Core Web Vitals son las métricas de Google que miden la experiencia real del usuario: tiempo de carga, interactividad y estabilidad visual. Lazy loading carga imágenes y componentes solo cuando el usuario los necesita. Web Workers ejecutan código pesado en un hilo separado para no bloquear la UI. Lighthouse audita todo esto automáticamente.

**Cuándo lo vas a necesitar:** cuando el sitio empiece a tener problemas de carga o cuando el SEO y el ranking en Google importen.

📖 [Core Web Vitals](https://web.dev/explore/learn-core-web-vitals) · [Lighthouse](https://developer.chrome.com/docs/lighthouse/overview)

### Accesibilidad avanzada (A11y)

ARIA (Accessible Rich Internet Applications) permite describir el rol, estado y propiedades de los elementos interactivos para lectores de pantalla. La navegación por teclado, el contraste de colores y la jerarquía de encabezados son requisitos legales en muchos países y afectan directamente el SEO.

**Cuándo lo vas a necesitar:** en proyectos gubernamentales, educativos o de salud donde la accesibilidad es obligatoria por ley.

📖 [ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/)

### Design Systems y Storybook (UI)

Un design system es una biblioteca de componentes reutilizables con reglas de diseño consistentes — botones, inputs, modals, tipografía, colores. Storybook documenta y visualiza cada componente de forma aislada. Es cómo trabajan los equipos de producto en empresas como Mercado Libre, Globant o Despegar.

**Cuándo lo vas a necesitar:** en equipos grandes donde múltiples desarrolladores construyen sobre la misma base visual.

📖 [Storybook Docs](https://storybook.js.org/docs)

### IA aplicada al Front-End (Tendencia)

Las herramientas de IA ya forman parte del flujo de trabajo real. GitHub Copilot y Cursor asisten mientras se escribe código. v0 by Vercel genera componentes React desde una descripción en texto. Bolt genera proyectos completos con frontend y backend. No reemplazan al desarrollador — aceleran el trabajo de quien ya sabe lo que hace.

**Cuándo lo vas a necesitar:** ya. Estas herramientas están en uso en equipos de producción hoy. Aprender a usarlas bien es una ventaja competitiva real.

📖 [GitHub Copilot](https://github.com/features/copilot) · [v0 by Vercel](https://v0.dev) · [Cursor](https://www.cursor.com)

---

## Lecturas paralelas — siempre

Independiente del nivel en que estés.

| Recurso | Descripción |
|---------|-------------|
| **javascript.info** | La mejor referencia de JavaScript en profundidad. Cubre desde los fundamentos hasta temas avanzados como prototypes, closures y async. Gratuito y en constante actualización. |
| **MDN Web Docs** | La documentación oficial del navegador. HTML, CSS y JavaScript explicados con ejemplos interactivos. La fuente más confiable para saber cómo funciona algo en el navegador. |
| **Refactoring UI** | Libro de diseño para desarrolladores. Enseña a tomar decisiones visuales sin ser diseñador: tipografía, espaciado, color y jerarquía. Muy práctico para mejorar el aspecto de los proyectos propios. |
| **Clean Code** | Robert C. Martin. Cómo nombrar variables, escribir funciones cortas y organizar el código para que otros — y vos en seis meses — lo entiendan. Aplica igual a JavaScript que a cualquier otro lenguaje. |

📖 [javascript.info](https://javascript.info) · [MDN en español](https://developer.mozilla.org/es/) · Libro: *Refactoring UI* — Adam Wathan & Steve Schoger · Libro: *Clean Code* — Robert C. Martin

---

## Resumen

**El camino es largo — y eso es bueno**

No hay que saber todo esto para conseguir el primer trabajo. Un junior que conoce HTML, CSS, JavaScript vanilla y los fundamentos de un framework ya tiene lo que la mayoría de las ofertas pide. El resto se aprende en el trabajo.