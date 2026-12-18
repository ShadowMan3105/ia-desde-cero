# A Presentar un flujo que pueda explicarse

TRAMO A / 00-08 MIN

Semana 10 · Estudiante página A · Objetivo observable: dibujar y probar un flujo con datos incompletos, umbral y repetición.

00-02 · Abre con el resultado

«Hoy diseñarán una automatización y demostrarán su recorrido con cuatro entradas. No vamos a activarla. Una automatización puede ahorrar trabajo repetido, pero si una regla está mal, también puede repetir un error.»

Materiales: cuaderno, lápices y cuatro tarjetas. La computadora es opcional. No crees cuentas, conectes credenciales ni abras flujos existentes del trabajo.

02-05 · Recupera experiencia cotidiana

«Piensen en una tarea repetida. ¿Qué dato conviene revisar antes de hacerla una y otra vez? Anoten una idea sin información real.»

Esperado: identificador, cantidad, destinatario, fecha, permiso o campos completos. Retoma dos ideas y señala que una regla debe poder explicarse.

05-07 · Define el entorno del aula

«n8n permite organizar pasos mediante nodos y conexiones. Hoy los nodos serán cajas en papel. No tendremos servicios conectados ni nodos de envío. Toda salida será una propuesta para revisar, nunca una compra.»

Si alguien trae un flujo de producción, pide no abrirlo ni ejecutarlo. Usa el caso ficticio de la guía; no improvises cambios sobre sistemas reales.

07-08 · Anticipa la evidencia

«Al final necesitaremos dos cosas: el dibujo y un registro que diga qué pasó con cada entrada. Un diagrama sin pruebas no nos permite asegurar cómo trataría una repetición. Pasen al visual de la página B.»

# B Explicar nodos y conexiones

TRAMO B / 08-18 MIN

Estudiante página B · Visual s10-b.

08-11 · Recorre el dibujo

«Un flujo es una secuencia de pasos conectados. Un nodo representa un paso. El disparador indica cuándo empezar. Hoy comenzamos manualmente una prueba; no recibiremos correos ni eventos reales.»

«Los datos de entrada describen una solicitud. La regla elige un camino. La revisión permite examinar la propuesta. La salida registra lo ocurrido en la simulación.»

11-14 · Separa automatización e IA

«Una automatización no tiene que usar IA. Si una cantidad supera diez, podemos elegir un camino con una regla explícita. Un modelo podría ayudar con otras tareas, pero añadirlo no sustituye controles ni convierte el resultado en verdad.»

Pregunta: «¿Hace falta que un modelo decida cuánto es mayor que diez?» Esperado: no; una comparación definida basta.

14-17 · Usa el visual como prueba

«Rodeen el lugar donde comprobamos la cantidad. Señalen dónde termina nuestro proceso. ¿El dibujo tiene un paso que compra o envía?» Esperado: termina en salida simulada, sin acciones externas.

Si alguien llama nodo a toda la aplicación, apunta a una sola caja: «Este es un paso; la herramienta organiza el conjunto». No exijas reproducir nombres exactos de nodos de una versión concreta.

17-18 · Transición

«Antes de dibujar más cajas, necesitamos definir qué decisiones tomar. Un flujo no adivina qué significa una solicitud repetida. Escribiremos las reglas de nuestro caso y después seguiremos exactamente su orden.»

# C Fijar un orden de reglas

TRAMO C / 18-26 MIN

Estudiante página C · Visual s10-c · Caso ficticio Mesa Papel.

18-20 · Lee los campos

«Cada solicitud trae identificador y cantidad. SOL-11 identifica una solicitud, no una persona ni una contraseña. Nuestro registro empieza vacío. Durante la prueba anotaremos identificadores vistos y resultados.»

20-23 · Recorre las reglas

«Primero comprobamos que existan ambos campos. Si falta alguno, el caso queda incompleto. Después buscamos el identificador en el registro. Si ya apareció, no preparamos otra propuesta. Si es nuevo, aplicamos la cantidad: de uno a diez, propuesta simple; más de diez, revisión especial. Cero, negativos u otros valores inadecuados requieren revisión por dato inválido.»

Aclara que las cantidades de los casos son números enteros de carpetas. Una entrada incompleta no continúa hasta recibir información suficiente en una nueva prueba controlada.

23-25 · Comprueba el orden

«¿Por qué buscamos repetidas antes de preparar la propuesta?» Esperado: para no preparar dos propuestas de la misma solicitud. «¿Dos solicitudes distintas de cuatro carpetas son necesariamente duplicadas?» Esperado: no; se compara identificador.

