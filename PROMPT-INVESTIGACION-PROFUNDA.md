# Encargo · investigación profunda sobre Abelardo de la Espriella y módulo independiente

**Para una sesión con Opus Max o Fable.** Trabajás sin contexto previo: leé esto
completo antes de actuar. Escrito el 30 de noviembre de 2026 por la sesión
anterior, con todo lo que afirma MEDIDO ese día y no recordado.

---

## 0 · LO PRIMERO, Y NO ES LA INVESTIGACIÓN

El registro está **sellado el 22 de octubre de 2026** y hoy es el 30 de
noviembre: **39 días sin que nada entre.** `origin/main` sigue en `565f244`
(v1161), el último commit de la sesión anterior, así que las tareas programadas
diarias **no están empujando nada**.

Medí esto, no lo supongas. Antes de investigar:

1. `node pruebas/revisar.js` — ¿pasa? ¿qué dicen los seis conteos?
2. `git log --oneline -5 origin/main` — ¿hay commits de la rutina después del 22 oct?
3. Lista las tareas programadas de la cuenta y mirá `enabled`, `last_run` y
   `next_run_at` de las dos que se llaman **«(diaria · sustituye a la de la web)»**
   —`trig_017ubARKPcw8Vu75z7q5yfS9` y `trig_01QFkxZFLmybKKnjMUQdfgEs`—.
   Las creó un agente, así que un agente SÍ puede editarlas. Las otras cuatro son
   de la web y **ningún agente puede tocarlas**; estaban pausadas desde el 17 de
   octubre.
4. Si las nuevas corrieron y fallaron, leé por qué antes de reescribir nada. Si
   no corrieron, decilo. **No arregles el síntoma subiendo el sello a mano:** un
   sello que avanza sin que entre un hecho es exactamente la mentira que la
   v1150 vino a prohibir.

Y decí en el informe final en qué quedó esto, aunque no sea lo que te pidieron.
39 días de registro sin tocar es más grave que cualquier hallazgo nuevo.

---

## 1 · QUÉ EXISTE HOY, medido el 30 de noviembre

Repositorio: `https://github.com/Jesmen21/mapa-comunitario`. Se desarrolla en
`main-r3g781-sgs5ww`; al cerrar, `merge --ff-only` a `main` y se suben las dos.
**Nunca `--force` sobre `main`.**

El módulo presidencial vive en:
- `assets/data/seguimiento-presidencial.json` — el registro del gobierno actual.
- `assets/data/seguimiento-petro.json` — el del gobierno anterior, para medir con
  la misma vara.
- `js/70-seguimiento.js` — ~11.500 líneas, la aplicación entera.
- `seguimiento.html`, `css/70-seguimiento.css`.
- `pruebas/revisar.js` (guardas estáticas, ~200 comprobaciones) y
  `pruebas/suites/tseg.js` (navegador, 158 aserciones; levanta su propio
  servidor, no necesita el 8199).

Cifras medidas hoy: **281 entradas** · **9 contradicciones** declaradas ·
**8 casos de corrupción** · **1.529 fuentes** en los dos registros · sello
`2026-10-22` · token `v1161`.

**Leé `CLAUDE.md` completo antes de tocar nada.** Son unas 1.200 líneas y cada
regla la pagó un defecto publicado. Leé también `BITACORA.md` por versión cuando
necesites el detalle de una decisión. No las resumas para ti: las reglas de la
sección «Lo que se declara, y no se calla» son las que te van a frenar.

---

## 2 · LA INVESTIGACIÓN · manden sondas en paralelo

Daniel quiere profundidad, no una pasada. **Despachá sondas de investigación en
paralelo**, una por tema, cada una con su propio barrido de internet. Son
agentes independientes: cada uno vuelve con un informe, no con la página.

### Los temas, y los dos que Daniel nombró explícitamente

**(a) CONTRADICCIONES Y CAMBIOS DE POSTURA.** Es el corazón del encargo. El
ejemplo que Daniel dio, con sus palabras: *«lo que él quería subir iba a la
canasta familiar y después sale a decir que él no fue, que ya no»*. **Ese caso
NO está en el registro**: medí «canasta familiar» sobre los dos registros y da
cero. Es un hallazgo, no un recordatorio.

