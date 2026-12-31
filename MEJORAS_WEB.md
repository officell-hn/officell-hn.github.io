# MEJORAS_WEB.md — OFFICELL Admin Panel

> 📌 **Pendientes de los tres proyectos:** `PENDIENTES.md` en el repo `officell-ia`
> (https://github.com/officell-hn/officell-ia/blob/main/PENDIENTES.md) — fuente única.
> Web no tiene pendientes abiertos: M1 y M2 quedaron cerrados el 13 y 17 de agosto.
> Última revisión: 2026-12-31

---

## ✅ 2026-12-31 — Ciclo limpio: 0 bugs nuevos. Barrido completo de los 7 archivos + descarte de 1 rama stale (habría regresado la garantía)

**Revisión semanal.** Auditoría cruzada de los 7 archivos del alcance (`tienda.html`,
`taller.html`, `seguimiento.html`, `index.html`, `admin-productos.html`,
`admin-taller.html`, `admin-keyson.html`) + `config.js`. **Sin bugs que rompan
funcionalidad, auth, el DOM, el CSS ni el escape.**

### 🔎 Auditoría cruzada (sin hallazgos que arreglar)

- **Auth 100% JWT Bearer** en los tres paneles: `POST /admin/login` → `d.jwt` →
  `sessionStorage oc_admin_jwt` → `Authorization: Bearer` vía `authHeaders()`.
  **0 rastros de `x-admin-token`** en código (grep en todo el repo; solo aparece en
  bitácoras como mecanismo ya eliminado). `apiFetch()` maneja `401` (alerta +
  `doLogout()`) en productos/taller; keyson hace `logout()` en `401` en cada GET.
  Cloudinary con preset **unsigned** (sin secretos en el cliente).
- **Lecturas del backend guardadas antes de `.length`/`.map`/`.filter`** (`|| []` o
  `Array.isArray(...)`) en los tres paneles (`d.productos||[]`, `d.pedidos||[]`,
  `d.ordenes||[]`, `!Array.isArray(d.clientes)`, `!Array.isArray(d.mensajes)`) y en las
  públicas (`Array.isArray(prodData.productos)`/`catData.categorias` en `tienda.html`,
  `d.ok && Array.isArray(d.productos)` en `index.html`, `Array.isArray(d.servicios)` y
  `Array.isArray(g.piezas)` en `taller.html`).
- **Texto del backend/usuario escapado con `esc()`/`escHtml()`** antes de `innerHTML`:
  `m.mensaje` (keyson); `equipo`/`cliente_*`/`notas`/`estado`/`estado_desc` (taller y
  seguimiento); `nombre`/`descripcion`/`categoria_web` e imágenes (`escHtml(u)`) en
  productos y tienda. La función canónica vive en `config.js` y escapa también `'`.
- **0 referencias DOM rotas:** cruzados por script todos los `getElementById('…')`/
  `querySelector('#…')` estáticos contra los `id=` de cada archivo → **todos resuelven**
  (productos, taller, keyson, tienda y públicas; incluido el `pago-paypal`/`pago-banco`/
  `pago-whatsapp` de la caja, que casa con lo que pasa `mostrarPago('paypal'|'banco'|
  'whatsapp')`, y el `button[onclick="imprimirPlantilla()"]` de admin-taller).
- **0 `var()` CSS sin resolver:** las usadas sin fallback existen en cada `:root`;
  `--verde` (botón de subida de admin-productos) va con fallback `#00A74A`.
- **Todas las llamadas a `QRCode`** (tienda confirmación, seguimiento, recibos e
  impresión del taller) con guard `typeof QRCode !== 'undefined'` + respaldo a
  `api.qrserver.com`.
- **Sintaxis:** `node --check` sobre los 11 bloques `<script>` inline de los 7 archivos
  (excluyendo `src=` externos y los `application/ld+json`) → **0 errores**.

### 🧹 `verificar_ramas.js` — descartada 1 rama stale que HABRÍA REGRESADO la garantía

El guardia avisó de `origin/claude/jolly-noether-2q7ul5` (ciclo 17-dic, "la vitrina no
muestra L.NaN si falta el precio"). Falso positivo clásico de squash-merge + clon shallow.
Verificado con diff **de dos puntos** (`git diff origin/main origin/claude/...2q7ul5`):

- **CÓDIGO ya en main:** su único aporte era `parseFloat(p.precio)` → `parseFloat(p.precio||0)`
  en `index.html` y `tienda.html`. Ambos archivos de main **ya traen `||0`** (L.651 y L.629);
  el diff de dos puntos no muestra diferencia en esas líneas. Nada que cherry-pickear.
- **⚠️ Mergearla REGRESARÍA la garantía:** el diff de dos puntos revela que el `index.html`
  de la rama tiene el texto **viejo** de garantía ("30 días" / "15 Días de garantía"),
  mientras main ya dice **"1 semana"** (commit `a959151`, posterior a la rama: la política real
  es 1 semana sobre la pieza que se cambia). Mergear la rama entera pisaría esa corrección
  en el home. Por eso **nunca** se mergea una rama entera cuando lo único útil ya está en main.
- **BITÁCORA:** el reporte 17-dic ya está en main (`PROGRESO.md` fila 2026-12-17). Nada único.

Registrada en `ramas_descartadas.txt`. **0 PRs abiertas** (`gh api .../pulls` = 0).

### 📝 Observaciones documentadas (no se tocan este ciclo)

- **(Media, heredada del 24-dic) admin-taller oculta la columna de Acciones en móvil.**
  El media query `@media(max-width:768px){ thead th:nth-child(n+5), td:nth-child(n+5)
  {display:none} }` oculta las columnas 5, 6 **y 7** (Estimado, Precio y **Acciones**).
  En `≤768px` la columna Acciones (Ver / Estado / 🖨️ / ✕) desaparece, así que desde el
  iPhone **no se puede abrir ni actualizar una orden** — solo copiar el código. Dado que
  Adonias trabaja también desde el iPhone (CLAUDE.md), esto limita un flujo real.
  **NO se cambia este ciclo:** el ciclo del 24-dic lo marcó "a confirmar con Adonias antes
  de tocarlo" (posiblemente intencional, vista "vistazo rápido"), y el buzón `officell-ia`
  sigue fuera de alcance (403), así que no hay forma de confirmar. Es una decisión de
  layout/UX, no un crash ni JS roto. **Pregunta abierta para Adonias:** ¿querés poder
  abrir/actualizar órdenes desde el teléfono? Si sí, el arreglo mínimo es ocultar solo
  Estimado+Precio (columnas 5 y 6) y **mantener Acciones** en móvil.
- **(Baja, nueva) `i.id.startsWith('ff-')` asume que el id es string.** En `tienda.html`
  (`abrirCheckout()` L.823 y `confirmarPedido()` L.903) se detectan los diamantes Free Fire
  con `carrito.some(i => i.id && i.id.startsWith('ff-'))`. Si un producto del backend llegara
  con `id` **numérico**, `i.id.startsWith` no existe y lanzaría `TypeError`, bloqueando la
  caja. **Hoy NO ocurre** (los ids del backend son strings/UUID; la caja funciona en
  producción), por eso es Baja y no se toca. Blindaje trivial si algún día hiciera falta:
  `String(i.id).startsWith('ff-')`.

---

## ✅ 2026-12-24 — Ciclo limpio: 0 bugs nuevos. Barrido completo de los 7 archivos + descarte de 1 rama stale

**Revisión semanal.** Auditoría cruzada de los 7 archivos del alcance (`tienda.html`,
`taller.html`, `seguimiento.html`, `index.html`, `admin-productos.html`,
`admin-taller.html`, `admin-keyson.html`) + `config.js`. **Sin bugs que rompan
funcionalidad, auth, el DOM, el CSS ni el escape.**

### 🔎 Auditoría cruzada (sin hallazgos que arreglar)

- **Auth 100% JWT Bearer** en los tres paneles: `POST /admin/login` → `d.jwt` →
  `sessionStorage oc_admin_jwt` → `Authorization: Bearer` vía `authHeaders()`.
  **0 rastros de `x-admin-token`** en código (grep en todo el repo; solo aparece en
  bitácoras como mecanismo ya eliminado). `apiFetch()` maneja `401` (alerta +
  `doLogout()`) en productos/taller; keyson hace `logout()` en `401` en cada GET.
  Cloudinary con preset **unsigned** (sin secretos en el cliente).
- **Lecturas del backend guardadas antes de `.length`/`.map`/`.filter`** (`|| []` o
  `Array.isArray(...)`) en los tres paneles (`d.productos||[]`, `d.pedidos||[]`,
  `d.ordenes||[]`, `!Array.isArray(d.clientes)`, `!Array.isArray(d.mensajes)`) y en las
  públicas (`Array.isArray(prodData.productos)`/`catData.categorias` en `tienda.html`,
  `d.ok && Array.isArray(d.productos)` en `index.html`, `Array.isArray(d.servicios)` y
  `Array.isArray(g.piezas)` en `taller.html`). El único `.map` sin guard previo cuelga
  dentro de `try/catch` y degrada sin romper.
- **Texto del backend/usuario escapado con `esc()`/`escHtml()`** antes de `innerHTML`:
  `m.mensaje` (keyson), `equipo`/`cliente_*`/`notas`/`estado`/`estado_desc` (taller y
  seguimiento), `nombre`/`descripcion`/`categoria_web` e imágenes (`escHtml(u)`) en
  productos y tienda. La función canónica vive en `config.js` y escapa también `'`.
- **0 referencias DOM rotas:** cruzados los `getElementById('…')`/`querySelector('#…')`
  estáticos contra los `id=` de cada archivo → todos resuelven (incluido el selector
  `button[onclick="imprimirPlantilla()"]` de admin-taller, que existe en L.163).
- **0 `var()` CSS sin resolver:** las usadas sin fallback existen en cada `:root`;
  `--verde` (botón de subida de admin-productos) va con fallback `#00A74A`.
- **Todas las llamadas a `QRCode`** (tienda confirmación, seguimiento, recibos e
  impresión del taller) con guard `typeof QRCode !== 'undefined'` + respaldo a
  `api.qrserver.com`.

### 📝 Observación documentada (Media) — admin-taller oculta la columna de Acciones en móvil

En `admin-taller.html` el media query `@media(max-width:768px){ thead th:nth-child(n+5),
td:nth-child(n+5){display:none} }` oculta las columnas 5, 6 **y 7** (Estimado, Precio y
**Acciones**). La columna Acciones (Ver / Estado / 🖨️ / Cancelar) **desaparece** en
pantallas angostas, así que desde el iPhone no se puede abrir ni actualizar una orden
—solo copiar el código tocando la celda—. No rompe el panel en la PC del negocio (que es
donde más se usa) y podría ser intencional (vista de "vistazo rápido" en el teléfono),
por eso **no se cambia este ciclo**: tocar el layout responsive es un cambio de
presentación y conviene confirmarlo con Adonias antes. **A confirmar:** ¿querés poder
actuar sobre las órdenes desde el teléfono? Si sí, la solución limpia es dejar visible
la columna Acciones en móvil (o pasar a una vista de tarjetas) en vez de ocultarla.
Prioridad **Media**.

### 🌿 Mantenimiento de `verificar_ramas.js` — 1 rama descartada

El guardia avisaba en falso de **1 rama**: `origin/claude/jolly-noether-vmpb3l`
(ciclo del **10-dic**, "ciclo limpio, sin bugs nuevos"). Mismo falso positivo de siempre
(squash-merge + clon shallow → `git merge-tree HEAD rama` aborta con "refusing to merge
unrelated histories", el guardia no puede comparar el árbol y la lista como pendiente).
Verificado que **no aporta nada único**: `git diff main...rama --name-only` muestra que
**solo toca docs** (`MEJORAS_WEB.md`, `PROGRESO.md`, `ramas_descartadas.txt`), **ningún
`.html`/`.js`**, y su contenido (el reporte 10-dic + el descarte de `08ij1g`) **ya está
en main** (MEJORAS_WEB.md `## 2026-12-10` y PROGRESO.md fila `2026-12-10`). Registrada en
`ramas_descartadas.txt` → el guardia vuelve a dar verde (exit 0). **0 PRs abiertas**
(`gh api .../pulls` = 0).

### ⚠️ Nota — buzón de coordinación no legible este ciclo

El buzón `COORDINACION_CLAUDE.md` (repo `officell-ia`) **no se pudo leer**: ese repo está
fuera del alcance de GitHub de la sesión (403) y no hay `add_repo` para pedirlo. Igual
que en los ciclos 03/10/17-dic. Si había un mensaje nuevo para esta máquina, quedó sin
leer — Adonias puede pegarlo acá si hace falta.

---

## ✅ 2026-12-17 — Bug real: "L.NaN" en el precio de la vitrina pública si un producto llega sin precio

**Revisión semanal.** Auditoría cruzada de los 7 archivos del alcance (`tienda.html`,
`taller.html`, `seguimiento.html`, `index.html`, `admin-productos.html`,
`admin-taller.html`, `admin-keyson.html`) + `config.js`. **1 bug real corregido** en
las dos vitrinas públicas.

### 🐞 Bug real corregido — `index.html` y `tienda.html` (precio sin guard → "L.NaN")

Las dos páginas **públicas** que arman la tarjeta de producto renderizaban el precio
con `parseFloat(p.precio).toLocaleString(...)` **sin fallback**. `parseFloat(undefined)`
(o `null`) da `NaN`, y `NaN.toLocaleString()` devuelve la cadena **`"NaN"`**, así que un
producto que llegara del backend sin la clave `precio` mostraba **`L.NaN`** justo en la
cara que ve el cliente: la vitrina de destacados del home (`index.html`) y el catálogo
(`tienda.html`). No rompe el render (no lanza), pero es texto roto en producción.

- `index.html` (destacados del home): `parseFloat(p.precio)` → **`parseFloat(p.precio||0)`**.
- `tienda.html` (catálogo): `parseFloat(p.precio)` → **`parseFloat(p.precio||0)`**.

Es el mismo patrón defensivo que el resto del código ya usa en todos lados
(`fmtNum(n)` hace `parseFloat(n||0)` en `admin-productos.html`; `pr.precio||0` en el
detalle de pedidos; `parseFloat(o.precio||0)` en el taller). En la práctica el backend
exige `precio>0` al crear (`guardarProducto()`), por eso no se había visto; el guard lo
blinda contra un producto viejo/importado o una respuesta parcial. Los diamantes FF
(`DIAMANTES_FF`) usan números literales, no necesitan guard. Verificado: `node --check`
sobre los `<script>` inline de `index.html` y `tienda.html` (0 errores) y
`node verificar_ramas.js` limpio (exit 0).

### 🔎 Auditoría cruzada (sin otros hallazgos)

- **Auth 100% JWT Bearer** en los tres paneles: `POST /admin/login` → `d.jwt` →
  `sessionStorage oc_admin_jwt` → `Authorization: Bearer` vía `authHeaders()`.
  **0 rastros de `x-admin-token`** en código (grep en todo el repo; solo aparece en
  bitácoras como mecanismo ya eliminado). `apiFetch()` maneja `401` (alerta +
  `doLogout()`) en productos/taller; keyson hace `logout()` en `401` en cada GET.
  Cloudinary con preset **unsigned** (sin secretos en el cliente).
- **Lecturas del backend guardadas antes de `.length`/`.map`/`.filter`** (`|| []` o
  `Array.isArray(...)`) en los tres paneles (`d.productos||[]`, `d.pedidos||[]`,
  `d.ordenes||[]`, `!Array.isArray(d.clientes)`, `!Array.isArray(d.mensajes)`) y en las
  públicas (`Array.isArray(prodData.productos)`/`catData.categorias` en `tienda.html`,
  `d.ok && Array.isArray(d.productos)` en `index.html`). El único `d.servicios.map` sin
  guard previo (`taller.html`) queda dentro de `try/catch` y degrada sin romper.
- **Texto del backend/usuario escapado con `esc()`/`escHtml()`** antes de `innerHTML`:
  `m.mensaje` (keyson), `equipo`/`cliente_*`/`notas` (taller), `nombre`/`descripcion`/
  `categoria_web` (productos, tienda), `estado_desc`/`notas` (taller, seguimiento). La
  función canónica vive en `config.js` y escapa también `'`.
- **0 referencias DOM rotas:** cruzados por script todos los `getElementById('…')`
  estáticos contra los `id=` de cada archivo → todos resuelven (incluido el selector
  `button[onclick="imprimirPlantilla()"]` de admin-taller, que existe en L.163).
- **Todas las llamadas a `QRCode`** (tienda confirmación, seguimiento, recibos e
  impresión del taller) con guard `typeof QRCode !== 'undefined'` + respaldo a
  `api.qrserver.com`.

### 🌿 Mantenimiento de `verificar_ramas.js` — 1 rama descartada

El guardia avisaba en falso de **1 rama**: `origin/claude/jolly-noether-gy02py`
(ciclo del **03-dic**, "arreglar fotos de destacados en el home"). Mismo falso
positivo de siempre (squash-merge + clon shallow → `git merge-tree HEAD rama` aborta
con "refusing to merge unrelated histories"). Verificado que **no aporta nada único**:
su único cambio de código (parseo JSON multi-imagen de destacados del home en
`index.html`) es **byte a byte idéntico** al de `main` (`git show origin/main:index.html`
vs la rama), y su reporte 03-dic ya está en ambas bitácoras de `main` (MEJORAS_WEB.md
`## 2026-12-03`, PROGRESO.md fila `2026-12-03`). Registrada en `ramas_descartadas.txt`
→ guardia en verde (exit 0). **0 PRs abiertas** (`gh api .../pulls` = 0).

### 📭 Nota: buzón no legible este ciclo

El `COORDINACION_CLAUDE.md` del repo `officell-ia` **no se pudo leer** (igual que el
ciclo pasado): el acceso GitHub de esta sesión está acotado a
`officell-hn/officell-hn.github.io` y la llamada a `officell-ia` responde **403** sin
`add_repo` disponible. Queda anotado para que Adonias lo revise desde Mac/PC/iPhone.

---

## ✅ 2026-12-10 — Ciclo limpio: sin bugs nuevos. Barrido completo de los 7 archivos + descarte de 1 rama stale

**Revisión semanal.** Auditoría cruzada de los 7 archivos del alcance (`tienda.html`,
`taller.html`, `seguimiento.html`, `index.html`, `admin-productos.html`,
`admin-taller.html`, `admin-keyson.html`) + `config.js`. **0 bugs nuevos** — el código
sigue sólido tras los arreglos acumulados de ciclos previos.

### 🔎 Qué se verificó (0 hallazgos)

- **Auth 100% JWT Bearer** en los tres paneles: `POST /admin/login` → `d.jwt` →
  `sessionStorage oc_admin_jwt` → `Authorization: Bearer` vía `authHeaders()`.
  **0 rastros de `x-admin-token`** en código (grep en todo el repo; solo aparece en
  bitácoras como mecanismo ya eliminado). `apiFetch()` maneja `401` (alerta +
  `doLogout()`) en productos/taller; keyson hace `logout()` en `401` en cada GET.
  La subida a Cloudinary usa preset **unsigned** (sin secretos en el cliente).
- **Lecturas del backend guardadas antes de `.length`/`.map`/`.filter`:** `|| []` o
  `Array.isArray(...)` en los tres paneles (`d.productos||[]`, `d.pedidos||[]`,
  `d.ordenes||[]`, `!Array.isArray(d.clientes)`, `!Array.isArray(d.mensajes)`) y en
  las públicas (`Array.isArray(prodData.productos)`/`catData.categorias` en
  `tienda.html`, `d.ok && Array.isArray(d.productos)` en `index.html`). El único
  `d.servicios.map` sin guard previo (`taller.html`) queda **dentro de `try/catch`**
  y degrada a "No se pudieron cargar los servicios" — no rompe la página.
- **Texto del backend/usuario escapado con `esc()`/`escHtml()`** antes de ir a
  `innerHTML`: `m.mensaje` (admin-keyson), `equipo`/`cliente_nombre`/`cliente_telefono`/
  `notas` (admin-taller), `nombre`/`descripcion`/`categoria_web` (admin-productos,
  tienda), `estado_desc`/`notas` (taller, seguimiento). La función canónica vive en
  `config.js` y escapa también `'`.
- **0 referencias DOM rotas:** cruzados por script todos los `getElementById('…')` y
  `querySelector('#…')` estáticos contra los `id=` de cada archivo (tienda 30,
  taller 6, seguimiento 3, index 6, admin-productos 49, admin-taller 49,
  admin-keyson 17) → todos resuelven.
- **0 `var()` CSS sin resolver:** chequeadas por script las variables usadas sin
  fallback contra las definidas en cada `:root` → todas existen (`--verde` en
  admin-productos lleva su fallback `#00A74A`).
- **Todas las llamadas a `QRCode`** (tienda confirmación, seguimiento, recibos e
  impresión del taller) con guard `typeof QRCode !== 'undefined'` + respaldo a
  `api.qrserver.com` si la librería no cargó.

### 🌿 Mantenimiento de `verificar_ramas.js` — 1 rama descartada

El guardia avisaba en falso de **1 rama**: `origin/claude/jolly-noether-08ij1g`, que es
la **rama de la PR #21** (el ciclo del 26-nov), **ya mergeada a `main` el 26-nov**
(squash). Mismo falso positivo de siempre (squash-merge + clon shallow →
`git merge-tree HEAD rama` aborta con "refusing to merge unrelated histories"). Su
contenido (reporte 26-nov en ambas bitácoras + descarte de `emcupv`) **ya está en
`main`**. **Importante:** esa rama **NO** se debe mergear — su `index.html` está
desactualizado (no tiene el parseo JSON multi-imagen de destacados del home, bug
arreglado el 03-dic), así que mergearla **regresaría** `index.html` al 📦 roto.
Verificado leyendo `main`; registrada en `ramas_descartadas.txt` → guardia en verde
(exit 0). **0 PRs abiertas** de ciclos anteriores (`gh api .../pulls` = 0).

**Nota:** el buzón `COORDINACION_CLAUDE.md` (repo `officell-ia`) **no es legible** desde
esta sesión (fuera del alcance de GitHub concedido a la sesión, 403; no hay `add_repo`).
Queda sin revisar este ciclo.

---

## ✅ 2026-12-03 — Bug real: las fotos de productos destacados en el home no cargan si el producto tiene más de una imagen

**Revisión semanal.** Barrido de los 7 archivos del alcance (`tienda.html`, `taller.html`,
`seguimiento.html`, `index.html`, `admin-productos.html`, `admin-taller.html`,
`admin-keyson.html`) + `config.js`, con auditoría cruzada públicas/paneles.

### 🐞 Bug real corregido — `index.html`, sección de destacados del home

El panel guarda la foto del producto en `imagen_url` de **dos** formas (ver `getImagenesValue()`
en `admin-productos.html`): si el producto tiene **una** foto, es una URL simple; si tiene
**varias** (hasta 5), es un **arreglo JSON** serializado (`["url1","url2",…]`). `tienda.html` y
`admin-productos.html` ya **parsean** ese caso antes de pintar la imagen, pero el bloque de
**productos destacados del home** (`index.html`) usaba `p.imagen_url` **crudo** como `src`:

```js
// ANTES                                          // DESPUÉS
<img src="${esc(p.imagen_url)}" …>                 let imgSrc = p.imagen_url || '';
                                                   if (imgSrc) { try { const arr = JSON.parse(imgSrc);
                                                     if (Array.isArray(arr)) imgSrc = arr[0] || ''; } catch(e){} }
                                                   <img src="${esc(imgSrc)}" …>
```

Resultado del bug: cualquier producto destacado con **más de una foto** ponía el texto JSON
(`["https://…", …]`) dentro de `src` → imagen rota → saltaba el `onerror` y el cliente veía el
📦 de marcador de posición **en la página principal**, justo donde entra la mayoría de las
visitas. Como el panel permite hasta 5 fotos y los destacados suelen ser los productos mejor
fotografiados, el home terminaba mostrando cajas vacías en vez del catálogo. Fix: mismo parseo
defensivo probado que ya usan `tienda.html` (`renderProductos`/`renderCarrito`) y
`admin-productos.html` — se toma la **primera** foto del arreglo; una URL simple pasa igual que
antes; un JSON roto cae al `catch` y usa el valor crudo (comportamiento previo). El texto ya iba
escapado con `esc()` y lo sigue estando.

Verificado: `node --check` sobre el bloque `<script>` inline de `index.html` (0 errores) y
`node verificar_ramas.js` limpio (exit 0).

### 🌿 Mantenimiento de `verificar_ramas.js`

El guardia avisaba en falso de **1 rama** (`emcupv`/19-nov) cuyo contenido **ya está en `main`**:
es la rama de la **PR #20**, que el ciclo del 26-nov ya **mergeó a producción**. Mismo falso
positivo de siempre (squash-merge + clon shallow → `git merge-tree HEAD rama` aborta con
"refusing to merge unrelated histories"). **Importante:** esa rama **no** se debe mergear —
su `admin-taller.html` trae el fallback viejo de API (`railway.app`) y **main ya usa**
`officell.duckdns.org`, así que juntarla **regresaría** la URL. Su único aporte de código (guard
de `QRCode` en `imprimir()`/`imprimirPlantilla()`) ya está en main. Registrada en
`ramas_descartadas.txt` → el guardia vuelve a dar verde (exit 0). **0 PRs abiertas** de ciclos
anteriores (`gh api .../pulls` = 0).

### 🔎 Auditoría cruzada (sin hallazgos nuevos)

- **Auth 100% JWT Bearer** (`Authorization: Bearer` + `sessionStorage oc_admin_jwt`) en los 3
  paneles. **0 rastros de `x-admin-token`** (grep en todo el repo).
- **0 `var()` CSS sin resolver** en ninguno de los 7 archivos (comprobado used-vs-defined; el
  `var(--verde,#00A74A)` del botón de subida de `admin-productos` **tiene fallback**).
- **Lecturas de arreglos del backend guardadas** (`Array.isArray`/`|| []`) en los 3 paneles y en
  las públicas; `.length` nunca cae sobre algo posiblemente `undefined`.
- **Texto del backend/usuario escapado** con `esc()`/`escHtml()` en todos los `innerHTML`
  (mensajes de WhatsApp en `admin-keyson`, equipo/cliente/notas en `admin-taller`, nombre/descripción
  en catálogo y checkout de `tienda.html`); todas las llamadas a `QRCode` con guard + respaldo externo.

### 📭 Nota: buzón no legible este ciclo

`COORDINACION_CLAUDE.md` (repo `officell-ia`) **no se pudo leer**: ese repo está fuera del alcance
de GitHub de la sesión (403). Se deja constancia, igual que en los ciclos del 29-oct, 12-nov,
19-nov y 26-nov.

---

## ✅ 2026-11-26 — Ciclo limpio: sin bugs nuevos. Se mergeó a producción la PR #20 (guard QR del taller) que llevaba una semana abierta y sin fusionar

**Revisión semanal.** Barrido de los 7 archivos del alcance (`tienda.html`, `taller.html`,
`seguimiento.html`, `index.html`, `admin-productos.html`, `admin-taller.html`,
`admin-keyson.html`) + `config.js`, con auditoría cruzada públicas/paneles.

### 🔀 PR previa resuelta ANTES de la revisión propia — PR #20 (rev. 19-nov) → **mergeada a main**

Al abrir el ciclo había **1 PR de la semana pasada abierta, lista y sin fusionar** (#20,
"guard de QRCode en impresión del taller"). Es un **bug real único** (el botón 🖨️ de cada
orden en `admin-taller.html` moría sin aviso si `qrcode.min.js` no cargaba) cuyo contenido **no
estaba en `main`**. No había otras PRs con que compararla, así que no hay duplicado que
descartar. Validada igual que una PR propia: test-merge local sin conflictos (solo tocaba
`admin-taller.html` + 3 `.md`, nada de `sitemap.xml`/`productos/`/`.github/`), `node --check`
sobre su bloque `<script>` (0 errores). **Mergeada a `main` (squash, #20) → el guard del QR ya
está en producción.** `verificar_ramas.js` en verde tras el merge (su contenido ya está en main).

### 🔍 Revisión propia — sin bugs que rompan funcionalidad

Los 7 archivos están sólidos. Chequeos mecánicos de este ciclo:

- **Sintaxis JS:** extraídos los bloques `<script>` inline de los 7 archivos y `node --check` en
  cada uno → **0 errores de sintaxis** (los bloques `application/ld+json` de datos estructurados
  son JSON válido, no JS, y se excluyen).
- **Auth:** 100% **JWT Bearer** (`Authorization: Bearer` + `sessionStorage oc_admin_jwt`) en los
  3 paneles; flujo login→jwt→401→logout correcto. **0 rastros de `x-admin-token`** (grep en todo
  el repo).
- **Refs DOM:** cruzados todos los `getElementById()`/`querySelector('#…')` contra los `id=`
  declarados en cada archivo → **todas resuelven**, 0 botones muertos.
- **CSS:** cruzadas todas las `var(--x)` contra sus definiciones → **todas resuelven** (`--verde`
  en `admin-productos` se usa con fallback `#00A74A`).
- **Lecturas del backend:** todos los `.length` sobre arreglos del backend están guardados
  (`|| []` / `Array.isArray`): `todosProductos`/`todosPedidos`/`categoriasCache` en
  `admin-productos`, `ORDENES` en `admin-taller`, `clientes`/`mensajes` en `admin-keyson`,
  `productos`/`categorias` en `tienda`/`index`.
- **`innerHTML`:** todo el texto libre del usuario/cliente que entra a `innerHTML` va escapado con
  `esc()`/`escHtml()` (p. ej. `m.mensaje` y nombres de cliente en `admin-keyson`; `equipo`,
  `cliente_nombre`, `cliente_telefono` en `admin-taller`).
- **QRCode:** todas las llamadas (`tienda.html`, `seguimiento.html`, los 2 métodos de
  `admin-taller.html`) tienen guard `typeof QRCode !== 'undefined'` + respaldo externo. La PR #20
  cerró el último hueco.

### 🟢 Mejoras Baja documentadas (defensivas, NO explotables — no se tocan este ciclo)

Misma clase que los ítems D1/D2 de ciclos anteriores: valores **generados por el backend** (no
texto del usuario) que caen crudos en `innerHTML`/`onclick` mientras sus hermanos de texto libre
sí escapan. No rompen nada hoy ni son explotables (su formato lo fija el backend), por eso se
documentan en vez de forzar un cambio cosmético:

- **D3 — `admin-taller.html`, `renderTabla()`:** `o.codigo_seguimiento`, `o.id`,
  `o.fecha_entrada` y `o.fecha_estimada` se interpolan crudos (el código va también dentro de un
  string JS en `onclick="copiarCodigo('…')"`). Son códigos/fechas que genera el backend
  (alfanumérico / `YYYY-MM-DD`), sin metacaracteres HTML. Fix futuro: pasar el código por
  `data-*`+`dataset` (como ya hace `admin-keyson`) en vez de interpolarlo en el `onclick`, y
  `esc()` en las fechas por consistencia con la vista pública de `taller.html`.
- **D4 — `admin-keyson.html`:** el resultado de `iniciales()` (1–2 caracteres) y
  `c.total_mensajes` (un conteo numérico) se insertan sin escapar. Máximo 1–2 caracteres o un
  número: no permiten cerrar una etiqueta ni inyectar atributos. Fix futuro: `esc()` por
  consistencia.

### 📭 Nota: buzón no legible este ciclo

`COORDINACION_CLAUDE.md` (repo `officell-ia`) **no se pudo leer**: ese repo está fuera del alcance
de GitHub de la sesión (403), igual que en los ciclos del 29-oct, 12-nov y 19-nov. Se deja
constancia; conviene que Adonias revise el buzón a mano o que se agregue `officell-ia` al alcance
de esta sesión.

---

## ✅ 2026-11-19 — Bug real: botón 🖨️ del taller muere si el CDN del QR no carga

**Revisión semanal.** Barrido de los 7 archivos del alcance (`tienda.html`, `taller.html`,
`seguimiento.html`, `index.html`, `admin-productos.html`, `admin-taller.html`,
`admin-keyson.html`) + `config.js`, con auditoría cruzada públicas/paneles:

- `node --check` sobre el bloque `<script>` en línea del archivo tocado (`admin-taller.html`) → 0 errores.
- Auth 100% **JWT Bearer** (`Authorization: Bearer` + `sessionStorage oc_admin_jwt`) en los 3
  paneles. **0 rastros de `x-admin-token`** (grep en todo el repo).
- 0 referencias DOM rotas (cruzado `getElementById()`/`querySelector('#…')` vs `id=` en los 3
  paneles — p. ej. los 32 ids que toca el script de `admin-taller.html` existen todos), 0 `var()`
  CSS sin resolver, headers de auth presentes en todas las llamadas protegidas, lecturas de
  arreglos del backend guardadas (`Array.isArray`/`|| []`), e interpolaciones a `innerHTML`
  escapadas con `esc()`/`escHtml()`.

### 🐞 Bug real corregido — `admin-taller.html`, `imprimir()`

El botón **🖨️** de cada orden (imprimir recibo A4/80mm — acción frecuente del día a día) llamaba
`QRCode.toDataURL(...)` **sin guard**. Si `qrcode.min.js` no cargó (CDN bloqueado/offline/ad-blocker),
`QRCode` es `undefined` y la llamada lanza **síncronamente** un `TypeError` **antes** de la cadena
`.then()/.catch()` — así que el `.catch` **nunca corre**: el botón quedaba **muerto, sin ningún
aviso** (solo un error en consola que el dueño no ve). No se podía imprimir el recibo del cliente.

```js
// ANTES                                   // DESPUÉS
QRCode.toDataURL(qrUrl,{...})              // const qrPromise = (typeof QRCode !== 'undefined')
  .then(...).catch(...)                    //   ? QRCode.toDataURL(qrUrl,{...}).catch(()=>qrExterno)
                                           //   : Promise.resolve(qrExterno);
                                           // qrPromise.then(...).catch(...)
```

Cae al servicio externo `api.qrserver.com` (mismo patrón que `confirmarPedido()` de `tienda.html`
y el guard de `seguimiento.html`), de modo que el recibo **sigue imprimiéndose con QR** aunque la
librería local falle. El camino feliz (CDN OK) no cambia: usa el QR local sin terceros.

### 🔒 Hardening aplicado (misma clase, defensivo) — `admin-taller.html`, `imprimirPlantilla()`

La hoja de recepción en blanco tenía la **misma** llamada sin guard (`await QRCode.toDataURL(...)`).
Ahí sí estaba dentro de un `try/catch`, así que no moría en silencio — pero abortaba **toda** la
plantilla con un alert de error. Mismo guard + respaldo a `api.qrserver.com`: ahora la plantilla
se imprime igual aunque el CDN del QR esté caído. Es la única clase de defecto que seguía abierta
en estos dos métodos; `seguimiento.html` y `tienda.html` ya la cubrían.

### 🌿 Mantenimiento de `verificar_ramas.js`

El guardia avisaba en falso de **6 ramas** (`772eqg`/24-sep, `dysbbr`/01-oct, `ilzhm8`/17-sep,
`p5bqxc`/08-oct, `w1z417`/29-oct y `ykm27q`/12-nov — esta última apareció a mitad de ciclo tras un
`git fetch --prune`) cuyo contenido **ya está en `main`** — mismo caso de los bloques anteriores:
squash-merge + clon shallow hacen que `git merge-tree HEAD rama` aborte con "refusing to merge
unrelated histories" y, sin poder comparar el árbol, las lista como pendientes. **0 PRs abiertas
previas** (`gh api .../pulls`). Verificado leyendo `main` archivo por archivo (todos los guards
están presentes) y registradas en `ramas_descartadas.txt` → el guardia vuelve a dar verde (exit 0).

### 📭 Nota: buzón no legible este ciclo

`COORDINACION_CLAUDE.md` (repo `officell-ia`) **no se pudo leer**: ese repo está fuera del alcance
de GitHub de la sesión (403). Se deja constancia, igual que en los ciclos del 29-oct y 12-nov.

---

## ✅ 2026-11-12 — Bug de seguimiento (QR pisa el pedido) + cierre de D1/D2 de escape

**Revisión semanal.** Barrido de los 7 archivos del alcance (`tienda.html`, `taller.html`,
`seguimiento.html`, `index.html`, `admin-productos.html`, `admin-taller.html`,
`admin-keyson.html`), dos auditorías cruzadas (públicas / paneles):

- `node --check` sobre **todos** los bloques `<script>` en línea de los 8 archivos → 0 errores.
- Auth 100% **JWT Bearer** (`Authorization: Bearer` + `sessionStorage oc_admin_jwt`) en los 3
  paneles. **0 rastros de `x-admin-token`**.
- 0 referencias DOM rotas, 0 `var()` CSS sin resolver (el único sin raíz, `var(--verde,#00A74A)`,
  tiene fallback), 0 handlers `on*` colgados, headers de auth presentes en todas las llamadas
  protegidas. Lecturas de arreglos del backend guardadas (`Array.isArray`/`|| []`).

### 🐞 Bug real corregido — `seguimiento.html`, `buscar()`

El QR del pedido se generaba con `QRCode.toCanvas(...)` **dentro del `try`**, después de haber
renderizado ya el pedido válido. Si `qrcode.min.js` no cargó (CDN bloqueado/offline/ad-blocker),
`QRCode` es `undefined` y la llamada lanza **síncronamente** `TypeError`: el `catch` de abajo
**pisaba el pedido ya mostrado** con un falso `⚠️ Error de conexión. Intenta de nuevo.` — un
cliente cuyo pedido SÍ se encontró veía un error inexistente.

```js
// ANTES (seguimiento.html)         // DESPUÉS
QRCode.toCanvas(...).catch(()=>{}); // if (typeof QRCode !== 'undefined') { QRCode.toCanvas(...).catch(()=>{}); }
```

Mismo guard que `tienda.html` ya aplica en `confirmarPedido()`. El camino feliz no cambia.

### 🔒 Hardening de escape aplicado (defensivo, Baja) — cierra D1 y D2

Tres campos `estado`/`condicion` (enums fijados por el propio panel) caían en su **valor crudo del
backend** dentro de `innerHTML` sin `escHtml()`/`esc()`, mientras el campo hermano sí escapaba.
No explotables hoy (son enums), pero es exactamente la clase que la revisión persigue y eran
inconsistencias ya anotadas como D1/D2 el 15-oct. Cerradas:

- `admin-productos.html` · `condBadge(c)` → `${escHtml(c||'—')}` (igual que `imprimirInventario`). **[D2]**
- `admin-productos.html` · `renderPedidos()` → `label: escHtml(p.estado || 'pendiente')` (solo el
  fallback; las etiquetas conocidas del `estadoMap` son literales seguros).
- `admin-taller.html` · `badgeLabel()` → `return m[estado] || esc(estado);` (usado en `renderTabla`
  y `verDetalle`, ambos `innerHTML`). **[D1]**
- `admin-taller.html` · recibo/print línea del Estado → `${esc(badgeLabelText(o.estado))}`. El
  escape va en el **call site**, no en `badgeLabelText()`, porque esa función también alimenta el
  CSV de `exportarCSV()` (escapar ahí corrompería el CSV con entidades HTML).

### 🧹 Mantenimiento de `verificar_ramas.js`

Registradas en `ramas_descartadas.txt` dos ramas que el guardia listaba en falso (squash-merge +
clon shallow → "unrelated histories"), con su contenido **verificado en main**:
`oaafyl` (10-sep, revertir el switch de producto al fallar el guardado — en main vía
`toggleCampo(…,chk)`) y `yjsn74` (15-oct, escapes de backend — en main). `verificar_ramas.js`
vuelve a dar verde (exit 0).

### 🔀 PR de ciclos anteriores

**PR #18** (rev. 29-oct, guard `(p.nombre||'')` en filtros de búsqueda) estaba abierta y lista:
revisada, validada (`node --check` limpio, única, sin tocar archivos generados) y **mergeada a
main** al inicio de este ciclo.

### Nota

El buzón `COORDINACION_CLAUDE.md` (repo `officell-ia`) **no se pudo leer**: ese repo está fuera del
alcance de GitHub de la sesión (403).

---

## ✅ 2026-10-29 — Hardening: guard de `nombre` en los filtros de búsqueda cliente

**Revisión semanal: sin bugs críticos.** Barrido de los 7 archivos del alcance (`tienda.html`,
`taller.html`, `seguimiento.html`, `index.html`, `admin-productos.html`, `admin-taller.html`,
`admin-keyson.html`):

- `node --check` sobre **todos** los bloques `<script>` en línea → 0 errores de sintaxis.
- Auth 100% **JWT Bearer** (`Authorization: Bearer` + `sessionStorage oc_admin_jwt`) en los 3
  paneles. **0 rastros de `x-admin-token`** (mecanismo eliminado).
- 0 referencias DOM rotas (cruzado `getElementById()` y `querySelector('#…')` vs los `id=`
  declarados en cada archivo).
- 0 variables CSS sin resolver. El único `var()` sin definición local, `var(--verde,#00A74A)` en
  el botón de subida de `admin-productos.html`, **tiene valor de fallback** → resuelve a verde, no
  es un bug.
- 0 handlers `on*` apuntando a funciones inexistentes.
- Datos del backend guardados consistentemente (`Array.isArray`/`|| []`) y datos de usuario/backend
  escapados con `esc()`/`escHtml()` en cada `innerHTML`.

**Hardening aplicado (defensivo, 1 clase).** El filtro de búsqueda del lado cliente llamaba
`p.nombre.toLowerCase()` **sin guard**, mientras el campo hermano `descripcion` **sí** estaba
guardado en la misma expresión:

```js
// tienda.html, renderProductos()
if (busquedaActiva && !p.nombre.toLowerCase().includes(busquedaActiva.toLowerCase())) return false;  // ❌
// admin-productos.html, filtrarTabla()/imprimirInventario()/exportarCSVProductos()
(!buscar || p.nombre.toLowerCase().includes(buscar) || (p.descripcion||'').toLowerCase().includes(buscar))  // ❌ nombre sin ||''
```

⛔ Si el backend devolviera alguna vez un producto sin `nombre`, `p.nombre.toLowerCase()` lanza
`TypeError`. El `throw` ocurre dentro del callback de `.filter`, **fuera de todo `try/catch`**: en
`tienda.html` `renderProductos()` se invoca desde `buscar()` (setTimeout), `filtrarCategoria()` y
`filtrarCondicion()`, no desde el `try` de `cargarProductos()`, así que la grilla deja de
actualizarse al buscar/filtrar. En `admin-productos.html` lo mismo desde `filtrarTabla()` (el
`oninput` del buscador). Hoy el alta de producto exige `nombre`, así que la probabilidad real es
baja — es un guard defensivo, no un crash reproducido.

| Archivo | Punto | Fix |
|---|---|---|
| `tienda.html` | filtro del catálogo (`renderProductos`) | `(p.nombre\|\|'').toLowerCase()` |
| `admin-productos.html` | `filtrarTabla`, `imprimirInventario`, `exportarCSVProductos` (3 puntos) | `(p.nombre\|\|'').toLowerCase()` |

Alineado con el `(p.descripcion||'')` que ya estaba justo al lado. El camino feliz no cambia.
Prioridad: **Baja** (defensivo). `taller.html` ya guarda sus filtros con `(o.equipo||'')` etc.;
`admin-taller.html` y `admin-keyson.html` no tienen el patrón.

**Mantenimiento de `verificar_ramas.js`.** Avisaba en falso de 2 ramas de PRs **ya mergeados**:
`origin/claude/jolly-noether-7ih9bc` (PR #9) y `origin/claude/jolly-noether-t0fkn8` (PR #10). Ambos
fueron squash-merge, así que `git merge-tree HEAD rama` aborta con "refusing to merge unrelated
histories" en el clon shallow y el guardia, sin poder comparar árboles, las listaba como
pendientes. Verificado leyendo `main` que su contenido está en producción (QR local en
`confirmarPedido()` de `tienda.html`; `escHtml(url)` en `actualizarPreviews()` de
`admin-productos.html`) y agregadas a `ramas_descartadas.txt` con el motivo → `verificar_ramas.js`
vuelve a dar verde (exit 0). Mismo caso documentado que el bloque del 8-oct.

**Nota de coordinación.** El buzón `COORDINACION_CLAUDE.md` (repo `officell-ia`) **no se pudo leer**
este ciclo: ese repo está fuera del alcance de GitHub de esta sesión (la API devuelve 403). Queda
pendiente revisarlo desde una sesión con acceso.

---

## ✅ 2026-10-15 — `tienda.html` y `taller.html`: datos del backend sin escapar e array sin guard

**El caso 1 — catálogo revienta si `/categorias` o `/productos` responde sin su arreglo
(`tienda.html`, `cargarProductos()`).** Las dos respuestas se usaban confiando **solo** en el
flag `.ok`, sin verificar que el arreglo anidado existiera:

```js
todosProductos = prodData.ok ? prodData.productos : [];          // ❌ productos puede faltar
if (catData.ok && catData.categorias.length > 0) { ... }          // ❌ .length sobre undefined
```

⛔ Si `/categorias` devuelve `ok:true` sin la clave `categorias` (DB vacía, payload parcial,
cambio de contrato del endpoint), `catData.categorias.length` lanza
`TypeError: Cannot read properties of undefined (reading 'length')`. El `throw` cae en el
`try/catch` de `cargarProductos()`, así que `renderProductos()` **nunca corre** y la página muestra
"No se pudo conectar con la tienda" aunque los productos sí hayan cargado. El caso de `productos`
ausente es más filoso: `todosProductos` queda `undefined` y, como los handlers de filtro/búsqueda
(`filtrarCategoria`, `filtrarCondicion`, `buscar` → `renderProductos`/`.filter`) **no** están
envueltos en `try/catch`, el primer clic en cualquier filtro lanza un `TypeError` no atrapado y
rompe toda la interacción del catálogo.

| Archivo | Línea | Problema | Fix aplicado |
|---|---|---|---|
| `tienda.html` | 485 | `prodData.ok ? prodData.productos : []` sin verificar el arreglo | `(prodData.ok && Array.isArray(prodData.productos)) ? prodData.productos : []` |
| `tienda.html` | 490 | `catData.ok && catData.categorias.length` sin verificar el arreglo | `catData.ok && Array.isArray(catData.categorias) && catData.categorias.length > 0` |

Mismo patrón `Array.isArray(...)` que ya aplican `seguimiento.html`, `admin-keyson.html` e
`index.html` (fix del 2026-10-08). El camino feliz no cambia.

**El caso 2 — XSS almacenado por el ícono de categoría sin escapar (`tienda.html`,
`renderProductos()`).** El ícono de categoría viene crudo del backend
(`mapaIconosCat[c.categoria] = c.icono`) y se interpolaba **sin escapar** en el `innerHTML` de cada
tarjeta de producto, tanto en el placeholder sin imagen como dentro del handler `onerror` de la
imagen:

```js
const icono = mapaIconosCat[p.categoria_web] || '📦';   // ❌ crudo
...
: `<div class="producto-img-placeholder">${icono}</div>`;                 // línea 604
onerror="...innerHTML='<div style=...>${icono}</div>'"                      // línea 601
```

⛔ Un `icono` como `"><img src=x onerror=alert(document.cookie)>` se renderiza como HTML real en la
línea 604 → **XSS almacenado** que se dispara en cualquier visitante del catálogo. Era inconsistente
con el **mismo** valor, que sí se escapa para los botones de filtro (línea 496,
`escHtml(c.icono + ' ' + c.label)`): escapar el ícono estaba claramente previsto y solo se omitió
aquí. El dato es de origen admin (las categorías las crea el panel), así que el riesgo real es menor
que el de un input de cliente, pero sigue siendo un hueco de escape.

| Archivo | Línea | Problema | Fix aplicado |
|---|---|---|---|
| `tienda.html` | 587 | `c.icono` interpolado crudo en `innerHTML` (líneas 601 y 604) | escapar en origen: `const icono = escHtml(mapaIconosCat[p.categoria_web] \|\| '📦')` |

Escapar en origen cubre los dos puntos de interpolación; los emojis no se ven afectados por
`escHtml`.

**El caso 3 — fechas sin escapar en la vista pública de seguimiento (`taller.html`,
`buscarOrden()`).** En el resultado de seguimiento, todos los campos de la orden pasan por `esc()`
(`equipo`, `cliente_nombre`, `codigo_seguimiento`, `estado`, `notas`, `formatTipo(...)`) **menos
dos**: las fechas, interpoladas crudas en `innerHTML`.

```js
<div class="dato-valor">${o.fecha_entrada || '—'}</div>          // ❌  línea 453
<div class="dato-valor">${o.fecha_estimada || 'Por confirmar'}</div>  // ❌  línea 457
```

⛔ Son campos del backend reflejados a cualquiera que consulte ese código de seguimiento. Hueco de
escape inconsistente idéntico al del `formatTipo` cerrado el 2026-07-16.

| Archivo | Línea | Problema | Fix aplicado |
|---|---|---|---|
| `taller.html` | 453 | `o.fecha_entrada` crudo en `innerHTML` | `${esc(o.fecha_entrada) \|\| '—'}` |
| `taller.html` | 457 | `o.fecha_estimada` crudo en `innerHTML` | `${esc(o.fecha_estimada) \|\| 'Por confirmar'}` |

(`esc('')` devuelve `''`, así que los respaldos `'—'` / `'Por confirmar'` siguen funcionando.)

**Verificación.** Extraídos los bloques `<script>` (JS real, excluyendo los `application/ld+json`) de
`taller.html` y `tienda.html` a `.js` temporales y corridos con `node --check`: todos sin errores de
sintaxis. `node verificar_ramas.js` → "Todo lo revisado esta en main".

**Mejoras no críticas documentadas este ciclo (defensa en profundidad, no son bugs explotables):**

| # | Archivo | Observación | Prioridad |
|---|---|---|---|
| D1 | `admin-taller.html` | `codigo_seguimiento`, `fecha_entrada` y `fecha_estimada` se interpolan sin `esc()` en la tabla/detalle. Son códigos y fechas generados por el backend con formato controlado y la vista es solo para el admin autenticado → no explotable, pero convendría escaparlos por consistencia. | Baja |
| D2 | `admin-productos.html` | `condBadge()` interpola `p.condicion` sin escapar (la ruta de impresión sí escapa). El valor es un enum fijo del `<select>` (nuevo/usado/reacondicionado) y el producto lo crea el admin → no controlable por atacante. Escapar por consistencia. | Baja |

**Notas de la revisión 2026-10-15:** revisados los siete archivos del alcance — `tienda.html`,
`taller.html`, `seguimiento.html`, `index.html` y los tres paneles `admin-productos.html`,
`admin-taller.html`, `admin-keyson.html` — más `config.js`. **Auth 100 % JWT Bearer vía
`sessionStorage oc_admin_jwt` + `Authorization: Bearer` en los tres paneles; ningún `x-admin-token`
ni `oc_admin_token` en el código** (verificado por grep). `seguimiento.html` e `index.html` limpios
(ya blindados con `Array.isArray` y `esc()` en ciclos previos). Los tres paneles limpios: todas las
refs `getElementById`/`querySelector` resuelven, todas las `var(--…)` están definidas en `:root`, los
arreglos del backend tienen guard (`|| []` en productos/taller, `Array.isArray` en keyson) y los
datos de cliente se escapan. Sin código muerto ni funciones duplicadas nuevas. 0 PRs de ciclos
anteriores sin fusionar al abrir la revisión. Sin pendientes abiertos en Web.

---

## ✅ 2026-10-08 — `index.html` leía `d.productos.length` sin guard y anulaba su propio fallback

**El caso.** El bloque de "productos destacados" del home (`index.html`, IIFE al final del `<body>`)
pide primero los destacados y, si no hay, cae a pedir el catálogo completo. El fallback ya está
escrito a la defensiva — `prods = (d.productos || []).slice(0, 8)` — pero **la primera lectura no**:

```js
let prods = d.ok && d.productos.length ? d.productos : [];   // ❌ d.productos puede venir undefined
```

⛔ **Si el endpoint `?destacados=true` responde `ok:true` sin la clave `productos`** (un refactor del
endpoint, un `ok` sin arreglo), `d.productos.length` lanza
`TypeError: Cannot read properties of undefined (reading 'length')`. El error **no cae en un
estado vacío**: revienta toda la IIFE hacia el `catch`, que pinta solo un enlace "Ver tienda →".
Peor aún, **el fallback al catálogo completo (que sí está blindado) nunca llega a correr**, porque el
`throw` ocurre antes. Resultado: el home se queda sin su carrusel de productos aunque el backend
general sí tenga catálogo.

| Archivo | Línea | Problema | Fix aplicado |
|---|---|---|---|
| `index.html` | 623 | `d.ok && d.productos.length` sin verificar que el arreglo exista | `d.ok && Array.isArray(d.productos) && d.productos.length` |

El fix usa `Array.isArray(...)`, el mismo patrón que ya aplica `seguimiento.html`
(`const items = Array.isArray(p.productos) ? p.productos : []`) y `admin-keyson.html`. El camino feliz
(destacados con datos → carrusel) no cambia; la única diferencia es que un `ok:true` sin `productos`
ahora **sí** cae al fallback del catálogo completo, como siempre se pretendió. Prioridad **Media**
(depende de que el backend cambie su contrato), costo nulo. Bloque `<script>` de `index.html` verificado
con `node --check` (2 bloques JS en línea, sin errores de sintaxis).

**Mantenimiento del guardia `verificar_ramas.js`.** El guardia avisaba en falso de **cinco ramas de PRs
ya mergeados** (#2, #3, #4, #5, #6 — contenido en producción desde julio/agosto). La causa: GitHub los
mergeó por *squash*, que crea un commit sin ancestro común con la rama; `git merge-tree HEAD rama`
aborta con *"refusing to merge unrelated histories"* y el script, al no poder comparar árboles, las
listaba como pendientes. Verificado uno por uno que el contenido está en `main` (README idéntico;
`filtrarTabla`/`filtrarPedidos`, `renderPaginacionProductos`, `esc(formatTipo(...))` presentes) y
registradas las cinco en `ramas_descartadas.txt` con el motivo. El guardia vuelve a dar verde limpio,
para que un pendiente real no se esconda entre falsos avisos.

**Notas de la revisión 2026-10-08:** revisados los tres paneles (`admin-taller.html`,
`admin-productos.html`, `admin-keyson.html`), `config.js` y las páginas de cliente que tocan el backend
(`tienda.html`, `seguimiento.html`, `taller.html`, `index.html`). **Auth 100 % JWT Bearer vía
`sessionStorage oc_admin_jwt` + `Authorization: Bearer` en los tres paneles; ningún `x-admin-token` ni
`oc_admin_token` en el código** (verificado por grep). Los `localStorage` de `tienda.html` son solo el
carrito, no auth. Los guards del backend quedaron consistentes en todos los puntos: `admin-productos`
(`|| []`), `admin-taller` (`|| []`), `admin-keyson` (`Array.isArray`), `seguimiento` (`Array.isArray`)
y ahora `index.html` (`Array.isArray`). Sin código muerto ni funciones duplicadas nuevas. Todo el JS en
línea de los archivos tocados compila.

**Hallazgos menores (prioridad Baja, no aplicados — no rompen funcionalidad):**

- `taller.html` (`cargarServicios`, ~línea 367): `d.servicios.map(...)` sin `Array.isArray`. Está dentro
  de un `try/catch`, así que un `ok:true` sin `servicios` no rompe la página — degrada al mensaje
  genérico "No se pudieron cargar los servicios." en vez de dejar la grilla vacía. Baja porque el
  `catch` ya lo contiene; si se quisiera consistencia total, aplicar el mismo `Array.isArray` que el
  resto.
- `taller.html` (~líneas 453 y 457): `${o.fecha_entrada || '—'}` y `${o.fecha_estimada || 'Por
  confirmar'}` se interpolan en `innerHTML` **sin `esc()`**, únicos campos del detalle de orden sin
  escapar (el resto pasa por `esc()`). Son fechas que fija el admin, no texto libre del cliente, así que
  el riesgo XSS es mínimo; es más una inconsistencia de endurecimiento. Baja.

---

## ✅ 2026-10-01 — `admin-productos.html` no protegía los arreglos del backend con `|| []`

**El caso.** Los otros dos paneles ya blindan los arreglos que llegan del backend:
`admin-taller.html` hace `ORDENES = d.ordenes || []` y `admin-keyson.html` antepone
`Array.isArray(...)` antes de leer `.length` (ese guard va en el PR abierto #14). **`admin-productos.html`
era el único que asignaba los arreglos en crudo:** `todosProductos = d.productos`,
`todosPedidos = d.pedidos` y `categoriasCache = d.categorias`.

⛔ **Si el backend responde `ok:true` sin la clave del arreglo** (un refactor del endpoint, un `ok` sin
`productos`, etc.), el valor queda `undefined` y la primera lectura de `.length`/`.map()` lanza
`TypeError: Cannot read properties of undefined (reading 'length')`:

- `cargarProductos()` → `updateStats(todosProductos)` revienta y la pestaña muestra
  **"Error: Cannot read properties of undefined…"** en vez del estado vacío **"Sin productos"**.
- `cargarPedidos()` → `renderPedidos()` revienta igual (en vez de **"Sin pedidos aún"**).
- `cargarCategorias()` → `categoriasCache` queda `undefined`; `poblarSelectCategoria()` corre **fuera**
  del `try`, así que el `.map()` revienta sin red de seguridad y en la siguiente llamada
  `categoriasCache.length` también explota.

| Archivo | Línea aprox. | Problema | Fix aplicado |
|---|---|---|---|
| `admin-productos.html` | 538 (`cargarCategorias`) | `categoriasCache = d.categorias` sin guard | `d.categorias \|\| []` |
| `admin-productos.html` | 568 (`cargarProductos`) | `todosProductos = d.productos` sin guard | `d.productos \|\| []` |
| `admin-productos.html` | 1172 (`cargarPedidos`) | `todosPedidos = d.pedidos` sin guard | `d.pedidos \|\| []` |

**Verificado:** el JS en línea sigue compilando (`new Function` sobre el bloque `<script>`). Cambio
mínimo y defensivo; el camino feliz (arreglo con datos → render normal) no cambia, y ahora los tres
paneles son consistentes. Prioridad **Media** (depende de que el backend rompa su contrato), pero el
costo del fix es nulo y cierra la inconsistencia entre paneles.

**Notas de la revisión 2026-10-01:** revisados los tres paneles (`admin-taller.html`,
`admin-productos.html`, `admin-keyson.html`), `config.js` y las páginas de cliente que tocan el backend
(`tienda.html`, `seguimiento.html`, `taller.html`). **Auth 100 % JWT Bearer vía `authHeaders()` en los
tres paneles; ningún `x-admin-token` en el repo** (verificado por grep). **0 referencias DOM rotas**
(cada `getElementById()` cruzado contra los `id=` de cada archivo: taller 45/45, productos 44/44,
keyson 14/14). Sin funciones duplicadas ni código muerto. Paginación, filtros de búsqueda, filtro de
fechas, export CSV (3 pestañas) + PDF/impresión de inventario, y spinners de carga presentes y
consistentes. Todo el JS en línea compila (`new Function`).

⚠️ **Dos revisiones anteriores siguen en PR abierto sin fusionar a `main`**, así que sus fixes **no
están** en el código vivo todavía: el PR **#14** (guards `Array.isArray` en `admin-keyson.html`) y el
PR **#13** (escapar el nombre del producto en el checkout de `tienda.html`). No se vuelven a tocar acá
para no duplicar; conviene fusionarlos.

**Hallazgos menores (prioridad Baja, no aplicados — no rompen funcionalidad):**

- `admin-taller.html` (`copiarCodigo`, ~línea 1152): `navigator.clipboard.writeText(c).then(...)` no
  tiene `.catch`. En un contexto sin permiso de portapapeles la promesa se rechaza sin aviso al usuario
  y sin el toast "¡Código copiado!". En `github.io` (HTTPS) funciona, por eso es Baja.
- `admin-productos.html` (botón subir foto, ~línea 403): usa `var(--verde,#00A74A)` pero `--verde` no
  está definido en `:root`; pinta bien por el valor de respaldo. Cosmético, ya anotado en revisiones
  previas; no se toca.

---

## ✅ 2026-09-24 — el panel de Keyson mostraba "Error" en vez del estado vacío (`admin-keyson.html`)

**El caso.** `admin-keyson.html` (chat de WhatsApp de Keyson) tiene dos GETs que renderizan
listas: `cargarClientes()` (lista de conversaciones) y `abrirConversacion()` (mensajes de una).
Ambos comprobaban el resultado así:

```js
const d = await r.json();
if (!d.ok || !d.clientes.length) { …estado vacío… }   // y el gemelo con d.mensajes
```

⛔ **`.length` sobre un arreglo ausente lanza `TypeError`.** Si el backend responde
`{ok:true}` **sin** la clave `clientes` (o `mensajes`) —contrato roto, respuesta parcial, o un
cambio futuro del backend—, `d.clientes.length` revienta, la excepción cae en el `catch` y el
panel pinta **"Error cargando clientes"** / **"Error cargando mensajes"**. Es decir: ante un
período legítimamente vacío el admin veía un error rojo en vez del mensaje correcto
("Sin conversaciones en este período" / "Sin mensajes registrados"). Confunde y hace pensar que
el panel está caído cuando no lo está.

| Archivo | Línea aprox. | Problema | Fix aplicado |
|---|---|---|---|
| `admin-keyson.html` | 271 (`cargarClientes`) + 336 (`abrirConversacion`) | `!d.clientes.length` / `!d.mensajes.length` lanzan `TypeError` si la clave del arreglo no viene en la respuesta; el error cae en el `catch` y muestra un mensaje de error engañoso en vez del estado vacío. | Se antepone `Array.isArray(...)` en ambos: `!d.ok \|\| !Array.isArray(d.clientes) \|\| !d.clientes.length`. Si el arreglo falta, cae limpio en el estado vacío correcto. Sin cambios en el camino feliz (arreglo con datos → `.map()` igual que antes). |

**Verificado:** el JS en línea de los dos bloques `<script>` compila (`new Function`). Cambio
mínimo y defensivo, del mismo tipo que el hardening que este ciclo ya viene aplicando.

**Notas de la revisión 2026-09-24:** revisados los tres paneles (`admin-taller.html`,
`admin-productos.html`, `admin-keyson.html`), `config.js` y las páginas de cliente que tocan el
backend (`tienda.html`, `seguimiento.html`, `taller.html`). **Auth 100 % JWT Bearer vía
`authHeaders()` en los tres paneles; ningún `x-admin-token` en el repo** (verificado por grep —
solo aparece en docs históricos). Sin variables CSS ni referencias DOM rotas, sin funciones
duplicadas ni código muerto. Paginación (25/25/20 en taller/productos/pedidos), filtros de
búsqueda, filtro de fechas del taller, export CSV en las tres pestañas + PDF/impresión de
inventario, y spinners de carga: **todo presente y consistente.** El QR del modal de confirmación
de `tienda.html` ya se genera localmente con respaldo externo (pendiente #19 cerrado). El checkout
maneja doble-submit, rechazo por stock del servidor y caída de red. Único hallazgo accionable: el
`.length` sin guard en Keyson (arriba), ya corregido. **No quedan pendientes abiertos en Web.**

---

## ✅ 2026-09-17 — el resumen del checkout no escapaba el nombre del producto (`tienda.html`)

**El caso.** En `tienda.html` el nombre del producto se pinta con `innerHTML` en varios lugares
(catálogo, ficha, carrito). En **todos** pasa por `escHtml()`… menos en uno: `abrirCheckout()`,
que arma el resumen del pedido (`#resumenItems`) justo antes de pagar.

⛔ **`abrirCheckout()` interpolaba `i.nombre` crudo** (`${i.nombre}` en vez de `${escHtml(i.nombre)}`),
siendo el **único** punto de la página donde un nombre de producto entra a `innerHTML` sin escapar.
Es el gemelo del fix que ya se hizo en `renderCarrito()` (que sí escapa). Los nombres los pone Adonias
desde el panel, así que no es una vía de inyección desde el cliente, pero **sí es un bug de
presentación real**: un producto con `<`, `>`, `&` o `"` en el nombre (p. ej. *"Cable 3-en-1 <USB-C>"*
o *"Funda 6.5\" antishock"*) se veía correcto en el carrito y **mangleado o cortado en la pantalla de
pago** — la última que ve el cliente antes de confirmar. Misma clase de hueco que se cerró en
`admin-productos.html` (previews, 2026-08-27) y `taller.html` (`formatTipo`, 2026-07-16): "escapar en
cada punto donde un dato del backend se interpola en HTML".

| Archivo | Línea aprox. | Problema | Fix aplicado |
|---|---|---|---|
| `tienda.html` | 820 (`abrirCheckout`) | El nombre del producto se interpolaba crudo en el resumen del checkout (`#resumenItems`); un nombre con `<`/`>`/`&`/`"` rompía el HTML de esa pantalla. | `${i.nombre}` → `${escHtml(i.nombre)}`, alineado con `renderCarrito()` y el resto de la página. |

**Nota:** las otras dos apariciones del nombre en `confirmarPedido()` NO necesitan escape y se dejaron
como están: una arma el **texto plano** del mensaje de WhatsApp (línea 919) y la otra el **JSON** del
pedido al backend (línea 931); ninguna toca `innerHTML`. La cantidad (`i.cantidad`) es numérica del
carrito, se dejó cruda igual que en `renderCarrito()`.

**Verificado:** el JS en línea de `tienda.html` compila (`node --check` sobre los bloques `<script>`,
excluyendo el `application/ld+json`). Cambio mínimo, una sola interpolación.

**Notas de la revisión 2026-09-17:** revisados los tres paneles (`admin-taller.html`,
`admin-productos.html`, `admin-keyson.html`), `config.js` y las páginas de cliente que tocan el backend
(`tienda.html`, `seguimiento.html`, `taller.html`). Desde la revisión anterior **no cambió código de
los paneles** — solo fichas de producto y el sitemap. **Auth 100 % JWT Bearer vía `authHeaders()` en
los tres paneles; ningún `x-admin-token` en el repo** (verificado por grep). **0 referencias DOM rotas**
(cruzado cada `getElementById()` contra los `id=` del archivo) y **0 variables CSS sin resolver**
(`var(--verde,#00A74A)` en `admin-productos.html` usa valor de respaldo, así que pinta bien; queda como
nota menor, no rompe nada). Sin funciones duplicadas ni código muerto. Paginación, filtros, export
CSV/PDF y spinners consistentes en los tres paneles. Único hallazgo accionable: el escape del checkout
(arriba), ya corregido. **No quedan pendientes abiertos en Web.**

---

## ✅ 2026-09-10 — el switch de la tabla de productos mentía cuando fallaba el guardado (`admin-productos.html`)

**El caso.** En la tabla de Inventario cada producto tiene tres switches (**En Web**, **Destacado**,
**Venta permanente**) que guardan al vuelo con `toggleCampo()` (PUT `/admin/producto/:id`).

⛔ **Si el PUT fallaba, el switch se quedaba pintado en el estado nuevo.** El `onchange` corre
**después** de que el navegador ya volteó el checkbox, así que ante un error de red o un rechazo del
backend (`d.ok` falso) lo único que pasaba era un `toast` de error que se va solo en 3 s. Resultado:
un producto que se ve **"En Web"** en pantalla y que el backend nunca publicó (o al revés, uno que
se cree despublicado y sigue a la venta). Silencioso y directo sobre lo que el cliente ve en la tienda.

| Archivo | Línea aprox. | Problema | Fix aplicado |
|---|---|---|---|
| `admin-productos.html` | 621/627/633 (render) + 853 (`toggleCampo`) | El checkbox no se revertía cuando el guardado fallaba; quedaba mostrando un estado que el backend no aceptó. | Los tres `onchange` pasan ahora el propio checkbox (`this`) a `toggleCampo(id, campo, valor, chk)`, y el `catch` hace `chk.checked = !chk.checked` para devolver el switch a su estado real. En `401` el `apiFetch` ya hace `doLogout()` (la app se oculta), así que revertir ahí no molesta. |

**Verificado:** el JS en línea compila (`new Function` sobre el bloque `<script>`). Cambio mínimo,
sin tocar el camino feliz (guardado OK sigue igual: actualiza `todosProductos`, `updateStats` y toast).

**Notas de la revisión 2026-09-10:** revisados los tres paneles (`admin-taller.html`,
`admin-productos.html`, `admin-keyson.html`), `config.js` y las páginas de cliente que tocan el
backend. Desde la revisión anterior (2026-09-04) **no cambió código de los paneles** — solo fichas de
producto y el sitemap. **Auth 100 % JWT Bearer vía `authHeaders()` en los tres paneles; ningún
`x-admin-token` en el repo** (verificado por grep). Sin variables CSS ni referencias DOM rotas, sin
funciones duplicadas ni código muerto. Paginación, filtros, export CSV/PDF y spinners consistentes.
Único hallazgo accionable: el switch que no revertía (arriba), ya corregido. **No quedan pendientes
abiertos en Web.**

---

## ✅ 2026-09-04 — la tienda muestra el rechazo del pedido (`e60ef74`)

**El caso.** El servidor pasó a rechazar los pedidos sin stock (`462dd25` del repo IA, decisión de
Adonias: *"que lo rechace y le diga cuánto hay"*). Al conectarlo apareció que la tienda no podía
mostrar ese rechazo.

⛔ **La rama de `ok:false` de `confirmarPedido()` era MUDA.** Estaba así:

```js
const d = await r.json();
if (d.ok) { codigo = d.codigo_seguimiento; ... }
// …y si NO venía ok, no pasaba nada
```

No se avisaba nada y **se abría WhatsApp igual** con el mensaje del pedido, así que el cliente
creía que había entrado. Lo único protegido era el modal de confirmación, por `if (codigo)`.

Ya era un fallo antes, pero con el rechazo por stock habría sido peor: a Adonias le llegaría por
WhatsApp un pedido que el sistema acababa de rechazar.

**El arreglo:** se guarda el mensaje del servidor en `rechazo` y se corta **antes** de
`window.open` de WhatsApp. El carrito **no se borra**, para que el cliente baje la cantidad y
reintente. Verificado que el corte va antes de abrir WhatsApp y que el JS en línea compila.

ℹ️ **El fallo de RED se dejó exactamente como estaba, a propósito.** Si la API no contesta
(excepción del `fetch`), WhatsApp se abre igual: perder la venta porque el servidor no respondió
sería peor que registrarla a mano. Solo se corta cuando el servidor **responde** que no.

**Prueba pendiente, de Adonias:** agregar algo con poco stock, subir la cantidad por encima desde
el carrito y confirmar. Debe verse el aviso con la cantidad real y **no** debe abrirse WhatsApp.

---

## ✅ Bug de lógica corregido — revisión 2026-09-03

| Archivo | Línea aprox. | Problema | Fix aplicado |
|---|---|---|---|
| `tienda.html` | 694 (`agregarCarrito`) + 783 (`cambiarQty`) | **EL BOTÓN "+" DEL CARRITO NO RESPETABA EL STOCK — anulaba parcialmente el guard de agotados (2026-08-09).** `agregarCarrito()` topa la cantidad al stock disponible (`if (carrito[idx].cantidad >= disponible)`), pero el botón **+** del panel del carrito llama a `cambiarQty(idx, +1)`, que hacía `carrito[idx].cantidad += delta` **sin ningún tope**. Un cliente podía agregar la última unidad (capada a 1) y luego subirla a 2, 3, … desde el carrito, pidiendo más de lo que hay en el local. La causa de fondo: al agregar, `carrito.push({ ...producto, cantidad: 1 })` **pisa** `producto.cantidad` (que trae el stock) con la cantidad pedida, así que `cambiarQty()` se quedaba sin el dato del stock para poder validar. | (1) Al agregar se guarda el stock aparte: `{ ...producto, cantidad: 1, _stock: disponible }`, y en el re-agregado se refresca `carrito[idx]._stock = disponible` con el stock más reciente. (2) `cambiarQty()` ahora, **solo al incrementar** (`delta > 0`), topa contra `_stock`: si `cantidad >= _stock` avisa (`Solo tenemos N unidad(es)…`) y no sube. **Degradación limpia:** los carritos ya guardados en `localStorage` no tienen `_stock` (`Number(undefined)` no es finito) → no se topan, igual que antes, y la revalidación real la hace el backend al registrar el pedido. `_stock` **no** se filtra: `confirmarPedido()` solo manda `{id, nombre, precio, cantidad}`, y el render del carrito no lo muestra. Verificado con chequeo de sintaxis del JS inline. |

**Notas de la revisión 2026-09-03:** revisados `admin-taller.html`, `admin-productos.html`, `admin-keyson.html`, `config.js` y las páginas de cliente que tocan el backend (`tienda.html`, `seguimiento.html`, `taller.html`). Desde la revisión anterior (2026-08-27) **no cambió código de los paneles** — solo se publicaron fichas de producto, el sitemap y el cambio de fotos del ZTE/Laver (documentado arriba). **Auth 100 % JWT Bearer vía `authHeaders()` en los tres paneles; ningún `x-admin-token` en el repo** (verificado por grep). `apiFetch()` maneja `401` en taller/productos; keyson hace `logout()` en `401`. Sin variables CSS ni referencias DOM rotas, sin funciones duplicadas ni código muerto nuevo. Paginación, filtros, export CSV/PDF y spinners consistentes en los tres paneles.
- **Único hallazgo accionable:** el tope de stock que faltaba en el botón "+" del carrito (arriba), ya corregido. Es la misma clase de guard que `agregarCarrito()` ya aplicaba al agregar; ahora ambos caminos (agregar / subir cantidad) quedan alineados.
- **Nota sobre el enunciado del task:** el sitio **no tiene** `admin-ventas.html`. Las ventas del taller se registran vía el modal de estado de `admin-taller.html` (abonos/adelantos → `POST /taller/adelanto/:id`) y los pedidos web viven en la pestaña Pedidos de `admin-productos.html`. No hay panel de ventas independiente que revisar.
- **No quedan pendientes abiertos en Web.**

---

## ✅ 2026-09-01 — fuera las fotos del mayorista (ZTE y Laver L3), commit `56f389f`

Las dos fotos que estaban publicadas eran **el catálogo de otro negocio**:

| Producto | Lo que llevaba encima |
|---|---|
| **ZTE Blade A56** | Logo de MUNDO INNOVACIÓN · `Cod. 182091` · `mayoreo.mundoinnovacionhn.com` · marca de agua sobre la caja · **la etiqueta de inventario del mayorista, con código de barras, pegada en la caja** |
| **Laver L3** | Logo de D-Tech PC Solutions · su teléfono `076 30 40 258` · "24 HOURS DELIVERY" · "ONE YEAR WARRANTY" · precio `6,950/=` en otra moneda |

Es la foto que le costó a la cuenta la sanción del 23-ago: Instagram borró el post
del ZTE y quitó el directo por un año.

**⛔ Se recortó SOLO EL APARATO, no la caja.** La etiqueta del mayorista iba pegada
en la caja: recortando el conjunto se venía puesta y el problema seguía publicado.
El aparato quedó montado sobre un set de podio con el logo de OFFICELL.

**Detalles que importan si hay que repetirlo:**
- **Mismo nombre de archivo** (`img/ZTE A56 128.jpg`, `img/Laver L3.jpg`). La ficha,
  la tienda y el `imagen_url` del inventario apuntan ahí, así que no hubo que tocar
  ninguna otra cosa. De paso pesan la cuarta parte: 488 KB → 116 KB y 305 KB → 122 KB.
- **El recorte NO se hizo con Cloudinary.** Su quitafondos solo acepta imágenes
  subidas a la cuenta, no remotas (`Only upload, private, authenticated kinds are
  allowed for the generative AI effect`). Se hizo local, **inundando el fondo blanco
  desde el borde hacia adentro** — un filtro global de "borrar lo claro" le habría
  hecho agujeros a la pantalla del Laver, que tiene recuadros blancos impresos.
- **Se comprobó que el archivo servido en producción había cambiado ANTES de levantar
  `foto_apta`.** Al revés, Renata podía publicar la foto vieja en esa ventana.

`foto_apta` quedó en TRUE para los dos: **60 aptas, 0 sin revisar, 1 bloqueada**
(el Teléfono Básico F5, que sigue con la foto del proveedor).

---

## ✅ Hardening aplicado — revisión 2026-08-27

| Archivo | Línea aprox. | Problema | Fix aplicado |
|---|---|---|---|
| `admin-productos.html` | 1065 (`actualizarPreviews`) | **HARDENING RENDERIZADO/ATRIBUTO (misma clase que el fix del 2026-07-16, hueco gemelo sin cubrir)**: `actualizarPreviews()` pinta el preview de cada foto con `<img src="${url}">`, inyectando la URL **sin escapar** dentro de un atributo delimitado por comillas dobles. La URL sale de `.img-campo.value` (lo que hay escrito en el campo). El ciclo 2026-07-16 escapó justo el **valor del input** en `agregarCampoImagen()` (`value="${escHtml(valor)}"`), pero la función hermana que **relee** esos valores y los vuelca al preview quedó cruda: una URL con `"` (guardada así en un producto, o pegada a mano) cierra el atributo `src` antes de tiempo e inyecta atributos espurios en el `<img>` del preview. Ruta solo-admin y autoinfligida, pero es exactamente el patrón de comillas-en-atributos que el proyecto ya venía cerrando (`onclick` con apóstrofes, `value` de imagen). | Escapada la URL con la función canónica: `src="${escHtml(url)}"`. `escHtml()` (config.js) convierte `"` → `&quot;`, así el atributo sobrevive intacto y el navegador resuelve la URL real. Sin cambios visibles para URLs normales. **Con esto los 100 % de los puntos donde una URL de imagen se interpola en HTML (input y preview) pasan por `escHtml()`.** |

**Notas de la revisión 2026-08-27:** revisados `admin-taller.html`, `admin-productos.html`, `admin-keyson.html`, `config.js` y las páginas de cliente (`tienda.html`, `seguimiento.html`, `taller.html`). **Sin bugs críticos ni de lógica JS este ciclo.**
- **Autenticación correcta** en los tres paneles: login → `POST /admin/login` → JWT → `Authorization: Bearer` vía `authHeaders()`. **Ningún** fetch usa `x-admin-token` ni auth incorrecta (verificado por grep en todo el repo). `apiFetch()` maneja `401` (alerta + `doLogout()`) en taller/productos; keyson hace `logout()` en `401` en cada GET. La subida a Cloudinary usa preset unsigned (sin secretos en el cliente) — correcto.
- **Sin CSS ni DOM rotos:** las 17 IDs que la lógica de `admin-productos.html` consulta (`buscar-ped`, `chk-cancelados`, `alerta-pendientes(-txt)`, `buscar-prod`, `filtro-cat`, `pag-productos`/`pag-pedidos`, `pagProdInfo`/`pagPedInfo`, `f-stockmin`, `f-codbarras`, `subida-estado`, `btn-subir-foto`, `imagenes-lista`, `img-previews`) existen en el HTML. Sin variables `var(--x)` sin definir. Sin funciones duplicadas ni código muerto nuevo.
- **Paginación, filtros, export CSV/PDF y spinners** presentes y consistentes en los tres paneles; los filtros sobreviven a mutaciones/recargas (fixes de ciclos 2026-07-02/09). El parseo de `productos` en Pedidos (arreglo / texto JSON / roto) es defensivo tanto en render como en el CSV. `enteroNoNegativo()` sigue distinguiendo el 0 (valor) del campo vacío.
- El único hallazgo accionable fue el hueco de escape gemelo en el preview de imágenes (arriba), ya cerrado. **No quedan pendientes abiertos en Web.**

---


---

## ✅ Mejora aplicada — revisión 2026-08-20

| Archivo | Línea aprox. | Problema | Fix aplicado |
|---|---|---|---|
| `tienda.html` | 432 (markup del modal) + 448 (script) + 958 (`confirmarPedido`) | **MEJORA #19 (Media, pendiente desde 2026-07-16): el QR de confirmación del pedido dependía de un servicio externo (`api.qrserver.com`).** Tras registrar el pedido, el `<img id="confirmQR">` cargaba el QR desde `https://api.qrserver.com/...&data=<trackUrl>`. Dos problemas: (1) **privacidad** — se enviaba la URL de seguimiento del cliente a un tercero; (2) **dependencia externa** — si qrserver.com estaba caído o bloqueado, el cliente veía un QR roto justo en el momento de la confirmación. Era el **único** de los tres puntos con QR que seguía usando el servicio externo (`seguimiento.html` migró en #18 el 2026-06-25; `admin-taller.html` ya usaba `QRCode.toDataURL()`). | Cargado `qrcode.min.js` (mismo CDN que taller/seguimiento) y agregado un `<canvas id="confirmQRCanvas">`. El QR ahora se genera **localmente** con `QRCode.toCanvas(qrCanvas, trackUrl, {width:160, margin:1, errorCorrectionLevel:'M'})` — sin enviar nada a terceros. **Respaldo:** si la librería no cargó (`typeof QRCode === 'undefined'`) o `toCanvas` falla, se cae al `<img>` externo vía el helper `qrExterno()`, así el cliente nunca se queda sin QR. Las tres páginas con QR quedan alineadas bajo el mismo enfoque local. Verificado con chequeo de sintaxis del JS inline. |

**Nota sobre el resto de la revisión:** se leyeron los cuatro paneles admin (`admin-taller.html`, `admin-productos.html`, `admin-keyson.html`) y las páginas públicas de seguimiento (`seguimiento.html`, `taller.html`, `tienda.html`). **Autenticación:** todas las llamadas usan `authHeaders()` con **Bearer JWT**; no queda ningún `x-admin-token` directo. **401:** `admin-taller` y `admin-productos` lo manejan vía `apiFetch()`; `admin-keyson` lo maneja con un chequeo `if (r.status === 401) { logout(); }` en cada fetch (equivalente). **Paginación, filtros, búsqueda y export CSV** ya están implementados en Taller, Inventario y Pedidos. No se encontraron bugs de lógica JS, referencias a DOM inexistentes ni funciones muertas nuevas. El único ítem accionable abierto era **#19**, aplicado arriba.

---

## ✅ Mejora aplicada — 2026-08-17

| Archivo | Línea aprox. | Problema | Fix aplicado |
|---|---|---|---|
| `admin-productos.html` | 320 (barra de Pedidos) + 1331 (`exportarCSVPedidos`) | **MEJORA M2 (Baja, pendiente desde 2026-07-30): la pestaña Pedidos no tenía export.** Taller (2026-06-12) e Inventario (2026-08-13) ya bajaban CSV; Pedidos era la única de las tres sin forma de sacar las ventas para conciliar el mes o pasárselas a un contador. | Agregado botón **⬇️ CSV** junto a **↻ Actualizar** y la función `exportarCSVPedidos()`, mismo patrón de los otros dos (escape de celdas, **BOM UTF-8**, total **en crudo** para que Excel lo sume). Columnas: Código, Cliente, Teléfono, Email, ID Juego, Productos, Total, Método, Estado, Fecha. Archivo `pedidos_YYYY-MM-DD.csv`. Sin resultados → `toast` y no descarga. |

**Tres decisiones propias de Pedidos, que los otros dos CSV no tenían que resolver:**
- **No se reusa `pedidosFiltrados`.** `renderPedidos()` guarda esa variable **antes** de descartar los cancelados, así que exportarla habría bajado pedidos que no están en pantalla. La función reaplica los **dos** filtros (búsqueda + toggle "Ver cancelados") para que el CSV muestre exactamente lo que ve Adonias.
- **Estados sin emoji.** La tabla pinta `⏳ Pendiente pago`; el CSV escribe `Pendiente de pago`. Un CSV termina en Excel, en un banco o donde un contador, y ahí el emoji sale como caja vacía. Mismo criterio que `badgeLabelText()` en el Taller.
- **Fecha `YYYY-MM-DD HH:MM:SS` en hora de Honduras.** `toLocaleString('es-HN')` mete una coma (se come una columna al leerlo a ojo) y ordena mal en Excel. Se arma con `en-CA` + `en-GB` sobre `America/Tegucigalpa`.

**Probado** con 21 casos sobre la función real extraída del HTML: filtros de búsqueda (cliente, `game_id`, email), toggle de cancelados, escape de comas en nombres de producto, `productos` como arreglo / como texto JSON / roto, fecha nula, respaldo a `paypal_order_id` cuando no hay `metodo_pago`, y el caso sin resultados. Sin bugs.

**Con esto quedan cerrados M1 y M2: las tres pestañas del panel exportan a CSV.**

---

## ✅ Mejora aplicada — revisión 2026-08-13

| Archivo | Línea aprox. | Problema | Fix aplicado |
|---|---|---|---|
| `admin-productos.html` | 277 (barra de acciones) + 800 (`exportarCSVProductos`) | **MEJORA M1 (Media, pendiente desde 2026-07-30): faltaba exportar el inventario a CSV.** El panel solo imprimía el inventario a PDF (`imprimirInventario()`); no había forma de bajarlo como CSV para abrirlo en Excel/Sheets, conciliar stock o pasarlo a un contador. El Taller sí tenía botón CSV (`exportarCSV()`) desde 2026-06-12. | Agregado botón **⬇️ CSV** junto a **🖨️ PDF** y la función `exportarCSVProductos()`, que **reusa el patrón ya probado del Taller**: respeta la búsqueda y la categoría activas (misma lógica de filtro que `imprimirInventario()`), escapa las celdas (`celda()` con comillas dobles), antepone **BOM UTF-8** (`﻿`) para que Excel lea tildes/ñ, y vuelca los numéricos **en crudo** (precio/costo/stock sin separadores de miles) para que Excel los trate como números. Columnas: Nombre, Categoría, Condición, Precio, Costo, Stock, Stock mínimo, Código de barras, En Web, Destacado, Venta permanente. Nombre de archivo `inventario_YYYY-MM-DD.csv` (fecha de Honduras). Si el filtro no deja productos, avisa con `toast` y no descarga. |

**Notas de la revisión 2026-08-13:** revisados `admin-taller.html`, `admin-productos.html`, `admin-keyson.html`, `config.js` y las páginas de cliente (`tienda.html`, `seguimiento.html`, `taller.html`), con foco en el código nuevo desde el último ciclo (subida de fotos a Cloudinary, campos Stock mínimo/Código de barras, fix de stock=0, "agregar al carrito desde la ficha", marcado de agotados). **Sin bugs críticos ni de lógica JS este ciclo.**
- **Autenticación correcta** en los tres paneles: login → `POST /admin/login` → JWT → `Authorization: Bearer` vía `authHeaders()`. **Ningún** fetch usa `x-admin-token` ni auth incorrecta (verificado por grep en todo el repo). `apiFetch()` maneja `401` en taller/productos; keyson hace `logout()` en `401` en cada GET.
- **Sin CSS ni DOM rotos** (verificado por script): 0 variables `var(--x)` sin definir y 0 `getElementById` a IDs inexistentes en los 6 archivos funcionales. Sin funciones duplicadas ni código muerto nuevo. `config.js` (que provee `esc()`/`escHtml()`) está incluido en todas las páginas que lo usan.
- **Código nuevo sólido:** la subida a Cloudinary usa preset unsigned (sin secretos en el cliente), topa a 5 fotos, valida 10 MB y reporta errores por foto; el fix de stock=0 (`enteroNoNegativo()`) distingue correctamente el 0 (valor) del campo vacío; `agregarCarrito()` revalida existencia al agregar desde la ficha y limpia la URL con `replaceState` antes de sumar (evita duplicar en F5); los agotados se muestran atenuados sin poder entrar al carrito.
- El único ítem accionable fue **M1** (export CSV de inventario), pendiente desde hace dos ciclos y de bajo riesgo (patrón ya existente en el Taller) — aplicado arriba. Queda **M2** (export CSV de pedidos, Baja) documentado más abajo.

### Mejora pendiente tras esta revisión

**M2 (Baja). Exportar pedidos a CSV.** — ✅ **RESUELTA el 2026-08-17**, ver arriba.
La pestaña Pedidos sigue sin export. Útil para conciliar ventas del mes (código, cliente, teléfono, game_id, total, método, estado, fecha). Mismo patrón `exportarCSV()` que ya usan Taller e Inventario. Prioridad baja: el volumen de pedidos web es menor y ya hay seguimiento por código.

---

## ✅ Mejora aplicada — revisión 2026-07-30

| Archivo | Línea aprox. | Problema | Fix aplicado |
|---|---|---|---|
| `admin-productos.html` | 555 (`renderProductos`) | **UX / RENDIMIENTO (pestaña Productos sin paginación)**: la tabla de inventario renderizaba **TODOS** los productos de una sola vez (`renderProductos` no paginaba), a diferencia de Pedidos (`17b`, 20/pág) y del Taller (25/pág), que sí paginan. Para una tienda de celulares el inventario crece a decenas o cientos de SKU, cada fila con `<img>` thumbnail → DOM grande, scroll pesado y render lento en móviles de gama baja. | Paginación client-side de **25 productos por página** (`POR_PAGINA_PRODUCTOS = 25`), reusando el mismo patrón probado de Pedidos: `renderProductos(prods, resetPagina=true)` guarda el set en `productosFiltrados` y vuelve a página 1 en cada filtro/búsqueda/recarga; `cambiarPaginaProductos()` navega sin resetear; `renderPaginacionProductos()` pinta la barra `◀ Anterior · Página X de Y (N productos) · Siguiente ▶` (id `#pag-productos`), oculta con ≤25 resultados. Los toggles, editar y eliminar siguen operando por `id`/`data-id`, no por índice de fila, así que la paginación no los afecta. `filtrarTabla()` y `eliminarProducto()` (que llama `filtrarTabla()`) resetean a página 1 — consistente con Pedidos. |

**Notas de la revisión 2026-07-30:** revisados `admin-taller.html`, `admin-productos.html`, `admin-keyson.html`, `config.js` y las páginas funcionales de cliente (`tienda.html`, `seguimiento.html`). **Sin bugs críticos ni de lógica JS.**
- **Autenticación correcta** en los tres paneles: login → `POST /admin/login` → JWT → `Authorization: Bearer` vía `authHeaders()`. `apiFetch()` maneja `401` (alerta + `doLogout()`) en taller/productos; keyson hace `logout()` en `401` en cada GET. **Ningún** fetch usa `x-admin-token` ni auth incorrecta.
- Sin `getElementById` a IDs inexistentes (verificado por script en los 3 admin). Sin variables CSS ni referencias DOM rotas. Sin funciones duplicadas ni código muerto nuevo. Escape HTML unificado en `config.js` (escapa también `'`).
- Columna nueva "Venta permanente" (`reposicion`, commit `3e15bb5`): coherente — header y `colspan=11` cuadran (11 columnas), el toggle reusa `toggleCampo` y actualiza el estado local correctamente.
- El único hallazgo accionable fue la falta de paginación en la tabla de Productos, ya corregida arriba.

### Mejoras identificadas — pendientes (revisión 2026-07-30)

**M1 (Media). Exportar inventario de productos a CSV.**
`admin-productos.html` ya imprime el inventario a PDF (`imprimirInventario()`, respeta filtros), pero no exporta CSV. El Taller sí tiene botón CSV (`exportarCSV()`, con BOM UTF-8 para Excel y escape de celdas). Propuesta: replicar `exportarCSV()` en Productos sobre `productosFiltrados` (columnas: Nombre, Categoría, Condición, Precio, Costo, Stock, En Web, Destacado, Venta permanente) — reutilizar el mismo helper `celda()` y el prefijo `﻿`. Bajo riesgo, patrón ya existente en el repo.

**M2 (Baja). Exportar pedidos a CSV.**
La pestaña Pedidos no tiene export. Útil para conciliar ventas del mes (código, cliente, teléfono, game_id, total, método, estado, fecha). Mismo patrón `exportarCSV()`. Prioridad baja: el volumen de pedidos web es menor y ya hay seguimiento por código.

> Última revisión: 2026-07-23

---

## ✅ Correcciones — revisión 2026-07-23

| Archivo | Línea aprox. | Problema | Fix aplicado |
|---|---|---|---|
| `README.md` | 112–116 | **DOC DESACTUALIZADA (auth)**: la sección "Acceso a ambos paneles" describía el mecanismo de autenticación **anterior**, ya eliminado del código: decía que los paneles se protegen con un header `x-admin-token` y que la sesión se guarda en `localStorage` (`oc_admin_token`). El código real (los tres paneles + `config.js`) usa **JWT**: login contra `POST /admin/login`, header `Authorization: Bearer <jwt>` vía `authHeaders()`, y sesión en `sessionStorage` (`oc_admin_jwt`). Cualquiera que leyera el README para entender/mantener la auth quedaba mal informado (buscaría un header y un storage que no existen). No hay ningún `x-admin-token` ni `oc_admin_token` en el código — solo en esta doc. | Reescrita la sección con el flujo real (login → JWT → `Authorization: Bearer`, `sessionStorage` `oc_admin_jwt`, `401` cierra sesión). |
| `README.md` | 108–110 | **DOC INCOMPLETA**: `admin-keyson.html` (panel de auditoría de conversaciones de WhatsApp) no estaba documentado entre los paneles administrativos, pese a existir y estar mantenido. | Agregada subsección `admin-keyson.html` (solo lectura: búsqueda de clientes + filtro por período). |

**Notas de la revisión 2026-07-23:** revisados los tres paneles (`admin-taller.html`, `admin-productos.html`, `admin-keyson.html`), `config.js`, y las páginas funcionales de cliente (`seguimiento.html`, `tienda.html`, `taller.html`). **Sin bugs críticos ni de lógica JS este ciclo.** Autenticación correcta en todo el admin (Bearer JWT vía `authHeaders()`; `apiFetch()` maneja 401 en taller/productos; keyson hace `logout()` en 401). Sin fetch con auth incorrecta (ningún `x-admin-token` en código). Sin variables CSS ni referencias DOM rotas. Sin funciones duplicadas ni código muerto nuevo (los hallazgos de código muerto de ciclos previos siguen resueltos). El checkout de `tienda.html` previene doble-submit y preserva el carrito si la API falla; paginación/filtros del admin sobreviven a mutaciones (corregido en ciclos 2026-07-02/09). El único hallazgo fue documentación de auth desactualizada en el README, ya corregida arriba. Las mejoras no críticas pendientes siguen listadas más abajo (paginación keyson, export en keyson, etc. — ninguna urgente).

> Última revisión: 2026-07-16

---

## ✅ Bugs corregidos — revisión 2026-07-16

| Archivo | Línea aprox. | Problema | Fix aplicado |
|---|---|---|---|
| `admin-productos.html` | 824 (`agregarCampoImagen`) | **BUG RENDERIZADO/ATRIBUTO**: la función construye cada campo de URL de imagen con `value="${valor}"` inyectando el valor sin escapar dentro de un atributo HTML delimitado por comillas dobles. Al **editar** un producto, `setImagenesValue()` → `agregarCampoImagen(u)` vuelca las URLs guardadas en el formulario. Una URL almacenada que contenga una comilla doble (`"`) cierra el atributo `value` prematuramente: el campo queda truncado o se inyectan atributos espurios, y al guardar se perdería/corrompería la URL de la imagen. Es exactamente la misma clase de bug de comillas-en-atributos que el proyecto ya corrigió en los `onclick` (apostrofes en `confirmarPago`, `abrirConversacion`), pero la ruta de imágenes quedó sin cubrir. | Escapado el valor con la función canónica: `value="${escHtml(valor)}"`. `escHtml()` (config.js) escapa `"` → `&quot;`, así el atributo sobrevive intacto y `dataset`/`.value` recuperan el valor original. Sin cambios de comportamiento para URLs normales. |
| `taller.html` | 448 (`buscarOrden`) | **HARDENING RENDERIZADO**: en la vista pública de seguimiento del taller, `buscarOrden()` escapa con `esc()` todos los campos que provienen del backend (`equipo`, `cliente_nombre`, `codigo_seguimiento`, `estado_desc`, `notas`…) **excepto** `${formatTipo(o.tipo_servicio)}`, que se interpolaba crudo en el `innerHTML`. `formatTipo()` devuelve etiquetas seguras de un mapa fijo, pero para un `tipo_servicio` desconocido cae al fallback `t.charAt(0).toUpperCase()+t.slice(1)` — el valor crudo del servidor. Inconsistente con el resto de la función y con `seguimiento.html`. | Envuelto en la función canónica: `${esc(formatTipo(o.tipo_servicio))}`. Ahora los 100% de los campos interpolados de esa vista pasan por `esc()`. Sin cambios visibles para los tipos conocidos. |
| `README.md` | 113–116 | **DOC DESACTUALIZADA**: la sección "Acceso a ambos paneles" describía un esquema de auth que ya no existe: "contraseña enviada como header `x-admin-token`" y "sesión en `localStorage` (`oc_admin_token`)". El sistema migró hace tiempo a JWT: la contraseña va a `POST /admin/login`, el backend responde un JWT que viaja en `Authorization: Bearer <jwt>` (helper `authHeaders()`), y la sesión se guarda en `sessionStorage` con la clave `oc_admin_jwt`. Un mantenedor futuro que confiara en el README buscaría un header y una clave de storage inexistentes. | Reescrita la sección para reflejar el flujo real (login → JWT → header `Authorization: Bearer` → `sessionStorage`/`oc_admin_jwt`). Cambio de documentación únicamente. |

**Notas de la revisión 2026-07-16:** revisados los 5 archivos con lógica de API (`admin-taller.html`, `admin-productos.html`, `admin-keyson.html`, `taller.html`, `tienda.html`, `seguimiento.html`, `index.html`) + `config.js`. **Autenticación:** correcta y consistente en todo el panel — cero rastros de `x-admin-token` o tokens legacy en el código; todos los fetch autenticados usan `authHeaders()` con Bearer JWT y `apiFetch()`/checks de 401 cierran sesión limpiamente. **Endpoints públicos** (taller/servicios, taller/orden, pedido, productos, categorías) no requieren auth — correcto. **CSS/DOM:** sin variables ni referencias a elementos inexistentes detectadas; paginación, filtros, export CSV/PDF, spinners de carga y estados de error/éxito presentes en todos los paneles. **Escape HTML:** unificado en `config.js`; los 2 huecos restantes (arriba) ahora cubiertos. No se encontraron bugs que rompan funcionalidad — los hallazgos son hardening de escape y una doc desactualizada.

---

## ✅ Bugs corregidos — revisión 2026-07-09

| Archivo | Línea aprox. | Problema | Fix aplicado |
|---|---|---|---|
| `admin-productos.html` | 917 (`cargarPedidos`) | **BUG UX (pérdida de filtro)**: `confirmarPago()`, `cambiarEstadoPedido()` y `eliminarPedido()` re-fetchean la lista con `cargarPedidos()`, que renderizaba `renderPedidos(todosPedidos)` — el set COMPLETO — ignorando la búsqueda activa en `#buscar-ped`. Flujo roto típico: el admin busca "María", encuentra su pedido pendiente, hace clic en **✅ Confirmar pago**, y la tabla salta a mostrar TODOS los pedidos, perdiendo la búsqueda justo después de actuar. Es exactamente la misma clase de bug que ya se corrigió en `eliminarProducto()` (rev. 2026-07-02, cambiado a `filtrarTabla()`), pero la pestaña Pedidos quedó sin arreglar. | `cargarPedidos()` ahora, tras actualizar `todosPedidos`, respeta la búsqueda activa: `const q = ...buscar-ped.value.trim(); if (q) filtrarPedidos(); else renderPedidos(todosPedidos);`. El toggle "Ver cancelados" ya se re-aplica dentro de `renderPedidos()`, así que ambos filtros sobreviven a la acción. |
| `admin-productos.html` | 519 (`cargarProductos`) | **BUG UX (pérdida de filtro)**: misma clase en la pestaña Productos. `guardarProducto()` (crear/editar) y el botón ↻ recargan vía `cargarProductos()`, que hacía `renderProductos(todosProductos)`. Editar un producto con un filtro de búsqueda o categoría activo reseteaba la tabla a todos los productos. `eliminarProducto()` sí preservaba el filtro (`filtrarTabla()`), quedando inconsistente con crear/editar/recargar. | `cargarProductos()` ahora corre `updateStats()` + `populateCatFilter()` sobre el set completo (correcto) y luego renderiza respetando el filtro: `const hayFiltro = buscar-prod.value.trim() \|\| filtro-cat.value; if (hayFiltro) filtrarTabla(); else renderProductos(todosProductos);`. Todo el admin queda consistente: los filtros sobreviven a mutaciones y a la recarga manual. |

**Notas de la revisión 2026-07-09:** revisados `admin-taller.html`, `admin-productos.html`, `admin-keyson.html` y `config.js`. Autenticación correcta en todos (`authHeaders()` con Bearer JWT, `apiFetch()` maneja 401; keyson hace `logout()` en 401). Sin variables CSS ni referencias DOM rotas detectadas. Escape HTML unificado en `config.js` (escapa también `'`). Los dos hallazgos fueron pérdida de filtro tras mutación/recarga (misma raíz), ya corregidos arriba.

---

## ✅ Bugs corregidos — revisión 2026-07-02

| Archivo | Línea aprox. | Problema | Fix aplicado |
|---|---|---|---|
| `admin-taller.html` | 1092 | **BUG RENDERIZADO**: `imprimir()` construía el HTML del recibo inyectando campos de datos del usuario (`o.cliente_nombre`, `o.cliente_telefono`, `o.equipo`, `o.tipo_servicio`, `o.problema`, `o.notas`) directamente en el template string sin escapar. Si algún campo contenía `<` o `>` (p.ej., equipo "Samsung <A54>", nombre "O'Brien & Hijos"), el HTML del recibo se renderizaba malformado — el texto desaparecía o el layout se rompía. La misma función sí usaba `esc()` en otros contextos (`verDetalle()`) pero no en la ruta de impresión. | Aplicado `esc()` en los 6 campos de usuario: `cliente_nombre`, `cliente_telefono`, `equipo`, `tipo_servicio`, `problema` y `notas`. Campos seguros (números, fechas, estado desde mapa fijo) no modificados. |
| `admin-productos.html` | 757 | **BUG UX**: `eliminarProducto()` llamaba a `renderProductos(todosProductos)` directamente después de eliminar un producto. Si el admin tenía activo un filtro de búsqueda o categoría, al borrar el producto la tabla saltaba a mostrar TODOS los productos (ignorando el filtro), desorientando al usuario y requiriendo re-filtrar manualmente. | Cambiado `renderProductos(todosProductos)` por `filtrarTabla()`, que re-aplica el filtro activo (`buscar-prod` + `filtro-cat`) sobre `todosProductos` actualizado. `updateStats()` y `populateCatFilter()` siguen recibiendo `todosProductos` completo, correcto. |
| `admin-keyson.html` | 199 | **CÓDIGO MUERTO**: `authHeadersPost()` estaba definida (devuelve headers con `Content-Type` + `Authorization`) pero nunca se llamaba en ningún punto del archivo. La página Keyson es de solo lectura (solo GET) y todas sus peticiones usan `authHeaders()`. La función colgaba sin uso desde al menos la revisión 2026-06-18. | Eliminada la función. Sin impacto funcional. |

---

## Mejoras identificadas en revisión 2026-07-02

### ~~P1. `filtrarPedidos()` no busca por `game_id`~~ ✅ APLICADA 2026-07-04

La búsqueda de Pedidos no incluía el campo `game_id` (ID de jugador de Free Fire), así que
no se podía localizar un pedido de recarga por el ID del jugador.
**Fix aplicado** en `filtrarPedidos()` (admin-productos.html): se agregó
`String(p.game_id||'').toLowerCase().includes(q)` al `.filter()` — con `String()` por si
el backend devuelve el ID como número (`.toLowerCase()` directo sobre número lanzaría error).

---

---

## ✅ Bugs corregidos — revisión 2026-06-25

| Archivo | Línea aprox. | Problema | Fix aplicado |
|---|---|---|---|
| `admin-taller.html` | 125 (CSS) | **BUG ANIMACIÓN**: `copiarCodigo()` aplicaba `animation:fadeIn 0.2s ease` en el toast de "¡Código copiado!" pero `@keyframes fadeIn` nunca fue definida en el bloque `<style>`. El toast aparecía sin animación. | Agregado `@keyframes fadeIn{from{opacity:0;transform:translateY(6px)}to{opacity:1;transform:translateY(0)}}` después de `@keyframes spin`. |
| `admin-keyson.html` | 188 | **BUG CONFIG**: La URL de la API estaba hardcodeada directamente: `const API = 'https://...'`. Los demás archivos admin usan `OFFICELL_CONFIG.API` vía `config.js` para que un cambio de endpoint solo requiera editar un archivo. Si Railway cambia la URL, `admin-keyson.html` quedaría roto mientras los demás se actualizan solos. | Agregado `<script src="config.js"></script>` y cambiado a `const API = (typeof OFFICELL_CONFIG !== 'undefined') ? OFFICELL_CONFIG.API : 'https://...'`. |
| `admin-keyson.html` | 195 | **BUG AUTH**: `authHeaders()` siempre devolvía `{ 'Authorization': 'Bearer ' }` — incluso cuando `TOKEN` era `''` (antes del login). Enviaba una cabecera con bearer vacío en lugar de omitirla, lo cual podía activar parsing inesperado en el backend. `authHeadersPost()` tenía el mismo problema. | `authHeaders()` cambiado a retornar `{}` si TOKEN es falsy. `authHeadersPost()` retorna solo Content-Type si TOKEN es falsy. Comportamiento ahora consistente con `admin-taller.html` y `admin-productos.html`. |
| `seguimiento.html` | 141 | **BUG URL**: Al construir la URL del QR de seguimiento, se hacía `'?codigo=' + p.codigo` sin `encodeURIComponent()`. Si el backend alguna vez devuelve códigos con caracteres especiales (espacios, `+`, `#`), la URL del QR quedaría malformada y el escaneo llevaría a una página de error. | Cambiado a `'?codigo=' + encodeURIComponent(p.codigo)`. |
| `admin-productos.html` | 972 / 996 | **BUG JS**: `confirmarPago(id, nombre)` recibía el nombre del cliente como string literal dentro del atributo `onclick`, delimitado con comillas simples: `onclick="confirmarPago('id','O'Brien')"`. Un apostrofe en el nombre (muy común en Honduras: "María O'Brien", "Café El Buen") cerraba el string JS prematuramente, generando `SyntaxError` en el onclick y dejando ese botón de confirmación de pago completamente inoperativo. `escHtml()` no escapa `'`. | Quitado el parámetro `nombre` del onclick. La función ahora solo recibe `id` (UUID sin caracteres problemáticos) y busca el nombre internamente: `const ped = todosPedidos.find(p => p.id === id); const nombre = ped?.nombre_cliente || '—';`. |

---

## ✅ Bugs corregidos — revisión 2026-06-18

| Archivo | Línea aprox. | Problema | Fix aplicado |
|---|---|---|---|
| `admin-keyson.html` | 252 | **BUG AUTH**: `cargarStats()` usaba `fetch()` directo. Un JWT expirado devolvía HTTP 401 pero solo hacía `if (!r.ok) return` sin cerrar sesión. El admin veía stats en blanco sin saber por qué, y el resto de la UI seguía bloqueada. | Agregado `if (r.status === 401) { logout(); return; }` antes del check de `!r.ok`. |
| `admin-keyson.html` | 335 | **BUG AUTH**: `abrirConversacion()` usaba `fetch()` directo para cargar los mensajes. Misma situación: 401 silencioso, mensajes no cargaban, sesión no cerraba. | Agregado `if (r.status === 401) { logout(); return; }` después del fetch de conversación. |
| `admin-keyson.html` | 278 | **BUG JS**: `cargarClientes()` construía el onclick como `onclick="abrirConversacion('${esc(c.client_phone)}','${esc(c.nombre||'')}')"`. La función `esc()` no escapa comillas simples (`'`). Un cliente con nombre como "O'Brien" o "Tía María" generaba HTML con onclick roto que arrojaba `SyntaxError` al hacer clic y dejaba ese cliente inaccesible. | Cambiado a atributos `data-*`: `data-phone` y `data-nombre`, con `onclick="abrirConversacion(this.dataset.phone,this.dataset.nombre)"`. El HTML encoda `"` correctamente y `dataset` decodifica el valor original. También corregido el marcado de cliente activo: de `el.onclick.toString().includes(phone)` (frágil) a `el.dataset.phone === phone` (exacto). |
| `admin-taller.html` | 341–352 | **BUG DATOS**: El select `#fTipoServicioEd` del modal de edición no tenía la opción `"diagnostico"`. Las órdenes creadas con tipo "Solo Diagnóstico" (valor `diagnostico`) al abrirse en edición no encontraban la opción en el select, quedaban en "Reparación General" (primera opción por defecto), y al guardar sobreescribían silenciosamente el tipo de servicio con `"reparacion"`. | Agregado `<option value="diagnostico">Solo Diagnóstico</option>` al select de edición. Agregado también `<option value="otro">Otro</option>` al select de creación para paridad. |
| `admin-productos.html` | 1033 | **CRASH JS**: `filtrarPedidos()` hacía `p.id.toLowerCase()` sin guardia. Si un pedido de la API llegaba sin campo `id` (NULL en BD o campo ausente), `.toLowerCase()` sobre `undefined` lanzaba `TypeError`, abortaba el `.filter()` completo y dejaba la tabla de pedidos vacía sin mensaje de error. | Cambiado a `(p.id||'').toLowerCase().includes(q)`. |
| `admin-productos.html` | 490 | **BUG SESIÓN**: El bloque `.catch()` del auto-login solo hacía `TOKEN = ''` pero no llamaba a `sessionStorage.removeItem('oc_admin_jwt')`. Ante un error de red transitorio al cargar la página, el JWT corrupto/inaccesible quedaba en sessionStorage. Al recargar se reintentaba la verificación fallida indefinidamente — el admin no podía entrar al panel sin abrir DevTools y limpiar manualmente. | Agregado `sessionStorage.removeItem('oc_admin_jwt')` en el catch. |

---

## ✅ Bugs corregidos — revisión 2026-06-11

| Archivo | Línea aprox. | Problema | Fix aplicado |
|---|---|---|---|
| `admin-taller.html` | 818 | **CRÍTICO**: `imprimirPlantilla()` usaba `.then()` en `QRCode.toDataURL(...)` dentro de un bloque `async/try/finally`. El `finally` corría inmediatamente después de registrar el callback `.then()`, antes de que el QR se generara. Resultado: el botón volvía a "🖨️ Plantilla" y se rehabilitaba mientras la ventana de impresión aún no había abierto. El usuario podía creer que falló y clickear de nuevo, creando órdenes dobles. | Convertido a `const qrDataUrl = await QRCode.toDataURL(...)`. El `finally` ahora corre después de que todo el flujo de impresión completa. |
| `admin-taller.html` | 1059 | **BUG**: El listener de "cerrar al click fuera" para `overlayEstado` solo hacía `this.classList.remove('open')`, sin llamar a `cerrarModalEstado()`. Si el admin abría un modal de estado con pago adelantado, marcaba el checkbox y el monto, luego cerraba clickeando fuera: al abrir la siguiente orden, el checkbox y el monto del adelanto anterior seguían activos. Podía registrar un pago adelantado sin querer en la orden equivocada. | Separado el listener de `overlayEstado` del loop. Ahora llama directamente a `cerrarModalEstado()` que resetea todos los campos de adelanto. |
| `admin-keyson.html` | 404 | **BUG**: `init()` se llamaba dos veces al cargar la página: una vez por `window.addEventListener('load', ...)` y otra vez por código inline al final del script. Resultado: `cargarStats()` y `cargarClientes()` se ejecutaban dos veces en cada carga, causando doble consumo de API. | Removida la llamada inline duplicada; el listener `load` es suficiente. |

---

## ✅ Bugs corregidos — revisión 2026-06-04

| Archivo | Línea aprox. | Problema | Fix aplicado |
|---|---|---|---|
| `admin-taller.html` | 696 | **CRÍTICO**: `actualizarEstado()` deshabilitaba el botón "Guardar Cambios" ANTES de validar el monto de pago adelantado. Si la validación fallaba, el `return` dejaba el botón bloqueado permanentemente (sin `finally`). El admin no podía guardar sin recargar la página. | Movidas las lecturas y validación de pago adelantado ANTES de la línea que deshabilita el botón. Ahora el `return` temprano es seguro. |
| `admin-taller.html` | 1044 | **BUG**: `esc()` no escapaba el carácter `&`. Nombres como "Pedro & María" podían renderizar mal en la tabla o en la vista de detalle. | Agregado `.replace(/&/g,'&amp;')` como primer paso en la cadena de reemplazos (debe ir primero para no re-escapar los `&` ya generados). |
| `admin-productos.html` | 511 | **BUG AUTH**: `cargarProductos()` usaba `fetch()` directamente en lugar de `apiFetch()`. Si el JWT expiraba mientras el admin tenía la pestaña abierta y hacía refresh manual, el 401 mostraba "Error" genérico en la tabla sin cerrar sesión automáticamente. | Reemplazado `fetch()` por `apiFetch()`. |
| `admin-productos.html` | 881 | **BUG AUTH**: `guardarProducto()` (crear/editar producto) usaba `fetch()` directamente. Un 401 mostraba el error por toast pero no forzaba logout. | Reemplazado `fetch()` por `apiFetch()`. |
| `tienda.html` | 803–838 | **BUG UX**: Al completar un pedido exitosamente, los botones "Confirmar pedido" quedaban deshabilitados y con texto "⏳ Enviando...". Si el cliente agregaba productos y abría el checkout nuevamente en la misma sesión, todos los botones de confirmación estaban bloqueados. | Los botones ahora guardan su texto original en `data-originalText` antes de deshabilitarse. El bloque `finally` siempre (no solo en fallo) re-habilita y restaura el texto de cada botón. |

---

## ✅ Bugs corregidos — revisión 2026-05-28

| Archivo | Línea aprox. | Problema | Fix aplicado |
|---|---|---|---|
| `admin-taller.html` | 500 | **CRÍTICO**: `cargarOrdenes()` enviaba `?estado=filtroActual` a la API cuando había un filtro activo, reemplazando `ORDENES` con solo ese subconjunto. Al hacer "Todos", `filtrar()` mostraba solo esas órdenes. Las stats mostraban conteos incorrectos. | Se eliminó el parámetro de la URL; el filtrado es ahora puramente client-side. `ORDENES` siempre tiene el set completo. |
| `admin-taller.html` | 556 | **BUG**: `renderStats(ordenes)` recibía un parámetro pero calculaba todo desde el global `ORDENES` (el parámetro era dead code). | Corregido para usar el parámetro recibido. |
| `admin-taller.html` | 889, 976 | **CRASH**: `window.open()` no tenía null-check en `imprimir()` ni en `imprimirPlantilla()`. Con popups bloqueados, `win.document.write(...)` arrojaba `TypeError` y rompía el flujo de impresión. (admin-productos.html sí tenía el check; taller no.) | Agregado `if (!win) { alert(...); return; }` en ambas funciones. |
| `admin-taller.html` | 703 | **FALLA SILENCIOSA**: El fetch de adelanto se hacía `await` pero la respuesta nunca se leía. Un error del servidor (401, 500) pasaba invisible — la orden se actualizaba pero el pago no se registraba. | Agregado `const da = await ra.json(); if (!da.ok) alert(...)`. |
| `tienda.html` | 425 | **CRASH EN CARGA**: `JSON.parse(localStorage.getItem('officell_carrito'))` sin try/catch. Si localStorage contenía JSON corrupto, la excepción se lanzaba en tiempo de evaluación del script, dejando `carrito` indefinido y toda la tienda rota. | Envuelto en IIFE con try/catch, retorna `[]` en caso de error. |
| `admin-productos.html` | 540 | **IMAGEN ROTA**: El thumbnail de la tabla de productos usaba `p.imagen_url` como `src` directamente. Para productos con múltiples imágenes, el campo es un JSON array `["url1","url2"]`, que el browser no puede cargar como URL. | Agregado parseo JSON para extraer la primera URL antes de asignarla al `src`. |
| `admin-productos.html` | 930 | **CRASH**: `JSON.parse(p.productos)` dentro de `renderPedidos` sin try/catch. Un registro con JSON malformado crasheaba el `.map()` completo dejando la tabla de pedidos vacía sin mensaje de error. | Envuelto en try/catch; retorna `[]` en caso de error de parseo. |

---

## ✅ Bugs corregidos — revisión 2026-05-14

| Archivo | Línea aprox. | Problema | Fix aplicado |
|---|---|---|---|
| `admin-productos.html` | 971 | **CRÍTICO**: `eliminarPedido` usaba `localStorage.getItem('adminJwt')` → siempre enviaba `null` como Bearer token, causando 401 en todas las eliminaciones de pedidos | Reemplazado por `authHeaders()` |
| `admin-productos.html` | 489, 257–258 | `showTab()` usaba `event.currentTarget` implícito (deprecated, falla en Firefox strict mode) | Pasado `this` desde onclick; función acepta `btn` como parámetro |
| `admin-taller.html` | 723–731 | `cancelarOrden()` no verificaba respuesta de la API; fallaba silenciosamente si el servidor devolvía error | Agregado `r.json()` + `if (!d.ok) throw` |
| `admin-productos.html` | 889 | `colspan="9"` en tabla de pedidos que tiene 10 columnas (celda de carga no ocupaba todo el ancho) | Corregido a `colspan="10"` |
| `tienda.html` | 644 | `renderCarrito()` usaba `item.imagen_url` directamente como `src`; si el campo es JSON array `["url1","url2"]`, la imagen del carrito se rompía | Parseo de JSON array para extraer primera URL |
| Todo el sitio (20 páginas) | — | Links de Hondubet apuntaban a sección casino en lugar de sección deporte | Todos los hrefs actualizados a la sección deporte (commit `2695368`) |

---

## 🔴 Alta prioridad (funcionalidad crítica o UX muy afectada)

### ~~1. Manejo de sesión expirada (401) en todas las páginas admin~~ ✅ IMPLEMENTADO
**Verificado 2026-06-11:** `apiFetch()` existe y funciona en `admin-taller.html` (línea 438) y `admin-productos.html` (línea 433). Todas las llamadas autenticadas usan el wrapper. Cuando hay 401, muestra "Sesión expirada" y llama a `doLogout()`.

---

### ~~2. Campo de búsqueda en tabla de órdenes del taller~~ ✅ IMPLEMENTADO
**Verificado 2026-06-11:** El toolbar de `admin-taller.html` ya tiene el campo `#buscarOrden` con `oninput="buscarEnOrdenes()"` y la función `buscarEnOrdenes()` / `aplicarFiltros()` filtra por equipo, cliente, teléfono y código de seguimiento. Funciona correctamente.

---

### ~~3. `filtrarPedidos()` no busca por `codigo_seguimiento`~~ ✅ YA RESUELTO
**Fix verificado 2026-06-04:** El código actual en `filtrarPedidos()` ya incluye `(p.codigo_seguimiento||'').toLowerCase().includes(q)` en el filtro. La búsqueda por código funciona correctamente.

---

## 🟡 Media prioridad (mejora de usabilidad significativa)

### ~~19. `tienda.html` — el QR del modal de confirmación usa servicio externo (`api.qrserver.com`)~~ ✅ IMPLEMENTADA 2026-08-20
**Detectado 2026-07-16.** En `confirmarPedido()` (≈línea 914), tras registrar el pedido el QR de seguimiento
se genera con `https://api.qrserver.com/v1/create-qr-code/?...&data=<trackUrl>`. Esto:
1. **Envía la URL de seguimiento del cliente a un tercero** (privacidad).
2. Añade una **dependencia externa** — si qrserver.com está caído o bloqueado, el cliente ve un QR roto.

`seguimiento.html` ya se migró a generación local con `qrcode.min.js` + `QRCode.toCanvas()` (ítem #18,
rev. 2026-06-25), y `admin-taller.html` usa `QRCode.toDataURL()` para sus recibos. `tienda.html` quedó
como el único punto que aún depende del servicio externo.
**Solución propuesta:** cargar `qrcode.min.js` (mismo CDN que ya usan taller/seguimiento) en `tienda.html`
y reemplazar el `<img src="api.qrserver.com…">` por un `<canvas>` generado con
`QRCode.toCanvas(el, trackUrl, {width:300, margin:1})`, con fallback al `<img>` externo si la librería no
cargó. Alinea las tres páginas con QR bajo el mismo enfoque local.
**Fix aplicado 2026-08-20:** ver la entrada del 2026-08-20 al inicio del archivo. Se cargó `qrcode.min.js`,
se agregó `<canvas id="confirmQRCanvas">` y el QR se genera con `QRCode.toCanvas(...)`; el `<img>` a
`api.qrserver.com` queda solo como respaldo (`qrExterno()`) si la librería no carga o falla.

---

### ~~4. Botón "Guardar" no se deshabilita durante `actualizarEstado()`~~ ✅ IMPLEMENTADO
**Verificado 2026-06-11:** Línea ~706 de `admin-taller.html`: `if (btnGuardar) { btnGuardar.disabled = true; btnGuardar.textContent = '⏳ Guardando...'; }` y el `finally` lo rehabilita. El patrón anti-doble-click está implementado.

---

### ~~5. Paginación en tabla de órdenes del taller~~ ✅ IMPLEMENTADA 2026-06-12
**Fix aplicado:** Paginación client-side de 25 órdenes por página. Barra `◀ Anterior · Página X de Y (N órdenes) · Siguiente ▶` bajo la tabla, oculta con ≤25 resultados. `aplicarFiltros()` guarda `listaFiltrada` y resetea a página 1 en cada cambio de filtro/búsqueda; `renderTabla()` renderiza solo el slice de la página actual; `verificarToken()` ahora pasa por `aplicarFiltros()` para mantener el estado sincronizado. Probado con DOM simulado (60 órdenes: navegación, clamp en extremos, reset por búsqueda).

---

### ~~6. Exportar órdenes del taller a CSV~~ ✅ IMPLEMENTADA 2026-06-12
**Fix aplicado:** Botón "⬇️ CSV" en el toolbar. `exportarCSV()` exporta `listaFiltrada` (respeta filtro de estado y búsqueda activos) vía `Blob` + `URL.createObjectURL`. Escapado RFC-4180 (comas, comillas, saltos de línea), BOM `\uFEFF` para que Excel detecte UTF-8, nombre `ordenes_taller_YYYY-MM-DD.csv` con fecha Honduras. Columnas: Código, Equipo, Cliente, Teléfono, Estado, Fecha Entrada, Entrega Estimada, Precio, Notas. Probado con DOM simulado.

---

### ~~7. `imprimir()` en admin-taller no tiene `.catch()` en QRCode.toDataURL~~ ✅ YA RESUELTO
**Verificado 2026-06-12:** La cadena de promesas de `imprimir()` (~línea 1021) ya termina con `.catch(err => { console.error(...); alert('Error al generar el QR del recibo. Intenta de nuevo.'); })`. Se corrigió junto con el fix de `imprimirPlantilla` sin registrarse en este MD.

---

### ~~8. `populateCatFilter` duplica opciones en el datalist del modal~~ ✅ YA RESUELTO
**Verificado 2026-06-12:** La función ya deduplica con `const todas = [...new Set([...cats, ...base])].sort()` antes de regenerar el datalist (~línea 541), con comentario "sin duplicar las opciones base".

---

### ~~9. `abrirModalEditar` serializa producto completo en atributo onclick~~ ✅ YA RESUELTO
**Verificado 2026-06-12:** El botón editar ahora usa `data-id="${p.id}"` con `onclick="abrirModalEditarPorId(this.dataset.id)"` (~línea 578), y `abrirModalEditarPorId(id)` busca el producto en `todosProductos` antes de llamar a `abrirModalEditar(p)`. El objeto ya no se serializa en el HTML.

---

## 🟢 Baja prioridad (nice to have)

### ~~10. Confirmación antes de logout~~ ✅ IMPLEMENTADO
**Verificado 2026-06-11:** Ambos archivos tienen `if (!confirm('¿Cerrar sesión?')) return;` en la función `logout()`.

---

### ~~11. Filtro de rango de fechas en órdenes del taller~~ ✅ IMPLEMENTADA 2026-06-12
**Fix aplicado:** Selector `#filtroFecha` en el toolbar con rangos sobre `fecha_entrada`: Todas / Hoy / Últimos 7 días / Este mes (fechas calculadas en zona horaria Honduras). Se combina con el filtro de estado, la búsqueda, la paginación y el export CSV (todos operan sobre `listaFiltrada`). Probado con DOM simulado incluyendo bordes de rango y órdenes sin fecha.

---

### ~~12. `auto-login` de admin-productos verifica consultando la lista de productos~~ ✅ IMPLEMENTADA 2026-06-25
**Fix aplicado:** Backend IA — nuevo `GET /api/tienda/admin/ping` (`authAdmin`) que solo devuelve `{ok:true}` sin descargar datos (commit IA `eb03e16`). Frontend — el auto-login de `admin-productos.html` ahora llama a `${API}/admin/ping` en vez de `/admin/productos` (commit web `267ab6c`).  
**⚠️ ORDEN DE DEPLOY:** desplegar primero el backend IA en Railway y verificar que `/admin/ping` responde; recién entonces pushear el cambio del web. Si el web se despliega antes, el auto-login daría 404.

---

### ~~13. Variable CSS `--azul` no definida en `tienda.html`~~ ✅ IMPLEMENTADA 2026-06-12
**Fix aplicado:** Agregado `--azul:#185FA5;` al bloque `:root` de tienda.html.

---

### ~~14. `previewImg()` es un wrapper trivial innecesario en `admin-productos.html`~~ ✅ IMPLEMENTADA 2026-06-12
**Fix aplicado:** `abrirModalEditar()` llama directamente a `actualizarPreviews()`; el wrapper `previewImg()` fue eliminado (0 referencias restantes).

---

### ~~15. Regla CSS vacía `.cat-datalist {}` en `admin-productos.html`~~ ✅ IMPLEMENTADA 2026-06-12
**Fix aplicado:** Regla vacía y su comentario eliminados.

---

### ~~17b. `admin-productos.html` — sección Pedidos sin paginación~~ ✅ IMPLEMENTADA 2026-06-25
**Fix aplicado:** Paginación client-side de 20 pedidos por página (`POR_PAGINA_PEDIDOS = 20`), mismo patrón que taller. Barra `◀ Anterior · Página X de Y (N pedidos) · Siguiente ▶` bajo la tabla, oculta con ≤20 resultados. `renderPedidos(pedidos, resetPagina=true)` guarda el set en `pedidosFiltrados` y vuelve a página 1 en cada filtro/búsqueda/toggle; `cambiarPaginaPedidos()` navega sin resetear. Respeta el orden (pendientes de pago primero) y el filtro de cancelados. (commit `d3cdee1`)

---

### ~~17c. `admin-keyson.html` — `init()` tiene lógica de UI duplicada al llamarse desde `login()`~~ ✅ IMPLEMENTADA 2026-06-25
**Fix aplicado:** `init()` dividido en `cargarDatos()` (solo los fetch: `cargarStats()` + `cargarClientes()`) e `init()` (restaura sesión guardada con UI, auto-login). `login()` ahora llama `cargarDatos()` directamente tras mostrar el panel; el listener `load` llama solo a `init()`. Eliminada la lógica de UI duplicada y el doble seteo de TOKEN. (commit `f0cfaee`)

---

### ~~17d. `seguimiento.html` — no redirige a `taller.html` cuando se ingresa un código de taller~~ ✅ IMPLEMENTADA 2026-06-25
**Fix aplicado:** En el mensaje de "código no encontrado", `seguimiento.html` ahora ofrece un enlace directo a `taller.html?codigo=...` con el código ya cargado (taller.html autocarga el parámetro y busca solo). Se usó el enfoque seguro sin heurística de prefijo (el formato de los códigos de tienda se genera en el backend y no se puede verificar desde el front), mostrando la sugerencia como ayuda secundaria sin afirmar nada incorrecto. (commit `53b1219`)

---

### ~~16. `esc()` de `admin-taller.html` y `escHtml()` de `admin-productos.html` son inconsistentes~~ ✅ IMPLEMENTADA 2026-06-25
**Fix aplicado:** Una sola función canónica de escape HTML en `config.js` (escapa `&`, `<`, `>`, `"`, `'` con guarda null/undefined), expuesta como `window.escHtml` y alias `window.esc`. Eliminadas las 7 definiciones locales duplicadas (admin-keyson, admin-productos, admin-taller, seguimiento, taller, tienda, index). `index.html` ahora también carga `config.js`. Corrige de paso el bug de seguridad de los admin que no escapaban la comilla simple. (commit `e5285d8`)

---

### ~~17. `admin-keyson.html` — `authHeaders()` incluye Content-Type en todas las peticiones~~ ✅ YA RESUELTO
**Verificado 2026-06-12:** Ya existen `authHeaders()` (solo Authorization, usada en los GET) y `authHeadersPost()` (con Content-Type) separadas — la solución propuesta está aplicada.

---

### ~~18. `seguimiento.html` — QR de seguimiento usa servicio externo~~ ✅ YA RESUELTO
**Verificado 2026-06-12:** `seguimiento.html` ya carga `qrcode.min.js` desde CDN (línea 82) y genera el QR localmente con `QRCode.toCanvas()` (línea 163). No queda referencia a qrserver.com.

---

*Generado automáticamente por revisión de código — OFFICELL Admin*
