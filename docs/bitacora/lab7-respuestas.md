# Laboratorio 7 · Respuestas · E035

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab7-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab7/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab7/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · Más sesiones no es más rendimiento
1. ¿Cuántas llamadas por segundo y qué p95 tuviste con 1, 2 y 8 sesiones? ¿Qué número de sesiones recomiendas y por qué?
Con 1 sesión obtuve 7,1 llamadas/s y una p95 de 141,9 ms. Con 2 sesiones conseguí 12,9 llamadas/s y una p95 de 183 ms, mientras que con 8 sesiones llegué a 14,1 llamadas/s, pero la p95 aumentó hasta 1.021,5 ms. Recomendaría utilizar 2 sesiones, ya que se consigue aproximadamente el 91 % del throughput de 8 sesiones con solo el 18 % de su p95 (183 frente a 1.021,5 ms). Además, teniendo en cuenta que el CPU_COUNT de la base de datos es 2, no tiene sentido aumentar mucho más las sesiones porque la CPU acaba siendo el cuello de botella.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261130T122925Z_C01_entender.txt y 20261130T123102Z_C01_validar.txt.
2. ¿Qué evento domina con 8 sesiones y qué significa en Oracle Free?
El evento que más aparece con 8 sesiones es resmgr:cpu quantum, con 229 muestras (70,9 %), frente a las 94 muestras de CPU. Esto significa que las sesiones están esperando a que el gestor de recursos de Oracle les permita utilizar la CPU, por lo que no es tiempo de trabajo efectivo, sino de espera. Oracle Free limita la instancia a 2 CPU mediante el Resource Manager; cuando hay más sesiones activas que CPU disponibles, las demás tienen que esperar su turno. Además, el AAS es de 7,9 mientras que el CPU_COUNT es de 2, lo que indica que hay muchas más sesiones activas de las que pueden ejecutarse simultáneamente en CPU.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261130T122953Z_C01_diagnosticar.txt.
3. Comprueba la ley de Little (N = X · R) con tus tres medidas.
La ley de Little establece que N = X · R, donde N es el número de solicitudes en el sistema, X es el throughput (llamadas por segundo) y R es el tiempo medio de respuesta en segundos. Al realizar los cálculos, con 1 sesión obtenemos 7,1 × 0,1373 ≈ 1; con 2 sesiones, 12,9 × 0,1528 ≈ 2; y con 8 sesiones, 14,1 × 0,5566 ≈ 7,9. Los resultados coinciden prácticamente con el número de sesiones utilizado. Esto demuestra que, cuando la CPU está saturada y el throughput apenas aumenta, añadir más sesiones provoca principalmente un aumento del tiempo de espera y de la latencia.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261130T123106Z_C01_observar.txt.

## Parte C · C03 · Literales y análisis completos
1. Análisis completos y tiempo con literales, con variables de enlace y con CURSOR_SHARING = FORCE (tus cifras).
Con literales, el tiempo total fue de 3.000 ms, con 5.062 hard parses y un tiempo de 0,6 ms por ficha. Además, el 91 % del tiempo se dedicó al análisis y se generaron 846 cursores diferentes, ocupando unos 22 MB de shared pool. Al utilizar variables de enlace, el tiempo bajó a 220 ms y los hard parses a 28, consiguiendo ser unas 13,6 veces más rápido y utilizando un único cursor. Por otro lado, con CURSOR_SHARING = FORCE el tiempo fue de 370 ms y también se redujeron los hard parses a 28. Aunque FORCE mejora mucho respecto a los literales, las variables de enlace siguen siendo la mejor opción.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261130T123301Z_C03_entender.txt, 20261130T123313Z_C03_diagnosticar.txt y 20261130T123330Z_C03_observar.txt.
2. ¿Por qué FORCE es un puente y no la solución? ¿Qué ve el DBA en V$SQL que lo delata (FORCE_MATCHING_SIGNATURE)?
CURSOR_SHARING = FORCE es una solución temporal porque sustituye automáticamente los literales por variables, pero no corrige el problema de la aplicación, que sigue generando consultas mal escritas. Además, puede perjudicar las estimaciones del optimizador cuando existen valores que necesitan un tratamiento diferente, como los que utilizan histogramas. En V$SQL se observan 839 SQL_ID distintos que comparten la misma FORCE_MATCHING_SIGNATURE (14573098645096361820), lo que indica que solo se diferencian en el valor literal: con variables de enlace serían un único SQL. Esto es un síntoma de que la aplicación concatena los valores en el texto de las consultas. Con FORCE, Oracle sustituye el literal por :"SYS_B_0". Por eso, FORCE puede utilizarse como medida provisional mientras se modifica la aplicación para utilizar variables de enlace, que es la solución definitiva.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261130T123313Z_C03_diagnosticar.txt y 20261130T123330Z_C03_observar.txt.

