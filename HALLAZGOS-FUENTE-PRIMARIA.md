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

## 3 · SECOP II y el Fondo Milagro · un cero que NO significa cero

Se consultó el dataset **«SECOP II — Contratos Electrónicos» (`jbjy-vk9h`)**,
hallado en el catálogo de `datos.gov.co` —no construido—, que trae
`valor_del_contrato`, `valor_pagado` y `valor_facturado`. Es decir: **la cifra
«girado» que el §2.6 del dossier da por desconocida tiene, en principio, dónde
mirarse.**

### 3.1 · Lo que hay, y es poco

Buscando por entidad y por objeto, SECOP II devuelve **tres registros**, que son
**DOS contratos**:

| Entidad contratante | Referencia | Firma | Proveedor | Objeto |
|---|---|---|---|---|
| **MINISTERIO DE HACIENDA** (NIT 899999090) | **6.001-2026** | **2026-10-05** | **Fiduciaria Colombiana de Comercio Exterior** (Fiducoldex, 800178148) | **«Constitución de un PATRIMONIO AUTÓNOMO FONDO MILAGRO en los términos del Decreto Legislativo 1379 de 2026»** |
| **PATRIMONIO AUTONOMO FONDO MILAGRO** (NIT 830054060) | **CONVENIO No 011-2026** | **2026-11-25** | **FONDO NACIONAL DE VIVIENDA** (Fonvivienda, 830121208) | aunar esfuerzos para la **atención habitacional de los hogares afectados** |

**Los dos registros de Hacienda son el MISMO contrato en dos estados** —misma
referencia, mismo `proceso_de_compra` (`CO1.BDOS.10972870`), misma `urlproceso`—:
uno «En ejecución» y otro «enviado Proveedor». **Contarlos como dos sería la
clase B**, dos codificaciones de un hecho. (De paso, un defecto del propio
SECOP: el NIT del proveedor va `800178148` en uno y `8001781488` en el otro, con
un dígito de más.)

**Y confirma de fuente primaria** lo que el dossier tenía de prensa: **el Fondo
lo crea el Decreto Legislativo 1379 de 2026**, citado en el objeto del contrato
de constitución.

**Dato nuevo, posterior a todo lo que la sonda alcanzó:** el convenio con
Fonvivienda es del **25 de noviembre**, dos semanas después del corte del 11 de
noviembre que el dossier cita, y va **hasta el 26 de noviembre de 2028**.

### 3.2 · EL CERO, y por qué no se publica como cifra

**Los dos contratos traen `valor_del_contrato`, `valor_pagado` y
`valor_facturado` en CERO.**

**No se publica «el Fondo Milagro ha pagado $0».** Sería exactamente la clase A,
por quinta vez: *una cifra que sale mecánicamente bien y no significa lo que
parece, porque su sentido depende de una condición que nadie comprobó*. Acá el
discriminante **viene en el mismo objeto**:

* **son instrumentos que no cargan valor.** Un contrato de **constitución de
  fiducia** y un **convenio de aunar esfuerzos** no mueven plata por el campo
  «valor del contrato»: la mueve el patrimonio autónomo por dentro. Un cero ahí
  es la forma normal del instrumento, no una medición de desembolso;
* **`origen_de_los_recursos` dice «Distribuido»** y **`nombre_ordenador_del_gasto`
  dice «No definido»** en los dos. Un contrato que de verdad girara tendría
  ordenador.

**Conclusión honesta, y es una ausencia declarada y no un dato: SECOP II NO
responde cuánto se giró.** El pendiente del §2.6 sigue abierto, pero su razón
cambia: no es que nadie haya mirado, es que **el instrumento no expone esa cifra
en esta fuente**. Dónde sí estaría: en los **informes mensuales al Congreso** que
la adición presupuestal le impuso al Fondo.

### 3.3 · Los nueve contratos contra los dos: SECOP no lo dirime, lo REENCUADRA

El dossier deja abierta la contradicción entre **nueve** contratos adjudicados
(Infobae, 11 de noviembre) y **dos** firmados (Fiducoldex al senador Ocampo, el
mismo día). SECOP II no resuelve cuál tiene razón, y lo que muestra es otra cosa,
que vale más:

**Como entidad contratante, el Patrimonio Autónomo Fondo Milagro tiene publicado
UN solo convenio.** Así que ni nueve ni dos: las cifras de prensa **no pueden
estar contando contratos del Fondo en SECOP**, porque no existen.

Y se ve dónde sí están. Buscando **demoliciones firmadas después del 1 de agosto
de 2026 en Pereira y Cali** —las dos ciudades y el concepto que el gerente
reportó al Congreso— aparecen contratos reales, **pero contratados por las
ALCALDÍAS, no por el Fondo**:

