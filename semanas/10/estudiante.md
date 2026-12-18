# A Diseñar una automatización sin activarla

TRAMO A / 00-08 MIN

Semana 10 · Automatizaciones con n8n · Una clase de 60 minutos

Una automatización ejecuta pasos definidos cuando ocurre una condición. Puede ayudar con tareas repetidas, pero también repetir un error muchas veces. Hoy aprenderás a dibujar un flujo, probarlo con casos ficticios y mostrar qué pasa con una repetición o un dato incompleto.

n8n es una herramienta para organizar flujos de trabajo mediante nodos y conexiones. Un nodo representa un paso. No hace falta instalarla para aprender a diseñar un flujo.

Trabajaremos en papel con una simulación de solicitudes de material. No conectaremos correo, bases de datos ni credenciales. No activaremos flujos ni incluiremos nodos de envío. Todos los resultados serán propuestas para revisar.

Mi punto de partida

Piensa en una tarea repetida. ¿Qué dato debería comprobarse antes de repetirla automáticamente?

Respuesta: ________________________________________

Respuesta: ________________________________________

Respuesta: ________________________________________

Al terminar entregarás un diagrama y un registro de prueba. El registro mostrará entradas y resultados concretos: un dibujo bonito, por sí solo, no demuestra que el proceso esté bien definido.

# B Las partes de un flujo

TRAMO B / 08-18 MIN

Un flujo combina un inicio y varios pasos. El disparador señala cuándo comienza. Los datos son la información de entrada. Una regla decide por qué camino continuar. La salida muestra el resultado de esos pasos.

![Flujo con inicio manual, datos ficticios, regla de cantidad, revisión de una propuesta y salida simulada.](../../assets/s10-b.svg)

En nuestro dibujo, una persona inicia la prueba. La entrada es una solicitud de carpetas. Una regla separa solicitudes pequeñas y solicitudes para revisión especial. La salida es una propuesta escrita, no una compra ni un envío.

Una automatización no necesita IA. Una regla como «si faltan datos, detener» puede funcionar sin un modelo. Añadir IA no elimina la necesidad de reglas, evidencia y revisión.

Sigue las flechas y rodea el lugar donde se comprueba la cantidad. Señala también dónde termina el proceso del aula.

Respuesta: ________________________________________

Respuesta: ________________________________________

Respuesta: ________________________________________

Un flujo real puede afectar otras herramientas si se conecta y recibe permisos. Hoy aprendemos la lógica mediante tarjetas. Dibujar una conexión no constituye autorización para configurarla.

# C Definir reglas antes de probar

TRAMO C / 18-26 MIN

Caso ficticio «Mesa Papel». Cada solicitud incluye un identificador y una cantidad entera de carpetas. El identificador distingue una solicitud de otra; no es una contraseña.

![Decisión por orden: comprobar campos, revisar si el identificador ya apareció, aplicar umbral de 10 y preparar resultado.](../../assets/s10-c.svg)

Reglas del ejercicio, en este orden:

1. Si falta identificador o cantidad, marcar «incompleta» y detener ese caso.
2. Si el identificador ya aparece en el registro de esta prueba, marcar «repetida» y no preparar otra propuesta.
3. Si la cantidad es de 1 a 10, preparar propuesta simple. Si es mayor de 10, marcar «revisión especial». Otros valores quedan para revisión por dato inválido.
4. Registrar el resultado. Nunca reservar, comprar ni enviar.

El registro empieza vacío. Conserva identificadores vistos y resultados durante esta prueba. En un sistema real habría que diseñar y comprobar cómo se mantiene ese registro entre ejecuciones.

Con el gráfico, explica por qué la revisión de repetidas ocurre antes de preparar una nueva propuesta.

Respuesta: ________________________________________

Respuesta: ________________________________________

Respuesta: ________________________________________

El umbral de 10 es una regla inventada del caso, no una recomendación universal.

# D Seguir dos entradas iguales

TRAMO D / 26-35 MIN

Ejemplo resuelto · Pantalla y registro simulados

Entradas, en orden:

- SOL-11: 4 carpetas.
- SOL-11: 4 carpetas otra vez.

![Registro de prueba simulado: primera SOL-11 con cuatro carpetas produce propuesta simple; segunda SOL-11 queda repetida sin segunda propuesta.](../../assets/s10-d.svg)

Primera entrada: los campos están completos y SOL-11 aún no figura en el registro. Cuatro está entre 1 y 10. Resultado: una propuesta simple pendiente de revisión. Registramos SOL-11.

Segunda entrada: tiene el mismo identificador. Resultado: repetida; no se crea otra propuesta. El registro conserva que esa entrada se vio de nuevo.

Conclusión resuelta: llegaron dos entradas, pero sólo se preparó una propuesta. No se ha enviado ni comprado nada.

Señala la fila que demuestra que se detectó la repetición. ¿Por qué contar entradas no basta para contar propuestas?

Respuesta: ________________________________________

Respuesta: ________________________________________

Respuesta: ________________________________________

Si dos solicitudes distintas tuvieran la misma cantidad, no serían duplicadas por ese motivo. Nuestra regla compara el identificador. Una repetición con datos diferentes necesitaría revisión; no debe sobrescribir silenciosamente la solicitud original.

# E Prueba tu flujo con cuatro casos

TRAMO E / 35-50 MIN

Práctica S10 A · 3 minutos preparar, 7 probar y 5 revisar

