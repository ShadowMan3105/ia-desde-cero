# A Pedir información entre aplicaciones

TRAMO A / 00-08 MIN

Semana 9 · APIs y conexiones · Una clase de 60 minutos

Hoy vas a reconocer una petición, una respuesta, un permiso y un error. Al terminar podrás explicar qué ocurrió en una consulta simulada y decidir qué revisar antes de repetirla. No necesitas programar ni abrir una cuenta.

Una oficina ficticia quiere consultar si quedan carpetas en su almacén. Una persona puede mirar una pantalla; una aplicación puede pedir esa información a otra mediante una interfaz acordada. La conexión no significa que la segunda aplicación haga cualquier cosa que le pidamos.

Trabajaremos con tarjetas impresas. No usaremos claves, direcciones de servicios reales, datos personales ni conexiones activas. Dibujar una petición no concede acceso al almacén de una organización.

Mi punto de partida

¿Qué diferencia imaginas entre consultar cuántas carpetas quedan y pedir que se retiren diez?

Respuesta: ________________________________________

Respuesta: ________________________________________

Respuesta: ________________________________________

Recorrido: B entender la interfaz, C seguir una consulta, D revisar un ejemplo, E resolver otro caso, F interpretar fallos y G explicar lo aprendido. H propone práctica adicional.

# B Una interfaz con un acuerdo

TRAMO B / 08-18 MIN

API significa Application Programming Interface; en español, interfaz de programación de aplicaciones. Es una manera definida para que programas soliciten funciones o intercambien información. No es necesariamente una IA ni una pantalla para personas.

![Una aplicación envía una petición según el acuerdo de la API; un servicio devuelve una respuesta y puede exigir autorización.](../../assets/s09-b.svg)

Lee el dibujo de izquierda a derecha. La aplicación prepara lo que quiere consultar. La interfaz establece cómo pedirlo y cómo interpretar la respuesta. El servicio comprueba lo necesario y responde. A veces devuelve un error.

Imagina un formulario con campos conocidos: artículo, cantidad disponible y fecha de consulta. La comparación ayuda, pero una API puede hacer mucho más que rellenar formularios.

El acuerdo también puede distinguir consultar y modificar. Que una aplicación pueda leer existencias no implica que pueda cambiar pedidos.

Señala en la imagen quién pide y quién responde. Rodea el lugar donde revisarías qué operaciones acepta el servicio.

Respuesta: ________________________________________

Respuesta: ________________________________________

Respuesta: ________________________________________

Una conexión necesita alcance claro: qué información, qué finalidad y qué acciones están autorizadas. Los servicios pueden tener límites y costes; revisa sus condiciones antes de conectarlos.

# C Cuatro preguntas para seguir la consulta

TRAMO C / 18-26 MIN

No memorices código. Sigue cuatro preguntas: ¿qué se pide?, ¿a quién?, ¿con qué permiso? y ¿qué contestó?

![Cuatro tarjetas: petición de lectura, destino simulado, permiso limitado y respuesta con datos y fecha.](../../assets/s09-c.svg)

Nuestra tarjeta de práctica dice: «Consultar existencias del artículo CAR-01 en Almacén Aula; sólo lectura». Almacén Aula es un servicio ficticio. Leer significa obtener información; modificar significa cambiarla.

Una respuesta útil necesita contexto. «18» no basta: ¿18 qué?, ¿de qué artículo?, ¿en qué fecha? Tampoco debemos confundir el momento de la consulta con el momento de actualización de los datos.

Las credenciales demuestran alguna identidad o acceso; los permisos determinan el alcance permitido. No escribas claves reales en prompts, ejercicios, imágenes o repositorios. Hoy representaremos el permiso con una tarjeta que dice «lectura autorizada».

En el dibujo, subraya el artículo y el alcance. Anota un dato que debería acompañar a la cantidad para poder usarla.

Respuesta: ________________________________________

Respuesta: ________________________________________

Respuesta: ________________________________________

Pedir menos información reduce exposición innecesaria. Para contar carpetas no necesitamos nombres ni correos del personal.

# D Una respuesta correcta no reserva material

TRAMO D / 26-35 MIN

Ejemplo resuelto · Interfaz simulada; no es una captura real

Fuente del caso: la aplicación está autorizada para consultar existencias de CAR-01. No tiene permiso para reservar ni modificar. La consulta se realiza el 12 de mayo ficticio a las 10:00.

![Pantalla simulada con la petición de CAR-01, estado 200, 18 carpetas actualizadas a las 09:45 y ausencia de reserva.](../../assets/s09-d.svg)

Petición: consultar CAR-01.
Respuesta: estado 200; artículo CAR-01; existencias 18 unidades; actualizado a las 09:45.

En este servicio simulado, 200 indica que la consulta se atendió correctamente. Los datos permiten decir: «La respuesta informa 18 carpetas, actualizadas a las 09:45». No permiten afirmar que siguen disponibles a cualquier hora ni que ya reservamos diez.

Borrador con error: «Ya aparté diez carpetas para el equipo».
Corrección: «La consulta informa 18 carpetas. No se ha realizado una reserva».

Señala en la pantalla qué respalda la cantidad y qué respalda la hora. Explica por qué ninguna tarjeta demuestra una reserva.

Respuesta: ________________________________________

Respuesta: ________________________________________

Respuesta: ________________________________________

Un estado técnico satisfactorio debe interpretarse junto con la operación y el contenido recibido.

