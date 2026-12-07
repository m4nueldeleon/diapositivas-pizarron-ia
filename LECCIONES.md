# Lecciones

Historial del motor: el porqué de cada regla, cómo se detectó y qué se midió. **Para escribir un deck basta
[REGLAS-DEL-AUTOR.md](REGLAS-DEL-AUTOR.md)**; este archivo es para quien modifica el motor o quiere la historia de una regla.

> **Histórico íntegro:** [archivo/LECCIONES-hasta-2026-10-21.md](archivo/LECCIONES-hasta-2026-10-21.md) (23 al 25-sep-2026,
> rondas 1 a 21, 576 líneas). Condensado el 21-oct-2026: arriba, las reglas vigentes con el archivo donde viven; abajo,
> completas, las entradas de las rondas 19 a 21. Nada se borró. Una corrección nueva va en una línea a REGLAS-DEL-AUTOR.md
> y aquí con fecha, porqué y cómo se detectó, la más nueva arriba.

## Reglas vigentes destiladas

Qué se hace, de qué ronda sale y dónde quedó. Las reglas para escribir un deck mandan desde REGLAS-DEL-AUTOR.md; lo de
motor y mantenimiento vive en CLAUDE.md.

### Escala y legibilidad
- Frase a 84-90 px en 1920 (76 si pasa de 15 palabras) y emoji visible de 200-250 px, calibrados contra cuadros del
  video y no a ojo (23 y 24-sep, calibración y ronda 1: la primera versión salió 1.45 veces más chica) →
  REGLAS-DEL-AUTOR.md («La lámina»), `references/ESTILO.md`.
- El texto secundario que se lee va a ≥ 48 px; solo los rótulos decorativos quedan a ~28-30 px (ronda 2: a 360 px de
  ancho, 44 px salían a ~8 px con QA en 100) → `references/LAYOUTS.md`.
- Caveat se mide por altura de x: la capa roja y la cita protagonista alcanzan ≥ 75 % de la x principal; la nota gris
  secundaria no, porque la réplica cayó de 8/10 a 6/10 (rondas 12 a 14) → `references/LAYOUTS.md`,
  `templates/runtime-legibilidad.js`.
- Una lista de hasta cinco renglones crece antes de encajar (72-84 px, piso 64, ≥ 45 % del alto útil); en 9:16 crece al
  centro óptico del 47 %, tiene escala propia y lo que en 16:9 va al lado va debajo (rondas 9, 11, 13 y 17) →
  REGLAS-DEL-AUTOR.md, `references/LAYOUTS.md`.
- Ninguna palabra se parte entre renglones, la burbuja admite su palabra más larga y las palabras de 1-2 letras no quedan
  solas (rondas 12 y 15) → `SKILL.md` §1, `scripts/lib/markup.mjs` (`pegarCortas`).
- Chat: una idea por burbuja (3 renglones en 16:9, 4 en 9:16), piso de 64 px en 9:16, burbuja al 82-86 % del ancho útil,
  la hora la garantiza el motor y en el celular la conversación va abajo (rondas 11, 13, 14 y 16) →
  REGLAS-DEL-AUTOR.md («El chat»).
- El perfil de sala es opt-in (`sala`): apagado del 35 %, nota a 72, pie a 44; en vivo no implica sala y Zoom va con
  `sala: false` (ronda 6, de una conferencia real en sala) → `SKILL.md` §3, `references/ESTILO.md` («Perfil de sala»).

### Estilo, tinta e íconos
- El sello es una etiqueta blanca opaca con grano solo en la tinta, y en seco entra completo y se queda quieto (rondas 2
  y 17) → `references/ESTILO.md`, `templates/runtime.js`.
- Capa roja: una marca por lámina (dos como tope) y un golpe fuerte cada 4-6 láminas; los modelos alternan golpes porque
  quien copia un modelo copia su ritmo (24-sep, «el modelo plano produce decks planos») → REGLAS-DEL-AUTOR.md («La lámina»).
- Íconos: se dibuja en SVG solo lo que en ESE set imprime texto, se confunde o se pierde, con el volumen del set; ✅ solo
  afirma inclusión; una marca real lleva su logo; los tonos de Fluent se miden (`tonos-fluent.json`) (rondas 2 a 5 y 7) →
  `references/EMOJIS.md`, `scripts/lib/emoji.mjs`, `scripts/medir-tonos-fluent.mjs`.
