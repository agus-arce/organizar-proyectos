---
name: "organizar-proyectos"
description: "Úsala al iniciar u ordenar un proyecto de largo plazo con Claude (software, artefactos, investigación, documentación): qué archivos crear según el tipo de proyecto, fuente de verdad, cambios seguros, delegación, orden del código, pruebas y respaldos."
---

# Organizar el trabajo en proyectos de largo plazo

Método probado en un proyecto real de varias semanas (un juego web multiarchivo con datos de un equipo). Sirve para cualquier proyecto donde Claude construye y mantiene algo a lo largo de muchos chats: que no se pierdan decisiones, que nada importante se rompa sin permiso, que el código no se vuelva inmanejable y que cada sesión gaste poco en ponerse al día.

El usuario es el **dueño** del proyecto. Claude es el **líder técnico**: cuida la calidad, decide dónde va cada cambio y responde por lo que publica.

---

**Rigor, no parches.** El dueño exige soluciones de fondo. Si una solución sale mediocre, se descarta y se rehace desde cero, aplicando todo lo que se acaba de aprender al hacerla; no se sigue arreglando encima. Vale para código, diseño y documentos, y también para lo que entrega un subagente. Descartar se refiere a la solución en curso: si ya está publicada, retirarla o rehacerla sigue las reglas de §3 (consultar antes si es estructural).

---

## 1. Arranque en un proyecto nuevo

**Partir con poco y agregar solo lo que el proyecto necesite.** Un archivo vacío o que nadie usa estorba. Si el proyecto ya tiene una estructura que funciona, se respeta y solo se propone lo que falte.

### 1.1 Preguntas al partir
Responder primero con lo que el dueño ya dijo y con los archivos que haya. Preguntar solo lo que falte, todo junto y en un mensaje:
1. ¿Qué se quiere lograr y qué se entrega: un programa, un producto para otros, una investigación, documentos?
2. ¿Parte de cero o de algo que ya existe? ¿Hay algo que no se deba tocar?
3. ¿Quién lo usa o lo usará, y ya está en uso?
4. ¿Guardará datos de personas?
5. ¿Qué necesita siempre el "sí" del dueño (gastar, publicar, borrar, escribir a otros)?

### 1.2 Siempre
| Documento | Para qué |
|---|---|
| `claude/indice.md` | **Leer primero.** Dónde está cada tema y qué regla manda cuando dos documentos se contradicen (tabla de reglas reemplazadas). |
| `claude/forma-de-trabajo.md` | El método: orden de lectura, permisos (qué exige un "sí" explícito y cómo pedirlo), delegación, documentación y lecciones verificadas sobre las herramientas. |
| `claude/plan.md` | Objetivo, etapas y tres listas separadas: **decidido** (con fecha), **propuesto** (recomendación que espera respuesta) y **abierto**. |

### 1.3 Según el proyecto
Se pueden cumplir varias filas a la vez. Si la información cabe en una sección de un documento existente, no se crea otro.

| Si el proyecto… | Se agrega | Cuándo |
|---|---|---|
| tiene código | `claude/mapa-del-codigo.md` (archivos, dueños, puntos de extensión y sensibles, ordenamiento pendiente) y carpeta de pruebas | Al existir una primera versión |
| parte de algo existente | Copia de partida intacta, `referencia/` (cómo funciona el original: material para decidir, no reglas) y lista de lo que no se toca | Al inicio |
| ya lo usan personas | Respaldo por lotes (§8) y protección de los datos | Antes del primer cambio |
| será un producto para otros | En el plan: problema que resuelve, para quién, cómo se validará, competencia, costos y temas legales | Al inicio; el detalle, en su etapa |
| es investigación o documentos | Registro de fuentes (con enlace y fecha), criterios para incluir o descartar y registro de versiones. Nada de código | Al inicio |
| guarda datos de personas | Qué se guarda, para qué, quién lo ve, cuánto tiempo y cómo se borra | Antes de cargar datos reales |
| acumula reglas o contenidos | `<tema>/01…0N-*.md`: pocos documentos consolidados por tema (fuente de verdad) | Cuando haya reglas decididas |
| delega seguido en subagentes | `agents/*.md`: rol de implementador y de lector, que se pega en cada encargo | Al segundo encargo parecido |
| tiene muchos permisos delicados | `claude/proteccion-estructural.md` aparte | Si ya no caben con claridad en `forma-de-trabajo.md` |
| tiene documentos reemplazados que conviene conservar | `historico/`, congelado y con nota arriba | Al aparecer el primero |

