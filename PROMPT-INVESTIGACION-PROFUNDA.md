# Dossier e instrucciones · Abelardo de la Espriella
### investigación en curso · y la separación del módulo en app propia

**Para una sesión con Opus Max o Fable.** Leé esto completo y después `CLAUDE.md`.

Escrito el **30 de noviembre de 2026** tras correr **seis sondas de
investigación**. Lo que sigue **ya está investigado**: no lo busques otra vez.
Lo que falta está nombrado con su documento y su número — eso es tu trabajo.

**Nada de esto está cargado al registro.** Espera el «cárguelas» de Daniel.

---

## 0 · EL ESTADO DEL INSTRUMENTO, antes de los hechos

### 0.1 · La red se abrió. El estándar sube.

`CLAUDE.md` afirma en tres sitios que «el proxy niega TODOS los dominios» y que
por eso el único canal es la búsqueda, cuyo estándar (v1003) sostiene **que** un
hecho ocurrió y no que se leyó la página. **Para los medios colombianos eso ya
no es cierto.** Medido hoy: `www.eltiempo.com` **200**, `www.lasillavacia.com`
**200**, `www.infobae.com` **301**, `colombiacheck.com` **200**; permitidos
además `elespectador`, `semana`, `portafolio`, `larepublica`, `elcolombiano`.

**Y una precisión medida, que importa para no repetir el error:** lo de arriba se
comprobó con `curl` **desde la sesión principal**, y una página de verificador se
abrió y se leyó entera. La sonda que corrió después reportó `ENOTFOUND` con
`WebFetch` para esos mismos dominios. **Así que el canal abierto está comprobado
por `curl`, no por `WebFetch`, y una sonda que reporte el dominio cerrado no
prueba que lo esté: comprobalo con `curl` antes de aceptar el bloqueo.**

**Las seis sondas corrieron ANTES de que abriera.** Por eso **todo** lo que
sigue está sostenido por resultados de búsqueda: **ninguna sonda abrió una sola
página.** Para un módulo que publica juicio sobre una persona real, ésa es la
diferencia entre «consta» y «consta que se buscó».

> **Tu primera tarea de método: cotejar contra la página las citas de §2 que vas
> a cargar.** Donde el dominio esté abierto, un «según los resultados» ya no
> es aceptable.

**Y corregí `CLAUDE.md`**: una regla que miente sobre su propia limitación es
peor que no tenerla.

**Sigue cerrado** y manda el estándar viejo: `corteconstitucional.gov.co`,
Diario Oficial, `camara.gov.co`, `normograma.com`, `datos.gov.co` (SECOP II),
`presidencia.gov.co`, `dane.gov.co` sin `www`, `ideaspaz.org`,
`cambiocolombia.com`. **Si los necesitás, pedilos** — se piden, no se suponen.

### 0.2 · 39 días sin registro, y dos tareas que no empujan

Sello en **22 de octubre**; hoy **30 de noviembre**. `origin/main` en `565f244`.
Las dos tareas diarias creadas por un agente
—`trig_017ubARKPcw8Vu75z7q5yfS9` y `trig_01QFkxZFLmybKKnjMUQdfgEs`— **no están
empujando**; un agente sí puede editarlas. Las otras cuatro son de la web y
ningún agente las toca.

Diagnosticá eso antes de investigar. **Y no lo arregles subiendo el sello a
mano**: un sello que avanza sin que entre un hecho es la mentira que la v1150
prohíbe.

---

## 1 · EL MÉTODO · por qué cada regla existe

El módulo publica un veredicto sobre una persona con nombre y **lo calcula
solo**. Una de las cuatro cuentas:

> cambios de postura: **1 → «Fiable» · 2 → «Dudosa» · 3+ → «Poco fiable»**, y
> manda el PEOR de los cuatro techos.

**Cada contradicción que cargues mueve en público el juicio sobre una persona.**
De ahí todo lo demás.

**1.1 · Una contradicción necesita DOS declaraciones.** La pregunta que resuelve
cada caso: **¿la primera mitad es algo que ÉL dijo, o algo que su Gobierno
HIZO?** Si es lo segundo, no es cambio de postura: es un acto con contrapunto.
Las dos se publican; solo la primera cuenta.

**1.2 · El motivo de una salida no es un hecho.** Hay la versión de quien se va
y la de quien lo saca. El hecho es la salida con su acto y su fecha; el motivo
va atribuido, y la entrada en `disputado`. **Nunca «lo echaron por decir la
verdad»**: eso es intención, y de intención no hay fuente.

**1.3 · «Renunció» ≠ «insubsistente» ≠ «lo removieron».** La diferencia es
jurídica y la fija el acto. Usá la palabra del acto, no la del titular.

**1.4 · Buscá lo que EXONERA con la misma energía.** No es cortesía: es la
validez del instrumento. Por cada denuncia, la preclusión, el archivo, el
desmentido. **Y el control de sesgo de tu propia pesquisa: si una línea solo
produce hallazgos en una dirección, está mal diseñada.**

**1.5 · Dos cifras que no cuadran piden la MEDIDA, no el arreglo.** La pregunta
no es cuál está mal: es **de qué mide cada una**. Este dossier tiene nueve casos
así y en ninguno se suma ni se elige.

**1.6 · Todo enlace sale de un resultado observado.** Dos sesiones escribieron
enlaces **construidos slugificando el titular** y hubo que retirarlos.

**1.7 · Un módulo que cuenta HECHOS no los CALIFICA jurídicamente.** Es la regla
que gobierna §2.5 y la pagó la v1118 reescribiendo un eje entero.

---

## 2 · EL EXPEDIENTE · lo establecido y el vacío exacto

### 2.1 · El IVA a la canasta familiar

**ESTABLECIDO.** El **29 de octubre de 2026** el Gobierno radicó la **«Ley de
Rescate Económico»** ante la Cámara: **PL 477 de 2026 Cámara**, publicado en
**Gaceta 1717 de 2026** — número **confirmado en cuatro fuentes independientes**
(El Tiempo, INCP, Actualícese, firmas de abogados), ya no de fuente única.
Mensaje de urgencia el **3 de noviembre**; ponentes el **13 o 15 de noviembre**;
primer debate en Comisiones Económicas Conjuntas el **18 de noviembre**. Al 30
de noviembre **no es ley**.

Radicaron el **ministro Miguel Gómez Martínez** y el **vicepresidente José
Manuel Restrepo**, en la Secretaría General de la Cámara. **Restrepo habló «en
representación del presidente»** — es decir, **él no defendió el proyecto en
primera persona ese día**.

El **15 de noviembre**, en la alocución de los 100 días: *«Mi Gobierno no
impondrá IVA a los productos de la canasta familiar»*; y la pieza que importa:
*«Desde el primer momento le indiqué al equipo económico que no se tocara el IVA
de la canasta básica»*, y que *«los técnicos de Hacienda lo consideraron
inviable»*. **No negó el hecho: trasladó la autoría a su equipo técnico.** El 17
el ministro confirmó el retiro; el 18 salieron la prepagada y la comida de
mascotas.

**DOS HALLAZGOS QUE PUEDEN DESARMAR EL CASO, y por eso van primero.**

1. **Portafolio sostiene que el anuncio NO era una nueva exención**, «pues su
   protección tributaria ya estaba contemplada en la propuesta original». Si es
   cierto, el proyecto **nunca gravó la canasta básica** —arroz, papa, yuca,
   hortalizas de vaina, panela, pan y arepa de maíz seguían exentos— y lo
   retirado fue el salto del 5 % al 19 % en un **subconjunto**: café, azúcar,
   aceites, pastas, chocolate. **El «reversazo» sería parcial.** Dirimilo contra
   el articulado del PL 477 **antes de publicar una palabra**: cambia el tamaño
   del hecho, y publicar «iba a gravar la canasta familiar» sería afirmar más de
   lo que la fuente afirma.
2. **Los dos titulares de El Tiempo NO se contradicen: miden objetos distintos.**
   El titular «no se gravarán los productos de la canasta familiar» mide **el
   anuncio del 15 de noviembre**; el cuerpo de la misma nota, que lista los
   exentos y el salto del 5 % al 19 %, mide **el texto radicado el 29 de
   octubre**. Uno es una promesa de noviembre, el otro una norma de octubre.
   Leerlos como contradicción es confundir la declaración con la norma — el
   error de categoría de la v1085 y la v1093.

**EL «ANTES» PERSONAL: NO EXISTE en lo hallado.** Dos sondas lo buscaron con
nueve consultas cada una. **No hay ninguna declaración personal suya, anterior
al 15 de noviembre, sobre no gravar la comida o la canasta familiar** — ni en
campaña, ni entre el 7 de agosto y el 29 de octubre, ni al radicarse.

**La única candidata real, con procedencia EN DISPUTA:** un video en el que
propone bajar el IVA **al 8 %**.