- `foco` hereda el estado final de la lámina anterior y centra su frase; el mapa 1-2-3 entra una vez y vuelve con `como`
  sin moverse de lugar: en el revelado por acumulación gana la continuidad (rondas 4, 5, 15 y 16) → REGLAS-DEL-AUTOR.md,
  `templates/runtime-filas.js` (`anclarMapas`).
- La rejilla crece con la cantidad (500 cajas en 25 × 20) (ronda 17) → `pruebas/r17-fidelidad.test.mjs`.
- El flujo vertical va centrado en su eje y QA lo mide (`ejesFlujo`) (cierre del ciclo, 24-sep) → `scripts/qa.mjs`,
  `pruebas/ejes-flujo.test.mjs`.

### Pieza, guion y venta
- La pieza y su duración se fijan antes del guion; una clase o un webinar no se comprimen y la pieza no se cambia en
  silencio (rondas 1 y 5) → REGLAS-DEL-AUTOR.md («La pieza»), `references/ARCOS.md`.
- Promesa con su «sin…» y el mecanismo en los primeros 25 s; la oferta en su orden con una sola acción; revelación de
  `vsl-corto` al 55-60 % y de `vsl` al 75-82 % (rondas 4 y 14) → REGLAS-DEL-AUTOR.md, `references/ARCOS.md`,
  `scripts/lib/reglas-arco.mjs` (`RANGO_REVELACION`), `pruebas/r14-documentos.test.mjs`.
- Objeciones propuestas como `OBJECION_N` y sin frecuencia; una compuesta se responde parte por parte y cada parte pide
  valor, plazo o contenido; la respuesta demuestra con otro diseño (rondas 4, 5, 14 y 18) → REGLAS-DEL-AUTOR.md
  («Guion y voz»), `scripts/lib/reglas-deck.mjs`.
- Demostrar es entrada → transformación → salida utilizable; anunciar no demuestra y una plantilla vacía es muestra
  (rondas 10, 12 y 18) → REGLAS-DEL-AUTOR.md, `SKILL.md` («Ruta mínima por pieza»).
- Prueba real o nada: un dato publicado de terceros es prueba de MERCADO con medio y fecha, un ejemplo se rotula y nunca
  se copian credenciales ni cifras de otro deck (rondas 1, 4 y 5) → REGLAS-DEL-AUTOR.md, `SKILL.md` §2 (regla 9).
- Una propuesta sigue sus 9 bloques con los números del cliente como huecos declarados (ronda 3) → `references/ARCOS.md`.
- Los huecos declarados no restan nota y nunca se quita un beat de venta para subirla (ronda 4) → REGLAS-DEL-AUTOR.md
  («Entregar»), `SKILL.md` §1.

### QA, primer render y guardia
- Lo que el ojo reprueba se vuelve una medida con su prueba; un aviso sin arreglo accionable y un falso error enseñan a
  ignorar el QA (cierre del ciclo, rondas 6 y 16) → `CLAUDE.md`.
- La nota automática no firma: la primera nota es la de `primer_render` y no se reemplaza, todo retoque se declara y un
  100 no sustituye mirar todas las hojas (rondas 8 a 10, 13 y 14) → REGLAS-DEL-AUTOR.md («Entregar»),
  `references/CALIDAD-PRIMER-RENDER.md`.
- Guardia de piezas aprobadas con nota, avisos, geometría por lámina y hash perceptual; `PZ_ACTUALIZAR_APROBADOS=1` solo
  después de mirar las láminas (rondas 14 a 16 y 18) → `CLAUDE.md`, `pruebas/r14-aprobados.test.mjs`.
- Una regla nueva se prueba contra la réplica, el demo y las piezas aprobadas; si un cuadro del video la contradice, gana
  el cuadro (rondas 14, 15 y 17) → REGLAS-DEL-AUTOR.md («Entregar»), `CLAUDE.md`.
- El `lado` que escribe el autor se respeta; el motor solo lo cambia si no cabe (ronda 15) → REGLAS-DEL-AUTOR.md.