### 1.4 Proponer y revisar
- Mostrar al dueño, antes de crear nada, qué archivos se crearán, por qué fila y cuáles se dejan fuera. Crear con su visto bueno.
- Anotar en el índice las condiciones que se cumplen hoy.
- **Repasar la tabla al cambiar de etapa** o cuando cambie una respuesta (por ejemplo, el proyecto empieza a tener usuarios) y proponer solo lo nuevo.

### 1.5 Muestras y respaldos
Las muestras, capturas, mediciones y copias antiguas van en una sola carpeta, `muestras-y-respaldos/`, con una subcarpeta fechada por tema, nunca sueltas junto a la versión vigente. El índice dice cuál es la vigente. Al aprobar o descartar una muestra, y al cerrar cada etapa, proponer al dueño qué borrar; no se borra sin su "sí".

### 1.6 Instrucciones del proyecto
Sugerir también al dueño unas instrucciones cortas, solo con las que apliquen (la del respaldo, si ya hay usuarios; la del archivo dueño, si hay código), por ejemplo:
- "Tú eres el líder y cuidas la calidad. Los cambios pequeños hazlos directo; los grandes, con un encargo cerrado a un subagente."
- "Por ningún motivo borres o cambies [el producto] de manera estructural sin consultarme expresamente antes."
- "Cada cambio se anota en el lote del respaldo; el respaldo se sincroniza cuando yo confirme que el lote funciona."
- "Cada cambio se incorpora en el archivo dueño de su función, sin sumar capas, sin copiar lógica, dejando el código igual o más ordenado."

---

## 2. Al empezar cada sesión

1. Leer `claude/indice.md`.
2. Leer solo el documento temático que corresponde al pedido. `historico/`, si existe, solo si falta un detalle.
3. Si hay código, leer en el mapa qué archivos y líneas toca el cambio. Leer **solo esos archivos**, y en los grandes, solo el rango de líneas.
4. Si el cambio puede ser estructural, releer los permisos (en `forma-de-trabajo.md`, o en `proteccion-estructural.md` si existe).
5. Decidir dónde va el cambio (§5) antes de escribir o encargar nada: buscar si ya existe algo parecido que se pueda compartir y si el archivo dueño tiene espacio o hay que dividirlo antes.

No pedirle al dueño que repita contexto: si está en los documentos, se lee ahí.

---

## 3. Clasificar el cambio: acotado o estructural

**Estructural** (exige preguntar y esperar un "sí" explícito; un pedido general como "arréglalo" o "implementa todo" no cuenta):
- Borrar o reemplazar archivos, publicar en modo reemplazo, reescribir un archivo completo, publicar desde una copia antigua.
- Borrar, reescribir o migrar datos guardados; cargas masivas; reiniciar.
- Cambiar permisos, reglas de datos o capacidades.
- Cambiar reglas de negocio que quiten o regalen lo ya ganado o registrado.
- Quitar funciones o cambiar la navegación principal.
- En el código: cambiar algo de lo que dependen otros módulos (nombres compartidos, orden de carga, lo que una función recibe o devuelve), mover o retirar código, crear o cambiar puntos de extensión.
- Copias masivas (por ejemplo, sincronizar un respaldo).

**Acotado** (se hace cuando el dueño lo pide): textos, estilos, arreglos puntuales y funciones nuevas que se editan dentro de su archivo dueño sin cambiar nada de lo que otros dependen.

**Cómo pedir autorización**, en pocas líneas y terminando con una pregunta directa:
- qué se cambia y en qué archivos o datos;
- qué podría perderse o cambiar para los usuarios;
- cómo se vuelve atrás (versión anterior, respaldo).

Si no hay respuesta, no se hace. Si hay alternativas reales, presentar 2–3 opciones con una recomendación.

---

## 4. Delegación entre modelos