| Quién | Qué sostiene |
|---|---|
| **La Silla Vacía · Detector de Mentiras** (calificó **«Engañoso»**) | el video de 54 s **no es de la campaña de 2026**: el original es una entrevista a Semana de **junio de 2021**, cuando era abogado. Y añade que **su programa de gobierno no menciona un IVA del 8 %** |
| **La Veintitrés** | el video que difundió la senadora **Jennifer Pedraza** lo **publicó él mismo en su cuenta de X el 12 de abril de 2026**, en plena campaña |

**No elijas.** La hipótesis que las reconcilia —y es hipótesis— es que sean **dos
clips distintos**. **La pieza que lo zanja: el video de X del 12 de abril de
2026.** Si es suyo y dice «al 8 %», hay dos declaraciones personales del mismo
objeto (el IVA) y **el caso se sostiene sin el texto legislativo**.

**Lo que SÍ hay, y es de otro objeto:** promesas generales de impuestos —«bajar
impuestos, nunca subirlos» (lema de campaña, recordado por Infobae el 30 de
octubre con video); «yo quiero una reforma tributaria para bajar los impuestos,
que es distinto» (entrevista, mayo de 2026, fecha aproximada); «los colombianos
no pagarán los platos rotos» (empalme, finales de julio); y del ministro Gómez,
«primero austeridad, no nuevos impuestos»—. **Usarlas como el «antes» de la
canasta sería estirar una promesa general para que cubra un hecho específico**:
el borde dibujado a conveniencia. Sirven para la contradicción de «bajar
impuestos» que el registro ya tiene en `tension`.

**VACÍOS, en orden de rendimiento:**
1. **El video de X del 12 de abril de 2026.** Es la pieza que decide el caso.
2. **El articulado del PL 477** (Gaceta 1717), para dirimir el punto de Portafolio.
3. **El programa de gobierno de campaña:** ¿prometió algo sobre alimentos? Solo
   el Detector dice haberlo revisado.
4. **Declaraciones de Restrepo y Gómez defendiendo la medida antes del 15 de
   noviembre.** Hoy solo constan por **la opinión de un tercero** en El
   Colombiano, que es juicio y no hecho — y cuya premisa temporal («17 días
   después de anunciarlo») tampoco está verificada.
5. **$23 bn vs $45 bn** del recorte; **105 / 106 artículos**; un **«Senado 328 de
   2026»** que solo una fuente trae. Ninguno resuelto.
6. **Ningún verificador chequeó el cambio de postura.** El único Detector sobre
   el tema es el del video del 8 %.

**RECOMENDACIÓN DE CARGA.** No cargar como cambio de postura **contado**. Sí
cargar, sin alimentar la cuenta: la **declaración del 15 de noviembre** como
hecho documentado con sus citas y el traslado de autoría; la **radicación del 29
de octubre (PL 477)** como acto de gobierno; y el caso en estado **`tension`**
con su vacío declarado en los cuatro campos —qué falta (el video del 12 de
abril), quién lo tiene (la cuenta de X), por qué limita (sin él el «antes» es un
texto que él no defendió en público), y cuándo puede existir (es material ya
publicado: **investigación, no trámite**).

### 2.2 · El DANE · la salida de Ricardo Valencia

**ESTABLECIDO.** Economista javeriano, subdirector general del DANE 2018–2022
bajo Oviedo. Nombrado por **Decreto 1260 del 19 de agosto de 2026** en reemplazo
de Piedad Urdinola. En su **primera** rueda de prensa, el **31 de agosto**,
presentando la GEIH de julio (desocupación **8,1 %** frente a 8,8 % un año
antes), preguntado por manipulación: *«no hemos encontrado ninguna anomalía en el
cálculo de los indicadores de mercado laboral»* — y precisó después que dijo
**«hasta la fecha»**. **Declarado insubsistente el 14 de septiembre**, a los
**26 días**. Reemplazo: **Juan Manuel Alvarado Nivia**.

**CORRECCIÓN QUE HAY QUE CONSERVAR:** no dijo que las cifras del gobierno pasado
«estaban bien» en general. Dijo que no había hallado anomalía **en el cálculo de
los indicadores de julio**. La versión amplia es más fuerte y es falsa.

**LAS DOS VERSIONES DEL MOTIVO, y van las dos.** Presidencia: que afirmó eso
*«sin que previamente se hubieran adelantado auditorías profundas»* y que
**incumplió la Directiva Presidencial 001** (coordinación de comunicaciones) al
dar esa rueda de prensa; dijo que respetaría la independencia técnica y ordenó
revisar las cifras. Él: *«No tuve ninguna comunicación del presidente»*, supo el
motivo por el comunicado, y sus dudas internas eran sobre la **actualización del
marco muestral**, no sobre manipulación: *«La independencia del DANE es una
obligación y una atribución establecida por la ley»*.

**Contexto:** el 10 de septiembre Oviedo reaccionó al anuncio de que el DANE no
daría más ruedas de prensa: *«Están violando la ley»* (**Ley 2335**). La rueda de
inflación de agosto se canceló a última hora. El sindicato, exdirectores y
académicos cuestionaron la medida.

**VACÍOS:** los **números de los decretos** de insubsistencia y de designación de
Alvarado (un medio dijo que al cierre no se conocían); la **fecha exacta** —14,
15 o 16 de septiembre según la fuente, y **solo el acto administrativo lo
zanja**—; el **texto completo del comunicado de Presidencia**; y **el texto de
la Directiva Presidencial 001**, que es la prueba del motivo invocado y **nadie
la ha leído**.

### 2.3 · El DANE · la cifra del mínimo (vivo, de esta semana)

**ESTABLECIDO.** El **26–27 de noviembre**, en la mesa de concertación del mínimo
2027, el DANE presentó: los ocupados que declaran ganar **exactamente** un
mínimo pasaron de **2.342.000** (ene–sep 2025) a **1.133.000** (ene–sep 2026),
**−51,6 %**; del 17,8 % al 8,5 % en participación. Los que ganan **por debajo**
subieron de 11,4 a **12.681.000**. El mínimo 2026 subió 23,7 %, a **$1.750.905**.

**La lectura política** (27–28 de noviembre): *«1.2 millones de personas dejaron
de ganar el salario mínimo»*, hoy «rebuscándose» en las calles, *«¡Se les
advirtió!»*. **Sin autoría fijada:** el extracto nombra a **Daniel Briceño** y
**Alfredo Deluque** sin asignar la frase. A Briceño sí consta un trino del 27 de
noviembre con el 2,3 → 1,1 millones y *«Petro empujó a millones a la pobreza»*.
La **CUT** también puso en duda las cifras, en la dirección opuesta.

**EL DESMENTIDO lo hizo Juan Daniel Oviedo**, exdirector, **no el DANE**, el
28–29 de noviembre, en X: *«¿Cayó a la mitad el número de personas que ganan un
salario mínimo? Las cifras del propio @DANE_Colombia dicen que NO. No es un error
de la entidad: es un límite de medición que se puede corregir antes de negociar
el mínimo de 2027.»* Dos argumentos: el registro formal **RELAB** dice lo
contrario (**23,4 % → 24,6 %** entre julio 2025 y julio 2026), y el **redondeo**
—quien declara **$1.750.000** queda **$905 por debajo** del mínimo legal y cae en
«menos de un mínimo»—. Anif e **INSILAB** coincidieron en la subestimación.
Oviedo pidió al DANE publicar valores exactos, rangos con banda de tolerancia y
cruces con cotizaciones **antes del 10 de diciembre**, y aclaró que esto **no**
demuestra que el alza del 23 % fuera inocua.

**Y EL DATO QUE TUMBA LA PREMISA DE «DEJÓ DESEMPLEADOS»:** el desempleo **bajó**
de 9,3 % a 8,8 % (ene–sep 2026); julio 8,1 % vs 8,8 %; mayo 8,0 % vs 9 %. Con el
matiz que repiten los analistas: parte de la caída viene de cuenta propia e
informalidad.

**Y la dirección contraria, para no publicar media verdad:** el exministro
**Antonio Sanguino** denunció el 29 de noviembre una supuesta manipulación —*«Son
199.677 más, no menos»*, sosteniendo que **2.123.349** sí declararon el mínimo—.
**Es una denuncia, no una verificación.**

**VACÍOS:** el **documento que el DANE entregó a la mesa**, que es la **fuente
primaria** y nadie ha visto; si **el DANE respondió** a Oviedo o a Sanguino —no
se halló, y si no respondió se escribe «no se halló» con qué se buscó, **nunca
«el DANE no respondió»**—; la **autoría de la frase** (`infobae.com` está
abierto: abrí la nota); la cifra de la **CUT** (14,8 % → 8,5 %) sin verificar.
**Dos fechas agendadas: 10 de diciembre** (lo que Oviedo pidió) y **30 de
diciembre** (plazo del decreto si no hay acuerdo).