| Entidad | Referencia | Firma | Valor | **Pagado** |
|---|---|---|---|---|
| Municipio de Pereira | 6914-2026 | 2026-09-17 | **$8.000.000.000** | **$1.463.379.312** |
| Municipio de Pereira | 6839-2026 | 2026-09-17 | $500.000.000 | $0 |
| Cali · UAE Servicios Públicos | 4182.010.26.1.762-2026 | 2026-10-08 | **$7.999.950.000** | $0 |
| Cali · Gestión del Riesgo | 4163.001.26.1.1113-2026 | **2026-11-27** | $3.708.021.522 | $0 |
| Cali · Gestión del Riesgo | 4163.001.26.1.631-2026 | 2026-10-05 | $515.216.559 | $0 |

**Ninguna de estas cifras coincide con las que el gerente reportó** ($4.624
millones en Pereira, $2.815 millones en Cali). **Y no se concluye de ahí que el
gerente se equivocara**: son **universos distintos** —él reportó procesos del
Fondo, esto son contratos municipales— y es la pregunta de la v1085, *¿de qué
mide cada una?*, no *¿cuál está mal?*.

**Lo que sí se puede afirmar, y es nuevo:** hay **$1.463.379.312 efectivamente
pagados** en una demolición en Pereira, por el municipio. Es la primera cifra de
plata **girada** que aparece en una fuente primaria en todo el expediente.

**Advertencia de método, que esta misma consulta se ganó:** buscar «1379» dentro
del objeto trajo contratos de Casanare, del ITM y de una biblioteca de 2018 a
2022 — **el patrón casó con números de referencia, no con el decreto**. Es el
barrido propio que hay que comprobar contra lo que ya existe (v878, v891, v1053).
Esos resultados se descartaron y no entran a ninguna cuenta.

---

## 4 · La Corte Constitucional · lo que confirma y lo que NO está

### 4.1 · Cómo se llegó, porque es reutilizable

`corteconstitucional.gov.co` y `presidencia.gov.co` **sirven una cáscara vacía a
`curl`**: son aplicaciones de JavaScript que pintan el contenido en el navegador.
Es un **sexto tipo de bloqueo**, distinto de los cinco anteriores, y se lee
exactamente igual que un sitio sin contenido.

**Tiene cura y está en este contenedor:** Chromium y Playwright vienen
instalados. Renderizando la página —**sin desactivar la verificación TLS, que el
README prohíbe: se confía en la CA del proxy**— el sitio aparece entero. Y
mirando el tráfico de la propia página se halla su API:
**`/webapi/api/Elastic/Consulta`**, con **1.029 comunicados indexados**.

**Queda escrito porque sirve para los demás:** ante un sitio del Estado que
contesta 200 con poco contenido, la pregunta no es si está caído — es si es una
SPA.

### 4.2 · C-366 de 2026 confirmada, con su expediente

El dossier decía «se menciona **C-366**, sin confirmar». **Confirmada, de la
propia Corte**, en el **Comunicado 34** (sesiones del 9 y 11 de noviembre,
publicado el 13):

* **Sentencia C-366/26, del 11 de noviembre.** M.P. **Juan Carlos Cortés
  González**. **Expedientes RE-409 y RE-410AC.**
* La emergencia del terremoto del 10 de agosto **es EXEQUIBLE**, condicionada.
* **El ámbito territorial queda limitado** a los municipios que registraron
  afectación según el **Reporte Situacional No. 054 de la UNGRD** —el dossier
  decía «informe 54», y el número es correcto— y a los demás de esos
  departamentos **que demuestren afectación concreta con soporte técnico**.
* **Impide usarla para problemas estructurales** y fija la forma de ejecución de
  las medidas financieras.
* **Y algo que el dossier no tenía: la Corte EXHORTÓ al presidente** a adoptar y
  ejecutar las acciones de atención **previstas en el ordenamiento ordinario**.

**Y corrige a El Tiempo**, que atribuyó la decisión a la «Corte Suprema»: es de
la **Sala Plena de la Corte Constitucional**, y ahora consta en su comunicado.

### 4.3 · Existe un Comunicado 36, y el dossier solo conocía hasta el 35

La lista completa de 2026 —**37 comunicados**— se bajó del índice. El más
reciente es el **36, de la sesión del 26 de noviembre**, publicado el 27, con
**47 páginas** y nueve sentencias (C-386 a C-394 y SU-391), expedientes D-16913,
D-17150, D-17331, D-17484, D-17514, **RE-401 y RE-430**.