Las nueve que SÍ están, para que no las dupliques: el FMI, el mérito en el
empleo público, religión (`cuenta: false`), comunidad LGBTIQ+, los ~90 decretos
del primer día contra 6 firmados, bajar impuestos y subir el salario mínimo a la
vez (`tension`), y tres `desmentida` —salario mínimo a un millón, bono
pensional—.

La forma: **una contradicción solo entra con LAS DOS declaraciones
documentadas**, `antes` y `despues`, cada una con su fuente y su fecha. Sin las
dos no entra. Estados: `documentada`, `tension`, `desmentida`.

**(b) DESMENTIDOS Y DESINFORMACIÓN, en las dos direcciones.** El otro ejemplo de
Daniel: *«lo del DANE diciendo que el aumento del salario mínimo dejó
desempleados, eso se desmintió»*. **Tampoco está en el registro.** Y fijate en la
dirección: es una afirmación que circuló y que un verificador tumbó. El módulo
tiene que registrar **las dos direcciones**: lo que se dijo contra él y resultó
falso, y lo que él dijo y resultó falso. Un registro que solo publica una de las
dos no es un registro.

Buscá en La Silla Vacía (Detector de Mentiras), ColombiaCheck y AFP Factual. Un
desmentido entra como `contradicciones.casos` con `"estado": "desmentida"`,
**nunca** al array de entradas como si fuera cierto.

**(c) EL DANE, Y POR QUÉ ES UN TEMA Y NO UN DATO.** Daniel nombró dos cosas
del mismo hilo: que el director del DANE **renunció por decir que las cifras del
gobierno pasado estaban bien**, y el desmentido del salario mínimo de arriba.
Las dos tocan lo mismo: **qué le pasa a quien produce la cifra oficial.** Eso no
es una entrada, es una línea de investigación, y pide el cuidado de siempre:

- **El motivo de una salida casi nunca es un hecho:** suele haber la versión de
  quien se va y la del Gobierno. Si discrepan, van las dos con su fuente, y la
  entrada queda `disputado`. Escribir una sola es elegir.
- **«Renunció», «fue declarado insubsistente» y «lo removieron» no son
  sinónimos** y la diferencia es jurídica. Usá la palabra que use el acto, no la
  del titular.
- Y lo que NO se puede escribir: que el Gobierno lo echó por decir la verdad.
  Eso es una atribución de intención, y de intención no hay fuente.

**(d) «FALSOS POSITIVOS» — Y LEÉ ESTO DOS VECES ANTES DE BUSCAR.**

Daniel usó esa palabra. **No la uses en el módulo.** La razón está medida y
escrita en `CLAUDE.md` desde la v1118, y es la regla más importante de todo este
encargo:

> Un módulo que cuenta HECHOS no los CALIFICA jurídicamente.

«Falso positivo» es una calificación penal —ejecución extrajudicial presentada
como baja en combate—. Encadenar hecho → tipo penal → juicio público sin
investigación, sin imputación y sin fallo es exactamente lo que el eje D tuvo
que dejar de hacer: estaba escrito contra el artículo 135 del Código Penal
(homicidio en persona protegida, que es un crimen de guerra) y hubo que
reescribirlo entero.

**Lo que SÍ se puede contar**, y es grave de sobra sin la etiqueta: *menores
muertos en operaciones militares, confirmados forensemente*, con **la respuesta
del Gobierno y el estado procesal viajando al lado del número**. Medicina Legal
confirma muertes y edades; **no** confirma que alguien sea «persona protegida»,
que es una categoría del DIH que depende de si participaba en hostilidades y la
determina un juez.

El hecho grave se sostiene solo. La etiqueta penal es lo único refutable — y es
lo que convertiría el módulo en demandable. Hay una guarda que vigila seis
etiquetas penales en los textos del eje: si la hacés saltar, **arreglá el texto,
no la guarda.**

**(e) LOS SHOWS.** Actos, anuncios y puestas en escena sin acto administrativo
detrás. Acá la distinción del registro ya existe y es la que hay que usar:
**anuncio ≠ acto ejecutado**, dicho con esas palabras —«anunció que», «firmó
el», «quedó en firme el»—. Un anuncio que no se ejecutó no se registra como
hecho consumado, y la brecha entre lo anunciado y lo firmado **es** el hallazgo.
Los ~90 decretos contra 6 firmados ya están: buscá los demás.