«Guardar este registro en papel sirve para la simulación. Un sistema real necesita un mecanismo diseñado y probado para conservarlo entre ejecuciones; escribir “evita duplicados” no lo implementa.»

25-26 · Transición

«Diez es el umbral ficticio de esta oficina. No es una regla de n8n ni una recomendación para todos. Vamos a comprobar cómo funciona con una solicitud que aparece dos veces.»

# D Mostrar una repetición con evidencia

TRAMO D / 26-35 MIN

Estudiante página D · Visual s10-d · Ejemplo resuelto visible.

26-28 · Prepara dos tarjetas iguales

«Las dos entradas dicen SOL-11, cuatro carpetas. Son dos llegadas de la misma solicitud. Empezamos con registro vacío.»

Muestra la primera tarjeta y recorre las reglas en voz alta: «Hay identificador y cantidad. El identificador no aparece. Cuatro está entre uno y diez. Preparamos una propuesta simple pendiente de revisión y registramos SOL-11.»

28-31 · Procesa la repetición

«Llega la segunda tarjeta. Los campos están completos, pero SOL-11 ya aparece. La marcamos repetida y no preparamos otra propuesta. El registro permite explicar por qué.»

Pregunta: «¿Cuántas entradas llegaron y cuántas propuestas se prepararon?» Esperado: dos entradas y una propuesta. «¿Cuántas compras hicimos?» Esperado: ninguna.

31-33 · Examina el visual

«Señalen la segunda fila de la pantalla simulada. Esa fila respalda que detectamos una repetición. Si sólo contáramos entradas, podríamos informar dos propuestas equivocadamente.»

Aclara que la pantalla fue creada para enseñar; no muestra un resultado de ejecución real.

33-35 · Agrega un límite útil

«Si SOL-12 también pidiera cuatro carpetas, sería otra solicitud. Si volviera SOL-11 con una cantidad distinta, tendríamos un conflicto que revisar. No reemplazaríamos silenciosamente el dato anterior ni produciríamos otra propuesta sin resolverlo.»

Error común: buscar duplicados sólo por cantidad o por texto parecido. Vuelve al identificador. «Ahora usarán un registro vacío nuevo. No copien SOL-11 a su práctica.»

# E Facilitar una prueba de cuatro entradas

TRAMO E / 35-50 MIN

Estudiante página E · Entregable: diagrama y registro S10 A.

35-38 · Prepara la prueba

«Lean SOL-21 con seis, SOL-22 sin cantidad, SOL-21 con seis otra vez y SOL-23 con catorce. El orden importa. Dibujen controles y caminos antes de anotar resultados.»

38-45 · Acompaña sin sustituir el recorrido

«En cada línea escriban entrada, comprobación importante, resultado y motivo. No basta poner bien o mal. Señalen la regla que corresponde.»

Apoyo: permite mover tarjetas sobre un diagrama impreso. Pregunta «¿aparece ya ese identificador?» antes de explicar la repetición. Si falta tiempo, acepta flechas a mano y frases cortas.

45-50 · Revisa y aplica variante

Clave del registro:

- SOL-21, seis: completa, nueva, de uno a diez; propuesta simple.
- SOL-22, sin cantidad: incompleta; detener y pedir aclaración.
- SOL-21, seis: repetida; no preparar otra propuesta.
- SOL-23, catorce: completa, nueva, mayor de diez; revisión especial.

Resultado: una propuesta simple, una solicitud incompleta y una para revisión especial; además, una entrada repetida. Ninguna compra ni envío.

Variante oral: si SOL-23 cambia a ocho en una nueva prueba desde registro vacío, produciría propuesta simple. Las otras tres entradas mantienen sus resultados. Se restablece catorce para la entrega original.

Evalúa aplicación, no memorización de la clave. Pide explicar un cambio de entrada y señalar la línea que lo respalda. Si la guía está disponible, sigue siendo necesario justificar el recorrido. La evidencia es el conjunto de diagrama, registro y explicación.

# F Separar muestra y seguridad

TRAMO F / 50-56 MIN

Estudiante página F · Visual s10-f.

50-52 · Aclara pinned data

«En n8n, pinned data significa datos de prueba fijados para reutilizar una muestra durante pruebas. Los datos fijados no se usan en ejecuciones de producción. No es una barrera de seguridad. No elimina credenciales, no revoca permisos ni garantiza que otros nodos no actúen.»

«Por eso nuestra actividad no usa conexiones, credenciales, nodos de envío ni activación. El papel es suficiente. No abran un flujo real para comprobar si fijar datos lo vuelve seguro.»

52-54 · Resuelve las situaciones

