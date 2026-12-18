# A Abrir una consulta entre aplicaciones

TRAMO A / 00-08 MIN

Semana 9 · Estudiante página A · Objetivo observable: reconstruir petición, respuesta, permiso y resultado de una consulta simulada.

00-02 · Presenta el propósito

«Hoy vamos a mirar lo que ocurre cuando una aplicación pide información a otra. No tendrán que programar. Al terminar podrán explicar qué se pidió, qué contestó el servicio y qué no ocurrió, aunque una respuesta suene convincente.»

Entrega el cuaderno y prepara tarjetas de papel. No abras configuraciones, cuentas, credenciales ni herramientas conectadas. Toda la secuencia funciona con las tarjetas del material.

02-05 · Activa una diferencia cotidiana

«Una oficina quiere saber cuántas carpetas quedan. ¿Es lo mismo consultar el número que retirar diez del almacén? Escriban una diferencia y compartan dos ejemplos.»

Esperado: consultar obtiene información; retirar, reservar o modificar produce otro efecto. Si responden «todo se hace desde la computadora», pregunta por el cambio en el almacén, no por el dispositivo.

05-07 · Acuerda el alcance

«Almacén Aula será nuestro servicio inventado. No vamos a poner nombres reales ni claves. Una tarjeta de permiso representa una autorización dentro del caso; no nos da autorización sobre ninguna organización.»

Pregunta: «¿Una conexión autoriza cualquier operación?» Esperado: no; hay que conocer su alcance.

07-08 · Orienta

«Seguiremos las letras del cuaderno. Primero aprenderemos la palabra API; después examinaremos una respuesta y ustedes resolverán otra consulta. Si una palabra resulta técnica, pidan un ejemplo. El resultado de hoy será una ficha que se pueda entender sin computadora.»

# B Explicar qué es una API

TRAMO B / 08-18 MIN

Estudiante página B · Utiliza el visual s09-b.

08-11 · Desarrolla el término

«API reúne las palabras Application Programming Interface. En español: interfaz de programación de aplicaciones. Es una manera definida para que un programa pida una función o información a otro. No significa inteligencia artificial. Muchas conexiones entre aplicaciones existen sin usar un modelo de IA.»

Señala las partes del visual. «Aquí está quien pide, aquí el acuerdo de la interfaz y aquí el servicio que responde. El acuerdo define qué operaciones existen y cómo interpretar lo que llega.»

11-14 · Usa una comparación limitada

«Imaginen un formulario con campos conocidos. Si el campo dice artículo, no ponemos cualquier instrucción. La comparación ayuda a entender un formato acordado; una API puede ofrecer muchas funciones y no tiene que mostrar un formulario en pantalla.»

Pregunta: «¿La API es necesariamente el lugar donde una persona hace clic?» Esperado: no; es una interfaz para programas.

14-17 · Comprueba con el dibujo

«Señalen quién solicita la información y quién responde. ¿Dónde buscaríamos qué operaciones admite el servicio?» Esperado: en el acuerdo o documentación de la API.

Si alguien dice que la API «conoce todo», recuerda que sólo ofrece funciones y datos del servicio según su diseño y permisos. No necesita memorizar arquitectura.

17-18 · Cierra la idea

«Tener una conexión no equivale a poder hacer cualquier cosa. En el almacén podremos consultar existencias sin tener permiso para cambiarlas. Vamos a leer una consulta con cuatro preguntas sencillas.»

# C Seguir petición permiso y respuesta

TRAMO C / 18-26 MIN

Estudiante página C · Visual s09-c y tarjeta «lectura autorizada».

18-20 · Lee el caso literalmente

«La petición dice: consultar existencias del artículo CAR-01 en Almacén Aula; sólo lectura. Vamos a preguntar qué se pide, a quién, con qué permiso y qué contestó. Estas preguntas sirven aunque no sepamos escribir código.»

Señala cada tarjeta. Identifica CAR-01 como un código de artículo ficticio, no una clave de acceso.

20-23 · Distingue acceso y alcance

«Una credencial puede demostrar identidad o acceso. El permiso establece qué se puede hacer. Tener acceso no demuestra que podamos modificar todo. Hoy la tarjeta “lectura autorizada” sustituye cualquier configuración real. No introduciremos claves en conversaciones, archivos o repositorios.»

Pregunta: «Para contar carpetas, ¿necesitamos nombres y correos del personal?» Esperado: no. La petición debe usar sólo los datos necesarios.

23-25 · Examina el contexto de una cifra

«Si sólo recibimos 18, ¿podemos utilizarlo sin preguntar nada?» Esperado: faltan artículo, unidad y fecha. «La hora en que pregunto y la hora en que se actualizaron las existencias pueden ser distintas.»