### Motor, entrega y mantenimiento
- El montaje empata guion y transcripción con alineación global por similitud de letras (23-sep: la búsqueda exacta ubicó
  1 de 10 anclas, la global 10 de 10) → `CLAUDE.md`.
- Presentar desde Keynote o Slides pide un paso por página (`--pdf-pasos`); `laminas.pdf` es solo documento (ronda 6) →
  `SKILL.md` §4, `references/PROTOCOLO.md`.
- La vitrina del repo (`docs/galeria.jpg`, `docs/animacion.gif`) se regenera al cambiar el estilo y una prueba vigila el
  número de diseños que dicen README, SKILL y LAYOUTS (cierre del ciclo) → `CLAUDE.md`, `scripts/vitrina.mjs`,
  `pruebas/documentacion.test.mjs`.
- Chromium: `textWrap` antes de `whiteSpace` (comparten `text-wrap-mode`) (ronda 14) → `templates/runtime.js`.
- REGLAS-DEL-AUTOR.md queda en ≤ 8 KB y la historia vive aquí (ronda 16) → `pruebas/r17-guardia.test.mjs`.

---

## Entradas recientes

## 2026-12-07 · Reglas de todo video en la salida de video

- **Qué pasó:** al revisar videos de prueba de otros formatos, el autor encontró marcas con ícono genérico en vez de
  su logo, un video que cortaba la última palabra y quedaba fuera de contexto, pausas muertas, textos chiquitos de
  relleno («oct 2026» se leyó como «2016») y un nombre de producto mal dicho que nadie corrigió. Pidió que ningún video,
  en ninguna skill, vuelva a salir así.
- **Qué se aprendió:** el deck podía pasar QA y el video salir con esas fallas: la regla 10 no exigía logo a una marca
  solo nombrada en el texto, el calendario conserva rótulos de 32 px y el montaje no corta la grabación, así que sus
  pausas y su final dependen de lo que llega.
- **Qué cambió:** `SKILL.md` §4 («Si la entrega es video») con las reglas 1, 3, 4, 5 y 7 de todo video: logo real por
  marca nombrada, cierre completo con 0.18 s de aire, pausas de más de 0.35 s fuera antes de montar, ningún texto de
  menos de 36 px salvo la firma y nombres verificados. Chequeos en `references/PROTOCOLO.md` §6 (paso 5) y una línea en
  `REGLAS-DEL-AUTOR.md` («Entregar»). QA y el motor no cambian: estos chequeos son de revisión, no automáticos.

## 2026-10-21 · Actualización general de skills

- **Qué cambió:** este archivo pasó de 576 líneas a reglas destiladas + las entradas completas de las rondas 19 a 21; el
  texto íntegro quedó en `archivo/LECCIONES-hasta-2026-10-21.md`. La descripción del frontmatter bajó de 728 a menos de
  700 caracteres, con las mismas frases de disparo y la frontera con la capa de escenario.
- **Por qué:** el estándar de skills pide condensar un LECCIONES de más de 400 líneas y una descripción ≤ 700 caracteres
  (la descripción es lo único que se lee antes de decidir qué skill usar).
- **Qué no cambió:** ninguna regla, ningún script ni REGLAS-DEL-AUTOR.md.

## 2026-09-25 · Medir cada ráfaga, sin fingir el cuadro (ronda 19, fidelidad)

- **Regla:** la ✕ sobre un arco tachado se ve desde lejos: ~90 px y plumón grueso. La nuestra medía la mitad y se perdía.
- **Regla:** cuando el cuadro del video usa fotos propias (la alcancía con billetes), la réplica mide su SECUENCIA (qué
  entra en el corte, qué se queda quieto) y no se empareja con el cuadro fijo: la silueta mediría la foto, no el motor.
- **Evidencia:** las 12 ráfagas medidas; todas coinciden en aparición (la nota nueva, el sello, el arco tachado y la pastilla
  entran completos en el corte) y la réplica queda estable en todas; encuadre 17/17 y elementos 10/17.
- **Pendiente medido:** en la presentación del calendario [28:58] las notas viven en los márgenes y el calendario llena el
  alto; el nuestro se encoge para hacerles sitio (h −7.4%). La réplica coloca las notas con `arriba` a la altura de su día.