**(f) LO QUE QUEDÓ ABIERTO Y HAY QUE CERRAR.** La `LISTA-QUE-SIGUE` de
`CLAUDE.md` tiene **un** renglón, y su fecha venció: esperaba hasta el **21 de
noviembre de 2026** dos señales —que el Gobierno presentara una vía alternativa
para blindar los requisitos mínimos de los cargos directivos, y que la Corte
Constitucional fallara sobre la ley de mérito (PL 056/2024 Cámara – 345/2024
Senado, objetado el 21 de agosto)—. **Hoy es el 30 de noviembre: esa fecha pasó
hace nueve días.** Averiguá qué ocurrió. De eso depende declarar la identidad de
objeto de la contradicción del mérito, y con ella el eje A, que hoy no publica
nivel. **La declaración la firma Daniel, no vos**: traé el hecho con su fuente y
decilo en el informe.

**(g) Y los 39 días en blanco.** Del 22 de octubre al 30 de noviembre no entró
nada. Barré ese periodo completo con la misma vara que el resto.

### Las sondas ya salieron una vez · reusá los encargos

La sesión del 30 de noviembre despachó **seis sondas** en paralelo sobre estos
mismos temas, y los encargos están afinados: cada uno lleva sus fuentes
preferibles colombianas, la exigencia de fecha del HECHO y no de publicación, la
prohibición de construir enlaces, y la instrucción explícita de **corregir la
premisa del usuario si no se sostiene** —que vale más que confirmarla—. Mirá el
informe de esa sesión antes de volver a pedir lo mismo; si los resultados ya
están, lo que falta es cargarlos, no buscarlos otra vez.

### Cómo se despacha cada sonda

Una sonda por tema, en paralelo, y cada una vuelve con:

- los hechos hallados, cada uno con **fecha del hecho** (no de publicación),
- sus fuentes con **enlace observado** (ver §4),
- qué NO pudo confirmar, y qué haría falta para confirmarlo,
- y, cuando toque una cifra, **de qué es esa cifra**: dos números que se
  contradicen piden la MEDIDA antes que el arreglo. La pregunta no es cuál está
  mal, es de qué mide cada una.

**No cargues nada al registro mientras investigás.** El protocolo de Daniel es
estricto y no es negociable: se le muestra el texto, él dice «cárguelas», y
hasta entonces el material vive en una rama de borrador que **no se fusiona a
`main`**. Ya existe una: `borrador-sonda-oct2026`, con sus propias guardas en
seco (`borrador-carga-sonda.guardas.js`). Usala o hacé otra igual.

---

## 3 · LA APP INDEPENDIENTE

Daniel quiere que el módulo presidencial **salga de URBIS y sea una app
propia**, y que **a futuro compartan datos**. Las dos mitades importan.

El repositorio ya tiene hecho este movimiento una vez y conviene copiarlo en vez
de inventarlo: **Visión Territorial** es una página propia
(`vision-territorial.html`) con su JS, su CSS, su service worker de ámbito
propio y su manifest, que comparte con `index.html` **exactamente dos archivos
de solo lectura**. `CLAUDE.md` tiene la sección entera —«Visión Territorial: la
cuarta puerta, aparte»— y `revisar.js` vigila cada una de esas separaciones en
un bloque propio. **Leela antes de diseñar nada.**

Lo que eso implica acá, y lo que hay que decidir con Daniel antes de escribir
código:

- **Qué se separa de verdad.** Página, service worker con su propio ámbito (y
  por tanto su propia caché que romper), claves de almacenamiento con su
  prefijo, un solo global. El token de versión va hoy en **NUEVE** archivos;
  una app nueva con su service worker suma uno más, y **manda `revisar.js`, no
  la lista escrita**.
- **Qué se comparte, y en qué dirección.** El registro JSON es el contrato
  natural: la app nueva lo **lee**, y quien lo escribe sigue siendo una sola
  cosa. Dos escritores sobre el mismo archivo es la clase B de este proyecto
  —dos codificaciones de un hecho— y se separan la primera vez que una mejora.
  Si alguna vez se escribe desde los dos lados, hace falta una guarda que los
  ate, no un acuerdo de que nadie se olvide.