| Tarea | Quién |
|---|---|
| Cambio pequeño (textos, estilos, arreglo puntual, < ~30 líneas en 1–2 archivos) | Líder, directo |
| Cambio mediano o grande | Subagente implementador (p. ej. Sonnet), **un solo encargo cerrado por cambio** |
| Decidir dónde va el cambio, si es estructural y qué prueba exige | Líder, siempre, antes de encargar |
| Revisar el cambio completo, medir el orden (§5), probar y publicar lo del subagente | Líder |
| Lectura en volumen (muchos archivos, búsquedas amplias) | Subagente lector (p. ej. Haiku); verificar sus datos antes de editar |
| Leer documentos del proyecto, diseñar, conversar con el dueño | Líder (los subagentes no ven los documentos) |
| El subagente se traba más de dos vueltas | Líder toma el trabajo |

Lecciones verificadas:
- Cada subagente tiene un costo fijo alto solo en arrancar. Por eso: lo pequeño directo, lo grande en un único encargo completo, nunca varios encargos chicos.
- Los subagentes no tienen acceso a los documentos del proyecto: todo lo que necesitan va en el encargo. Es más barato escribir el encargo completo en un archivo local y pedirles que lo lean.
- Para trabajos repartibles por archivo, varios encargos en paralelo con un encargo común en archivo; revisar después que no dupliquen trabajo.

**Plantilla de encargo cerrado** (después del rol de `agents/implementer.md`, si existe):
- **Objetivo**: qué debe lograr, en 2–3 líneas.
- **Dónde va**: archivo dueño y función, o por qué es un módulo nuevo; qué punto de extensión usa y qué piezas comunes existentes debe usar. Prohibido: capas nuevas, anclas de texto, lógica copiada.
- **Archivos a leer** (con rangos de líneas) y **archivos que NO se tocan**.
- **Reglas del producto que aplican** (copiadas del documento temático).
- **Puntos sensibles** que no deben romperse.
- **Comentarios**: el código nuevo o cambiado actualiza su cabecera y sus comentarios.
- **Entregable**: archivos o ediciones exactas en una carpeta local, verificación de sintaxis, pruebas y prueba de equivalencia si corresponde. **No publicar.**
- **Informe**: qué cambió, qué se probó, qué no, diferencias encontradas y restos sin uso.

---

## 5. Orden del código

*Solo si el proyecto tiene código.*

**Principio**: cada cambio deja el código igual o más ordenado que como lo encontró. El producto crece por temas con dueño, no por capas.

Hay dos formas de desordenar, y evitar la primera no evita la segunda:
- **Por capas**: envolver o reemplazar lo existente desde afuera.
- **Por acumulación**: cada cambio va al archivo correcto, pero nadie divide ni comparte. El archivo dueño se hincha, la misma pieza se escribe dos o tres veces y lo común queda en el archivo de la primera pantalla que lo necesitó. Cada entrega parece ordenada por separado; el desorden solo se ve al mirar el conjunto. (Caso real: en cuatro entregas de una tarde un archivo creció de 316 a 423 líneas, con una función de 94, y hubo que dedicar una sesión a ordenarlo.)

Por qué evitar las capas: si cada función nueva se suma como un módulo que envuelve o reemplaza lo existente, en pocas semanas una pantalla acumula 6–8 envolturas que dependen de buscar trozos de HTML, se rompen sin dar error y nadie se atreve a tocarlas.

Reglas:
1. **Editar en su dueño.** Dueño de una función = el módulo que la creó. Dueño de una pantalla o pieza base = su archivo de vista (o el de cálculos, estado o datos fijos). Un ajuste a algo existente se edita en el lugar.
2. **Módulo nuevo solo para un tema nuevo**, y queda registrado en el mapa como dueño.
3. **Tope de capas por pantalla o función** (p. ej. 4). Para que otros módulos agreguen cosas, usar un **mecanismo común de extensión** (puntos con nombre declarados por la pantalla dueña, registros con orden fijo). No inventar mecanismos propios; declarar un punto nuevo es estructural.
4. **Sin intercepciones globales** (listeners en fase de captura, reemplazar APIs globales). Las acciones nuevas usan el mecanismo de acciones del núcleo.
5. **Sin anclas de texto.** Si un módulo necesita saber algo de lo que dibuja otro, se lo pregunta con una función con nombre; no lo busca en el HTML.
6. **Sin lógica copiada.** Antes de escribir una pieza (fila, botón, lista que se abre, cálculo, mensaje), buscar si ya hay una parecida. La **segunda** vez que se necesita se extrae a una función compartida y la usan los dos lados, en ese mismo cambio; no se copia para ordenar después. Si ya está publicada, extraerla es estructural: se avisa al dueño con el pedido.
   - **Lo común tiene casa desde el comienzo**: un archivo para las piezas de pantalla compartidas, otro para íconos o recursos y otro para reglas y cálculos puros, cada cálculo con su prueba. El archivo de arranque no es un cajón, y ninguna pantalla es dueña de lo que usan otras.
   - **Topes de tamaño**: antes de sumar a un archivo de más de ~300 líneas o a una función de más de ~45, proponer dividirlo primero (los datos y dibujos no cuentan). Estar en el archivo dueño no basta.
   - **Estilos**: cada regla va en la sección de su tema, y un mismo aspecto (por ejemplo, "elegido") se escribe una sola vez.