### 2.4 · La ley de mérito · PL 056/2024 Cámara – 345/2024 Senado

**ESTABLECIDO, y es hecho nuevo que el registro no tiene.** El **21 de agosto**
el Presidente objetó el proyecto por inconstitucionalidad e inconveniencia —**siete
objeciones**, la primera ley que se niega a sancionar—. El informe de la comisión
accidental propuso acoger **una sola**, la de correspondencia entre título y
contenido, y rechazar las demás. **El Congreso insistió, y de forma coincidente:
Senado 78 a favor y 4 en contra el 22 de septiembre; Cámara 130 votos el 23.** El
expediente está en la **Corte Constitucional desde el 23 de septiembre**: **más
de dos meses sin decisión hallada.** Ni archivado ni hundido.

Argumentos del Gobierno, con sus palabras: «innecesario» porque el **Decreto Ley
770 de 2005** ya fija estándares; «invade competencias propias del Ejecutivo»;
los trámites extra —estudio de Función Pública y **concepto previo de la Sala de
Consulta del Consejo de Estado**— lo harían «más lento y burocrático»; y, según
el Secretario Jurídico **Andrés Barreto**, «cierra el paso a jóvenes
profesionales». Presidencia afirmó no estar contra el mérito.

**LAS DOS SEÑALES DEL 21 DE NOVIEMBRE: NO SE HALLARON.** Ni la vía alternativa
ni el fallo. **El renglón de la `LISTA-QUE-SIGUE` se queda abierto**, y la razón
se escribe así: «no hallado por búsqueda, con estas nueve consultas, en esta
fecha» — **nunca «el Gobierno no la presentó»**. Las tres fuentes primarias
están bloqueadas.

**Y lo que apareció en su lugar apunta al revés del blindaje:**
- **Decreto 1384 del 9 de septiembre de 2026**, descrito de **dos maneras que no
  coinciden**: unas fuentes dicen que **aplaza los concursos de mérito** de la
  CNSC hasta el 31 de diciembre, facultando a suspenderlos por acto motivado;
  otra, que **habilita plantas temporales** en la Rama Ejecutiva hasta esa fecha
  con solo concepto de Función Pública. **No son lo mismo. Abrí el texto.** El
  motivo reportado del aplazamiento es el sismo.
- Un **borrador de decreto de Función Pública** —primicia de Cambio— que
  eliminaría el concurso público para las ternas de directores regionales del
  **SENA, el ICBF y el Invías**, dejándolas en el representante legal, y
  permitiría terminar concursos en curso. **Sin número ni fecha.** Averiguá si se
  expidió.

**VACÍOS:** el **expediente** en la Corte (`OP-xxxx`), ponente y fecha de
reparto; los **comunicados 34 y 35 de Sala Plena** (sesiones del 9, 11 y 12 de
noviembre, nueve decisiones con texto pendiente, **ninguna identificada con este
proyecto** — confirmalo); la **Gaceta 1308 de 2026** con el informe de
objeciones; **el texto del Decreto Ley 770 de 2005**, que es el eje del argumento
del Gobierno y **nadie lo ha leído** aunque es comprobable; y la discrepancia
**«derrota» vs «acuerdo»** —LaFM titula «Gobierno pierde pulso en el Senado»; El
Tiempo e Infobae lo presentan como votación «tras acuerdo», citando al ministro
**Rodrigo Lara**—. **Las dos describen la misma votación: decí qué sostiene cada
una.**

### 2.5 · Menores muertos en operaciones militares

**LEÉ ESTO ANTES DE LOS HECHOS.** El usuario usó «falsos positivos». **En el
módulo no se escribe.**

> Un módulo que cuenta HECHOS no los CALIFICA jurídicamente.

Es una calificación penal. El eje D estaba escrito contra el **artículo 135 del
Código Penal** —homicidio en persona protegida, crimen de guerra— y hubo que
reescribirlo (v1118). **Medicina Legal confirma muertes, sexo y edades; no
confirma que alguien sea «persona protegida»**, que es categoría del DIH que
depende de si participaba en hostilidades y la determina un juez.

**Lo que se cuenta:** *menores muertos en operaciones militares, confirmados
forensemente*, con **la respuesta del Gobierno y el estado procesal al lado del
número**. Hay una guarda que vigila seis etiquetas penales: si salta, **arreglá
el texto, no la guarda**.

**ESTABLECIDO · la cifra y su desglose que no cuadra.** Medicina Legal, por su
director **Ariel Cortés**, el **28 de octubre de 2026**: **8 menores muertos en
operaciones militares desde el 7 de agosto** — 5 hombres, 3 mujeres, todos de 17
años o menos. El corte **excluye** el bombardeo ordenado ese mismo día en Chocó.
Balance anual: **~17 en todo 2026**, de los cuales **~9 del tramo final de
Petro**.

**Los casos individualizados suman SIETE, no ocho. El octavo no está
identificado por ninguna fuente** —ni fecha, ni lugar, ni operación—. La Silla
Vacía, el 21 de noviembre, solo desglosa **seis**. **Es un hallazgo, no un
descuido: el total agregado es público y la lista que lo compone, no.**

| # | Fecha | Operación / lugar | Menores | Quién confirmó |
|---|---|---|---|---|
| 1 | 10–11 ago | **Beta** · Tibú y San Calixto (N. de Santander), contra el ELN · primer bombardeo | **1, de 16 años** · se supo **más de 20 días después** | entra en el conteo de Medicina Legal; sin confirmación nominal con enlace propio |
| 2 | 27 ago | **Amón** · El Retorno (Guaviare), estructura de 'Calarcá' | **3 — dos de 15 y uno de 16** | Medicina Legal identificó 9 de 10 cuerpos; MinDefensa **Jorge Eduardo Mora** confirmó las edades |
| 3 | 30 o 31 ago | **Azarías** · Miraflores (Guaviare), Frente Carolina Ramírez | **2** | **Medicina Legal confirmó el 4 de septiembre que dos de los MUERTOS eran menores**, contra el parte inicial del Gobierno que los reportó «recuperados» |
| 4 | 10 oct | Tibú (Catatumbo), Frente 33 · cuarto bombardeo | **1 — mujer, 16 años** | Medicina Legal confirmó identidad, sexo y edad; Mora lo confirmó el 13 de octubre |

**Discrepancias sin resolver:** el balance del 10 de agosto —**Ejército: 2
guerrilleros; El Tiempo: 8 muertos**—; la edad de ese menor, que El Tiempo pone
como «16» y «18» **en el mismo texto**; la fecha de Azarías; su total (23 muertos
/ 24 cuerpos); y un despacho de EFE que llama a la víctima del 10 de octubre «la
**cuarta** menor muerta», cifra que no concuerda con el conteo corrido de siete.

**Operaciones del periodo SIN menores reportados**, y «no se reportaron» no es
«Medicina Legal cerró la identificación»: **Chocó** (28 o 31 de octubre, 7
muertos, expresamente excluido del corte de 8), **Noah** (9 de noviembre, Tibú, 4
muertos — con drones MQ-9 Reaper de EE. UU. según fuentes citadas por El Tiempo e
Infobae, no en el parte militar público) y **Ninfa** (21 de noviembre, Mapiripán,
5 muertos).

**LA RESPUESTA DEL GOBIERNO.** MinDefensa **Mora**, 31 de agosto: los menores «se
encontraban en **función continua de combate**»; la operación cumplió «todos los
estándares legales»; «la responsabilidad recae en las estructuras armadas que
los reclutan»; «**los instrumentalizaron**»; anunció **denuncias ante la
Fiscalía**. Misma fórmula el 13 de octubre para la adolescente de Tibú.
**Presidente**, 31 de agosto en X: «**Todo mi respaldo a las operaciones
militares**». El 2 de septiembre: Azarías fue «el más contundente de los últimos
12 años». El 28 de octubre, el mismo día del corte, anunció «un bombardeo muy
importante y estratégico». Posición institucional: un estándar más estricto
haría «materialmente imposible» el bombardeo aéreo, y el Gobierno **impugnó** el
fallo que los condicionaba.

**No se halló** ninguna declaración que reconozca error operacional, ordene
revisar la inteligencia previa, o mencione reparación a las familias. **Es una
ausencia en los resultados, no una afirmación sobre su conducta.**

**EL ESTADO PROCESAL, y es lo que más se malinterpreta: al 30 de noviembre no
hay imputación ni fallo en ninguno de estos casos.**
- **Procuraduría: cinco indagaciones.** Su delegado **Néstor Osuna**: buscan
  establecer si antes de los operativos «existía conocimiento o era posible
  conocer la presencia de niños, niñas o adolescentes». **Ambigüedad sin
  resolver:** una lectura las ubica en los bombardeos de agosto de 2026; el
  titular de El Tiempo las asocia a «bombardeos que dejaron **15** menores», que
  es cifra del periodo Petro. Pueden ser dos conjuntos.
