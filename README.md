# IKI — Todo lo que te hace feliz

Tienda online multicategoría de IKI (Colombia): venta asistida por WhatsApp,
publicada en **https://ikib2c.github.io/iki/** desde el repositorio
`github.com/ikib2c/iki`. Sin frameworks, sin build, sin backend: HTML + CSS +
JS en un archivo, catálogo generado automáticamente y panel de administración
que publica la configuración por API.

Este documento cubre el sistema al 100%, con énfasis en la **actualización
del catálogo**.

---

## 1. Arquitectura de archivos

| Archivo / carpeta | Rol |
|---|---|
| `index.html` | Tienda completa (HTML + CSS + JS en un archivo). Todo el comportamiento vive aquí |
| `catalogo.js` | Catálogo activo (2.440 productos; 1.764 de juguetería/escolar sincronizados y 1.715 visibles). **Lo genera el cron**: no se edita a mano |
| `data/configuracion.js` | Configuración publicada desde el panel ("Publicar para TODOS"). La mantiene el panel vía API de GitHub: nadie la edita a mano |
| `legal.html` | 8 políticas con anclas; absorbe la configuración publicada (razón social, NIT, contacto) |
| `scripts/sync_catalogos.py` | Descarga los 5 proveedores, normaliza, cura, clasifica, escribe `catalogo.js` y los 5 Excel |
| `.github/workflows/sync-catalogos.yml` | Cron cada 6 horas (+ manual): sincroniza, commitea y publica — absorbe lo publicado por el panel con `pull --rebase` y push con 3 reintentos; timeout de 20 min y cola (no cancela corridas en marcha) |
| `.github/workflows/qa-smoke.yml` | QA smoke diario (12:00 UTC) contra la tienda publicada: abre/cierra issue automático con etiqueta `qa-smoke`; timeout de 20 min |
| `img/p/` | Imágenes rehospedadas de la tienda (miniaturas webp, hash del URL) |
| `qa_admin_e2e.js`, `qa_aterrizaje_precios.js` | Suites E2E locales (panel: 52 checks; aterrizajes y matemática: 51 checks) |
| `qa_smoke_produccion.js` | Smoke L4 de producción (31 checks de lectura) contra ikib2c.github.io/iki; escribe `smoke_resultado.txt` (ignorado) |
| `sitemap.xml`, `robots.txt` | SEO: envío a Google Search Console; canonical en index/legal. Al comprar el dominio oficial: actualizar URLs (GitHub Pages redirige 301 automáticamente) |
| `PLAN_AUDITORIA_E2E_QA.md` | Plan de auditoría E2E/QA: niveles L0-L5, severidades, calendario |
| `generar_enlace_config.py` | **Local** (en `.gitignore`): arma el enlace de configuración de un solo toque (token) |
| `GitHub.txt` | **Local** (en `.gitignore`): donde vive el token de GitHub |
| `IKI_Brief_Branding.md` | Manual de marca y del sistema publicado |
| `*_Catalogo.xlsx` | Excel completos por proveedor (5), generados por el sync |
| `dropi-analytics/` | **Sistema de inteligencia de Dropi** (externo a la tienda): mide ventas reales por delta de stock, genera el informe por categorías (perfumería, joyas, ropa, calzado, relojes, pijamas) en HTML/PDF/Excel y corre automático 2 veces al día — ver su `README.md` |

---

## 2. Actualización del catálogo (pipeline completo)

El cron corre `scripts/sync_catalogos.py` cada 6 horas. El pipeline, paso a paso:

### 2.1 Descarga de los 5 proveedores

Cada proveedor es una **línea de inventario interna** (`l1`–`l5`): ante el
cliente nunca aparece un nombre de proveedor (una sola marca: IKI).

| Línea | Proveedor | Fuente | Categorías que alimenta |
|---|---|---|---|
| `l1` | Gava Joyería | Shopify `products.json` (17 colecciones) | joyas |
| `l2` | Sublimados Majestic | Supabase REST (pijamasalmayor.com) | pijamas, conjuntos, pantalones, shorts, interior, enterizos, ninos, navidad |
| `l3` | Juguetería Taiwan | `catalogo.js` público (GitHub Pages) | juguetes, escolar |
| `l4` | Solobabys | Shopify (15 colecciones) | bebe, regalos |
| `l5` | Open Mind | Shopify | urbana |