- **Qué NO se comparte.** El veredicto se CALCULA, no se escribe: no hay
  veredicto en el JSON, sale de contar. Si la app nueva recalcula por su cuenta,
  son dos rutas de cálculo del mismo hecho y van a divergir. O lo calcula una
  sola y la otra lo consume, o hay una guarda que compara las dos.
- **Y la pregunta que decide todo lo anterior:** ¿la app nueva es una
  **vista** del mismo registro, o un **producto** con su propio registro que
  algún día se sincroniza? Las dos son defendibles y piden arquitecturas
  distintas. **Preguntale a Daniel antes de elegir**, con el canje de cada una
  escrito. No lo decidas por él.

---

## 4 · LAS REGLAS QUE NO SE NEGOCIAN

Están todas en `CLAUDE.md` y éstas son las que este encargo va a tocar seguro:

- **Todo enlace sale de un resultado OBSERVADO** —búsqueda o página abierta—.
  Un enlace construido por patrón no se escribe; si no se vio, la fuente se deja
  fuera. La sesión anterior escribió **dos enlaces inventados** que parecían
  plausibles, armados slugificando el titular, y hubo que retirar los dos.
- **Cada fuente lleva `rol`: `acto` | `efecto` | `contexto`.** No existe `dato`
  ni `dato-de-apoyo`. Había siete fuentes con un rol inventado y la guarda no las
  veía porque recorría las claves por nombre.
- **Se recoge POR FORMA, nunca por nombre de clave.** Cinco veces el mismo
  denominador estrecho. Si escribís una guarda, que recorra el objeto y recoja
  por lo que la cosa ES —cadenas largas, objetos con `n` y `u`—.
- **«NO SE HALLÓ», nunca «NO RESPONDIÓ».** Lo primero es un hecho sobre nuestra
  búsqueda; lo segundo es una afirmación sobre la conducta del Gobierno, y no la
  podemos hacer. Y decí **qué buscaste**.
- **Denuncias ≠ condenas.** Captura no es condena. Si no consta decisión
  judicial, eso se escribe.
- **No afirmes autoría que la fuente no afirma.** Se dice quién la atribuye.
- **Un caso que se cae baja de estado, no se borra.** Borrar es esconder. Y
  buscá activamente los archivos y las preclusiones: la acusación circula mucho
  más que la exoneración, y publicar solo la mitad que acusa le hace daño a una
  persona real.
- **La misma vara mide a los dos gobiernos.** Aflojarla en un registro sería la
  manera silenciosa de inclinar la comparación. Si una regla nueva solo mueve
  cifras en una dirección, está tallada.
- **Mirá el papel.** Toda tanda que cambie lo que se imprime termina
  componiendo la pantalla y LEYENDO el texto que sale — no el literal que lo
  produce ni la aserción que lo mide. Es el método que más defectos reales ha
  encontrado acá, y ninguno se veía leyendo el código. Ojo: el `contrapunto`
  **no** se pinta en la lista; para leerlo hay que abrir `#/hecho/<i>`.
- **Una guarda que falla se arregla en el defecto, nunca aflojando la guarda.**

Y una del entorno, medida: **desde este contenedor el proxy niega todos los
dominios.** El único canal es la búsqueda, y su estándar sostiene **que** un
hecho ocurrió, no que se leyó la página. Una serie numérica cae del otro lado de
esa raya. Si necesitás abrir páginas de verdad, decilo en el informe en vez de
publicar un número que no pudiste dirimir.

---

## 5 · QUÉ ES «TERMINADO»

1. El estado de las tareas programadas y de los 39 días, diagnosticado y dicho.
2. Las sondas corridas, cada una con su informe: hallado, no confirmado, y qué
   falta.
3. El material redactado en la rama de borrador, con sus guardas en verde, **sin
   cargar**, y el texto puesto delante de Daniel para su «cárguelas».
4. Qué pasó con las dos señales del 21 de noviembre.
5. La decisión de arquitectura de la app **planteada con su canje, no tomada**.
6. `revisar.js` sin rojos, `tseg` sin bajar de 158, los seis conteos sin bajar,
   el sello sin mentir, y el papel leído.

Y lo que no se hace: subir nada a `main` sin que Daniel nombre el hash.