Empieza con un registro vacío distinto del ejemplo. Aplica las reglas de C, en este orden de llegada:

1. SOL-21: 6 carpetas.
2. SOL-22: cantidad en blanco.
3. SOL-21: 6 carpetas.
4. SOL-23: 14 carpetas.

Dibuja el flujo con inicio, controles, dos caminos de cantidad y resultado. Después escribe un registro con cuatro líneas: entrada, comprobación importante, resultado y motivo.

Respuesta: ________________________________________

Respuesta: ________________________________________

Respuesta: ________________________________________

Anota cuántas propuestas simples se preparan y cuántos casos requieren aclaración o revisión. No cuentes una entrada repetida como una solicitud nueva.

Respuesta: ________________________________________

Respuesta: ________________________________________

Respuesta: ________________________________________

Entregable: diagrama más registro. Usa flechas y palabras; no necesitas reproducir la interfaz de n8n.

Revisión en pareja: repitan la prueba desde un registro vacío, cambiando sólo la cantidad de SOL-23 a 8, y expliquen qué resultado cambiaría. Después restablezcan 14 en su entrega. ¿La modificación afecta a las otras tres entradas? Justifiquen siguiendo las flechas, no por intuición.

Las reglas están a la vista. El aprendizaje consiste en aplicarlas y explicar la evidencia de cada decisión.

# F Pruebas, reintentos y límites

TRAMO F / 50-56 MIN

En n8n, fijar datos de prueba, llamado pinned data, permite reutilizar una muestra durante ciertas pruebas. Los datos fijados no se usan en ejecuciones de producción. Esa función no es una barrera de seguridad: no quita permisos ni garantiza que otros pasos no actúen.

![Comparación de muestra de datos, límites técnicos de la práctica y revisión de un resultado incierto antes de reintentar.](../../assets/s10-f.svg)

Nuestra práctica es segura porque no conecta servicios ni credenciales, no incluye nodos de envío y no se activa. Puede resolverse por completo en papel. Si alguien muestra una interfaz, debe ser una demostración aislada con datos ficticios y sin pasos externos.

Caso A: «Fijé datos, así que puedo dejar conectado un nodo que envía correos». ¿Qué falla en esa conclusión?
Caso B: «La pantalla se congeló; repetiré una operación de compra». ¿Qué habría que averiguar primero?

Respuesta: ________________________________________

Respuesta: ________________________________________

Respuesta: ________________________________________

Usa el visual para separar datos de prueba y límites efectivos. Los reintentos deben tener condiciones y un límite; no son un botón universal para arreglar resultados desconocidos. Detectar duplicados requiere un mecanismo comprobado, no sólo una instrucción escrita.

# G Cuenta el recorrido de una entrada

TRAMO G / 56-60 MIN

Salida S10 · Explica con tu diagrama

Elige la cuarta entrada de tu práctica y cuenta su recorrido: inicio, comprobación, regla y resultado. Señala la línea del registro que demuestra tu explicación.

Respuesta: ________________________________________

Respuesta: ________________________________________

Respuesta: ________________________________________

Responde dos preguntas:

- ¿Qué evidencia te permite afirmar que no se preparó dos veces una propuesta para SOL-21?
- ¿Qué diferencia hay entre un dato de prueba fijado y un límite que impide una acción externa?

Respuesta: ________________________________________

Respuesta: ________________________________________

Respuesta: ________________________________________

Conservo en mi portafolio el diagrama y las cuatro líneas de prueba. Si otra persona cambia una entrada, debería poder anticipar qué resultado cambiará y por qué.

Un criterio para mejorar mi flujo:

Respuesta: ________________________________________

Respuesta: ________________________________________

Respuesta: ________________________________________

No es necesario automatizar todo. Antes de conectar una herramienta real, hay que acordar responsabilidades, revisar permisos, probar casos problemáticos y decidir cómo detectar errores. Hoy practicamos el diseño y la explicación. El dibujo del aula no aprueba una puesta en producción.

# H Añade una prueba problemática

TRAMO H / FUERA DE LOS 60 MINUTOS

Práctica sugerida · 25 minutos · Sin conexiones

Nuevo registro vacío. Entradas ficticias, en orden:

- SOL-31: 2 carpetas.
- SOL-32: 0 carpetas.
- SOL-33: 11 carpetas.
- SOL-31: 2 carpetas.

5 minutos: copia o mejora tu diagrama y revisa el orden de las reglas.
10 minutos: prueba las cuatro entradas y deja una línea de evidencia por caso.
5 minutos: imagina que vuelve SOL-31 con 9 carpetas. Diseña una salida «repetición con datos diferentes: revisar» que no reemplace la solicitud original ni prepare otra propuesta automáticamente.
5 minutos: revisa los resultados.

Entregable: diagrama actualizado, cinco líneas de registro y una frase que explique qué revisaría una persona.

Autoevaluación: ¿controlé campos y valores?, ¿usé el identificador?, ¿distinguí revisión y propuesta?, ¿evité acciones externas?, ¿expliqué el caso contradictorio?

Prompt tutor: «Usa las reglas ficticias de Mesa Papel. Revisa mi registro con una pista por vez antes de mostrar respuestas. Pregúntame qué evidencia justifica cada resultado. No conectes herramientas ni ejecutes el flujo».


---

[Volver al programa](../../README.md) · [Fuentes oficiales](../../FUENTES.md) · [PDF de esta clase](../../pdf/semana-10-estudiante.pdf)