### 2.2 Curación por proveedor

- **Gava → joyas**: con imagen, precio $5k–$500k, dedup por nombre, máx. 4 fotos por producto.
- **Majestic → 8 categorías** (ver 2.3 y 2.4): rango $18k–$110k, exige imagen, descarta ocultos y "(Copia)", tallas y estampados como variantes (máx. 8).
- **Taiwan → juguetes y escolar**: replica el 100% del inventario elegible que Taiwan concilia con POSGold (activo, existencias, foto, costo y rentabilidad); `escolar`/`cubo-rubik` van a escolar y el resto a juguetes. Precio 2 > 0, dedup por SKU/id de origen, sin tope comercial ni dedup por nombre. La descarga Node se decodifica siempre como UTF-8 (también en Windows).
- **Solobabys → bebe y regalos**: solo disponibles; no-combos a bebe, los 10 combos más caros a regalos.
- **Open Mind → urbana**: disponibles con precio real e imagen.

### 2.3 Organización de Majestic en 8 categorías (clasificador por nombre)

La "categoría" del proveedor viene sucia (`shortiras`, `familiar`, `shorts`
vs `Short Dama`, `Sin categoría`…), así que el sync clasifica por **nombre**
con reglas ordenadas:

```
temporada (navidad/halloween/grinch/santa)  >  niños  >  pijamas/pareja  >
enterizos/batolas  >  conjuntos/blusas  >  ropa interior  >  pantalones/trios  >
shorts/bermudas  >  juanitas
```

Categorías resultantes de tienda (tono suave e icono propios en `CATS`):

| Categoría | Productos |
|---|---|
| Pijamas de pareja | 7 |
| Conjuntos y blusas | 16 |
| Pantalones y capris | 16 |
| Shorts y bermudas | 15 |
| Ropa interior y juanitas | 13 |
| Enterizos y batolas | 7 |
| Niños y niñas | 8 |
| Navidad y Halloween | 17 |

### 2.4 Pijamas de familia: precio real por prenda

Majestic publica las pijamas de familia con precio **placeholder** ($3), pero
la tarjeta trae `precios_familia` con el precio real **por prenda y talla**
(dama, dama plus, caballero, 2XL unisex, niño 2/4–14/16). El sync las expande
en un producto por prenda:

- Nombre: `Pijama Familiar Navideña · Dama` (3 familias: de Personajes, Navideña y Grinch).
- **Tallas como chips**: niño con 2/4, 6/8, 10/12, 14/16; dama/caballero con Única/Plus/2XL.
- **Estampados de familia como chips**: Grinch, Reno, Santa y Mickey, Simpsons, Stitch, Avengers, Ironman, Capitán América… (máx. 8).
- Se respetan las **opciones deshabilitadas** de cada tarjeta (match exacto por etiqueta: "Dama" no cae dentro de "Dama Plus").
- Piezas de niño también quedan en "Niños y niñas".

### 2.5 Nombres limpios

- Typos del proveedor corregidos: `Corsert`→`Corset`, `Boddy`→`Body`, punto final suelto (`Bolero Tanga.`→`Bolero Tanga`).
- Título tipo español con palabras cortas en minúscula (de, con, y, x…).
- Las etiquetas de prenda (`· 2XL Unisex`) NO pasan por el formateador de títulos.

### 2.6 IDs y Catálogos permanentes (IKI-XXXX)

`catalogo.js` reutiliza el `id` (`m30`, `t409`…) y el `cid` (`IKI-0030`) de
cada producto primero por **prefijo + SKU**; solo cuando no existe SKU usa
**prefijo + nombre normalizado** (`norm_clave`). Así dos referencias pueden
compartir nombre sin intercambiar enlaces, y la curación del héroe/favoritos
y los enlaces de pedidos viejos (`?art=IKI-XXXX`) no se rompen.

Protecciones activas:

- **`norm_clave`**: minúsculas + `corsert→corset` + `boddy→body` + punto final.
- **`ID_FIJOS` / `CID_FIJOS`**: restauraciones manuales (el Pantalon Bolero
  Tanga recuperó su `m30`/`IKI-0030` tras perderlos con la corrección del
  punto). Los números restaurados no pueden heredarse por nombre.
- **`QUEMADOS_ID` / `QUEMADOS_CID`**: números que pertenecieron a un producto
  durante unas horas y jamás se reemiten (nadie hereda enlaces ajenos).