Respuesta al ejercicio: cualquier dato pertinente, como artículo, unidad, fecha de actualización o ubicación si el servicio maneja varios almacenes. No exigir todos a la vez.

25-26 · Transición

«Subrayen artículo y alcance. Con esas piezas podremos leer una respuesta sin convertir una consulta en una reserva. Pasen al ejemplo de la página D.»

Apoyo: permite señalar tarjetas en lugar de escribir; evalúa la distinción conceptual.

# D Leer una respuesta sin inventar una acción

TRAMO D / 26-35 MIN

Estudiante página D · Visual s09-d · Ejemplo resuelto compartido.

26-28 · Establece la fuente

«La consulta se hace el 12 de mayo ficticio a las diez. Sólo tenemos permiso de lectura para CAR-01. La pantalla es una ilustración docente, no la evidencia de una conexión real.»

Lee la respuesta: «Estado 200; CAR-01; 18 unidades; actualizado a las 09:45».

28-31 · Interpreta cada dato

«En este caso 200 indica que la consulta se atendió correctamente. La cantidad y la unidad dicen 18 carpetas. La actualización es de las 09:45, quince minutos antes de la consulta. ¿Qué demostraría una reserva? Necesitaríamos una operación y una confirmación de reserva; aquí no existen.»

Pregunta: «¿Podemos asegurar que a las cinco de la tarde quedarán las mismas 18?» Esperado: no. Una consulta representa la información disponible en ese momento, no una promesa futura.

31-33 · Corrige la nota

«La frase “ya aparté diez carpetas” añade una acción que no se hizo. La corregimos: “La consulta informa 18 carpetas. No se ha realizado una reserva”. No necesitamos simular una reserva para aprender esta diferencia.»

33-35 · Vincula visual y evidencia

«Señalen cantidad y hora en la pantalla. Expliquen por qué ninguna tarjeta demuestra que se apartó material.» Esperado: petición de lectura, sin operación de reserva ni recibo de esa acción.

Error común: interpretar cualquier estado satisfactorio como éxito de la tarea de negocio completa. Regresa al verbo exacto de la petición: consultar. «Ahora tendrán un artículo distinto; no arrastren las unidades del ejemplo.»

# E Acompañar la ficha de sobres

TRAMO E / 35-50 MIN

Estudiante página E · Evidencia: ficha S9 A. Las respuestas de esta guía pueden consultarse; pide justificar y aplicar una variante.

35-38 · Lee sin resolver

«SOB-02 son sobres tamaño grande. Sólo está permitida la lectura. Lean las tres tarjetas y separen lo que proviene de la respuesta de lo que afirma la nota de IA.»

38-45 · Trabajo individual o en pareja

«Entreguen cuatro partes: petición y permiso, dos correcciones con evidencia, frase corregida y una acción fuera del permiso. Si calculan un total, escriban cómo lo obtuvieron.»

Apoyo gradual: «¿Qué palabra aparece inmediatamente después de 24? ¿La tarjeta dice sobres o paquetes? ¿Dónde está la confirmación de un pedido?» No des las dos correcciones antes de que intenten localizar respaldo.

45-50 · Revisa la evidencia

Clave: consultar SOB-02 en Almacén Aula con permiso de lectura. La respuesta dice 24 paquetes, no 24 sobres. No hay un pedido de 100 ni permiso para crearlo. Son 24 × 25 = 600 sobres, cantidad calculada a partir de los paquetes, no un dato adicional recibido.

Respuesta válida: «La consulta informa 24 paquetes de 25 sobres, actualizados el 15 de mayo a las 08:30. Equivalen a 600 sobres según esos datos. No se ha creado un pedido».

Fuera de alcance: crear, modificar o enviar un pedido, o alterar existencias.

Criterios: diferencia unidad y cantidad; conserva actualización; distingue lectura de acción; respalda correcciones. Variante oral para verificar comprensión: «Si cada paquete tuviera 20, ¿qué cambiaría y qué seguiría sin autorizarse?» Esperado: 480 sobres; crear pedidos continúa fuera del permiso.

# F Razonar ante fallos e incertidumbre

TRAMO F / 50-56 MIN

Estudiante página F · Visual s09-f · Ninguna conexión real.

50-52 · Lee las tarjetas

«Un error aporta información, pero no explica toda la causa. HTTP significa Hypertext Transfer Protocol: protocolo de transferencia de hipertexto. Son reglas para intercambiar peticiones y respuestas en la web. En APIs que usan HTTP, 403 indica acceso rechazado y 429 un límite de solicitudes. Tiempo agotado significa que no recibimos respuesta a tiempo; no es un código HTTP.»