- **Regla:** cada réplica nueva es una oportunidad de calibrar. La gráfica del video llena el lienzo (la nuestra salía ~10%
  más chica en cada eje) y en el mapa con manos la mano manda sobre la tecla. Un ajuste que acierta en un eje y rompe otro
  (zoom a la pastilla del reparto: +8.5% de ancho y la flecha del demo a 43 px) se revierte.

- **Evidencia:** 7 de 12 ráfagas medidas, las 7 coinciden en aparición y estabilidad; encuadre 12/12 y elementos 10/12.

## 2026-09-25 · Una regla que cuenta palabras no mide ancho (juez r19, 88.95 sobre 058d029)

- **Regla:** en `colocarAnotaciones` (`templates/runtime.js`), la llave de una lista SIN columnas en 16:9 solo probaba
  el lado derecho (correr el bloque, partir la nota en dos renglones, encoger el zoom); si con ítems de largo normal
  (~9 palabras) nada de eso bastaba, el código hacía `puestas.push(...); return;` sin red y la nota salía del lienzo:
  `armar.mjs` truena con 4 errores («la nota de la llave se sale del lienzo», «invade el margen horizontal a -291 px»).
  La rama vertical (9:16) sí tenía una ruta completa (`llaveBajo`); la horizontal, no.
- **Porqué:** un juez que escribe su propio deck 16:9 (no un ejemplo ya calibrado) topó con esto en el primer intento y
  tuvo que acortar los ítems a la fuerza para poder seguir. Es el mismo patrón que la lección de ronda 17 («el 9:16 no
  es un 16:9 angosto»), pero en sentido inverso: aquí faltaba portar el repliegue de 9:16 A 16:9.
- **Arreglo:** `llaveAbajo()` se extrajo como función compartida entre las dos ramas; si el corrimiento y el piso de
  64 px de la rama horizontal no cierran (`exceso>0`), cae al mismo repliegue de 9:16 (llave bajo la lista, nota
  centrada debajo), y si el conjunto sigue sin caber, encoge la ZOOM de la lista (no la nota) en pasos de .06 hasta el
  mismo piso de 64 px que ya usa el resto del motor. Verificado con el caso exacto del juez (2 ítems, `armar.mjs` pasa
  de 4 errores a 0 errores/0 avisos, QA 100/100) y con la suite completa (616 pruebas, guardia de 9 aprobados sin
  cambios).
- **Regla:** `demostracionChat` (`scripts/lib/conversacion.mjs`) tenía una lista negra de 4 frases EXACTAS para anuncios
  de demo («vamos a mostrar», «te enseñaré»...). «Enseguida te muestro cómo queda armado todo el proceso completo»
  colaba como demostración porque ninguna frase de la lista coincidía Y «queda» está en la lista de palabras que la
  regla trata como «concreto». Se sumaron las formas conjugadas reales del verbo mostrar/enseñar en presente («te
  muestro/enseño cómo/que», «aquí te muestro») a la misma lista negra — no una raíz gramatical, porque «muestro» no
  comparte raíz ortográfica con «mostrar» (el diptongo o→ue la rompe).
- **Regla:** la tabla `FAMILIAS` (misma función, para `revisarComponentes`) exigía la raíz literal del componente de la
  objeción. «No tengo tiempo ni equipo ni experiencia» respondido con «todo corre desde tu celular» seguía marcando
  «equipo» como sin resolver porque el texto dice «celular», no «equip-». Se sumó una familia de sinónimos
  (equipo/celular/computadora/laptop/teléfono/dispositivo): el patrón ya existía para otros componentes (tarda↔plazo,
  incluye↔trae) pero «equipo» no tenía la suya.
- **Regla:** `layouts-texto.mjs` arma una lista 9:16 de ≤2 ítems de ≤6 palabras a 144 px SIN comprobar el ancho de la
  columna: «Un solo lugar para pagar» (5 palabras, 25 caracteres) partía en 4 renglones de una palabra («Un solo /
  lugar / para / pagar») en la columna angosta. El heurístico de PALABRAS no mide caracteres/ancho real, y esa medida
  solo se puede hacer en el navegador (el build no tiene DOM). `ampliarListas` (`runtime-legibilidad.js`) ahora, para
  toda lista vertical sin contraste, baja la letra de 4 en 4 hasta el piso de 64 px si algún ítem pasa de 2 renglones —
  el mismo patrón que ya usaban el contraste horizontal y el contraste vertical apilado, aplicado aquí a la lista
  simple. Medir renglones de un `.item-texto` exige un `Range` sobre su nodo de texto, no `getClientRects()` del
  elemento: al ser hijo directo de `.item` (`display:flex`), el spec lo «blockifica» y su propia caja sale como UNA
  sola aunque el texto envuelva varios renglones.