- **Guarda-red**: si el catálogo nuevo queda con <50% de los productos
  previos (proveedor caído/descarga parcial), se aborta y se conserva el
  catálogo vigente.

### 2.7 Imágenes propias

- **Miniaturas de Taiwan rehospedadas** en `img/p/<md16>.webp` (rutas
  relativas `assets/fotos/…` resueltas contra su base pública; rehost
  incremental por hash del URL absoluto).
- **Fotos de Majestic rehospedadas y redimensionadas**: Supabase servía
  los originales del proveedor (100–200 KB para casillas de 235 px); el
  sync las reduce a **webp 640 px, ~46 KB promedio** (máx. 78 KB) con
  Pillow — la descarga inicial bajó de 6,7–8,4 MB a **~3 MB**. Cero
  dominios ajenos en las fotos; rehost incremental por hash del URL.
- **Cadena de respaldo en la tienda**: foto fallida → siguiente foto de la
  galería del producto → placeholder "IKI" de la categoría (`fbkFrom`
  anti-bucles; el lightbox y los carruseles reciclan el mismo `<img>`).

### 2.8 Excel por proveedor

5 Excel con formato de marca (cabecera carbón, moneda COP, autofiltro y hoja
Resumen), generados en cada corrida.

### 2.9 Cron de GitHub Actions

Cada 6 horas: checkout con historial completo → sync → `git add catalogo.js
*.xlsx img` → si hay cambios: commit `[skip ci]` → **`git pull --rebase`**
(absorbe lo publicado por el panel vía API, sin conflicto posible: el panel
solo toca `data/configuracion.js`) → push, con **3 intentos** (espera de 10 s
entre intentos) por si el panel publica justo en paralelo.

---

## 3. Precios

`precioFinal = Precio 2 de POSGold × multiplicador × (1 + comisión)`

Para juguetes y escolar, la comisión de IKI es **50%** y el resultado se
redondea solamente al peso más cercano (`redondeo: 0`). Ejemplos: Precio 2
$400 → IKI $600; Precio 2 $240.000 → IKI $360.000. Taiwan vende al Precio 2
exacto con margen 0; IKI replica esa base y agrega su comisión, **sin
recargo estacional** (`margenTemporada: 0`).

Prioridad: **1)** precio exacto fijado en el panel → **2)** margen de
temporada → **3)** margen de categoría → **4)** margen global.

- **Redondeo configurable**: actualmente 0 (peso más cercano). El panel
  conserva las opciones 50 / 100 / 500 / 1.000 con semántica de techo si se
  vuelve a activar un redondeo comercial.
- **Orden del catálogo**: por defecto, de **mayor a menor precio** (el más
  costoso primero, empates por orden original). Desde el selector también se
  puede volver a menor precio, recomendados o categoría.
- Márgenes por categoría: las 8 de Majestic al **60%**, joyas 70%,
  juguetes/escolar 50%, regalos 30%, bebé 25%, urbana 20%, global 25%.
  Las líneas distintas de `l3` están ocultas actualmente.
- **Temporada**: la ventana queda alineada con Taiwan (1-oct al 31-dic),
  pero su recargo es 0 y no modifica la comisión ordinaria del 50%.

---

## 4. Panel de administración

Acceso: footer "Administración", `?admin` o Ctrl+Shift+A (clave de
conveniencia, no seguridad).

- **Publicar para TODOS**: sube la configuración vigente (tienda + precios,
  **SIN la clave del panel**) a `data/configuracion.js` vía API de GitHub, con
  **versión siempre creciente**; todos los visitantes la ven en ~1 minuto.
  Reintenta si alguien publicó en paralelo (409/422).
- **Precedencias**: lo publicado manda sobre la fábrica del archivo; lo
  guardado en el navegador ("Guardar en MI computador") solo previsualiza
  hasta que exista algo publicado más nuevo (la absorción lo descarta).
- **Token de GitHub**: fine-grained, Contents Read and write, solo este
  repositorio; vive únicamente en el navegador. Se puede cargar con el
  **enlace de configuración** de un solo toque (`python
  generar_enlace_config.py`, local): viaja en el `#fragmento` de la URL (nunca
  al servidor) y se autolimpia de la barra y del historial.
- **Copiar configuración (respaldo)**: el flujo antiguo por portapapeles,
  queda como respaldo sin conexión.