**Los dos RE nuevos importan**, porque «RE» es revisión de decreto legislativo de
estado de excepción: **hay más control automático sobre decretos de la emergencia
del que el dossier registra**, y ninguno está mirado.

### 4.4 · EL NEGATIVO, que es el hallazgo de esta sección

**La Corte NO ha publicado decisión sobre las objeciones a la ley de mérito.**

Se comprobó así, y el método importa tanto como el resultado: las objeciones
presidenciales se tramitan bajo expediente **«OP-»**, y en los **cuatro
comunicados** del 28 de octubre al 26 de noviembre —33, 34, 35 y 36, leídos
enteros— **no aparece ningún expediente OP-**, ni «plantas globales», ni
«056/2024», ni «345/2024». Las únicas coincidencias de «mérito» y «requisitos
mínimos» son prosa jurídica de otros casos.

**Esto convierte un «no se halló» en una medición.** El renglón de la
`LISTA-QUE-SIGUE` ya no descansa en que una búsqueda no encontró nada: descansa
en que **los comunicados oficiales de la Sala Plena, en el periodo revisado, no
contienen esa decisión**.

**Y su límite va escrito, porque sin él la afirmación sería más grande de lo que
el material aguanta:** son **cuatro comunicados**, no el año entero, y un
comunicado recoge las decisiones que la Sala decide comunicar. **No se puede
decir «la Corte no ha fallado»** — se dice **«no consta decisión publicada en los
comunicados 33 a 36»**, que es lo que se comprobó. Cerrarlo del todo pide el
buscador de expedientes de la Secretaría, que es otra tanda.

### 4.5 · Presidencia pide CAPTCHA, y ahí se para

El Comunicado 34 cita la ubicación **oficial** del texto de los decretos 1261 y
1348: `dapre.presidencia.gov.co/normativa/normativa/`. Es un enlace **observado
en una fuente primaria**, así que se pidió abrir ese host — y se abrió.

**No sirve igual.** El sitio está detrás de un WAF que responde con un desafío
`bobcmn` / `TSPD`, y al renderizarlo con el navegador real contesta:

> *«Esta solicitud es para verificar si usted es un visitante humano y prevenir
> envío de solicitudes automatizadas… ¿Cuál es el código de la imagen?»*

**Es un CAPTCHA, es decir una negativa explícita a clientes automáticos, y no se
rodea.** Se registra y se para. Eso explica además por qué
`www.presidencia.gov.co` devolvía 31 KB sin un solo enlace: **era el mismo
desafío**, no una página vacía.

**Consecuencia para el dossier, y hay que decirla:** el **texto de los decretos
sigue sin leerse** —ni el 1261, ni el 1379 del Fondo Milagro, ni los ~190 sin
identificar—, y ahora por una razón distinta de la del Diario Oficial. **Las dos
rutas al texto de un decreto están cerradas por causas diferentes: una por 502,
la otra por CAPTCHA.** Lo que sí funciona es **un humano en su propio
navegador**.

---

## 5 · El rastro del dinero · por qué NO se puede seguir en SECOP II

Cuarta tanda, sobre el hilo 3.4 del dossier. **La conclusión no es que falte
mirar: es que esta fuente, por construcción, no lo muestra.**

### 5.1 · Una cifra falsa, cazada antes de escribirla

Una primera consulta por entidades «de gestión del riesgo de desastres» desde el
sismo devolvió **216 contratos, $11.458 millones en valor y $534 millones
pagados**. Escrito así, cualquiera lo lee como **la UNGRD**.

**Es falso, y por completo.** Desglosadas las 216, las entidades son:
**Valle del Cauca (115), Casanare (72) y Cundinamarca (29)** — tres secretarías
**departamentales**, ninguna es la UNGRD, y dos no tienen relación con el
terremoto.

**Queda escrito como caso**, porque es la clase A en su forma más barata y van
**siete**: *una cifra que sale mecánicamente bien y no significa lo que parece,
porque nadie comprobó sobre qué conjunto se calculó.* El discriminante costaba
**una consulta**: agrupar por entidad antes de sumar. **La regla práctica: ante
un agregado, nunca se publica el total sin haber visto la lista que lo compone.**

### 5.2 · La UNGRD de verdad: siete contratos, y ninguno es reconstrucción

Con el nombre correcto —la entidad se llama **`UNGRD`** a secas en SECOP II, con
679 contratos históricos—, desde el **10 de agosto de 2026**:

| | |
|---|---|
| **Contratos** | **7** |
| **Valor** | **$154.766.666** |
| **Pagado** | **$14.436.568** |
| **Facturado** | $40.436.568 |