- **Fiscalía:** el MinDefensa anunció que presentaría denuncias. **Sin radicado,
  sin noticia criminal publicada, sin imputación.**
- **Justicia Penal Militar:** la única indagación documentada corresponde al
  bombardeo de **noviembre de 2025** — gobierno anterior.
- **JEP: nada.**
- **Las tutelas, en orden:** el **Juzgado 34 de Familia de Bogotá** (jueza
  Viviana Arciniegas) ordenó abstenerse de operaciones aéreas donde hubiera
  información verificable de presencia de menores, aclarando que **no era
  prohibición general**, y fijó **cinco condiciones**; el **Juzgado Tercero Penal
  de San José del Guaviare** dictó medida análoga para ese departamento; un fallo
  de **Cúcuta del 29 de septiembre** ordenó reforzar la precaución; el **Juzgado
  Octavo Administrativo de Cúcuta** admitió el **14 de octubre un incidente de
  desacato** contra el presidente, el ministro Mora y el comandante **Erik
  Rodríguez Aparicio**, negando suspender operaciones mientras decide — **sin
  decisión al 30 de noviembre**; y el **23 de octubre la Sala de Familia del
  Tribunal Superior de Bogotá declaró IMPROCEDENTE la tutela y revocó** la
  decisión del Juzgado 34. **El fundamento fueron requisitos de procedencia
  —entre ellos que no se delimitó el grupo de menores—, NO una conclusión de que
  los bombardeos fueran legales.** Esa distinción la hacen explícita las fuentes
  y hay que conservarla.
- **Control político:** **moción de censura al ministro Mora negada el 23 de
  septiembre, 65 votos contra 17.** Y el **19 de noviembre** el congresista
  **Alejandro Toro** presentó en Ginebra una denuncia ante el Consejo de DD. HH.
  de la ONU respaldada por más de 50 legisladores — **presentación política de
  parte, no actuación abierta por la ONU**.

**ORGANISMOS INDEPENDIENTES.** La **Defensoría** es la que más ha hablado: la
defensora **Iris Marín** dio **73 menores muertos en operativos militares entre
el 7 de agosto de 2022 y el 23 de junio de 2026** (31 en 2025) — **ese conteo
termina antes de este gobierno**. Sus frases: «son víctimas», «no podemos
resignarnos», «nos estamos acostumbrando a que mueran menores de edad» (13 de
octubre); pidió **evaluar si los bombardeos son la mejor opción** y sostuvo que
el Estado, sabiendo la alta probabilidad de menores reclutados, **tiene el deber
de extremar la precaución**. Reclutamiento: 1.173 menores entre 2024 y julio de
2026, **97 en lo corrido de 2026**, con **subregistro** advertido. **Save the
Children** pidió reforzar la prevención. **HRW**: su Informe Mundial 2026
consigna 15 niños, pero **cubre 2025** — gobierno anterior; **nada sobre este
periodo**. **OACNUDH, COALICO y Comisión de la Verdad: nada hallado sobre este
gobierno.**

**QUIÉN USÓ LA EXPRESIÓN, con nombre y fecha** — registro de dichos, no de
conclusiones: **Juan Manuel Santos** (~27 de noviembre) cuestionó cómo el
Gobierno exhibe los resultados de la ofensiva; Infobae titula que «**habría
insinuado**» que promueve «falsos positivos», **y Santos aclaró que era una
advertencia basada en la experiencia colombiana, no una acusación de que
actualmente se estén produciendo**. **Mora** respondió «inaceptable y
profundamente irresponsable». El **Centro Democrático** replicó contra Santos
recordando que fue ministro de Defensa «durante los 'falsos positivos'». La
**Revista RAYA** afirma, según testimonios propios, una ejecución extrajudicial
en una operación contra las ACSN — **no es caso de menores y no está confirmado
por ninguna autoridad**. El **ELN** usó la etiqueta tras un bombardeo en
Venezuela — tampoco es caso de menores. **Volcánicas** titula «asesinados»: es
la calificación del medio. **Ningún congresista aplicó la expresión a estos casos
concretos.**

**VACÍOS:** la identidad del **octavo caso**; el balance del 10 de agosto; a qué
periodo corresponden las cinco indagaciones; si la **Fiscalía** abrió noticia
criminal; el estado del **desacato** después del 3 de noviembre; el **fallo de
fondo** de la tutela de Guaviare; el **balance forense** de Chocó, Noah y Ninfa;
y **un corte de Medicina Legal posterior al 28 de octubre, que no existe
publicado**.

### 2.6 · La brecha anunciado / ejecutado · casos nuevos

**El Fondo Milagro es el caso más nítido, y lo importante es no sumar:** tres
cifras miden tres cosas.

| Cifra | Qué mide |
|---|---|
| **$624.656 millones** | **aprobado** por el Consejo Directivo, del PGN, con origen en el préstamo del Banco Mundial |
| **$7.440 millones** | **procesos contractuales** reportados por el gerente al Congreso — **1,2 % de lo aprobado** ($4.624 M demoliciones en Pereira, $2.815 M en Cali) |
| **sin cifra pública** | **girado** a los territorios. El Observatorio Fiscal de la Javeriana dijo que con la información pública al **5 de noviembre** no halló registro que permita establecerlo |

El Fondo lo crea el **Decreto 1379**, de los once (**1379–1389**) firmados el **9
de septiembre**. Denominador: el Registro Único de Damnificados tiene **363.791
familias / 776.119 personas**. **Segunda contradicción sin resolver:** **nueve**
contratos adjudicados a ocho compañías al 11 de noviembre (Infobae) frente a
**dos** firmados según lo que Fiducoldex entregó ese mismo día al senador
Alejandro Ocampo. Hechos adyacentes con su estado: cambio de gerencia (salida de
Jaime Andrés Uribe, llegada de Luis Felipe Henao); el presidente **ordenó
reversar** una nómina de $765 millones el 13 de noviembre; el vicepresidente del
Senado **presentó denuncias** ante Fiscalía, Procuraduría, Contraloría y SIC el
23 de noviembre — **ninguna autoridad se ha pronunciado: es un señalamiento**.

**El Estatuto Antiterrorista: las fuentes se contradicen de frente sobre si está
radicado.** El Espectador, 17 de octubre: «no ha llegado al Congreso». El
Meridiano: los ministros **Rodrigo Lara** e **Iván Cancino** lo radicaron ante la
Cámara, **nota sin fecha**. Otra fuente lo ubica en el Consejo Superior de
Política Criminal el 8 de octubre. El balance de 100 días lo lista **pendiente**.
**No hay número de proyecto en ninguna fuente.** Y **la lista de terroristas no
existe como acto firmado**: la Sala Penal de la Corte Suprema pidió ajustar el
proyecto antes de que llegue al Congreso, señalando que la lista oficial y una
nueva extinción de bienes chocarían con la Constitución. **Lo dirime la
Secretaría General de Cámara o Senado, hoy inalcanzable: es la contradicción más
gruesa del expediente.**

**El plan de choque de 90 días: dos mediciones que no coinciden.** Prometió
(abril de 2026) «la captura o se les pueda dar de baja a **diez cabecillas**», y
las fuentes le atribuyen además **330.000 hectáreas** asperjadas y **reducir a la
mitad** los homicidios. La Silla Vacía cuenta **1 de 10** —declarando su
criterio: solo los que él nombró explícitamente, porque «alto valor» es
subjetivo—; otra lectura cuenta **4 de 10**. **Miden universos distintos; no se
promedian.** La FIP concluye que no cumplió sus metas principales y que la Fuerza
Pública tiene disponible «apenas el 46 % de sus capacidades». **Y él negó después
haber prometido recuperar la seguridad en 90 días** — queda registrado como su
posición. Balance oficial en contraste: 47.873 capturas, siete bombardeos
estratégicos, 212 toneladas de droga.

**El glifosato, caso de forma particular y vale registrarlo así: no es "no
firmó", es "firmó un acto que por su propio texto no produce el efecto
anunciado".** **Resolución 0006 de 2026 del Consejo Nacional de
Estupefacientes**, del **18 de agosto**, publicada en el Diario Oficial, dejó sin
efecto la Resolución 6 de 2015 que suspendía la aspersión. **El propio acto dice
que la derogatoria «no implica la reanudación automática»**: faltan plan de
manejo ambiental de la ANLA en cumplimiento de la **Sentencia T-413 de 2021** y
consulta previa étnica. **Ninguna fuente confirma que la aspersión haya
comenzado ni las 330.000 hectáreas.**