## Parte C · C04 · El informe que se desborda a TEMP
1. Bloques de TEMP, tipo de pasada y tiempo del informe antes y después. ¿Qué hacía el disparador de logon?
En la ejecución LEGADO, el informe tardó 6.170 ms y escribió y leyó 5.457 bloques de TEMP (42,6 MB), realizando una pasada 1 PASS. Al eliminar el disparador (DROP TRIGGER t6.c04_legado), la sesión vuelve automáticamente a la política AUTO: el tiempo bajó a 930 ms, sin utilizar TEMP y realizando una ordenación OPTIMAL, es decir, completamente en memoria. Además, al limitar el informe a los 100 primeros resultados, el tiempo se redujo hasta 130 ms. El problema estaba en el disparador T6.C04_LEGADO, que cada vez que iniciaba sesión la cuenta de informes establecía workarea_size_policy = MANUAL y limitaba sort_area_size a 1 MB. Aunque la instancia permitía hasta 100 MB por área de trabajo, el disparador impedía aprovechar esa memoria.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261130T123429Z_C04_entender.txt, 20261130T123432Z_C04_diagnosticar.txt y 20261130T123448Z_C04_observar.txt.
2. ¿Por qué el TOP 100 cabe en memoria y el informe completo no?
El informe completo necesita ordenar todas las filas, por lo que debe mantener una gran cantidad de datos en memoria antes de poder devolver los resultados. En este caso, necesita 48 MB con la política MANUAL y 63,7 MB con AUTO. Sin embargo, al utilizar FETCH FIRST 100 ROWS ONLY, Oracle aplica SORT ORDER BY STOPKEY, recorriendo las filas pero conservando únicamente las 100 mejores hasta ese momento. Por eso, esta operación necesita mucha menos memoria y puede realizarse de forma OPTIMAL, sin utilizar TEMP. Esto demuestra que reducir la cantidad de datos antes de ordenarlos es mucho más eficiente que intentar ordenar todos los registros más rápido.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261130T123448Z_C04_observar.txt.

## Parte D · C07 · EXPLAIN PLAN frente al plan real
1. Copia el predicado que delata el problema en el plan real y explica de dónde sale.
El predicado que muestra el problema es:

filter(TO_NUMBER("CODIGO_POSTAL")=:B1)

El problema se produce porque la columna CODIGO_POSTAL es de tipo texto, mientras que la variable :B1 se está pasando como número, como se puede ver en la sección Peeked Binds del plan (:B1 (NUMBER): 30038). Por este motivo, Oracle convierte la columna mediante TO_NUMBER para poder realizar la comparación. Al aplicar una función sobre la columna, el índice IX_T6_PED_CP deja de ser útil, ya que está creado sobre el texto original y no sobre el resultado de esa conversión. Como consecuencia, Oracle realiza un TABLE ACCESS FULL sobre PEDIDO, con un coste de 1.450.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261130T123550Z_C07_diagnosticar.txt.
2. Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio?
Con la versión V1, que utiliza una variable de tipo NUMBER, se realizaron 5.228 lecturas por búsqueda y la p95 fue de 59,2 ms, utilizando un TABLE ACCESS FULL. En cambio, con la versión V2, utilizando el mismo tipo de dato que la columna, las lecturas bajaron a 3 y la p95 fue inferior a 1 ms, utilizando un INDEX RANGE SCAN. La diferencia se debe a que EXPLAIN PLAN no ejecuta realmente la consulta, sino que predice el plan sin conocer el tipo de la variable (la trata como texto). Por eso predijo un INDEX RANGE SCAN y no detectó la conversión que se producía con V1. Para comprobar lo que ocurre realmente hay que utilizar DISPLAY_CURSOR, que muestra el plan real, los predicados y las variables utilizadas.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261130T123546Z_C07_entender.txt, 20261130T123550Z_C07_diagnosticar.txt y 20261130T123557Z_C07_validar.txt.

## Parte D · C08 · E-Rows frente a A-Rows
1. Estimación y filas reales antes y después del grupo de columnas. ¿En qué línea del plan se separan por primera vez?
2. ¿Por qué el optimizador multiplicaba mal las dos selectividades?

## Parte E · C12 · Estadísticas obsoletas
1. Filas según las estadísticas y reales; método de unión y lecturas antes y después.
2. ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo?

## Parte E · C13 · El ciclo de estadísticas con red
1. Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que comprueba cada paso.
2. ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta?

## Parte E · C14 · El índice invisible
1. Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más?
2. Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?

## Parte F · C17 · INC-604 con AWR, ASH y ADDM
1. SLI y SLO; p95 antes y después; instantáneas AWR que usaste.
2. ¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el ÚNICO cambio?

## Parte F · C18 · SQL Plan Management
1. PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea base.
2. ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda pendiente para que no vuelva a pasar?

## Parte G · Incidente 1 · INC-606
- **Síntoma (con números):**
- **Playbook y pasos seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita):**

## Parte G · Incidente 2 · INC-609
- **Síntoma (con números):**
- **Playbook y pasos seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita):**

## Parte G · Incidente 3 · INC-612
- **Síntoma (con números):**
- **Playbook y pasos seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita):**

## Parte H · Reflexión
1. De todo el laboratorio, ¿qué cambio dio más mejora por menos riesgo? Justifícalo con tus números.
2. Un caso no evaluable (sin ★) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