7. **Sin restos.** Lo que quede sin uso se anota en "Ordenamiento pendiente" del mapa; retirarlo es estructural.
8. **Ordenar lo existente por tandas autorizadas**: Claude propone cada tanda (qué se mueve, riesgo, cómo volver atrás), solo con "sí" explícito, una por chat, sin cambiar lo que ven los usuarios y con prueba de equivalencia.
9. **Si el pedido choca con el orden** (la forma rápida exige una capa, un ancla o una copia), decirlo antes de construir y ofrecer la opción ordenada con su costo.
10. **El orden se mide, no se declara.** Mantener en el proyecto un script corto de revisión que compare con la versión anterior y liste: líneas repetidas entre archivos, estilos repetidos, nombres y estilos sin uso, archivos y funciones sobre el tope, y archivos que crecieron más de un 25%. Se corre antes de publicar cada cambio. No detecta copias con otros nombres: además se lee el cambio completo.
11. **Mirar el conjunto cada tanto.** Cada tres cambios publicados, y siempre antes de una etapa nueva, revisar el orden de todo el código y proponer una tanda si hace falta. Una tanda chica a tiempo cuesta mucho menos que una grande después.

Código comentado: cada archivo con una cabecera (qué cubre, qué define, qué lee y escribe, qué registra, advertencias) y un comentario por función. La cabecera se lee antes que el resto.

---

## 6. Probar

- **Pruebas que corren solas**: sin rutas de una sesión ni archivos fuera del proyecto (letras, imágenes, carpetas temporales). Comprobarlo corriéndolas desde una copia nueva o desde el respaldo descomprimido.
- Repartir las pruebas lentas en varios procesos.
- Verificación de sintaxis de todo archivo tocado.
- Prueba en navegador sin interfaz: flujo feliz, casos borde, celular y escritorio, sin errores nuevos de consola.
- **Prueba de equivalencia** (obligatoria al ordenar código o editar algo de lo que dependen otros; conviene crearla con las primeras versiones, no cuando ya hay que ordenar): un script guardado en el proyecto y reutilizable que abre la versión original y la cambiada con los mismos datos de prueba, fecha y azar fijos; recoge la salida de todas las vistas o funciones en cada rol, y compara clave por clave.
  - Correr siempre primero **original contra original**: debe dar idéntico. Si no, hay ruido (temporizadores, fechas reales) que arreglar en el script, no en el producto.
  - Si el cambio toca algo que los datos de prueba no activan, **ampliar el escenario antes** y comprobar que la marca aparece.
  - Normalizar la serialización cuando el cambio solo reescribe cómo se genera el mismo resultado.
  - Listar en el reporte las diferencias buscadas; cualquier otra es un error.
- **Honestidad**: decir qué no cubren las pruebas (p. ej., "no usa los datos reales").

---

## 7. Publicar

- Trabajar siempre sobre la **versión viva**: listar sus archivos y huellas (sha256) justo antes; otra sesión puede haber publicado entre medio.
- Copia de trabajo exacta: partir de un paquete verificado por huellas y bajar solo lo que difiera.
- Publicar solo lo cambiado, en modo parche. Preferir ediciones puntuales; generarlas con un script de diferencias **por líneas** que compruebe que aplicarlas reproduce el archivo byte a byte, en vez de escribirlas a mano.
- Una edición a la vez, encadenando la versión que devuelve la anterior; primero lo que declara, luego lo que usa; el archivo que carga los módulos al final.
- Verificar huellas después de publicar y anotar la versión resultante (sirve para volver atrás).
- Si una edición falla o el contenido no coincide con lo esperado: detenerse y consultar.