- **Límite (abierto):** la réplica de r255 (tachones/boleto) y r403 (sello) mejoraron pero siguen en «revisar» (IoU
  0.500 y 0.598); la cobertura temporal quedó en 7/12 ráfagas sin comparar la trayectoria real del cursor; y
  `revisarComponentes` sigue con un falso positivo cuando la respuesta usa una paráfrasis que no está en `FAMILIAS`
  (p. ej. «sin experiencia previa» no resuelve un componente de «experiencia» a menos que la palabra clave calzada por
  `clave()` coincida). Estos tres quedan documentados y sin tocar: requieren trabajo de calibración visual contra los
  cuadros del video (fuera del repo) o extender `FAMILIAS` caso por caso, que no se puede generalizar sin arriesgar
  nuevos falsos negativos.

## 2026-09-25 · Un parche sobre el caso exacto no es la corrección de raíz (juez r20, 88.80 sobre 15116d4)

- **Regla:** un juez independiente probó los tres "arreglos" semánticos de r19 con paráfrasis NUEVAS (no las mismas
  frases) y los tres seguían fallando. La lección: cuando el pendiente es «una lista fija coló X», sumar X a la lista
  cierra el caso reportado pero no el defecto — hay que preguntar qué PATRÓN describe X, no qué FRASE.
- **Regla:** `demostracionChat` (`conversacion.mjs`) tenía una lista negra de frases EXACTAS para el anuncio de una
  demo («te muestro cómo queda», sumada en r19). «Mira cómo queda armado…», «aquí puedes ver cómo se resuelve…» y
  «checa cómo queda…» — ninguna coincide con la lista, las tres colaban. El patrón real no es el verbo (mostrar,
  enseñar, mirar, checar, ver todos sirven igual de anuncio) sino la construcción «cómo/qué + verbo de estado»
  (queda, resuelve, funciona, se ve) sin ningún dato propio detrás. Se reemplazó la lista de frases por esa
  construcción general, con una salvedad: si la frase SÍ trae un dato (cifra, día o palabra de entregable como
  «archivo», «enlace», «cotización»), no descalifica — «mira cómo queda: 12 páginas listas» demuestra igual que
  «aquí está el reporte: quedó listo el jueves».
- **Regla:** `revisarComponentes` (misma función) resolvía un componente con `String.includes()`: la respuesta
  «videollamadas» resolvía el componente «llamada» porque la cadena «llama» aparece DENTRO de «videollamadas», sin
  que sea la misma palabra ni un sinónimo real de la familia `FAMILIAS`. Cambiar `.includes(r)` por una prueba con
  límite de palabra (`\b` + la raíz) basta: ahora exige que la raíz empiece una palabra, no que aparezca a media
  palabra por accidente ortográfico.
- **Regla:** `reglasRespuestaObjecion` (`reglas-arco.mjs`) derivaba una «pregunta de objeción» de CUALQUIER mensaje
  de un chat con «?» que viniera de `otro`, sin filtrar si el contenido era realmente una objeción. Una pregunta de
  agenda («¿la llamada es en mi hora o en la tuya?») —dos partes unidas por «o», como cualquier objeción compuesta—
  se marcaba con el mismo aviso que «no tengo tiempo ni dinero». El filtro que faltaba: la pregunta debe traer una
  duda/negación real (no, nunca, dudo, preocupa, miedo, inseguro, difícil, caro…) o tocar un tema ya conocido
  (`TEMAS`); una pregunta neutra de logística no entra a `revisarComponentes`.
