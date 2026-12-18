# A Datos pequeños, cuentas comprobables

TRAMO A / 00–08 MIN

Hoy organizarás una lista en filas y columnas, reconocerás un posible duplicado y comprobarás una suma con una condición. Entregarás datos marcados, una operación y una explicación. Una hoja de papel basta; la computadora es opcional.

Una fila representa un registro, como un pedido. Una columna contiene un tipo de dato, como su identificador o cantidad. Una celda está en el cruce de una fila y una columna. Su referencia combina letra y número: C2 significa columna C, fila 2.

La IA puede proponer fórmulas y explicar datos. Tú debes comprobar qué filas incluyó, qué unidad sumó y si interpretó correctamente el estado de cada registro.

Pregunta inicial: si hay dos filas con cantidad 4, ¿significa necesariamente que una está repetida? Escribe qué otro dato necesitarías mirar.

Respuesta: ________________________________________

Respuesta: ________________________________________

Respuesta: ________________________________________

Trabajaremos con pedidos ficticios de carpetas. No abriremos inventarios reales ni borraremos registros.

# B Leer filas y reconocer repeticiones

TRAMO B / 08–18 MIN

![Estructura de una hoja con identificador, cantidad y estado](../../assets/s07-b.svg)

El visual muestra cuatro ideas. El identificador permite distinguir pedidos. La cantidad necesita una unidad. El estado permite seleccionar registros que cumplen una condición. Una coincidencia merece revisión, pero no siempre demuestra duplicación.

Dos pedidos distintos pueden tener la misma cantidad. Incluso un identificador repetido puede necesitar investigación: tal vez la tabla representa líneas diferentes del mismo pedido. Primero hay que entender qué representa cada fila.

En esta clase cada fila representa un pedido completo. Si el responsable del caso confirma que una fila es una copia accidental, podremos excluirla del cálculo sobre el papel, conservando la fuente.

Responde con el visual: ¿qué revisarías si dos filas tienen identificadores distintos y ambas muestran 2 carpetas? ¿Y si todos los campos coinciden?

Respuesta: ________________________________________

Respuesta: ________________________________________

Respuesta: ________________________________________

No elimines automáticamente lo que se parece. Documenta la regla y la confirmación antes de decidir qué contar.

# C Pedir una fórmula explicada

TRAMO C / 18–26 MIN

![Proceso para definir datos, condición, operación y prueba manual](../../assets/s07-c.svg)

Antes de pedir una cuenta, define qué quieres contar. «Total de carpetas registradas» y «carpetas entregadas» pueden dar resultados distintos. El visual separa datos, condición, operación y comprobación.

En la hoja del ejemplo D, C2:C5 significa las celdas de la columna C desde la fila 2 hasta la 5. Una fórmula de suma puede escribirse =SUMA(C2:C5) o =SUM(C2:C5), según la aplicación y su configuración. Los dos puntos indican un rango continuo. Si no usas hoja digital, escribe la suma manual.

Petición: «Explica qué suma ese rango. Señala el duplicado confirmado y calcula por separado las carpetas únicas y las entregadas. Muestra las filas incluidas y una comprobación manual. No modifiques el archivo original».

Señala en el visual qué parte falta si la respuesta entrega sólo un número sin identificar filas ni operación.

Respuesta: ________________________________________

Respuesta: ________________________________________

Respuesta: ________________________________________

Una fórmula válida puede responder la pregunta equivocada. Hay que comprobar significado y resultado.

# D Ejemplo resuelto con una copia accidental

TRAMO D / 26–35 MIN

![Hoja simulada con cuatro pedidos y una fila repetida](../../assets/s07-d.svg)

Columnas: A identificador; B área; C cantidad de carpetas; D estado. La fila 1 contiene esos encabezados.

Fila 2: Q11; Archivo; 3; entregado.
Fila 3: Q12; Recepción; 2; pendiente.
Fila 4: Q13; Archivo; 4; entregado.
Fila 5: Q13; Archivo; 4; entregado.

Fuente adicional del caso: el responsable confirma que la fila 5 es copia accidental de la 4. No son dos pedidos distintos.

Ejemplo resuelto: sumar C2:C5 da 3 + 2 + 4 + 4 = 13 carpetas registradas, incluyendo la copia. Sin contar la copia: filas 2, 3 y 4; 3 + 2 + 4 = 9 carpetas únicas. Entregadas sin copia: filas 2 y 4; 3 + 4 = 7 carpetas.

Marca en el visual las filas de la última operación. Explica por qué 13 no responde «entregadas sin duplicar».

Respuesta: ________________________________________

Respuesta: ________________________________________

Respuesta: ________________________________________

Conservamos la fuente y anotamos qué excluimos y por qué.

# E Cuenta con una condición nueva

TRAMO E / 35–50 MIN

Nueva hoja ficticia. Encabezados en fila 1: A identificador; B área; C cantidad de carpetas; D estado.