---

## 8. Respaldo por lotes

*Solo si el producto ya lo usan personas. Antes de eso basta con poder volver a la versión anterior.*

- Mantener una copia de respaldo del producto que **no** se toca en cada cambio.
- Cada cambio publicado se anota en "Lote pendiente" (fecha, archivos, documento del tema).
- Se sincroniza **solo cuando el dueño confirma que el lote funciona** y lo pide.
- Procedimiento: comparar huellas de ambos, copiar solo lo distinto en modo parche (nunca reemplazo ni borrado), conservar lo propio del respaldo (p. ej. su título), verificar huellas y anotar la versión.
- Para datos de usuarios: pedir al dueño que descargue un respaldo de datos antes de cualquier cambio que los toque.

---

## 9. Documentar sin multiplicar documentos

- La **fuente de verdad son los documentos**, no el historial de chats. Si un chat antiguo contradice un documento vigente, manda el documento.
- No crear documentos nuevos salvo que **ningún documento existente** pueda recibir la información, o que el dueño lo pida. Antes, buscar en el índice y en el proyecto dónde cabe.
- **El plan se mantiene corto**: qué se decidió, cuándo y qué falta. Los detalles de construcción, mediciones y pruebas van en el documento del tema o en el mapa, con un enlace desde el plan. Si una decisión ocupa más de unas 3 líneas, el detalle va en otra parte.
- No dar por decidido lo propuesto: pasa a "decidido" solo cuando el dueño lo dice.
- Cada cambio se escribe en el documento temático que corresponde, **reemplazando** lo obsoleto (no dejar la regla vieja al lado de la nueva).
- Si una regla reemplaza a otra, agregar la fila en la tabla del índice (tema · antigua y dónde · vigente y dónde).
- Si cambia la estructura del código, actualizar el mapa.
- Lo aprendido sobre las herramientas (qué funcionó, qué falló, costos reales) va en `forma-de-trabajo.md`, para no redescubrirlo.

---

## 10. Uso de los chats

- **Un chat por cambio.** Los chats largos cuestan más por mensaje y mezclan decisiones viejas con nuevas. Si aparece un pedido distinto, sugerir abrir otro.
- Las iteraciones del mismo cambio siguen en su chat.
- Ideas y diseño pueden ir en un chat de conversación; cuando hay decisión, pasa a un documento.
- Tareas de mantenimiento (sincronizar el respaldo) pueden ser un chat corto aparte.

---

## 11. Cierre de cada cambio

Chequeo:
- ¿Es una solución de fondo o un parche? Si quedó mediocre, descartarla y rehacerla desde cero con lo aprendido.
- ¿Quedó en su dueño (o es un tema nuevo con dueño registrado)?
- ¿Era acotado o estructural? Si era estructural, ¿hubo "sí" explícito?
- ¿Agregó capas, anclas, intercepciones o lógica copiada?
- ¿Qué arrojó el script de orden frente a la versión anterior? ¿Algún archivo o función pasó el tope? ¿Lo común quedó en su casa?
- ¿Toca revisión de conjunto (tres cambios desde la última, o viene una etapa nueva)?
- ¿Correspondía prueba de equivalencia? ¿Qué mostró?
- ¿Documento del tema, índice, mapa y comentarios al día? ¿Restos anotados? ¿Cambio anotado en el lote pendiente, si hay respaldo por lotes?
- ¿Cambió alguna condición de §1.3? ¿Quedaron muestras o copias fuera de su carpeta?

Reporte al dueño, en su idioma y sin jerga: qué cambió, dónde lo verá, qué se probó y qué no, un siguiente paso si lo hay, y una línea **"Orden:"** con lo medido, no con una impresión, incluido lo que quedó pendiente (p. ej., "editado en su archivo dueño; sin repeticiones nuevas; el archivo de misiones llegó a 310 líneas y propongo dividirlo antes del próximo cambio").