# Hallazgos de fuente primaria · 30 de noviembre de 2026

Primera tanda de trabajo sobre el dossier, **después** de abrir los sitios del
Estado. Todo lo de acá **se leyó del registro oficial**, no de prensa: es el
primer material del expediente que cambia de grado probatorio.

**Nada de esto está cargado al registro.** Espera el «cárguelas».

---

## 1 · El registro de proyectos de ley de la Cámara

Se bajó **entero**: 6.809 proyectos con número, fechas, autor, estado, comisión
y legislatura, por el endpoint de exportación del propio buscador de
`camara.gov.co`. **Es la fuente primaria del trámite legislativo** y sustituye a
la prensa en todo lo que sigue.

### 1.1 · PL 477 de 2026 Cámara — «Ley de Rescate Económico»

| Campo del registro oficial | Valor |
|---|---|
| No. Cámara | **477/2026C** |
| Fecha Cámara | **2026-10-29** |
| Autor | **Ministro de Hacienda y Crédito Público Miguel Gómez Martínez** |
| **Estado de Ley** | **«Trámite en Comisión»** |
| Comisiones | **Tercera y Cuarta Constitucional Permanente** |
| Tipo · Origen · Legislatura | Ley Ordinaria · Cámara · 2026-2027 |

**Qué resuelve.** El §4.11 del dossier decía «estado real al 30 de noviembre:
desconocido», porque la sonda no halló ninguna votación. **Ya no es desconocido:
está en trámite en comisión y NO es ley.** Y las «Comisiones Económicas
Conjuntas» de la prensa son, en el registro, la Tercera y la Cuarta.

**Y confirma de fuente primaria tres cosas que el dossier tenía solo de prensa:**
la fecha del 29 de octubre, que el autor es el ministro de Hacienda —**no el
presidente**, que es justo lo que sostiene el §2.1 sobre el traslado de autoría—
y el número del proyecto.

**Título exacto**, que conviene citar entero porque ninguna nota lo trae
completo: *«Por la cual se expide la Ley de Rescate Económico, con el propósito
de estabilizar las finanzas públicas, reducir el gasto y generar crecimiento
económico en un marco de equidad, eficiencia y progresividad, y se dictan otras
disposiciones.»*

**Objeto declarado:** *«rescatar la economía nacional mediante la reducción del
gasto público, la creación de mecanismos que generan progresividad y equidad y
permiten la obtención de ingresos, la promoción del crecimiento económico, la
atracción de capitales e inversión extranjera, la estabilización de las finanzas
públicas y el fortalecimiento de la institucionalidad fiscal, así como la
intensificación del contro…»* (truncado en el propio registro).

**LO QUE SIGUE SIN RESOLVERSE, y hay que decir por qué.** El objeto **no
menciona el IVA**, así que **el registro no dirime el punto de Portafolio**: si
la canasta básica ya estaba exenta en el texto radicado, el «reversazo» fue
parcial. **Eso solo lo dice el ARTICULADO**, que vive en la Gaceta 1717 — y la
Gaceta está bloqueada por una razón técnica precisa, no por política: **se sirve
por HTTP plano en `svrpubindc.imprenta.gov.co`, y el proxy de esta sesión solo
túnel HTTPS.** El host está permitido y aun así no se puede leer.

### 1.2 · PL 056/2024 Cámara – 345/2024 Senado — «Plantas globales de empleo»

**Es la ley de mérito**, y es el renglón que queda en la `LISTA-QUE-SIGUE`.

| Campo del registro oficial | Valor |
|---|---|
| No. Cámara · No. Senado | **056/2024C** · **345/2024S** |
| Fecha Cámara | 2024-07-24 |
| Autor | **Hernán Darío Cadavid Márquez** |
| **Observaciones** | **«OBJETADO POR INCONVENIENCIA E INCONSTITUCIONALIDAD»** |
| **Estado de Ley** | **«Trámite objeciones presidenciales»** |
| Comisión | Séptima Constitucional Permanente |

**Título exacto:** *«Por la cual se reglamenta la actualización de las plantas
globales de empleo, en lo atinente a los requisitos mínimos para acceder a cargos
del nivel directivo en el sector público y empresas con participación estatal, y
se dictan otras disposiciones»*.

**Qué resuelve, y es lo más importante de esta tanda.** El renglón que queda en
la `LISTA-QUE-SIGUE` espera un HECHO de afuera: *que el Gobierno presente una vía
alternativa para blindar los requisitos mínimos*, con **fecha de revisión el 21
de noviembre de 2026**. Esa fecha **ya pasó**, y hasta hoy el renglón se sostenía
en que la sonda «no halló» nada.

