# Mis respuestas

Frases cortas. Mejor concreto que largo.

## Parte 1 · La semana que viene (media página como máximo)

Es la tercera vez este mes que el robot se rompe de forma parecida.

**¿Parche rápido o arreglo de fondo? (elige uno):**
Elegiría un arreglo de fondo.

**Qué harías, en concreto:**
Añadiría pruebas para la fecha que usamos en la URL, los dos formatos de página y los importes con y sin punto de miles. Antes de generar el informe, comprobaría que hay datos para cada cine y cada día y mostraría un error con el cine y la fecha si falta alguno.

**Cuánto tiempo te llevaría:**
Estimo dos horas

**¿Merece la pena ese tiempo? (sí o no, y por qué):**
Me parece que compensa porque en noviembre ya salió un informe con importes incorrectos aunque el robot terminó sin errores.


## Parte 2 · La petición que elegiste

**Elijo (escribe solo una letra: A, B o C):**
A
**Por qué esta (3–5 líneas):**
Administración ya usa el informe y ha detectado que algunos cines salen por encima de su cierre de caja.
La diferencia era de 255 entradas y 2.185,80 €, concentrada en Puerto, Arenal y Alameda.
Elegí A porque podía comprobar si los reembolsos explicaban esa diferencia en cada cine.

**Por qué no las otras dos (una línea cada una):**
- B. Para calcular el coste real del Martes Nimbo, primero tendría que acordar con Marketing qué quiere medir.
- C. El gráfico habría llevado al comité las mismas cifras descuadradas del informe.

**Qué has construido y cómo has comprobado que está bien:**
Cambié el robot para que reste las entradas y los importes reembolsados antes de guardar las ventas del día. Si la página solo trae uno de los dos campos de reembolso, el error indica cuál falta y en qué cine y fecha.
Ejecuté python3 run.py en mi terminal y cotejé con ayuda de la IA las entradas y los ingresos de los diez cines con el cierre de Administración. Coincidieron los diez. El total pasó de 67.164 entradas y 513.228,80 € a 66.909 entradas y 511.043,00 €.

**Si has elegido B: ¿qué significa para ti «lo que cuesta»? (una frase):**

**Qué queda pendiente:**
Quedan por añadir las pruebas de regresión y el aviso antes de generar el informe si faltan datos de algún cine o día.

## Parte 3 · Una idea de producto (5–10 líneas)

**Para quién:**
Para la persona de Administración que cuadra la taquilla cada lunes.

**Qué problema le resuelve:**
Le evita comparar a mano las entradas y los ingresos de los diez cines antes de enviar el informe.

**La versión más pequeña que harías primero:**
Dejaría pegar el cierre de caja de una semana y mostraría, por cine, la diferencia en entradas e ingresos.
La probaría con el cierre del 23 al 29 de noviembre.

**Cómo sabrías que ha funcionado:**
Dejaría pegar el cierre de caja de una semana y mostraría, por cine, la diferencia en entradas e ingresos.
La probaría con el cierre del 23 al 29 de noviembre.

## Notas

**Qué se rompió:**
El robot buscaba el importe con el ID total-ventas, pero en las páginas de Ribera aparecía como recaudacion. Al llegar a ese cine, lanzaba un error y se paraba. Una vez arreglado eso, el informe salía, pero todavía incluía las entradas y los importes de las sesiones reembolsadas.

**Cómo lo comprobaste:**
Ejecuté python3 run.py en mi terminal después de cada cambio. Con el primer arreglo se descargaron los diez cines durante los siete días y se generó el informe. Después de descontar los reembolsos, comparé con ayuda de la IA las entradas y los ingresos de cada cine con el cierre de Administración. Cuadraron los diez.

**Qué harías después:**
Añadiría pruebas para los dos formatos de página, las fechas de la URL y los importes con y sin punto de miles. También comprobaría que hay datos para cada cine y cada día antes de generar el informe.

**Qué hizo la IA y qué hiciste tú:**
La IA me ayudó a localizar el fallo de Ribera, propuso cambios y revisó el diff. Yo apliqué los cambios en el repositorio y ejecuté el programa completo en mi terminal para comprobar el informe que iba a entregar.

**Algo en lo que la IA se equivocó o que tuviste que corregirle, y cómo te diste cuenta** (si no hubo nada, dilo tal cual):
No detecté ningún error en el código que me propuso la IA. Lo comprobé ejecutando python3 run.py en mi terminal y comparando las entradas y los ingresos de los diez cines con el cierre de Administración.

**Algo que decidiste distinto de lo que te proponía la IA, y por qué** (si no hubo nada, dilo tal cual):
El primer ejemplo daba un error genérico cuando faltaba un dato de reembolso. En el código final, el mensaje indica qué ID falta, además del cine y la fecha. Así puedo ir a la página y buscar el campo concreto.

**Cuánto tardaste en cada parte:**

| Parte | Minutos |
|---|---|
| Parte 1 | 20 |
| Parte 2 | 10 |
| Parte 3 | 10 |
| Notas | 10 |