- **Porqué:** el patrón se repite en LECCIONES.md al menos tres veces ya (r17, r18, r19): una regla de texto que
  compara contra una lista fija de frases o una raíz literal siempre se evade con la primera paráfrasis que no está
  en la lista. La corrección sostenible es describir la FORMA del problema (construcción gramatical, límite de
  palabra, vocabulario de dominio), no enumerar sus instancias conocidas.
- **Límite (abierto):** el juez también reportó `r1738` (ráfaga `i_calendario`) como el peor IoU medido (0.203) tras
  ampliar la cobertura de 7 a 12 ráfagas. Se investigó la hipótesis del juez (un desfase de 1-2 cuadros en el
  `corte`) y NO es la causa: las dos anotaciones del cuadro de referencia («I like this person's content», «I need
  to buy this product») YA estaban en `pruebas/replica/deck.json` (`dia: 1` y `dia: 14`, con su `lado`/`arriba`/
  `paso`) desde una ronda anterior. La comparación visual (`comp_4.jpg`) muestra que el contenido es correcto pero
  la geometría no calza con precisión (offsets de la caja y de las flechas de anotación) — es un problema de
  calibración fina de posición, no de temporización ni de contenido faltante. Corregirlo exige iterar
  render→captura→comparación visual contra el cuadro real (fuera del repo) varias veces, como ya documentaron rondas
  anteriores para r255/r403; no se adivinó un valor de `arriba`/`lado` sin esa verificación. `demostracionChat` y
  `revisarComponentes` siguen usando reglas semánticas basadas en vocabulario/regex, no en comprensión real: un
  humano sigue debiendo leer cada componente/demostración marcado, estas reglas solo bajan cuánto hay que revisar.

## 2026-09-25 · El calendario se encogía por sus propias notas (juez r21, 88.65 sobre 6b87732)

- **r1738 resuelto (parcial):** el pendiente abierto en r20 SÍ tenía una causa de motor, no solo de calibración fina.
  `layouts-datos.mjs → calendario`: el modo «grande» (casi todo el alto del lienzo, barra de 160px, ref_1760) se
  desactivaba en cuanto la lámina traía `anotaciones` con `dia` — exactamente el caso de r1738 (dos notas al margen)
  — y caía al tamaño chico (altura útil H−2·mv en vez de H−80). Las notas viven en el margen lateral y NUNCA ocupan
  el ancho de la tarjeta, así que no había ninguna razón real para excluirlas de «grande»; era una condición
  sobrante. Quitarla sube el `parecido` de 0.896 a 0.974 y el IoU de silueta de 0.203 a 0.27 (el encuadre pasa de
  w−4.8%/h−7.4% a w−2.3%/h−1.5% contra el video). El margen de la nota al borde del lienzo se acotó a 15px (antes
  40px fijos) cuando la tarjeta es grande: con la tarjeta más ancha, 40px dejaba la flecha de conexión por debajo de
  60px (qa.mjs ya la avisa como «garabato», un umbral que no se tocó). r1760 (sin notas) no cambió: 0.989→0.989.
- **Por qué seguía en «revisar»:** el IoU de silueta compara píxeles de tinta, no la caja de encuadre. Con 0.27
  sigue bajo el umbral de 0.8 de `compararAnclas`, pero la mejora de encuadre y de `parecido` confirma que la
  dirección es correcta: cerrar la brecha entera exigiría además ajustar el tamaño exacto de celda y el punto de
  inserción de cada flecha, iterando contra el cuadro real — el mismo patrón de r255/r403, documentado, no adivinado.
- **Objeción declarativa:** `reglasRespuestaObjecion` (reglas-arco.mjs) pedía un "?" literal ADEMÁS de
  `pareceObjecionChat` para considerar un mensaje como objeción. La corrección de r20 (duda/negación real, no
  cualquier «?») era necesaria pero el filtro adicional del signo sobraba y excluía la forma MÁS natural de objetar
  en español: una afirmación («No tengo presupuesto, ni sé si funciona, ni quiero comprometerme sin verlo»). El
  juez verificó en vivo que sus propias láminas «objecion»/«respuesta» no generaban ningún aviso por esta causa.