Fila 2: R21; Archivo; 5; entregado.
Fila 3: R22; Recepción; 2; pendiente.
Fila 4: R23; Archivo; 3; entregado.
Fila 5: R24; Recepción; 2; entregado.
Fila 6: R23; Archivo; 3; entregado.

El responsable confirma que la fila 6 es copia accidental de la 4.

35–38: copia las cinco filas y marca la copia confirmada. No marques como duplicadas otras filas sólo por compartir cantidad.

38–45: calcula tres resultados: suma de todas las filas; suma sin contar la copia; suma de las entregadas sin contar la copia. Escribe las filas y operaciones correspondientes.

Respuesta: ________________________________________

Respuesta: ________________________________________

Respuesta: ________________________________________

45–50: compara con una pareja. Propón una fórmula para sumar el rango completo y explica por qué esa fórmula sola no responde las otras dos preguntas.

Respuesta: ________________________________________

Respuesta: ________________________________________

Respuesta: ________________________________________

Entregable: datos marcados, tres operaciones y una regla de inclusión. Puedes consultar las soluciones, pero debes explicar el caso nuevo.

# F Filtrar no borra ni verifica

TRAMO F / 50–56 MIN

![Diferencias entre filtrar, sumar, revisar duplicados y conservar la fuente](../../assets/s07-f.svg)

Un filtro muestra filas que cumplen una condición y oculta otras de la vista. No significa que las filas ocultas se hayan borrado. Tampoco demuestra que los datos visibles sean correctos.

Una suma normal de un rango incluye las celdas del rango aunque sus filas estén ocultas por un filtro. Por eso, ver sólo «entregado» no basta para concluir que una fórmula SUMA calcula únicamente lo visible. Debes comprobar qué operación se utiliza y qué filas cuenta.

Usa la hoja E para evaluar esta afirmación ficticia: «Filtré entregado; por tanto, la suma de C2:C6 ya excluye pendientes y duplicados».

¿Qué dos supuestos necesitas revisar? ¿Qué filas contarías tú para responder entregadas sin copia?

Respuesta: ________________________________________

Respuesta: ________________________________________

Respuesta: ________________________________________

Señala en el visual qué acción cambia sólo la vista y cuál exige justificar una regla. No se borrará ninguna fila de un sistema real; todas las decisiones quedan anotadas en papel.

# G Explicar antes de confiar

TRAMO G / 56–60 MIN

Una cuenta bien presentada debe indicar qué se calcula, qué filas se incluyen, la unidad, la operación y el resultado. Si hay una exclusión, debe quedar registrada con su motivo.

Responde:

1. ¿Por qué dos cantidades iguales no demuestran un duplicado?
2. ¿Qué diferencia hay entre el total de todos los pedidos y el total de pedidos entregados?
3. Si la IA propone una fórmula que usa C2:C4, pero tu lista llega hasta la fila 6, ¿qué comprobarías antes de usarla?

Respuesta: ________________________________________

Respuesta: ________________________________________

Respuesta: ________________________________________

Vuelve a tu trabajo E. Elige una operación y explícasela a una persona que no ha visto la hoja. Debe entender qué contaste y qué dejaste fuera.

Respuesta: ________________________________________

Respuesta: ________________________________________

Respuesta: ________________________________________

Entrega las tres operaciones y tu regla de inclusión. Se permite sumar a mano o con calculadora. La evidencia es una explicación comprobable, no obtener un número de una herramienta sin saber de dónde salió.

# H Práctica entre clases

TRAMO H / FUERA DE LOS 60 MINUTOS

Práctica sugerida de 25 minutos. Datos ficticios completos, todos en carpetas:

Fila 2: S1; 2; entregado.
Fila 3: S2; 6; pendiente.
Fila 4: S3; 2; entregado.
Fila 5: S2; 6; pendiente.

La fila 1 contiene A identificador, B cantidad y C estado. El responsable confirma que la fila 5 es copia accidental de la 3.

5 minutos: dibuja la hoja. 10 minutos: calcula total registrado, total sin copia y entregadas sin copia. 5 minutos: escribe una petición que pida explicar filas y operaciones. 5 minutos: revisa una diferencia con el ejemplo de clase.

Entregable: hoja marcada, tres cálculos y explicación de por qué S1 y S3 se conservan.

Autoevaluación: ¿mantuve la unidad?, ¿expliqué la copia?, ¿distinguí pendientes y entregadas?

Respuesta: ________________________________________

Respuesta: ________________________________________

Respuesta: ________________________________________

Prompt tutor: «Revisa mi cálculo con estos datos ficticios. Pregúntame primero qué filas incluí. Dame una pista antes del resultado y espera mi intento. No modifiques archivos ni supongas que cantidades iguales son duplicados».


---

[Volver al programa](../../README.md) · [Fuentes oficiales](../../FUENTES.md) · [PDF de esta clase](../../pdf/semana-07-estudiante.pdf)