**Liquidación de EPS: anuncio sin acto hallado.** El 4 de septiembre, en la
Cumbre de Gobernadores en **Mompox**, dijo que las EPS intervenidas no viables
«deberán ser liquidadas». **No se halló resolución de la Supersalud** para
ninguna de las siete en intervención (Asmet Salud, Capresoca, Coosalud, Emssanar,
Famisanar, Nueva EPS, SOS); el único listado verificable **tiene corte al 31 de
julio**, anterior al anuncio, así que **no prueba nada posterior**. Queda
`sin-acto`. Sí se ejecutó un acto distinto: el **20 de septiembre** se suspendió
preventivamente el giro de **$38.724 millones** ante la Adres y se excluyeron 26
prestadores.

**«El Milagro de las Regiones»: 187 proyectos anunciados, cero contratos
adjudicados publicados.** El **16 de septiembre**: 187 proyectos por **$515.000
millones**. El **17**, en Riohacha: **$22.000 millones** para el drenaje pluvial
—y, **cifra aparte que no se suma**, otros $22.000 millones «fondeados,
contratados y disponibles» para 180 viviendas en Fonseca—. El único avance
posterior hallado es el balance de MinVivienda del 16 de noviembre: cuatro obras
subieron del 88,3 % al 94,5 % **y no nombra el drenaje**.

**Los «90 decretos del primer día», con precisión numérica:** firmó el **7 de
agosto** los decretos **1133 a 1138**; el **1136** oficializó el gabinete y dejó
en firme los 18 ministros; el **1134** nombró a Andrés Barreto. **El objeto de
los decretos 1135, 1137 y 1138 no está detallado en ninguna fuente** — no lo
inventes. Y **hubo una segunda tanda los días siguientes**, lo que importa para
no leer «6» como cifra final del arranque.

**Lo que SÍ se ejecutó, que también va:** la **embajada en Jerusalén**,
inaugurada el **14 de octubre** en la calle Rabí Akiva (embajadora Tania
Gilinski; Colombia salió del Grupo de La Haya) — con la foto intermedia de la
brecha: antes de octubre la Cancillería reconocía que no había podido hacer el
traslado. La **emergencia económica**: Decreto Legislativo **1261** del 19 de
agosto (**15 departamentos** en la mayoría de las notas, **16** en un titular de
Infobae), modificado por el **1348** del 31 de agosto, y **avalada con límites
por la Corte Constitucional en la Sentencia C-366 del 11 de noviembre**: solo
municipios con daño registrado según el informe 54 de la UNGRD, nada de gasto
ajeno al desastre ni de financiar el déficit, nada estructural ni para el sistema
penitenciario, y 20 días hábiles para recalcular el costo. **Ojo: una nota de El
Tiempo atribuye esa decisión a la «Corte Suprema», y es un error de ese medio.**
La **reversión del alza de la gasolina** de $46 por galón (1–2 de octubre), con
congelamiento desde el 1 de noviembre y costo fiscal de $15.500 millones por el
Fepc — **sin decreto ni resolución numerada hallada: fue una orden presidencial**.
Y la adición de **$3,86 billones** al presupuesto de 2026, aprobada el 25 de
noviembre.

**Dos balances que miden cosas distintas, y eso va escrito al lado:** el oficial,
«100 días, más de 100 milagros», 52 páginas, **251 logros** reportados por
entidades — es un recuento de **actuaciones**; y el de **CAMBIO**, sobre **61
promesas** de campaña: **26 con algo que mostrar, 24 en anuncios o sin avances**
— recuento de **promesas**. No son contradictorios: cuentan universos distintos.
Aprobación **48,7 %** (AtlasIntel para Bloomberg), tres puntos menos que en
agosto.

**NO CONFIRMADO, no escribir como hecho:** la radicación del Estatuto
Antiterrorista; la promesa de reducir **$4 billones** de deudas de EPS (única
mención: un actor político interesado); un recorte del 40 % al presupuesto de
Deporte (un medio citando **un tuit**); una orden de un juez de Bogotá para
detallar el destino de los recursos del terremoto, más un incidente de desacato
(solo en resúmenes de dos medios de opinión, **sin enlace ni juzgado**); el pago
efectivo del subsidio del 40 % del smmlv; el desembolso de los **segundos** US$200
millones del Banco Mundial; la ejecución de los $22.000 millones del drenaje y de
los 187 proyectos; y el objeto de los decretos 1135, 1137 y 1138.

---

## 3 · CUATRO HILOS QUE NADIE HA CERRADO

Hasta acá son casos. Esto son **patrones**, y un patrón se afirma **contando**.
Cada uno con su hipótesis y **qué lo falsificaría** — si solo encontrás evidencia
a favor, la pesquisa está mal hecha.

**3.1 · La independencia de las instituciones técnicas.** Las piezas están
sueltas y nadie las ha puesto juntas: el DANE deja de dar ruedas de prensa y
Oviedo dice «están violando la ley» (**Ley 2335** — leela y comprobalo); su
director sale a los 26 días; los concursos de la CNSC se aplazan por el Decreto
1384; un borrador quitaría el concurso para SENA, ICBF e Invías; y el Gobierno
objeta la ley que blindaba los requisitos directivos. **Qué lo falsificaría:**
que el aplazamiento tenga causa externa documentada —el sismo se menciona—; que
la Ley 2335 no obligue a dar ruedas de prensa; que el borrador nunca se
expidiera; que haya nombramientos por concurso en el mismo periodo.

**3.2 · El patrón de los reversazos.** El Colombiano tiene pieza sobre «los
reversazos»; Cambio, sobre «renuncias, retiros y polémicas» de los 100 días.
**Los dos dominios están abiertos.** Contá: cuántos anuncios se retiraron, en qué
plazo medio, y cuántas veces la autoría se trasladó.

> **LA TRAMPA DE CONTEO, y es la más importante de este dossier.** El conteo de
> «reversazos» de la prensa y el de «cambios de postura» del registro **son dos
> medidas distintas**. La prensa cuenta giros; el registro cuenta
> contradicciones con **dos declaraciones documentadas**. Si la prensa dice doce
> y el registro puede probar tres, **el registro dice tres** — y eso no es
> timidez: es que ese número mueve un juicio público. Publicar el doce de la
> prensa sería la clase A: una cifra que sale mecánicamente bien y no significa
> lo que parece.

**3.3 · La atribución a subalternos.** Caso cero documentado: el IVA atribuido a
«los técnicos de Hacienda». Y el patrón adyacente: el día de la radicación habló
**Restrepo en su nombre**, no él. Buscá si se repite — y si se repite, **qué
dijeron los subalternos nombrados**: ellos también son personas, y atribuirles
una decisión que no tomaron es tan injusto como lo contrario. **Qué lo
falsificaría:** casos en que asumió la autoría de una medida impopular.

**3.4 · El rastro del dinero.** Fondo Milagro ($624.656 M aprobados / $7.440 M
contratados / girado desconocido); los **$100.000 millones** de la UNGRD para
subsidios de arriendo —**asignados**, y nadie ha contado los **girados**—; el
Banco Mundial (200 desembolsados + 200 aprobados = **400**, frente a **450** de
cupo del que habló Hacienda: **una ejecución y un anuncio de cupo, no el mismo
número**); los 187 proyectos. **Dónde:** SECOP II en `datos.gov.co` (**cerrado:
pedilo**), informes de la UNGRD, Diario Oficial. **Qué lo falsificaría:** que lo
girado coincida con lo anunciado. Buscalo con la misma energía.

---

## 4 · LOS 39 DÍAS · 22 de octubre a 30 de noviembre

**Ya barridos.** Una sexta sonda cubrió la ventana entera. Lo que sigue **no hay
que volver a buscarlo**; hay que cotejarlo contra la página y cargarlo. **Su
cobertura no es uniforme**: del 22 al 31 de octubre y del 5 al 12 de noviembre es
escasa, del 15 al 30 de noviembre densa. **Eso no dice que no pasara nada en los
huecos: dice que no se halló.**

### 4.1 · El acto más grande de la ventana: el presupuesto por decreto

El **22 de octubre** el Ejecutivo expidió **por decreto con fuerza de ley** el
**PGN 2027: Decreto 1599 de 2026**, por **$634,9 billones**. Causa: el Congreso no
lo aprobó antes de la medianoche del **20 de octubre** — Senado y Cámara aprobaron
textos distintos sobre coberturas de precios del petróleo y del dólar y no se
conciliaron. Fundamento invocado: **art. 348 de la Constitución y art. 59 del
Estatuto Orgánico del Presupuesto**. Composición: $392,5 bn funcionamiento ·
$155 bn deuda · $86,9 bn inversión, con **el 44 % (≈$281 bn) financiado con
deuda** y un recorte de austeridad de $17,4 bn. **Cuatro fuentes independientes.**
El representante **David Racero** anunció demanda y lo llamó «ilegal»; **ninguna
demanda admitida** contra el 1599 se halló.