- **Un nivel arriba de la subcadena:** r20 corrigió que «videollamadas» resolviera «llamada» por `String.includes`
  sin límite de palabra. El juez r21 encontró el MISMO patrón un nivel de abstracción arriba: `familia()`
  (conversacion.mjs) agrupaba por `k.startsWith(raiz)` sin límite de longitud, así que «comprometerme» caía en la
  familia comprar/pedir/orden solo por compartir las 5 letras «compr» con «comprar» — un verbo distinto, no una
  conjugación. La raíz de respaldo sin familia real (`k.slice(0,5)`) agravaba el problema: para «comprometerme»
  daba literalmente el mismo «compr», así que el arreglo directo (limitar `familia()`) no bastaba por sí solo; el
  respaldo también necesitaba conservar casi toda la palabra. La regla general: una palabra de la MISMA familia solo
  alarga la raíz con una desinencia corta (-o, -as, -ar, -ando, -amos…, ≤ 4 letras); un remanente largo señala una
  palabra distinta. Además, `clave()` podía escoger un pronombre indefinido («alguien») en vez del sustantivo real
  («soporte») cuando empataban en longitud — un descarte de vocabulario, no de forma, pero del mismo origen: nadie
  había probado el caso con un pronombre de relleno.
- **Chat de un mensaje, ancla arriba:** pendiente abierto desde r19. La causa no era de tamaño de letra sino de
  POSICIÓN: `anclaArriba` (construir.mjs) ya sabía anclar listas/tarjetas al tercio superior cuando se revelan de a
  uno; extenderlo a un chat de un único mensaje corto en vertical resuelve el «~70% de lienzo vacío» sin tocar
  ninguna escala de letra (que además está topada por `coherenciaChats` a 1.3× el chat más pequeño del deck — subir
  la letra del mensaje solitario no habría sido suficiente en un deck con otros chats más chicos). Se probó
  extender esto a 2 mensajes también, pero un `sello` o una `procedencia` («Ejemplo ficticio») se posicionan
  asumiendo el chat centrado y se encimaban con el mensaje al moverlo arriba (guardia de aprobados, reel-juez-r17):
  se acotó a exactamente 1 mensaje, que además es el caso que documentaron los tres jueces.
- **Cursor por forma, no solo presencia:** la región compartida cursor/ruta de d_123 solo medía si había tinta
  neutra (presencia) y su caja. `medirRegion` ahora arma opcionalmente una rejilla 16×16 de la región (la misma
  idea que ya usaba tinta.mjs para el glifo de un emoji) e `iouSiluetas` la compara entre referencia y réplica: una
  segunda métrica que se SUMA a presencia/caja, nunca las reemplaza, y sigue sin certificar identidad exacta del
  asset (el estado lo dice explícitamente). Contra el video real da una serie con variación genuina (0.70 → 0.22 a
  lo largo de la ráfaga), no un valor plano — la mano se aleja de la posición de referencia según avanza el
  arrastre, una señal más honesta que «hay tinta en la caja».
- **Reel > 60s, ahora con adónde recortar:** el juez necesitó CINCO rondas de recorte a ciegas para bajar un reel de
  ~1:23 a ~1:08 porque el aviso solo decía «pasa de 60 s; recorta beats», sin decir DÓNDE. `laminaMasLarga`
  (tiempos.mjs) suma los segundos de voz por lámina y el mensaje del reel ahora nombra la que más acumula.
- **Hallazgos nuevos, sin resolver esta ronda:** (1) `armar.mjs` no genera ni un PNG mientras quede un solo aviso,
  incluida la duración — un autor que solo use el flujo de producción documentado puede quedarse ciego, iterando el
  guion sin ver jamás el render; solo `render.mjs --qa` reveló los problemas de geometría reales. (2) Un reel de
  10-14 láminas con los 8 elementos típicos de una pieza completa (chat, lista+llave, flujo, tarjetas, contraste,
  cifra, objeción, pago del gancho) no cabe en 60s ni con recorte agresivo — quizá ARCOS.md necesite una franja de
  60-90s para esta combinación exacta, en vez de asumir que siempre cabe recortando voz.
- **Porqué (patrón repetido):** de nuevo, un parche sobre el caso reportado (el "?" del juez r20, la subcadena de
  r20) no cierra el hueco si la regla de fondo sigue basada en superficie (un signo literal, un prefijo sin límite).
  La corrección que resiste una paráfrasis nueva describe la FORMA gramatical o geométrica del problema.
