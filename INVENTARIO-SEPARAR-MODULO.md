# Inventario · separar el módulo presidencial de URBIS

**Solo lectura. No se cambió una sola cadena.** Esperando el nombre.

Medido el 30 de noviembre de 2026 sobre `main-r3g781-sgs5ww`.

---

## 1 · Dónde aparece la marca

| Archivo | Apariciones | Qué son |
|---|---|---|
| `seguimiento.html` | **10** | título, 6 metas sociales, 2 textos de cuerpo |
| `js/70-seguimiento.js` | **22** | 8 de marca visible · 7 de método · 3 de almacenamiento · correo · logo |
| `css/70-seguimiento.css` | **10** | **9 son comentarios**; 1 es la nota de que la paleta sale del logo |
| `service-worker.js` | **29** | caché global, compartida con todo URBIS |
| `manifest.json` | **2** | `name` y `short_name` |

`index.html` tiene 252, pero **no es del módulo**: es el resto de URBIS.
**No existen `robots.txt` ni `sitemap.xml`** en el repositorio.

---

## 2 · La buena noticia: el patrón de separación YA existe

**Visión Territorial ya se separó**, y es el molde:

* página propia, **service worker propio** (`sw-vt.js`, ámbito
  `/vision-territorial`), **manifest propio** (`manifest-gobierno.json`), CSS y
  JS propios, claves de almacenamiento con prefijo propio, **un solo global**;
* y `revisar.js` **vigila cada separación** en un bloque dedicado.

Hay además cuatro manifests ya hechos: `-educativo`, `-empresarial`,
`-gobierno`, `-reportes`.

---

## 3 · Lo que al módulo presidencial le falta hoy

**Esto es lo que hay que crear, y es poco:**

1. **No tiene service worker propio.** `seguimiento.html` **no registra
   ninguno**: lo sirve el global, con `CACHE = 'urbis-v1161-…'`. Un service
   worker nuevo es **un décimo archivo de versión** — hoy son nueve, y
   **manda `revisar.js`**, no la lista escrita.
2. **No tiene manifest propio.** Usa `manifest.json`, que es el de **todo
   URBIS**: `name: "URBIS"`, `scope: "/"`, `start_url: "/"`.
3. **No tiene icono propio.** Usa `assets/icons/icon-192.png`.

---

## 4 · Lo que hay que tocar, por tipo

### 4.1 · Marca visible — mecánico

* `seguimiento.html:17` título · `:27` `og:site_name` · `:29` `og:title` ·
  `:31` `og:url` · `:32` `og:image` · `:35` `og:image:alt` · `:37`
  `twitter:title` · `:39` `twitter:image`
* **La tarjeta para compartir hay que rehacerla**: `assets/og/og-seguimiento.png`
  y su fuente `assets/og/og-seguimiento.fuente.html`.
* `js/70:6254` el logo de la ficha → `assets/brand/urbis-logo.png`
* `js/70:6260` **«Analizado por URBIS_CO»** y `js/70:6271` **«urbispro.city»** —
  van **quemados en la firma de la ficha**, que es la imagen que la gente
  comparte por WhatsApp.
* `css/70:13` la paleta **se tomó del logo real de URBIS**. **Logo nuevo =
  decisión de paleta**, no solo de imagen.

### 4.2 · Navegación de vuelta — una sola

`js/70:526-527` el botón dice **«Volver a URBIS»**, y `js/70:538` lleva a
`index.html`. **Es el único enlace hacia el resto de URBIS.** Decisión: ¿la app
nueva vuelve a algún lado, o no tiene vuelta?

### 4.3 · Los textos de método — NO son mecánicos

Estos **nombran a URBIS como autor del juicio**, y son la voz del instrumento:

* `seguimiento.html:335` *«URBIS no toma partido: registra y cita…»*
* `seguimiento.html:352` *«Seguimiento elaborado por el equipo URBIS…»*
* `js/70:1387` *«hechos que URBIS ya registró CON FUENTE»*
* `js/70:1750` *«la advertencia metodológica de URBIS»*
* `js/70:5029` y `js/70:5127` *«la postura de quien opera URBIS»*
* `js/70:9985` *«la opinión firmada de quien opera URBIS»*

**Renombrarlos a ciegas cambia quién firma un juicio público sobre una persona
con nombre.** Van uno por uno, leyendo.

### 4.4 · Dos que rompen cosas si se tocan mal

* **`js/70:10085` el correo `urbisprocity@gmail.com`** es **el canal de
  rectificación**. Si cambia, hay que mantener el viejo vivo: una corrección que
  rebota es peor que no ofrecer el canal.
* **`js/70:11642 · 11653 · 11656` las claves `urbis_consulta_*`** de
  `localStorage`. **Cambiar el prefijo borra en silencio lo que la gente ya tiene
  guardado.** O se migran, o se decide perderlas y se dice.

---

## 5 · Lo que depende de Daniel · nada de esto lo decido yo

1. **El nombre.** Todo lo demás cuelga de acá.
2. **El logo**, y con él **la paleta**, porque la actual se derivó del logo.
3. **El dominio.** ¿Subdominio, dominio nuevo, o seguir dentro de
   `urbispro.city` con página aparte? **Cambia el `scope` del service worker y
   las URL sociales**, y un dominio nuevo **pierde las URL ya compartidas**.
4. **El nombre del repositorio**, y si se parte o se queda junto.
5. **Si comparte datos con URBIS**, que es la pregunta del dossier que sigue
   sin contestar: **¿vista del mismo registro, o producto con registro propio?**
   Las dos son defendibles y piden arquitecturas opuestas.
6. **La firma de los textos de método** (4.3): ¿quién firma el juicio?
7. **Las claves guardadas** (4.4): ¿migrar o perder?

---

## 6 · Tamaño real del trabajo

**Más chico de lo que parece.** Descontando los 9 comentarios del CSS y los 252
de `index.html` que no son del módulo, **son unas 45 cadenas**, de las cuales
**7 piden criterio** y el resto es mecánico. Lo que de verdad cuesta son las
**tres piezas nuevas** —service worker, manifest, icono—, y de las tres hay
**molde ya probado** en Visión Territorial.

**Lo que no se puede hacer hasta que haya nombre:** nada de esto. Por eso queda
como inventario.