**Y una contradicción que hay que dirimir antes de cargar:** Reporteros Asociados
publicó «De La Espriella celebra aprobación de presupuesto histórico», que choca
de frente con la versión del hundimiento por vicio de trámite. **Las dos no pueden
ser ciertas. `eltiempo.com` y `portafolio.co` están abiertos.**

### 4.2 · Los otros decretos, y los ~190 que nadie identificó

- **1610 · 27 de octubre:** delega en ministros funciones presidenciales sobre
  nombramientos, ascensos militares y prórrogas de intervenciones en salud.
- **1630 · 30 de octubre:** **Alejandro Ordóñez Maldonado** a MinInterior,
  posesionado el **4 de noviembre**, en reemplazo de **Rodrigo Lara Restrepo**,
  cuya salida (21 de octubre) coincidió con el hundimiento del PGN. **La fecha del
  1630 la da una sola fuente.**
- **1790 · 19 de noviembre:** **Martín Eduardo Botero Cardona** a Países Bajos
  —abogado públicamente opositor a la CPI, y desde La Haya se gestiona la relación
  con la CPI, la CIJ y la Corte Permanente de Arbitraje—, **Miguel Uribe Londoño**
  a Reino Unido y **Alberto Rafael Cepeda Sarabia** a Italia. **Ningún medio
  confirmó un retiro de Colombia de la CPI: eso es especulación de prensa, no un
  acto**, y así se registra o no se registra.
- **6 de noviembre:** seis embajadores **de carrera** (Polonia, Suecia, Dinamarca,
  Egipto, Jamaica, Trinidad y Tobago) y ratificación de cuatro. **Importa porque
  corrige una cifra:** El Tiempo midió a los 100 días «22 embajadores designados,
  ninguno de carrera», y esa medición es **anterior** a estas designaciones.

**EL HUECO ESTRUCTURAL, y es el hallazgo de método de la sonda: la numeración
salta de 1599 (22 oct) a 1790 (19 nov). Son del orden de 190 actos
administrativos sin identificar en cuatro semanas.** Un registro que publique
«estos fueron los decretos de noviembre» con uno solo estaría afirmando algo
falso por omisión. **Se cierra recorriendo el Diario Oficial — que está cerrado:
pedilo.**

**Anunciados y NO confirmados como firmados** —la forma que este dossier persigue
en §2.6—: el **decreto de líneas de base de San Andrés**, anunciado el 18 de
octubre para firmarse **hoy, 30 de noviembre**, presentado como «deuda histórica
de 48 años» con la Ley 10 de 1978 (**cinco fuentes del anuncio; ninguna de la
firma** — es el acto de política exterior de mayor consecuencia de la ventana);
un **borrador** sobre corridas de toros (20 de noviembre, modificaría el Decreto
0703 de 2026); y la **«contrarreforma pensional»**, anunciada «en las próximas
horas» sin fecha ni radicación confirmada.

### 4.3 · El IVA: hay una TERCERA declaración, y es del 19–20 de noviembre

Material nuevo para §2.1. El **19 de noviembre** el presidente envió una **carta de
seis páginas a los ministros**, dirigida formalmente al ministro de Ambiente
**Fabio Arjona** y distribuida a todo el gabinete: exigencia de lealtad a las
promesas de campaña y «cero compromisos políticos», decisiones sobre pauta oficial
y viajes al exterior, anuncio de evaluación de funcionarios — y **rechazo expreso a
nuevos impuestos sobre la canasta familiar**. Frase citada: *«Si le fallamos al
pueblo, nos lo cobrarán las urnas en 2027 y 2030»*. **Tres fuentes
independientes.** Es decir: la posición del 15 de noviembre **se reiteró por
escrito interno cuatro días después**, lo que la vuelve una posición sostenida y
no una frase de alocución. **Sigue siendo el «después»: no crea el «antes».**

### 4.4 · El Gobierno como ACUSADOR · cuatro frentes, cero decisiones

Es la exención de la v1109 —el Gobierno es el acusador— con cuatro casos nuevos.
Van a la línea de tiempo, categoría `corrupcion`, **nunca a `casos`**.

- **18 de noviembre · Barrancabermeja.** Radicó **en persona**, en el búnker de la
  Fiscalía, denuncia por **más de $119.000 millones** de regalías. Alegato
  central: **seis de siete procesos contractuales con un único oferente**.
  Señalado: el alcalde **Jonathan Stiven Vásquez Gómez**, por interés indebido en
  la celebración de contratos y tráfico de influencias. Un contrato citado: un
  **colegio de $20.708 millones** inconcluso con plazo vencido. **Y la respuesta
  va con el hecho** (v1088): Vásquez lo llamó **«persecución política»**, dijo que
  demostraría dónde están los recursos —colegios, granjas solares, vías,
  acueducto—, que **no eligió a los contratistas ni era el ordenador del gasto**,
  retó al presidente a explicar el Fondo Milagro, y se declaró dispuesto a que los
  organismos de control revisen. **No consta ninguna decisión judicial.** Vásquez
  tiene aparte un proceso penal distinto, sin fallo.
- **18 de noviembre · «sexocontratos».** Señaló **48 contratos de prestación de
  servicios** del gobierno de Petro a cambio de favores sexuales y anunció un
  **dossier** para la Fiscalía; el director del DAPRE **Carlos Ríos** habló de 48
  mujeres ante el Congreso. Origen: declaraciones de la excontratista **Deicy
  Jiménez**. **Petro ha negado** usar recursos o cargos para favores personales.
  **Sin imputación, sin decisión, y sin confirmación de que el dossier se haya
  radicado.**
- **«El libro de la verdad»:** informe de **135 páginas** con **82 casos**, de los
  cuales **23** serían posibles casos de corrupción. **Y la pieza que hay que
  publicar con él: el propio presidente reconoció que no todos son necesariamente
  actos sujetos de investigación.** La fiscal **Luz Adriana Camargo** anunció un
  grupo especial (**Zeneida López Cuadrado** y **Madeleyne Pérez Ojeda**),
  **pero su fecha no está fijada y la cobertura parece anterior a la ventana: no
  lo cargues como hecho de la ventana sin fecharlo.**
- **Anunciado y no radicado:** denuncia por presunta **infiltración en la DNI**;
  dijo que iría «todas las semanas» a la Fiscalía y no hay registro posterior.
- **No verificado, no cargar:** un contrato de la Unidad para las Víctimas que
  habría pasado de **$674 millones en 2020 a más de $130.347 millones en 2026**
  — fuente única y marginal, sin fecha.

### 4.5 · El Gobierno como ACUSADO

- **Fondo Milagro · 13 de noviembre.** Es el hecho de contratación más documentado
  de la ventana y **cierra el caso abierto en §2.6**. **Jaime Andrés Uribe Tamayo**
  renunció a la gerencia; **el presidente dijo en X que él pidió la salida**.
  Cifras alegadas: nómina mensual de **≈$765,6 millones con 72 cargos**, y un
  sueldo propio de **cerca de $40 millones**; además **lenta ejecución**. Ordenó
  **revertir** los pagos. Lo denunciaron, con nombre, la senadora **Kamelia
  Zuluaga** y la representante **Catherine Juvinao**. **El agravante que importa:
  al día de la renuncia la Junta Directiva todavía no había definido el reglamento
  de contratación ni el manual operativo**, según el propio funcionario — lo que
  explica el 1,2 % contratado de §2.6 mejor que cualquier hipótesis. Sucesor:
  **Luis Felipe Henao**, posesionado el **17 de noviembre**, prometió sueldo no
  superior a **$8 millones** y dijo que pediría acompañamiento de Transparencia
  por Colombia, Procuraduría y Contraloría. **Eso es una intención anunciada: no
  se halló ninguna investigación abierta por Contraloría ni Procuraduría sobre el
  Fondo.** El Senado aprobó **≈$2,7 billones** para el fondo con **obligación de
  informes mensuales al Congreso** — ésa es la fuente que cerraría §3.4.
- **Finales de octubre · Procuraduría:** **indagación previa** sobre contratos del
  **esposo de una representante de San Andrés**, tras señalamientos públicos del
  presidente, en dos documentos de la Delegada Disciplinaria de Instrucción 6.
  **Abrir indagación no implica falta.**
- **Iván Cepeda, en tres fechas:** **28 de octubre**, tras control político al
  ministro de Agricultura **Indalecio Dangond**, anunció denuncias penales y
  disciplinarias contra el presidente y el ministro por presuntos **nexos con
  narcoparamilitares** y **despojo de tierras**, ante la **Comisión de
  Acusación**; **2 de noviembre**, demanda por supuestos vínculos con grupos
  narcotraficantes; **5 de noviembre**, comunicación a **15 congresistas
  estadounidenses y al fiscal general de EE. UU.**. El ministro de Justicia
  **Iván Cancino** **pidió pruebas**. **Son acusaciones de un senador: no consta
  imputación, decisión judicial ni apertura formal.** Esto es `senalamiento`, el
  estado por defecto, y **no pesa en el veredicto**.