Pregunta A: «Fijé datos y dejé conectado un nodo de envío. ¿Es seguro por ese motivo?» Clave: no; fijar una muestra no impide efectos externos de otros pasos. La actividad debe permanecer aislada, sin ese nodo ni conexiones operativas.

Pregunta B: «Una compra quedó sin respuesta. ¿La repetimos?» Clave: primero comprobar el resultado de la operación anterior mediante una vía autorizada. La incertidumbre no demuestra que no se haya realizado; repetir puede duplicar el cargo o pedido.

54-56 · Cierra con límites comprobables

«Los reintentos necesitan condiciones, límites y controles. No son siempre adecuados. La detección de repetidas del papel tampoco garantiza que un flujo real conserve un registro entre ejecuciones.»

Pide señalar en el gráfico la muestra de datos y el límite efectivo del aula. Corrige la frase «modo de prueba significa imposible causar cambios»: la seguridad depende de la configuración y del aislamiento real, no de la etiqueta.

«Lleven esta distinción a su explicación final: datos simulados y capacidad de actuar son asuntos distintos.»

# G Evaluar el recorrido y cerrar

TRAMO G / 56-60 MIN

Estudiante página G · Salida S10, con el diagrama a la vista.

56-57 · Pide una explicación breve

«Elijan la cuarta entrada. Expliquen por dónde pasa y señalen la línea que respalda su respuesta. Pueden usar las reglas; no estamos evaluando memoria.»

Clave: SOL-23 tiene cantidad catorce e identificador nuevo, pasa control de campos y repetidas, supera diez y queda para revisión especial. No produce una compra.

57-59 · Revisa los dos límites

Pregunta 1: evidencia de que SOL-21 no produjo dos propuestas. Esperado: primera línea con propuesta simple y tercera marcada repetida sin otra propuesta; identificador comparado con el registro.

Pregunta 2: diferencia entre muestra fijada y límite de acción. Esperado: la muestra facilita repetir datos de prueba; el aislamiento y la ausencia de conexiones/credenciales/pasos externos limitan efectos en esta actividad. Fijar datos por sí solo no hace eso.

59-60 · Conserva evidencia

«Guarden diagrama y registro. Una mejora útil podría ser aclarar qué ocurre con cero, con datos que faltan o con un identificador repetido que trae otra cantidad. H les propone precisamente esa última situación.»

Registra logrado, con apoyo o nueva práctica según explicación y evidencia. Si alguien cuenta la repetida como nueva propuesta, vuelve a una sola tarjeta y al registro; no pide repetir toda la clase.

«La puesta en producción requeriría otro trabajo, con responsables y permisos. Esta clase termina en un diseño probado con casos ficticios.»

Distribución: A 8, B 10, C 8, D 9, E 15, F 6 y G 4 minutos; total 60.

# H Revisar una entrada contradictoria

TRAMO H / FUERA DE LOS 60 MINUTOS

Estudiante página H · 25 minutos sugeridos · Diagrama más cinco líneas de registro.

«En casa o entre sesiones, prueben un caso nuevo sin abrir conexiones. Dedicarán cinco minutos al diagrama, diez a cuatro entradas, cinco a una contradicción y cinco a revisar.»

Clave de las primeras cuatro entradas, con registro vacío: SOL-31 y dos carpetas produce propuesta simple. SOL-32 y cero queda para revisión por dato inválido. SOL-33 y once necesita revisión especial. SOL-31 y dos otra vez se marca repetida sin segunda propuesta.

Quinta entrada: SOL-31 con nueve contradice los datos de la solicitud original. Una solución válida agrega una comparación de cantidad cuando ya existe el identificador: misma cantidad, repetida; cantidad distinta, «repetición con datos diferentes: revisar». Se conserva el original y no se genera otra propuesta automáticamente.

No exijas implementar almacenamiento ni nombres concretos de nodos. Evalúa que la persona pueda explicar por qué no sobrescribiría el primer registro. La pregunta útil es «¿cómo sabríamos si cambió la solicitud o llegó un dato equivocado?».

Retroalimentación con pista: «Busca qué dato identifica la solicitud» o «Compara la cantidad nueva con la que conservaste». Pide mejorar una línea antes de mostrar una solución.

Variante para quien termina pronto: dos identificadores diferentes con la misma cantidad. Deben pasar como solicitudes distintas si cumplen el resto de reglas. La práctica termina con evidencia escrita; no se convierte en una invitación a publicar o activar un flujo.


---

[Volver al programa](../../README.md) · [Fuentes oficiales](../../FUENTES.md) · [PDF de esta clase](../../pdf/semana-10-maestro.pdf)