---

## 5. Visibilidad (una sola fuente de verdad)

`prodVisible` (categoría viva + no oculto + catálogo no oculto) y `catViva`
(al menos un producto visible) gobiernan TODAS las superficies: grid,
subnav, burbujas (con precio "desde" real), chips (conteos honestos), menú
móvil, carruseles (sin filas vacías), héroe, favoritos, buscador, upsells del
lightbox y enlaces de Tienda del footer. Ocultar un catálogo en el panel
arrastra todo lo suyo; el filtro activo vuelve a "Todo" si su categoría
murió.

**Estado actual (diciembre 2026)**: solo la línea `l3` (Juguetería Taiwan)
está habilitada y dentro de ella solo Juguetes está visible; Escolar está
sincronizada pero oculta desde el panel. `l1/l2/l4/l5` también están ocultas.
Para volver a mostrar todo: panel → Catálogos de inventario y Categorías →
marcar las líneas/categorías → "Publicar para TODOS".

---

## 6. Héroe y favoritos

- **Héroe de juguetería** (solo escritorio, 6 productos): una selección de
  juguetes, con texto "Un mundo de juguetes te espera / Juguetes y artículos
  didácticos para todas las edades". Se cura desde el panel (heroIds) y se
  publica. En pantallas pequeñas el héroe está oculto y sus fotos son lazy
  (cero descargas regaladas).