- **6 de noviembre:** **47 quejas o denuncias** contra el presidente ante la
  Comisión de Investigación y Acusación desde la posesión — **y la propia fuente
  advierte que la cifra se mueve «a medida que ingresan nuevas denuncias o se
  archivan casos»**, así que es un acumulado bruto y no un recuento de casos
  vivos. Publicarlo sin esa cláusula sería la clase A.

### 4.6 · Los controles sobre el presidente · tres episodios

- **«Primo Gay».** Exhibición pública de **dos capturados** en **Montería**, en la
  que se dirigió al detenido en términos que los medios describen como
  insultantes; él lo defendió el 18 de noviembre: *«Aquí tienen a alias Primo Gay,
  capturado, procesado y motilado como corresponde»*. **La fecha de la exhibición
  no está fijada.** Hacia el **15 de noviembre** un **juez de control de garantías
  de Medellín** **compulsó copias** a la Comisión de Acusaciones para determinar
  si se vulneró la dignidad humana del detenido, y remitió el expediente a la
  Procuraduría por otros funcionarios. **El Tiempo precisa que esa decisión no
  afectó la legalidad de las aprehensiones, y compulsar copias no es un juicio de
  responsabilidad.** Y el giro que hay que publicar con el hecho: hacia el **20 de
  noviembre la Comisión Nacional de Disciplina Judicial ordenó actuaciones
  disciplinarias contra EL JUEZ**, por «múltiples quejas e informaciones recibidas
  por diferentes medios». Los **jueces de garantías de Medellín** respaldaron al
  juez y el magistrado **Hugo Quintero**, vicepresidente de la Corte Suprema,
  cuestionó la investigación contra él. **Cuatro fuentes independientes.**
- **El «wokismo» · un cambio de postura que no es voluntario, y por eso NO cuenta.**
  El **20 de noviembre** la **Sección Segunda del Consejo de Estado** falló tutela
  ordenándole, en cinco días, **aclarar que las personas identificadas con el
  «wokismo» no son enemigas de los valores de la Nación** y **retirar el video de
  su canal de YouTube**, y ordenó a Presidencia y al Ministerio de las Culturas
  retirar las publicaciones del discurso. Origen: un discurso del **15 de octubre**
  en el Claustro de Santa Clara; fue la **segunda** tutela por ese discurso, una de
  ellas del ciudadano ateo **Iván Manuel López Garnica**, y el tribunal sostuvo
  que **el ateísmo tiene la misma protección constitucional que cualquier
  religión**. El **26 de noviembre publicó la rectificación y acató**. **Cuatro
  fuentes**, que discrepan sobre el medio (Instagram o video). **Cómo se registra:
  es el cumplimiento de una orden judicial, no una reversión propia, así que NO
  alimenta la cuenta de cambios de postura** — y mezclarlo con los reversazos
  inflaría el número que mueve el veredicto. La tensión que los medios subrayan
  —que él se ha declarado ateo mientras su discurso usa lenguaje religioso— es
  material de `tension`, con sus dos declaraciones, o no es nada.
- **28 de noviembre · Comisión de Acusaciones, Expediente 7686.** Designó
  investigador —el representante **José Luis Duarte Contreras**— para determinar si
  la **adhesión al «Escudo de las Américas»** y la **presencia de militares
  estadounidenses en Tumaco** cumplieron requisitos constitucionales. La denuncia,
  de **Wálter Aguirre Mazo**, sostiene que la adhesión **no pasó por el Senado ni
  tuvo concepto previo del Consejo de Estado**. **Designar investigador no implica
  responsabilidad.** Toca directamente la entrada de adhesión del 12 de agosto que
  ya está en el registro: **es su desenlace, así que actualizá esa entrada, no
  creés otra** (clase B).
- **Y dos de prensa, que van con su matiz:** la **CRC** publicó «otro regaño» por
  **exceder el tiempo de la alocución y abordar temas no autorizados** —la de los
  100 días—, y el «otro» implica un reproche anterior **que no está fechado**; y la
  carta del 19–20 de noviembre incluyó un cuestionamiento a los formatos de
  diálogo con periodistas («Eso no sirve para nada»), que **Infobae lee como
  postura agresiva hacia la prensa y El Heraldo como un llamado a la lealtad con
  las promesas**. **Dos lecturas opuestas del mismo documento: se publican las
  dos, o ninguna.**

### 4.7 · Lo que EXONERA · la búsqueda se hizo y el hallazgo es corto

Esto es §1.4 puesto a prueba, y el resultado hay que decirlo entero.

- **16 de noviembre:** la **Sección Quinta del Consejo de Estado NEGÓ** una tutela
  contra el presidente por haber coronado una imagen de la Virgen de Fátima,
  concluyendo que **no vulneró el principio de laicidad**. Es un fallo **en su
  favor** y descansa en **una sola fuente, de medio confesional**. **Necesita una
  segunda antes de publicarse.**
- **Mediados de octubre** (justo antes de la ventana): el alto tribunal **negó la
  suspensión provisional** de la personería de **Defensores de la Patria**, sin
  decidir el fondo.
- La actuación **contra el juez** del caso Primo Gay, que no es exoneración pero
  corre en dirección contraria a la acusación.
- **Varios desmentidos de verificadores que lo favorecen** (§4.8).

**Y EL HALLAZGO QUE MÁS PESA, que es una ausencia: no se halló NINGUNA preclusión
ni archivo de la Fiscalía dictado en la ventana** — ni sobre este gobierno, ni
sobre el anterior, ni sobre los 82 casos del «libro de la verdad». La única
preclusión que apareció es de **junio de 2026** (Nydia Érika Bautista) y cae
fuera. **La lectura honesta es que sea sesgo de cobertura y de canal, no ausencia
real: la acusación circula mucho más que el archivo.** Por eso se escribe
**«no hallado, con estas consultas, en esta fecha»** y **nunca «no hubo
archivos»** — y mientras no se consulten los comunicados de la Fiscalía y los
estados de proceso de la Rama Judicial, **el registro va a quedar con las
acusaciones cargadas y los desenlaces en blanco, que es exactamente el sesgo que
el módulo existe para no tener.** Es la tarea de §1.4, y es una tarea de archivo,
no un trámite.

**Dato de dirección incierta, no cargar como decisión:** el 21 de noviembre
Infobae reportó que la Fiscalía **evaluaría** incluir **más de 80 procesos de la
«primera línea»** en negociaciones judiciales, atribuyéndolo a Semana y advirtiendo
que no está confirmado. **Es una evaluación.**

### 4.8 · Los verificadores, y la asimetría que hay que publicar

**Casi todos los chequeos sobre él que se recuperaron desmienten bulos que lo
PERJUDICABAN**, no afirmaciones suyas: que trabajaría con Santiago Peña en Ueno
Bank (la foto es real, pero de la posesión del 7 de agosto); un audio «mi patria
es Estados Unidos» generado por IA; un E-14 con 1.338 votos cuando la
Registraduría registra 138; una propuesta de subir la edad de pensión difundida
con una nota que **suplantaba a W Radio**; recortes del mínimo; eliminación de
primas. **Y dicho con precisión: en lo que se pudo ver, ningún verificador
desmintió una afirmación propia del presidente dentro de la ventana.**

**Eso se publica con su reserva, no como un elogio ni como una sospecha**: puede
ser cierto, o puede ser efecto del canal único de búsqueda, y **las dos se ven
igual desde afuera**. Es la forma del «no hallado» de la v1123 aplicada a un
hallazgo que lo favorece — **y la misma vara: si una ausencia en su contra se
declara como ausencia de búsqueda, una ausencia a su favor también.**

**La excepción, y es un desmentido en las DOS direcciones:** ColombiaCheck
concluyó que **ninguna encuesta sitúa la aprobación en 72,4 % ni la desaprobación
en 92 %** — la primera cifra venía de un análisis de redes sociales sin validez de
encuesta. **Fecha medida en esta sesión abriendo la página: las fechas de su
cuerpo son del 3 y el 30 de septiembre de 2026, así que el chequeo NO cae en la
ventana** — la sonda no pudo fijarla y ésta es la corrección.

**Y las cifras de aprobación de la ventana son un caso de «cada cifra lleva su
medida» (v1093), no una contradicción:**

| Firma | Cifra | Campo | Qué mide |
|---|---|---|---|
| **DatAnálisis** (con El Tiempo) | **aprobación 51,5 %** · desaprobación 43 % · **imagen favorable 52 %** · desfavorable 39,6 % | 14–22 nov · 5.133 personas · 41 municipios | las dos cosas, declaradas aparte |
| **Cifras y Conceptos** (Polimétrica) | **favorabilidad por debajo del 50 %** | 30 oct – 10 nov · 2.628 presenciales · 52 municipios | imagen personal |
| **CB Global Data** | **46,9 %** de imagen positiva, a la baja desde septiembre | noviembre · medición latinoamericana | imagen personal |