# E Reconstruye otra consulta

TRAMO E / 35-50 MIN

Práctica S9 A · 3 minutos leer, 7 resolver y 5 revisar

Caso ficticio: el equipo necesita conocer las existencias de SOB-02, sobres tamaño grande. La aplicación sólo puede consultar inventario. No puede crear pedidos.

Tarjeta 1. Petición: consultar SOB-02 en Almacén Aula.
Tarjeta 2. Respuesta: estado 200; artículo SOB-02; 24 paquetes; 25 sobres por paquete; actualizado el 15 de mayo ficticio a las 08:30.
Tarjeta 3. Nota de una IA: «Hay 24 sobres y ya pedí 100 más».

Entrega una ficha con estas cuatro partes:

1. Petición, destino y permiso utilizado.
2. Dos afirmaciones de la nota que necesitan corrección y su evidencia.
3. Una frase corregida que conserve cantidad, unidad y actualización.
4. Una acción que queda fuera del permiso.

Respuesta: ________________________________________

Respuesta: ________________________________________

Respuesta: ________________________________________

Si calculas el número total de sobres, muestra la operación y aclara que es una cantidad derivada de la respuesta.

En pareja, revisen si la ficha diferencia una consulta realizada de una compra o un pedido. Tener información suficiente para proponer una acción no equivale a haberla realizado.

# F El error también informa

TRAMO F / 50-56 MIN

Lee el mensaje y la documentación del servicio; no cambies permisos ni repitas acciones a ciegas.

HTTP significa Hypertext Transfer Protocol: protocolo de transferencia de hipertexto. Son reglas para intercambiar peticiones y respuestas en la web. Algunas APIs usan HTTP.

![Tres resultados de una consulta: 403 acceso no permitido, 429 límite temporal y tiempo agotado con resultado desconocido.](../../assets/s09-f.svg)

En este ejercicio:

- 403: el servicio rechazó el acceso solicitado. Revisar el alcance autorizado; no buscar cómo saltarlo.
- 429: se alcanzó un límite de solicitudes. Revisar la espera indicada por el servicio.
- Tiempo agotado: no llegó respuesta a tiempo. No demuestra por sí solo éxito ni fracaso.

El significado completo depende de la API. Un fallo de red puede no devolver un código.

Clasifica sin ejecutar:

A. Una consulta devuelve 403. ¿Qué revisarías primero?
B. Un pedido tarda demasiado y no sabemos si se creó. ¿Qué comprobarías antes de repetirlo?

Respuesta: ________________________________________

Respuesta: ________________________________________

Respuesta: ________________________________________

Marca en el gráfico la tarjeta que deja un resultado incierto. Repetir una acción de escritura podría duplicar un pedido. Una consulta de lectura también debe respetar límites y permisos.

# G Explica lo que realmente ocurrió

TRAMO G / 56-60 MIN

Salida S9 · Puedes consultar tus notas

No evaluamos si recuerdas números de códigos. Evaluamos si sabes separar el encargo, el acceso y la evidencia.

1. Explica una API a una persona que no programa, usando el caso del almacén.
2. Una respuesta informa «6 cajas, actualizadas ayer». ¿Qué podrías afirmar y qué no darías por hecho?
3. Si un programa puede leer un inventario, ¿qué necesitarías comprobar antes de pedirle que lo cambie?

Respuesta: ________________________________________

Respuesta: ________________________________________

Respuesta: ________________________________________

Mi evidencia de hoy

Conservo la ficha S9 A con la petición, el permiso, la respuesta interpretada y una corrección respaldada por datos. Otra persona debería poder seguir mi explicación sin abrir ninguna aplicación.

Una pregunta que llevaría al responsable de una conexión real:

Respuesta: ________________________________________

Respuesta: ________________________________________

Respuesta: ________________________________________

Para el trabajo cotidiano, empieza por saber qué operación necesitas y qué datos son imprescindibles. No pegues una clave para «ver si funciona». La configuración de accesos debe seguir el procedimiento autorizado de la organización.

# H Practica una consulta sin conectarte

TRAMO H / FUERA DE LOS 60 MINUTOS

Práctica sugerida · 25 minutos · Papel o documento local

Nuevo caso ficticio. La consulta de CAJ-03 sólo permite leer. Devuelve: estado 200; 7 cajas; 12 archivadores por caja; actualización del 18 de mayo ficticio a las 16:00. Una nota propone: «Hay 7 archivadores; ya reservé tres cajas».

5 minutos: dibuja aplicación, API y servicio. Rotula una flecha de petición y otra de respuesta.
10 minutos: prepara una ficha con operación, permiso, datos recibidos, corrección de la nota y un dato que convendría volver a comprobar antes de decidir.
5 minutos: agrega una variante: no llega respuesta. Explica qué sabes y qué queda incierto.
5 minutos: revisa tu trabajo.

Entregable: una página con dibujo y ficha, sin claves ni conexiones reales.

Autoevaluación: ¿diferencié cajas y archivadores?, ¿conservé la fecha?, ¿evité presentar una reserva como realizada?, ¿expliqué la incertidumbre?

Prompt tutor: «Revisa mi ficha usando sólo estos datos ficticios. Hazme una pregunta y dame una pista antes de mostrar una respuesta. No ejecutes acciones ni pidas credenciales».


---

[Volver al programa](../../README.md) · [Fuentes oficiales](../../FUENTES.md) · [PDF de esta clase](../../pdf/semana-09-estudiante.pdf)