- **Vigencia de la curación (30-oct-2026)**: los syncs eliminan del catálogo
  lo retirado por el proveedor; si héroe/favoritos curan un producto caído,
  los checks 2.7/2.8 del smoke L4 lo marcan y abren el issue `qa-smoke`.
  Caso resuelto: el proveedor retiró el Enterizo Halloween (`m85`) después
  del publish del 21-oct, el sync del 28-oct lo sacó del catálogo, el smoke
  lo marcó el 29-oct (issue #1) y el 30-oct se publicó la curación nueva
  sustituyéndolo por `m101` (Pijama Navidad Familiar) — 31/31 verificado.
- **Header**: junto al logo va el eslogan ("Todo lo que te hace feliz, en un
  solo lugar") como tagline de escritorio; en móvil se oculta (el logo basta).
- **Favoritos del carrusel**: 20 productos de juguetería.
- Los IDs son estables: la curación sobrevive a los syncs.

---

## 7. Compra, buscador y dopamina

- **Checkout por fases** (pedido → datos → entrega → pago → notas) con
  validación en vivo y consecutivo `PED-YYYYMMDD-NNN`.
- **Vuelo al carrito**: la foto de la tarjeta vuela al carrito (WAAPI, arco
  ~520 ms, miniatura en caché); sin vuelo con checkout abierto o
  `prefers-reduced-motion`; badge con rebote elástico y vibración en celulares.
- **Pedido SIEMPRE directo por wa.me** en cualquier dispositivo: WhatsApp
  abre con el chat del vendedor listo (sin selector de apps ni elección de
  número); la hoja PNG del pedido se **descarga** para adjuntarla en el
  mismo chat.
- **Enlace de alistamiento**: cada artículo del pedido lleva enlace
  `?art=IKI-XXXX` a su ficha (CIDs permanentes, jamás reutilizados), y la
  navegación aterriza directo en la tarjeta (con su panel de cantidad).
- **Buscador con cobertura total**: normaliza tildes y ñ ("navidena",
  "nino"), busca por **palabras sueltas en cualquier orden** ("grinch
  dama"), incluye el **código IKI-XXXX y el SKU** del proveedor, y avisa
  "+N resultados más" cuando el tope de 8 recorta consultas amplias.

### Eventos para el Pixel de Meta

Con el ID configurado en el panel (Redes y analítica → Pixel de Meta) la
tienda emite: `PageView`, `ViewContent` (value + content_ids), `AddToCart`
(value + item_price + num_items), `Search`, `InitiateCheckout` (contents
completo) y **`Purchase` al enviar el pedido con el VALOR TOTAL de la
compra** en COP + contents con id, cantidad y precio unitario — Meta capta
el valor de cada compra y los anuncios optimizan por compras reales. (GA4
recibe los mismos eventos con nombres estándar: `purchase`, etc.)

---

## 8. Rendimiento medido (octubre 2026)

Medido con CDP (bytes reales por red, caché fría, CDN caliente):

| Métrica | Escritorio | Móvil |
|---|---|---|
| FCP / LCP | 636 ms | 508 ms |
| Carga completa | ~1,0 s | ~1,0 s |
| Descarga inicial | 3,0 MB | 3,6 MB |
| Peso por foto | ~46 KB promedio (máx. 78 KB) | igual |

LCP < 650 ms en ambos (Google considera "bueno" < 2.500 ms). Las ~3 MB
iniciales son ~55 fotos visibles de la vitrina (favoritos + carruseles +
grid), todas lazy: solo se descargan las que entran al viewport.

---

## 9. Pruebas

Cada cambio de fondo se verifica antes de publicar (bloques reales extraídos
del código + E2E en navegador contra la tienda en vivo):

| Suite | Cobertura |
|---|---|
| Config publicada | 38/38: absorción, precedencias, PUT con sha/409/403, clave nunca publicada |
| Dopamina | 24 de lógica + 10 E2E: vuelo, bump, autolimpieza, reduced-motion |
| Visibilidad | 18/18: ocultar l3 (mata 2 categorías), restauración, filtro muerto |
| Organización | 11/11: 8 categorías, m30 restaurado, márgenes, precios exactos |
| Familiares | 11/11: 13 prendas, tallas/estampados, enlaces viejos |
| Panel admin (`qa_admin_e2e.js`) | 52/52: las 3 vías de acceso + login/clave nueva, todos los campos y funciones del panel |
| **Aterrizaje y matemática (`qa_aterrizaje_precios.js`)** | **51/51: los 20 favoritos + 1.º y último de los 5 carruseles + 6 del héroe + buscador + `?art=` aterrizan en SU tarjeta con panel abierto; los 99 precios exactos contra el catálogo; carrito/líneas/totales/mensaje WhatsApp/hoja de pedido** |
| Subnav + Pixel | 9/9: degradado y snap de categorías, funnel completo del pixel con valores exactos (Purchase $323.200 verificado) |
| Orden + precios POSGold | Catálogo mayor→menor global; 1.764/1.764 productos con Precio 2 +50% y redondeo al peso más cercano |
| Buscador | Cobertura 100%: 99/99 nombre exacto, 15/15 sin tildes/ñ, 21/21 dos palabras, IKI-XXXX y SKU |
| **Producción (`qa_smoke_produccion.js`)** | **31/31 checks de lectura contra la tienda publicada: home/SEO (título, og:, canonical, schema.org), catálogo (≥2.000, visibles según config, héroe/favoritos vivos, códigos y precios), muestra de 20 imágenes, config sin secretos, legal, robots/sitemap, 12 activos y deploy de Pages** |

**Producción (automática):** el smoke L4 corre diario a las 12:00 UTC vía
`qa-smoke.yml` (o a mano con `node qa_smoke_produccion.js`): 31 checks de
lectura — si algo falla abre un issue `qa-smoke` con el log y se cierra solo al
recuperarse. Validado en producción: el 29-oct detectó la curación huérfana
(héroe/favoritos apuntando a `m85` ya retirado por el proveedor) y al publicar
la curación corregida pasó 31/31 y el issue se cerró con el diagnóstico; el
10-nov detectó un deploy de Pages caído (fallo transitorio de GitHub) — la
tienda siguió sirviendo la versión anterior, el deploy siguiente lo sanó y el
issue se cerró solo en la corrida posterior.
Plan completo en `PLAN_AUDITORIA_E2E_QA.md` (niveles L0-L5,
severidades y calendario).

---

## 10. Operación diaria

| Tarea | Cómo |
|---|---|
| Cambiar precios, héroe, favoritos, ocultar productos/categorías/catálogos | Panel → "Ver cambios ahora" (previsualiza) → "Publicar para TODOS" |
| Previsualizar sin publicar | Panel → "Guardar en MI computador" (solo este navegador) |
| Configurar un navegador nuevo del panel | `python generar_enlace_config.py` → abrir el enlace una vez |
| Refrescar el catálogo ya | Pestana Actions → "Sincronizar catalogos" → Run workflow |
| Volver a mostrar todas las líneas | Panel → Catálogos de inventario → marcar l1/l2/l4/l5 → Publicar |
| Respaldar la configuración sin GitHub | Panel → "Copiar configuración (respaldo)" |