**Varias notas mezclan favorabilidad con aprobación: son indicadores distintos y
no se comparan entre firmas sin separarlos.** Y ojo con §2.6: el **48,7 %** de
AtlasIntel para Bloomberg es **otra firma, otro campo y otro indicador** que el
51,5 % de DatAnálisis. **No son una contradicción y no se promedian.** En el
Pacífico la desaprobación supera la aprobación.

### 4.9 · Y el resto de la ventana, en una línea cada uno

- **Decreto Legislativo 1419** (alivios tributarios de la emergencia): su recaudo,
  **$2,7 billones**, es el que alimenta la **adición presupuestal aprobada el
  24–25 de noviembre** — eso ata dos cifras que en §2.6 iban sueltas.
- **Corte Constitucional, ≈11 de noviembre:** la sentencia sobre la emergencia que
  §2.6 cita como **C-366**; **el número no está confirmado.** Confirmalo.
- **Rotación:** El Tiempo contó **más de 17 funcionarios salidos en 100 días**;
  Cambio documentó «casi cada semana un relevo», con el caso de **Hanna Escobar**,
  relevada de la Dirección de Medicamentos y Tecnologías en Salud **menos de una
  semana después de asumir**. Ése es el patrón de §3.1 con material propio.
- **Decreto 1525** (protesta social), del **13–14 de octubre**, anterior a la
  ventana pero invocado dentro de ella: *Estatuto de reacción, uso y verificación
  de la fuerza legítima del Estado y protección del derecho a la protesta pacífica
  ciudadana*, modifica el **Decreto 003 de 2021** y **permite intervención directa
  de la fuerza pública sin agotar fases de mediación** cuando desde el inicio
  aparezcan armas, explosivos o material incendiario, o agresión o retención
  ilegal. Criticado por la oposición, respaldado por **Asocapitales**. **Es la
  norma de fondo del ítem de Santa Marta: si esa entrada se vuelve a tocar, ésta
  es su norma, y sigue sin autorizar la lectura de «violencia del Gobierno contra
  manifestantes».**
- **Nombramiento no confirmado, no cargar:** **Viviane Morales Hoyos** como
  Consejera Comisionada para la Paz (23 de octubre) — fuente única y débil.
- **Dos resoluciones y nada más:** la **2595** de MinHacienda (bonos de Ecopetrol)
  y la **12189** de Cancillería (exención recíproca de visa con Israel, vigente
  desde el 1 de septiembre, **anterior a la ventana**). **Un registro que quiera
  cubrir resoluciones de la ventana está en blanco, y eso no lo arregla la
  prensa.**
- **Y el anexo de Wikipedia sobre el gabinete NO se usa:** registra a Ordóñez y a
  «Carlos Ramiro Chavarro» en Interior el mismo día. **Es contradictorio consigo
  mismo.**

### 4.10 · Discrepancias de la ventana que quedan ABIERTAS

Van así, sin elegir y sin promediar, porque cada una mide algo distinto o nadie
sabe qué mide:

**Crédito del BID** US$450 M / US$842 M / US$849 M · **Villavicencio** 23 vs 24
heridos y fecha 23 (medios colombianos) vs 24 (Euronews) · **apagón de Nariño**
drones vs detonaciones, y **Cedenar dice «falla técnica» mientras Presidencia dice
«atentado», sin autoría atribuida por ninguna autoridad** · **dólar** +12 % vs
+15 % en el mes, que se explica en buena parte por confundir **TRM certificada**
con **cierre de mercado** · **PIB 3T** −0,8 % trimestral vs +1,52 %
desestacionalizado, que son dos series y no dos respuestas · **fallecidos del
sismo** 329 / 331 / 335 · y **deuda pública 62,2 % del PIB**, de fuente secundaria
sin cita **y sin decir si es bruta o neta**, que es exactamente la distinción que
§2.6 y la v1093 dejaron escrita: sin ella la cifra no se puede comparar con
ningún umbral legal, y **tampoco con el 60,5 % que el registro ya publica**.

### 4.11 · Cobertura NULA en la ventana, y se declara

**Israel, Venezuela, aranceles con EE. UU. y calificadoras: cero hechos fechados
entre el 22 de octubre y el 30 de noviembre.** Las calificaciones vigentes
—Moody's Baa3, S&P BB−, Fitch BB— son **todas anteriores**. Esto se escribe: la
lista vacía con su razón es lo que separa «revisado y no hay» de «nadie lo miró»
(v1061, v1094). **Y sigue sin estado, porque la sonda no pudo abrir nada:** la
Ley de Rescate (ninguna votación hallada; el plazo de 30 días vence ≈3 de
diciembre y el debate del 1–2 de diciembre es la cita), la **Ley de Acogimiento**
(tres versiones incompatibles de su etapa), el **Estatuto Antiterrorista** —cuya
última fuente, del 1 de noviembre, dice que **no estaba radicado**, y donde la
nota que afirmaba lo contrario **en realidad describe la Ley de Acogimiento, que
es otra iniciativa**; y donde el dato nuevo es que **la Defensoría del Pueblo votó
EN CONTRA** en el Consejo Superior de Política Criminal—, el dato de empleo de
octubre, y el estado material de la reconstrucción, del que **no hay ningún
balance de la UNGRD ni del RUD posterior a octubre**.

## 5 · LAS REGLAS DURAS

- **Cada fuente lleva `rol`: `acto` | `efecto` | `contexto`.** No existe `dato`.
- **Se recoge POR FORMA, nunca por nombre de clave.**
- **Toda entrada lleva `id`.**
- **`tipoFuente` obligatorio**, y cinco portales con el mismo cable son **una**
  fuente. Un boletín de Presidencia es `declaracion` hasta que un medio con
  reportería propia lo confirme.
- **Anuncio ≠ acto ejecutado. Denuncias ≠ condenas. Captura no es condena.**
- **El sello `actualizado`** a hoy en hora de Colombia, **nunca por detrás de la
  entrada más nueva**.
- **Mirá el papel.** El `contrapunto` **no** se pinta en la lista: abrí
  `#/hecho/<i>`.
- **Una guarda que falla se arregla en el defecto, nunca aflojándola.**
- **La misma vara mide a los dos gobiernos.** Buena parte de las cifras de arriba
  son del periodo de Petro: **no las misatribuyas**, y medilas igual.
- **Nada se carga sin el «cárguelas». Nada sube a `main` sin que Daniel nombre el
  hash.** El borrador vive en `borrador-sonda-oct2026`, con sus guardas en seco.

---

## 6 · LA APP INDEPENDIENTE

**No lo inventes: este repositorio ya hizo ese movimiento.** Visión Territorial
es página propia con su JS, su CSS, su service worker de ámbito propio y su
manifest, y comparte con `index.html` **exactamente dos archivos de solo
lectura**. `revisar.js` vigila cada separación en un bloque propio. Copiá la
forma.

Lo que se decide **con Daniel, no por él**:
- **¿Es una VISTA del mismo registro, o un PRODUCTO con registro propio que
  algún día se sincroniza?** Las dos son defendibles y piden arquitecturas
  opuestas. Planteale el canje.
- **Quién escribe.** Dos escritores sobre el mismo archivo es la clase B:
  coinciden el día que se escriben y se separan la primera vez que uno mejora.
  Si se escribe desde los dos lados, hace falta **una guarda que los ate**.
- **El veredicto se calcula, no se escribe.** Si la app nueva lo recalcula, son
  dos rutas del mismo hecho y van a divergir.
- **El token de versión** va en nueve archivos; un service worker nuevo suma uno.
  **Manda `revisar.js`.**

---

## 7 · QUÉ ES «TERMINADO»

1. Las tareas programadas y los 39 días, diagnosticados y dichos.
2. `CLAUDE.md` corregido donde afirma que el proxy niega todo.
3. Las citas de §2 que vayas a cargar, **cotejadas contra la página**.
4. Los vacíos de §2 conseguidos, o declarados no hallados **con qué se buscó**.
5. Los patrones de §3 contados, con su evidencia en contra buscada.
6. El material redactado en el borrador, guardas en verde, **sin cargar**, y el
   texto delante de Daniel.
7. La arquitectura de la app **planteada con su canje, no decidida**.
8. `revisar.js` sin rojos, `tseg` ≥ 158, seis conteos sin bajar, sello sin
   mentir, papel leído.

Y lo que no es una tarea: **el módulo juzga en público a una persona con
nombre.** Cuando dudes entre la versión fuerte y la que podés probar, publicá la
que podés probar y declará lo que falta. **El instrumento vale por lo que no
afirma.**
