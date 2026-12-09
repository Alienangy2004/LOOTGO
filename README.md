# 🛒 LOOTGO

> Plataforma web (MVP) de **pedidos a comercios locales** cercanos al **ITGAM** (Instituto Tecnológico de Gustavo A. Madero), desarrollada con **Nuxt 3 + Vue 3 + Tailwind CSS**.
> Proyecto académico — Ingeniería en TICs, 2026.

LootGo permite a un usuario iniciar sesión, explorar locales (pizzerías, farmacias, panaderías y ferreterías), revisar su catálogo, agregar productos a un carrito, confirmar un pedido con tiempo estimado de entrega, consultar sus notificaciones, ver su ubicación en un mapa de Google y enviar solicitudes de soporte que se guardan en Google Sheets.

---

## 📑 Tabla de contenido

1. [Características](#-características)
2. [Stack tecnológico](#-stack-tecnológico)
3. [Estructura del proyecto](#-estructura-del-proyecto)
4. [Arquitectura y flujo](#-arquitectura-y-flujo)
5. [Páginas y rutas](#-páginas-y-rutas)
6. [Componentes, layout y composables](#-componentes-layout-y-composables)
7. [API del servidor (Nitro)](#-api-del-servidor-nitro)
8. [Modelo de datos](#-modelo-de-datos)
9. [Autenticación y persistencia](#-autenticación-y-persistencia)
10. [Sistema de diseño y temas](#-sistema-de-diseño-y-temas)
11. [Instalación y ejecución](#-instalación-y-ejecución)
12. [Configuración (`nuxt.config.ts`)](#-configuración-nuxtconfigts)
13. [Despliegue](#-despliegue)
14. [Problemas conocidos y limitaciones](#-problemas-conocidos-y-limitaciones)
15. [Hoja de ruta sugerida](#-hoja-de-ruta-sugerida)
16. [Autor](#-autor)

---

## ✨ Características

| Módulo | Descripción |
|---|---|
| 🔐 **Login / Registro** | Pantallas de acceso con estilo neón. Sesión simulada mediante `localStorage`. |
| 🛡️ **Middleware global** | Protege todas las rutas: sin sesión redirige a `/login`. |
| 🏪 **Listado de comercios** | 8 locales en 4 categorías, con icono, calificación y número de reseñas. |
| 📦 **Catálogo por tienda** | 10 productos por local (80 en total) con precio, emoji y especificaciones (stock, categoría, etc.). |
| 🛒 **Carrito global** | Estado compartido con `useState`; subtotal, envío fijo de \$10 y total. |
| ✅ **Confirmación de pedido** | Genera un tiempo estimado aleatorio (20–45 min) y crea una alerta. |
| 🔔 **Alertas** | Historial de pedidos confirmados persistido en `localStorage`, con opción de eliminar. |
| 👤 **Perfil editable** | Datos del usuario editables en línea (solo en memoria). |
| 🗺️ **Mapa GPS** | Google Maps JavaScript API + geolocalización del navegador. |
| 📨 **Soporte / Contacto** | Formulario que envía los datos a una API Nitro, la cual los reenvía a **Google Sheets** mediante Google Apps Script. |
| 🌗 **Modo día / noche** | Cambio de tema con variables CSS, persistido en `localStorage`. |
| 💎 **UI glassmorphism** | Tarjetas translúcidas, fondo con gradiente animado y botones neón animados. |

---

## 🧰 Stack tecnológico

| Tecnología | Versión | Uso |
|---|---|---|
| [Nuxt](https://nuxt.com) | `^3.11.0` | Framework (enrutado por archivos, auto-imports, servidor Nitro) |
| [Vue](https://vuejs.org) | `^3.4.0` | UI con `<script setup>` y Composition API |
| [Vue Router](https://router.vuejs.org) | `^4.3.0` | Enrutado (gestionado por Nuxt) |
| [@nuxtjs/tailwindcss](https://tailwindcss.nuxtjs.org) | `^6.14.0` | Integración de Tailwind |
| [Tailwind CSS](https://tailwindcss.com) | `^3.4.19` | Estilos utilitarios |
| PostCSS + Autoprefixer | `^8.5.9` / `^10.4.27` | Procesamiento de CSS |
| Google Maps JS API | — | Mapa y marcador de ubicación (`libraries=places`) |
| Google Apps Script + Sheets | — | "Base de datos" para los formularios de soporte |
| Google Fonts (Poppins) | — | Tipografía |
| GitHub Actions | — | CI/CD hacia GitHub Pages |

> **Requisitos:** Node.js 18+ (el workflow de CI usa Node 20) y npm.

---

## 📁 Estructura del proyecto

```
LOOTGO/
├── .github/
│   └── workflows/
│       └── deploy.yml          # CI/CD: build estático y despliegue a GitHub Pages
├── assets/
│   └── css/
│       └── main.css            # Tailwind + variables de tema + glassmorphism + botones neón
├── components/
│   ├── AppHeader.vue           # Barra superior: ubicación, botón Contactar y Login/Logout
│   ├── AppFooter.vue           # Navegación inferior fija (Comercios, Alertas, Perfil, Mapa)
│   ├── ContactForm.vue         # Formulario de soporte -> POST /api/contact
│   ├── ProductCard.vue         # (vacío, reservado)
│   └── StoreCard.vue           # (vacío, reservado)
├── composables/
│   └── useCart.ts              # Estado global del carrito
├── data/
│   └── products.json           # Datos locales de ejemplo (usados por /products/cis)
├── layouts/
│   └── default.vue             # Layout principal + botón de tema día/noche
├── middleware/
│   └── auth.global.ts          # Protección de rutas (global)
├── pages/
│   ├── index.vue               # Inicio: lista de comercios
│   ├── login.vue               # Inicio de sesión
│   ├── register.vue            # Registro
│   ├── cart.vue                # Resumen del pedido y confirmación
│   ├── alerts.vue              # Notificaciones de pedidos
│   ├── profile.vue             # Perfil del usuario
│   ├── map.vue                 # Mapa con geolocalización
│   ├── contact.vue             # Página de soporte (usa ContactForm)
│   ├── store/
│   │   └── [id].vue            # Detalle/catálogo de un comercio
│   ├── category/
│   │   └── [slug].vue          # Placeholder de categorías
│   └── products/
│       └── cis.vue             # Catálogo de prueba desde data/products.json
├── public/
│   ├── favicon.ico
│   └── robots.txt
├── server/
│   └── api/
│       ├── stores.ts           # GET  /api/stores  -> catálogo completo (8 locales)
│       ├── contact.post.ts     # POST /api/contact -> reenvío a Google Sheets
│       └── products.ts         # (vacío, reservado)
├── utils/
│   └── formatters.ts           # (vacío, reservado)
├── app.vue                     # Raíz: <NuxtLayout><NuxtPage/></NuxtLayout>
├── nuxt.config.ts              # Configuración de Nuxt
├── package.json
├── tsconfig.json
└── .gitignore
```

---

## 🏗️ Arquitectura y flujo

La aplicación funciona como **SPA** (`ssr: false`): todo se renderiza en el navegador, mientras que el servidor **Nitro** expone dos endpoints de API.

```mermaid
flowchart LR
    subgraph Navegador["Navegador (SPA Vue/Nuxt)"]
        MW["middleware auth.global"]
        P["Páginas"]
        C["useCart (useState)"]
        LS[("localStorage: isAuth, alertas, user-theme")]
    end
    subgraph Nitro["Servidor Nitro"]
        S["GET /api/stores"]
        CT["POST /api/contact"]
    end
    GAS["Google Apps Script"]
    GS[("Google Sheets")]
    GM["Google Maps API"]

    MW --> P
    P <--> C
    P <--> LS
    P -- useFetch --> S
    P -- $fetch --> CT
    CT --> GAS --> GS
    P --> GM
```

### Flujo de usuario (compra)

```mermaid
sequenceDiagram
    actor U as Usuario
    participant L as /login
    participant H as / (Inicio)
    participant T as /store/:id
    participant K as /cart
    participant A as /alerts

    U->>L: Ingresa correo y contraseña
    L->>L: localStorage.isAuth = "true"
    L->>H: navigateTo('/')
    H->>H: useFetch('/api/stores')
    U->>T: Selecciona un comercio
    U->>T: "Añadir al carrito" (addToCart)
    T->>K: Botón flotante "Revisar Pedido"
    U->>K: "Confirmar y Pagar"
    K->>K: Guarda alerta en localStorage y vacía carrito
    K->>A: navigateTo('/alerts')
```

---

## 🧭 Páginas y rutas

| Ruta | Archivo | Layout | Descripción |
|---|---|---|---|
| `/login` | `pages/login.vue` | Sin header/footer | Formulario de acceso. Si correo y contraseña no están vacíos, guarda `isAuth` y redirige a `/`. |
| `/register` | `pages/register.vue` | Sin header/footer | Registro (nombre, correo, contraseña). Muestra un `alert` y redirige a `/login`. No persiste datos. |
| `/` | `pages/index.vue` | Completo | Lista los comercios obtenidos de `/api/stores` (con `refresh()` al montar). |
| `/store/:id` | `pages/store/[id].vue` | Completo | Cabecera con gradiente del comercio y cuadrícula de productos con especificaciones. Botón flotante al carrito cuando hay productos. |
| `/cart` | `pages/cart.vue` | Completo | Lista de productos, subtotal, envío (\$10), total y tiempo estimado aleatorio (20–45 min). Al confirmar crea una alerta y redirige a `/alerts`. |
| `/alerts` | `pages/alerts.vue` | Completo | Muestra las alertas guardadas en `localStorage` y permite eliminarlas. |
| `/profile` | `pages/profile.vue` | Completo | Datos del usuario (Nombre, Carrera, Semestre, Institución, Correo, Bio) con modo edición. |
| `/map` | `pages/map.vue` | Completo | Mapa de Google centrado por defecto en `19.4851, -99.1102` (zona ITGAM, CDMX) y botón "Recalibrar Posición" usando `navigator.geolocation`. |
| `/contact` | `pages/contact.vue` | Completo | Página de soporte que contiene `<ContactForm />`. |
| `/category/:slug` | `pages/category/[slug].vue` | Completo | Placeholder: solo muestra el `slug`. |
| `/products/cis` | `pages/products/cis.vue` | Completo | Catálogo de prueba leído de `data/products.json` (el botón aún no tiene acción). |

---

## 🧩 Componentes, layout y composables

### `layouts/default.vue`
- Botón flotante (☀️/🌙) que alterna el atributo `data-theme` en `<html>` y lo guarda en `localStorage['user-theme']`.
- Oculta `AppHeader` y `AppFooter` en `/login` y `/register`.

### `components/AppHeader.vue`
- Muestra una dirección fija ("Calle Falsa 123 – Cerca de ITGAM").
- Botón **Contactar** → `/contact`.
- Botón **Iniciar/Cerrar Sesión**: lee `localStorage['isAuth']`; al cerrar sesión lo elimina y redirige a `/login`.

### `components/AppFooter.vue`
Barra de navegación inferior fija con 4 accesos: 🏪 Comercios (`/`), 🔔 Alertas, 👤 Perfil, 🗺️ Mapa.

### `components/ContactForm.vue`
- Campos obligatorios: `nombre`, `correo`, `telefono`, `proyecto`, `mensaje`.
- Envía `POST /api/contact`; muestra estado de carga y limpia el formulario al terminar.

### `composables/useCart.ts`

```ts
const { cart, addToCart, total } = useCart()
```

| Elemento | Tipo | Descripción |
|---|---|---|
| `cart` | `Ref<Array>` | Estado global (`useState('cart')`). Cada item = producto + `id_cart` (timestamp) + `quantity: 1`. |
| `addToCart(product)` | `function` | Agrega el producto y muestra un `alert` de confirmación. |
| `total` | `ComputedRef<number>` | Suma de `price * quantity`. |

> ⚠️ El carrito vive en memoria: se pierde al recargar la página.

---

## 🔌 API del servidor (Nitro)

### `GET /api/stores`
Devuelve un arreglo con los 8 comercios y sus productos (datos estáticos en `server/api/stores.ts`).

```bash
curl http://127.0.0.1:3001/api/stores
```

### `POST /api/contact`
Valida y reenvía el formulario de soporte a un **Google Apps Script** (Web App) que escribe en una hoja de cálculo.

**Body (JSON):**
```json
{
  "nombre": "Angel Armando",
  "correo": "angel@itgam.mx",
  "telefono": "5512345678",
  "proyecto": "LOOTGO MVP",
  "mensaje": "Describe tu solicitud..."
}
```

| Código | Respuesta |
|---|---|
| `200` | `{ "status": "success", "message": "Datos guardados en Google Sheets" }` |
| `400` | `Todos los campos son obligatorios` |
| `500` | `Error al conectar con Google Sheets` |

<details>
<summary>Ejemplo de Google Apps Script (lado receptor)</summary>

El script de Google no forma parte del repositorio. Un receptor mínimo compatible sería:

```js
function doPost(e) {
  const data = JSON.parse(e.postData.contents)
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet()
  sheet.appendRow([new Date(), data.nombre, data.correo, data.telefono, data.proyecto, data.mensaje])
  return ContentService.createTextOutput(JSON.stringify({ ok: true }))
    .setMimeType(ContentService.MimeType.JSON)
}
```
Debe publicarse como *Aplicación web* con acceso "Cualquier usuario".
</details>

---

## 🗃️ Modelo de datos

### Comercio (`Store`)

```ts
interface Store {
  id: string          // 'piz-1', 'far-2', ...
  name: string        // 'Pizzería "La Toscana"'
  category: string    // 'Pizzerías' | 'Farmacias' | 'Panaderías' | 'Ferreterías'
  color: string       // Clases de gradiente Tailwind, p.ej. 'from-red-600 to-orange-500'
  icon: string        // Emoji
  rating: number      // 4.4 – 4.9
  reviews: number
  products: Product[] // 10 por comercio
}

interface Product {
  id: string          // 'tosc-1', 'game-3', ...
  name: string
  price: number       // MXN, entero
  img: string         // Emoji
  specs: string[]     // Descripciones; incluyen 'Categoría: X' y 'Stock: N'
}
```

### Catálogo incluido

| ID | Comercio | Categoría | ⭐ | Reseñas | Rango de precios |
|---|---|---|---|---|---|
| `piz-1` | 🍕 Pizzería "La Toscana" | Pizzerías | 4.8 | 145 | \$85 – \$220 |
| `piz-2` | 🚀 Pizzería "Gamer Slice" | Pizzerías | 4.9 | 92 | \$45 – \$240 |
| `far-1` | 💊 Farmacia "Salud Total" | Farmacias | 4.7 | 210 | \$20 – \$320 |
| `far-2` | 🌿 Farmacia "Naturista Vida" | Farmacias | 4.6 | 128 | \$45 – \$450 |
| `pan-1` | 🍞 Panadería "El Trigal" | Panaderías | 4.4 | 180 | \$4 – \$350 |
| `pan-2` | 🥖 Panadería "Boulangerie D'Or" | Panaderías | 4.8 | 110 | \$30 – \$180 |
| `fer-1` | 🛠️ Ferretería "El Martillo Negro" | Ferreterías | 4.7 | 95 | \$45 – \$1,800 |
| `fer-2` | 🧱 Ferretería "Suministros Industriales" | Ferreterías | 4.5 | 64 | \$12 – \$1,400 |

### Alerta (en `localStorage['alertas']`)

```ts
interface Alerta {
  id: number     // Date.now()
  msg: string    // "¡Pedido confirmado! Llegará en aproximadamente N min a tu ubicación."
  fecha: string  // Fecha/hora en formato es-MX
}
```

---

## 🔐 Autenticación y persistencia

La autenticación es **simulada** (sin backend ni validación real de credenciales):

| Clave `localStorage` | Valor | Quién la escribe | Quién la lee |
|---|---|---|---|
| `isAuth` | `"true"` | `login.vue` | `auth.global.ts`, `AppHeader.vue` |
| `alertas` | `Alerta[]` (JSON) | `cart.vue`, `alerts.vue` | `alerts.vue` |
| `user-theme` | `"light"` \| `"dark"` | `layouts/default.vue` | `layouts/default.vue` |

**Reglas del middleware (`middleware/auth.global.ts`)**, ejecutadas solo en cliente:
1. Sin `isAuth` y la ruta no es `/login` ni `/register` → redirige a `/login`.
2. Con `isAuth` e intentando ir a `/login` → redirige a `/`.

---

## 🎨 Sistema de diseño y temas

Definido en `assets/css/main.css`:

| Variable CSS | Día (`:root`) | Noche (`[data-theme="dark"]`) |
|---|---|---|
| `--bg-gradient` | Pasteles (crema, rosa, celeste) | Azules profundos / índigo |
| `--text-main` | `#1e293b` | `#f8fafc` |
| `--bg-card` | `rgba(255,255,255,0.7)` | `rgba(15,23,42,0.85)` |
| `--accent-neon` | `#289bb8` | `#38bdf8` |
| `--shadow` | Suave | Profunda |

**Clases reutilizables:**
- `.rendered-card` — tarjeta glassmorphism (`backdrop-filter: blur(12px)`, bordes redondeados de 2rem).
- `.btn-neon-anim` — botón neón con borde animado. Requiere **4 `<span>` vacíos** dentro:
  ```html
  <button class="btn-neon-anim">
    <span></span><span></span><span></span><span></span>
    Texto
  </button>
  ```
- `.neon-input-render` — input con borde y brillo neón al enfocar.
- El `body` tiene un fondo de gradiente animado (`@keyframes flow`, 15 s) y tipografía **Poppins**.

---

## 🚀 Instalación y ejecución

```bash
# 1. Clonar el repositorio
git clone https://github.com/Alienangy2004/LOOTGO.git
cd LOOTGO

# 2. Instalar dependencias (ejecuta también `nuxt prepare`)
npm install

# 3. Servidor de desarrollo -> http://127.0.0.1:3001
npm run dev
```

| Script | Comando | Descripción |
|---|---|---|
| `dev` | `nuxt dev --host 127.0.0.1 --port 3001` | Servidor de desarrollo |
| `build` | `nuxt build` | Build de producción con servidor Nitro (`.output/`) |
| `generate` | `nuxt generate` | Build estático (`.output/public`) |
| `preview` | `nuxt preview` | Previsualiza el build de producción |
| `postinstall` | `nuxt prepare` | Genera tipos y la carpeta `.nuxt` |

> 💡 Para entrar a la app basta con escribir **cualquier** correo y contraseña en `/login`.

> ⚠️ El HMR está desactivado (`vite.server.hmr: false`); tras modificar archivos hay que **recargar el navegador manualmente**.

---

## ⚙️ Configuración (`nuxt.config.ts`)

| Opción | Valor | Motivo |
|---|---|---|
| `ssr` | `false` | Renderizado solo en cliente (evita errores de hidratación y permite usar `localStorage`/`google` directamente). |
| `modules` | `['@nuxtjs/tailwindcss']` | Tailwind CSS. |
| `css` | `~/assets/css/main.css` | Estilos globales. |
| `app.baseURL` | `'/'` | Pensado para Vercel (en GitHub Pages sería `/LOOTGO/`). |
| `app.head` | Título `LootGo - ITGAM 2026`, viewport y script de Google Maps | Metadatos y carga del SDK de mapas. |
| `experimental.appManifest` | `false` | Soluciona el error `#app-manifest` en Windows. |
| `devServer` | `127.0.0.1:3001` | Host y puerto locales. |
| `typescript` | `typeCheck: false`, `strict: false` | TS permisivo. |
| `vite.server` | `hmr: false`, `watch.usePolling: true` | Evita bloqueos del watcher en la PC local. |
| `vite.esbuild.tsconfigRaw` | Config TS embebida | Evita problemas de resolución del tsconfig en esbuild. |

---

## ☁️ Despliegue

### Vercel (recomendado)
La configuración actual (`baseURL: '/'`) está ajustada para Vercel, que detecta Nuxt automáticamente y ejecuta `nuxt build`. Con este método **sí funcionan** las rutas de API (`/api/stores`, `/api/contact`).

1. Importar el repositorio en Vercel.
2. Framework: *Nuxt.js* (autodetectado). Build: `npm run build`.
3. Desplegar.

### GitHub Pages (workflow incluido)
`.github/workflows/deploy.yml` se ejecuta en cada `push` a `main`:
1. Instala Node 20 y dependencias.
2. Ejecuta `npx nuxi generate`.
3. Publica `.output/public` en GitHub Pages.

> ⚠️ GitHub Pages es hosting **estático**: los endpoints de Nitro (`/api/stores`, `/api/contact`) **no estarán disponibles**, por lo que la lista de comercios y el formulario de soporte no funcionarán. Además habría que cambiar `app.baseURL` a `/LOOTGO/`. Para usarlo de verdad, mover los datos de `stores.ts` a un JSON importado en el cliente y llamar directamente al Apps Script.

---

## 🐞 Problemas conocidos y limitaciones

| # | Archivo | Problema | Solución sugerida |
|---|---|---|---|
| 1 | `pages/cart.vue` / `composables/useCart.ts` | `cart.vue` usa `removeFromCart`, pero `useCart` **no lo exporta** → el botón ⊖ lanza un error. | Añadir `const removeFromCart = (i) => cart.value.splice(i, 1)` y devolverlo en `useCart`. |
| 2 | `pages/profile.vue` | "Cerrar Sesión" no borra `isAuth`; el middleware redirige de nuevo a `/`. | Ejecutar `localStorage.removeItem('isAuth')` antes de `navigateTo('/login')`. |
| 3 | `pages/alerts.vue` | Usa la clase `btn-rendered`, que no existe en el CSS. | Cambiar por `btn-neon-anim`. |
| 4 | `nuxt.config.ts`, `server/api/contact.post.ts` | La **API key de Google Maps** y la URL del Apps Script están escritas en el código. | Moverlas a variables de entorno (`.env` + `runtimeConfig`) y restringir la API key por dominio. |
| 5 | `pages/store/[id].vue` | El badge "10 PRODUCTOS" está fijo y el botón flotante muestra el total **con** envío. | Usar `store.products.length`; mostrar el subtotal o rotularlo como total. |
| 6 | `composables/useCart.ts` | El carrito no persiste al recargar y no agrupa cantidades del mismo producto. | Persistir en `localStorage` e incrementar `quantity` si el producto ya existe. |
| 7 | Autenticación | Simulada: cualquier credencial no vacía es válida; el registro no guarda datos. | Integrar un backend real (Firebase Auth, Supabase, API propia). |
| 8 | `pages/profile.vue` | Datos fijos en código; los cambios se pierden al recargar. | Guardar en `localStorage` o en el backend. |
| 9 | `pages/map.vue` | Si el script de Google Maps aún no carga, `google` es `undefined` al montar. | Esperar la carga del script (callback o `@googlemaps/js-api-loader`). |
| 10 | Varios | Archivos vacíos: `ProductCard.vue`, `StoreCard.vue`, `server/api/products.ts`, `utils/formatters.ts`. | Implementarlos o eliminarlos. |
| 11 | `pages/category/[slug].vue`, `pages/products/cis.vue` | Páginas de prueba sin enlaces desde la navegación. | Completar o eliminar. |
| 12 | Despliegue | El workflow de GitHub Pages no es compatible con las rutas de API (ver [Despliegue](#-despliegue)). | Usar Vercel o adaptar a modo estático. |

---

## 🗺️ Hoja de ruta sugerida

- [ ] Corregir los errores listados arriba (carrito, logout, clases CSS).
- [ ] Mover secretos a variables de entorno.
- [ ] Implementar `StoreCard` y `ProductCard` para reutilizar en `index.vue` y `store/[id].vue`.
- [ ] Filtrado por categoría real en `/category/[slug]`.
- [ ] Persistencia del carrito y control de cantidades/stock.
- [ ] Autenticación y base de datos reales.
- [ ] Mostrar los comercios como marcadores en el mapa.
- [ ] Agregar pruebas (Vitest + `@nuxt/test-utils`).

---

## 👤 Autor

**Armando Martínez (Angel Armando)** — Ingeniería en TICs, ITGAM.
Repositorio: [github.com/Alienangy2004/LOOTGO](https://github.com/Alienangy2004/LOOTGO)

### Historial principal

| Fecha | Hito |
|---|---|
| 2026-03-26 | Configuración inicial de Nuxt 3 |
| 2026-04-13 | Lógica de compra, comercios con 10 productos, mapa, Tailwind, perfil, login y alertas (8 locales) |
| 2026-04-15 | Botón login/logout dinámico en el header; ajustes de `baseURL` para GitHub Pages / Vercel |
| 2026-04-17 | API Nitro + Google Sheets para soporte, corrección de la ruta de contacto, mejoras de glassmorphism |