«En un sistema real hay que leer el mensaje y la documentación. No todos los fallos de red incluyen un código. No solucionamos un rechazo inventando permisos, usando otra cuenta o buscando una ruta para saltarlo.»

52-54 · Plantea las dos decisiones

«A: una consulta devuelve 403. ¿Qué revisamos primero? B: un pedido tarda demasiado. No sabemos si se creó. ¿Qué comprobamos antes de repetirlo?»

Clave A: destino y operación solicitados, mensaje recibido y alcance autorizado; acudir al responsable si falta acceso. No ampliar permisos por cuenta propia.

Clave B: buscar el estado o registro del pedido mediante una vía autorizada y determinar si se realizó. Repetir una escritura con resultado incierto puede duplicarla. En clase sólo se explica; no se crea ningún pedido.

54-56 · Cierra el gráfico

«Marquen tiempo agotado como resultado incierto. No podemos escribir “falló y no pasó nada” ni “terminó bien” sin otra evidencia. Ante 429 seguiríamos la espera indicada y las instrucciones del servicio, sin repetir sin límite.»

Error común: convertir reintentar en una regla automática para todo. Pide distinguir leer y modificar. «El siguiente tramo recoge una explicación en sus palabras, no una prueba de códigos numéricos.»

# G Recoger una explicación verificable

TRAMO G / 56-60 MIN

Estudiante página G · Evidencia breve de salida S9.

56-57 · Presenta el criterio

«Pueden consultar el material. No tienen que recordar códigos. Quiero saber si pueden explicar el intercambio y reconocer lo que la evidencia permite afirmar.»

57-59 · Recoge tres respuestas

Clave 1: una API es una interfaz acordada para que aplicaciones soliciten funciones o información; en el ejemplo, una aplicación consulta existencias y recibe una respuesta del almacén. Acepta lenguaje cotidiano si diferencia quien pide, la interfaz y quien responde.

Clave 2: la fuente informa seis cajas, con actualización de ayer. No conocemos necesariamente existencias actuales, cantidad de piezas por caja ni una reserva. Debe conservarse la unidad y el límite temporal.

Clave 3: comprobar la operación requerida, el permiso específico, la autorización del usuario u organización y los datos/destino. Poder leer no concede permiso para cambiar.

59-60 · Conecta con el trabajo posterior

«Conserven la ficha: deberá permitir que otra persona vea qué se pidió y qué se demostró. Anoten una pregunta que llevarían a quien administra una conexión real. Si no saben quién es esa persona, esa es una buena duda para aclarar antes de usarla.»

Registra logrado, con apoyo o nueva práctica. Si alguien cree que una clave visible se puede reutilizar libremente, corrige de inmediato sin pedirle mostrarla. La opción de papel sigue siendo suficiente.

Tiempo total: 8 + 10 + 8 + 9 + 15 + 6 + 4 = 60 minutos. H ocurre después de la sesión.

# H Orientar la práctica adicional

TRAMO H / FUERA DE LOS 60 MINUTOS

Estudiante página H · 25 minutos sugeridos · Entregable de una página.

«La práctica usa otro artículo y otra unidad. No conecten aplicaciones. Dibujen el intercambio, escriban una ficha y expliquen qué cambia cuando no llega una respuesta.»

Secuencia prevista: cinco minutos para el dibujo, diez para la ficha, cinco para la variante de incertidumbre y cinco para autoevaluar. Puede hacerse íntegramente en papel. Si se usa tutor, sólo se comparten los datos ficticios y el trabajo propio en una herramienta autorizada.

Clave de revisión: CAJ-03 devuelve siete cajas con doce archivadores por caja; son 84 archivadores por cálculo. La actualización es el 18 de mayo a las 16:00. La afirmación «siete archivadores» confunde unidades; la reserva de tres cajas no tiene evidencia y excede lectura.

Una corrección posible: «La consulta informa siete cajas de doce archivadores, actualizadas el 18 de mayo a las 16:00. No se ha realizado una reserva». Puede agregarse el total calculado con su operación.

En la variante de tiempo agotado, el estudiante debe decir que no recibió confirmación. No debe inventar una cantidad ni asumir que una acción terminó. Si la variante sigue siendo de lectura, no existe una reserva que repetir.

Devuelve retroalimentación con una pista: «Revisa la palabra que acompaña al siete» o «Señala la evidencia de la reserva». Luego pide una corrección propia.

Transferencia opcional: cambiar a cinco cajas de ocho y explicar 40 archivadores conserva el método. No califiques la memorización de siglas ni la velocidad de escritura.


---

[Volver al programa](../../README.md) · [Fuentes oficiales](../../FUENTES.md) · [PDF de esta clase](../../pdf/semana-09-maestro.pdf)