Y lo que son, que es lo que importa: el mayor es **$37,8 millones a una persona
natural**; siguen **$31,2 millones** a otra, **$30 millones a la Imprenta
Nacional**, **$20 millones a Servicios Postales**, y tres contratos de
**$11 a $13 millones** a personas naturales. **Ninguno es obra, vivienda,
demolición ni atención de damnificados.** Son gastos administrativos corrientes.

### 5.3 · Lo que eso SÍ permite afirmar, y lo que NO

**NO se puede decir «la UNGRD no ha contratado para el terremoto».** Sería la
misma clase de error de 5.1, un peldaño más arriba: **la ausencia en una fuente
no es ausencia en el mundo** (v861, v1123). Hay al menos tres explicaciones
legítimas que esta consulta no descarta: que los recursos se ejecuten por el
**Fondo Nacional de Gestión del Riesgo**, que es un patrimonio autónomo con
fiduciaria y nombre propio; que la contratación de urgencia manifiesta se
publique por otra vía; y que los **$100.000 millones de subsidios de arriendo**
se muevan como **giros y no como contratos** — un subsidio no es un contrato.

**Lo que SÍ se puede afirmar, y es el hallazgo estructural de esta tanda:**

> **El dinero de la reconstrucción no es rastreable en SECOP II.**

Y se sostiene en **dos mediciones que apuntan al mismo sitio**: el **Fondo
Milagro** aparece con sus contratos en **valor cero**, porque una fiducia y un
convenio no cargan valor; y la **UNGRD** aparece con siete contratos
administrativos. **Las dos cosas son consistentes con una sola causa: la plata se
mueve dentro de patrimonios autónomos, y SECOP II no expone lo que pasa adentro.**

**Esto no es una acusación.** Un patrimonio autónomo es una figura legal y
ordinaria para administrar recursos de desastre, y la propia Corte avaló la
emergencia. **Es una afirmación sobre la VISIBILIDAD**, y como tal es la que hay
que publicar: no «no se ha girado», sino **«no es verificable en la fuente
pública de contratación»**, que es un hecho sobre el instrumento y no sobre la
conducta de nadie.

**Y dice dónde mirar**, que es lo que convierte un vacío en tarea y no en muro
(v849, v1065): **los informes mensuales al Congreso** que la adición
presupuestal le impuso al Fondo. Es la única fuente identificada que, por
mandato, tendría que traer lo girado.

### 5.4 · Riohacha: $419,9 millones contra $22.000 millones anunciados

Buscando **drenaje** en **Riohacha** desde el 1 de septiembre, SECOP II devuelve
**un solo contrato**: la **Alcaldía Distrital de Riohacha**, contrato
**565-2026**, firmado el **7 de octubre**, por **$419.934.011**, **pagado $0**,
con VG & JJ Soluciones de Ingeniería Integral S.A.S.

El anuncio del 17 de septiembre fue de **$22.000 millones** para el drenaje
pluvial. **$419,9 millones es el 1,9 % de eso.**

**Y la misma cautela de 5.3, que acá es obligatoria porque la tentación es
grande:** esto **no demuestra** que los $22.000 millones no existan. El contrato
podría venir después, ir por otra entidad, o describirse con otra palabra que
«drenaje». **Lo medido es:** al 30 de noviembre, en SECOP II, con ese criterio,
**consta un contrato de $419,9 millones y ningún pago**. Se publica así, con el
criterio de búsqueda escrito al lado, **o no se publica**.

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
* **«Cuánto se giró» del Fondo Milagro sigue sin respuesta**, y ahora con su
  razón medida: el instrumento no expone esa cifra en SECOP II. La fuente que la
  tendría son los informes mensuales al Congreso. `pendiente`
* **Los nueve contra los dos contratos no se dirimió**, y se reencuadró: el
  Fondo tiene UN convenio publicado como entidad contratante. `pendiente`
* **El texto de ningún decreto se leyó**, por dos causas distintas: el Diario
  Oficial contesta 502 y Presidencia pide CAPTCHA. `pendiente`
* **Los expedientes RE-401 y RE-430 del Comunicado 36 no se miraron**, y son
  control automático sobre decretos de la emergencia. `pendiente`
* **El buscador de expedientes de la Secretaría de la Corte no se usó**, que es
  lo que cerraría del todo el renglón de la ley de mérito. `pendiente`
* **El Fondo Nacional de Gestión del Riesgo no se buscó por su nombre propio**,
  y es la hipótesis principal de dónde está el dinero. `pendiente`
* **Los informes mensuales al Congreso del Fondo Milagro no se buscaron.** Es la
  única fuente identificada que por mandato traería lo girado. `pendiente`
* **Nada se cargó al registro.** `pendiente`