**Ahora hay una medición y no una ausencia:** el registro oficial de la Cámara
marca el proyecto, al 30 de noviembre, en **«Trámite objeciones presidenciales»**
— es decir, **sigue exactamente en la etapa de las objeciones, sin desenlace
registrado**. Ni archivado, ni ley, ni sustituido.

**Y lo que eso NO autoriza a decir**, que es la mitad que importa: el registro
describe **el trámite de ESTE proyecto**. **No dice que el Gobierno no haya
presentado una vía alternativa** — una vía alternativa sería *otro* proyecto, con
*otro* número, y no aparecería acá. Así que el renglón **no se cierra**: lo que
cambia es que su razón ya no es «no se halló por búsqueda» sino **«el proyecto
objetado sigue en trámite de objeciones según el registro oficial, consultado el
30 de noviembre de 2026»**, que es una afirmación comprobable y no un hueco.

**Cómo se cerraría de verdad:** barriendo los 6.809 proyectos por **objeto**
—requisitos de cargos directivos, plantas de empleo, mérito— en la legislatura
2026-2027, para ver si nació otro. El archivo ya está bajado; es trabajo de una
tanda, **no un trámite ante nadie**.

**Dato nuevo menor pero útil:** el autor del proyecto es **Hernán Darío Cadavid
Márquez**. El dossier no lo tenía, y un proyecto de origen parlamentario
—no del Ejecutivo— cambia cómo se lee la objeción.

---

## 2 · El estado de la red, medido y con las causas separadas

Se abrieron diecisiete sitios del Estado. **No todos sirven, y las causas piden
acciones distintas** (v899), así que van separadas y no como «no se pudo».

### Sirven (10)

`www.camara.gov.co` · `www.senado.gov.co` · `leyes.senado.gov.co` ·
`www.corteconstitucional.gov.co` · `www.presidencia.gov.co` ·
**`www.datos.gov.co`** (SECOP II, 731 KB) · `www.procuraduria.gov.co` ·
`www.consejodeestado.gov.co` · `www.defensoria.gov.co` · y los nueve medios ya
abiertos más `dane.gov.co`.

### No sirven, por cuatro causas distintas

| Sitio | Qué pasa | Qué se hace |
|---|---|---|
| `minhacienda` · `suin-juriscol` · `funcionpublica` | **403 del proxy** | es política de red; el README dice **no reintentar ni rodear**. Se reporta |
| `diariooficial.imprenta.gov.co` | **502 en el CONNECT** | el proxy llega y el destino falla. Reintentar otro día |
| **`svrpubindc.imprenta.gov.co`** (la Gaceta) | **sirve por HTTP plano**, y el proxy **solo soporta HTTPS** | **el host está permitido y aun así no se lee.** Es el muro del articulado |
| `fiscalia.gov.co` | **la conexión la resetea el sitio** | es el servidor, no el proxy |
| `medicinalegal` · `cancilleria` | **403 del propio sitio**, y con agente genérico **sigue en 403** | bloqueo de cliente automático del sitio |

**La del Diario Oficial y la de la Gaceta son las dos que más cuestan**, porque
entre las dos están el texto de todo decreto y el articulado de todo proyecto —
los ~190 actos sin identificar del §4.2 y el punto de Portafolio del §2.1.

**Y una lección de método que vale escribir:** el dossier daba esos sitios por
«cerrados, pedilos». **Pedirlos no alcanzó**: tres siguen en 403, dos los
rechaza el sitio y uno es inalcanzable por protocolo. **«Permitido» y
«legible» son dos cosas**, y confundirlas habría dejado al dossier prometiendo
un canal que no existe.

---

## 3 · Lo que esta tanda NO hace

* **El articulado del PL 477 sigue sin leerse**, así que **el punto de Portafolio
  sigue sin dirimirse y el caso del IVA no se puede cargar como reversazo
  total**. `pendiente` — y su causa no es falta de búsqueda: es que la Gaceta se
  sirve por HTTP.
* **El renglón de la ley de mérito no se cierra**, por la razón escrita arriba:
  el registro describe este proyecto y no la existencia de otro. `pendiente`
* **Los 6.809 proyectos no se barrieron por objeto.** El archivo está bajado y
  es trabajo de una tanda. `pendiente`
* **SECOP II está abierto y no se consultó todavía** — es el hilo 3.4 del
  dossier, el rastro del dinero del Fondo Milagro. `pendiente`
* **Nada se cargó al registro.** `pendiente`
