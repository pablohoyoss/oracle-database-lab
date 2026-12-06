# Laboratorio 8 · Respuestas · E035

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab8-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab8/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab8/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · La sesión bloqueadora
1. En el árbol de `t8 bloqueos`, ¿quién bloqueaba, en qué estado (STATUS) y cuántos segundos llevaba así? ¿Cuántas sesiones esperaban y qué evento?
Según 20261206T123250Z_C01_diagnosticar.txt, en el árbol de bloqueos la sesión raíz era el SID 222 (SERIAL# 6198, ACTION pantalla-ana), que estaba en estado INACTIVE y llevaba 27 segundos así (LAST_CALL_ET). Que esté INACTIVE significa que no está ejecutando ninguna sentencia en ese momento, pero como lanzó un UPDATE y no hizo COMMIT ni ROLLBACK, la transacción sigue abierta y mantiene el bloqueo. Debajo tenía 3 sesiones esperando (SID 4, 58 y 223) bajo el evento enq: TX - row lock contention sobre la fila de la cuenta 1 de Ana en CUENTA, algo que confirma V$LOCK al mostrar al 222 con el bloqueo TX en modo X(6) (BLOCK = 1) mientras las otras tres lo pedían (REQUEST X(6)).
2. ¿Por qué no se arregla subiendo el aislamiento ni reiniciando la base? ¿Qué hace MAX_IDLE_BLOCKER_TIME y qué valor pusiste?
Subir el nivel de aislamiento no sirve porque eso solo cambia la foto que lee cada sesión, pero dos escrituras sobre la misma fila tienen que esperarse en cualquier nivel (de hecho, la escritura con WAIT 5 falló a los 5,02 s con ORA-00054 y ORA-40097), y reiniciar la base de datos tiraría a todos los usuarios sin evitar que el problema vuelva a pasar. En 20261206T123524Z_C01_solucionar.txt corté solo al bloqueador con ALTER SYSTEM KILL SESSION '222,6198' IMMEDIATE (usando SID y SERIAL# porque el SID se reutiliza), lo que deshizo el −10 de Ana y dejó el saldo en 1015 (20261206T123528Z_C01_validar.txt), así que habría que avisarla. Para evitar que una sesión deje una transacción abierta mientras el usuario no hace nada, configuré MAX_IDLE_BLOCKER_TIME a 5 (en lugar de 0), para que Oracle mate automáticamente cualquier sesión inactiva que lleve más de 5 minutos bloqueando a otras.

## Parte B · C02 · El interbloqueo (ORA-00060)
1. Copia las dos filas del grafo (*deadlock graph*) y explica qué tenía y qué pedía cada sesión.
Pregunta 1

En 20261206T124120Z_C02_diagnosticar.txt (sacado de la traza FREE_ora_3294.trc a la que apuntaba el ORA-00060 del alert log de las 12:41:11, vista desde SQL con V$DIAG_TRACE_FILE_CONTENTS) sale el grafo del interbloqueo:

TX-00020015-...  session 177 holds X  |  session 37  waits X
TX-00010014-...  session 37  holds X  |  session 177 waits X
La sesión 177 tiene el bloqueo exclusivo X sobre su recurso TX (la fila que ya había modificado) y pide el de la 37, mientras que la 37 tiene el suyo y pide el de la 177, formando un ciclo cerrado. Esto pasa por las líneas 3 y 5 de L8_TRANSFERIR, porque cada transferencia bloquea primero su cuenta origen y luego su destino: L1 bloqueó la cuenta 201 y pidió la 202, y al mismo tiempo L2 bloqueó la 202 y pidió la 201.
2. ¿Qué deshizo Oracle exactamente (la sentencia o la transacción)? ¿Por qué el orden fijo de bloqueo lo evita?
Al detectar el deadlock (20261206T124111Z_C02_provocar.txt), Oracle no canceló la transacción completa, sino que deshizo únicamente la sentencia de la sesión víctima (el segundo UPDATE, en la línea 5 de L1), dejando su transacción abierta con el primer cambio hecho hasta que el bloque EXCEPTION ... ROLLBACK del lote deshizo el resto; por eso en 20261206T124114Z_C02_entender.txt solo se aplicó la transferencia de 20 € de L2, quedando la 201 en 1020 y la 202 en 980 (suma 2000). Al arreglar el código bloqueando las filas por orden de ID (SELECT ... ORDER BY id_cuenta FOR UPDATE), ambas sesiones intentan bloquear primero la cuenta 201, de modo que la segunda se queda esperando en cola en vez de bloquear la 202 y evita el ciclo. Así en 20261206T124206Z_C02_validar.txt y 20261206T124209Z_C02_observar.txt se ve que no hubo ningún ORA-00060, los saldos quedaron en 1010 y 990, y L2 terminó a las 12:42:04 (2 segundos después que L1, a las 12:42:02) tras esperar su turno.

## Parte B · C03 · La clave ajena sin índice
1. ¿Qué evento y qué petición (REQUEST) tenía el DELETE en 26ai, y sobre qué tabla apuntaba ROW_WAIT_OBJ#?
Según 20261206T124532Z_C03_entender.txt y 20261206T124538Z_C03_diagnosticar.txt, la sesión bajas (SID 62, en estado ACTIVE) llevaba 19 segundos bloqueada bajo el evento enq: TX - row lock contention esperando a la sesión cafeteria (SID 223, INACTIVE desde hace 22 s). En V$LOCK se ve que el DELETE pedía el bloqueo TX con REQUEST S(4) (compartido, porque no quiere modificar la fila de la cafetería sino comprobar si existen hijos) mientras la sesión 223 mantenía un bloqueo de tabla TM RX(3) sobre MOVIMIENTO. Además, ROW_WAIT_OBJ# apuntaba a la tabla hija MOVIMIENTO a pesar de que la cuenta 10003 tenía 0 movimientos; esa fue la pista clave de la «firma» del problema, que se confirmó en la consulta de claves ajenas sin índice al devolver FK_MOV_CUENTA (MOVIMIENTO.ID_CUENTA), algo que en versiones anteriores de Oracle se habría visto como enq: TM - contention.
2. Tiempo del DELETE antes y después del índice. ¿Por qué creaste el índice ONLINE?
Antes de crear el índice (20261206T124532Z_C03_entender.txt), el DELETE nunca llegaba a terminar: llevaba 19 segundos bloqueado y seguiría parado hasta que la cafetería hiciera COMMIT o ROLLBACK, porque sin índice Oracle tiene que esperar a cualquier transacción abierta en MOVIMIENTO para asegurar que la cuenta 10003 no tiene movimientos hijos. Tras crear el índice (20261206T124547Z_C03_solucionar.txt), el DELETE tardó solo 0,01 segundos incluso con el INSERT de la cafetería abierto (20261206T124558Z_C03_validar.txt), ya que Oracle consulta directamente el índice para verificar que no hay filas para esa cuenta sin bloquearse. Se creó con ONLINE (tardó 1,57 s, tras cortar antes las sesiones abiertas porque ONLINE sí espera a las transacciones ya activas) para no bloquear las inserciones nuevas de la aplicación mientras se construía, dejando como mejora a valorar indexar también CUENTA.ID_CLIENTE si se hacen borrados o cambios de clave en CLIENTE.

## Parte B · C04 · La actualización perdida
1. Saldo esperado y saldo obtenido. Dibuja (en texto) la secuencia de lecturas y escrituras que pierde el ingreso.
Según 20261206T125157Z_C04_entender.txt, el saldo esperado tras los tres ingresos de 100 € era 1300 €, pero el obtenido fue 1200 € porque se perdió uno de ellos por una actualización perdida (lost update). En 20261206T125201Z_C04_diagnosticar.txt se ve el patrón del código (línea 4: SELECT sin FOR UPDATE, línea 5: pausa de 1 s, línea 6: escribe saldo = v_saldo + p_importe), donde READ COMMITTED garantiza cada sentencia suelta pero no el bloque leer-calcular-escribir:

1,0 s: I1 lee saldo = 1000 (sin bloquear)
1,6 s: I2 lee saldo = 1000 (antes de que I1 confirme)
2,2 s: I1 escribe saldo = 1100 y hace COMMIT
2,3 s: I3 lee saldo = 1100 (ya confirmado por I1)
2,6 s: I2 escribe saldo = 1100 y hace COMMIT (sobrescribe y pierde el ingreso de I1)
3,3 s: I3 escribe saldo = 1200 y hace COMMIT (ORA_ROWSCN 10576967 a las 12:51:53)

Ninguna vista de bloqueos ni el alert log lo detectan como fallo de este caso porque hubo 0 sesiones esperando y los tres ingresos terminaron sin error (los 3 ORA- que salen en el alert log son de casos anteriores); simplemente I2 calcula y escribe un valor absoluto en el segundo 2,6 usando una lectura del 1,6 que ya había quedado vieja.
2. Compara SELECT ... FOR UPDATE, UPDATE atómico y control optimista con versión: qué ganas y qué pierdes con cada uno.
Tras aplicar SELECT ... FOR UPDATE en 20261206T125204Z_C04_solucionar.txt, el saldo final dio 1300 € sin errores (20261206T125211Z_C04_validar.txt), y las tres alternativas se diferencian así:

Bloqueo pesimista (SELECT ... FOR UPDATE): la segunda sesión espera a que la primera confirme para leer el saldo ya actualizado. Ganas total seguridad y puedes ejecutar lógica o comprobaciones antifraude sobre el valor leído antes de guardar, pero pierdes velocidad porque las operaciones se serializan en cola (por eso los tres ingresos tardaron 4 segundos en validar).
Actualización atómica (UPDATE ... SET saldo = saldo + 100): la suma se delega directamente al motor en una sola instrucción sin lectura previa. Ganas máxima rapidez y sencillez sin bloqueos largos, pero pierdes la posibilidad de leer el saldo antes para validar reglas de negocio o límites previos.
Control optimista (columna VERSION con WHERE version = :v_leida): se lee sin bloquear y al guardar se comprueba si la versión sigue intacta; si otro la cambió, el UPDATE afecta a 0 filas y salta el aviso. Ganas concurrencia sin esperas mientras el usuario opera, pero pierdes simplicidad en el código porque la aplicación debe capturar el conflicto y reintentar la operación.

La corrección de los datos siempre tiene un coste (ya sea esperar en cola o programar reintentos), pero es un precio necesario para no perder dinero por el camino.

## Parte B · C09 · ORA-00054 y la cola de pagos
1. ¿Qué sesión, MODULE/ACTION y modo (LOCKED_MODE) tenía la tabla cuando falló el ALTER TABLE? ¿Cuánto valía DDL_LOCK_TIMEOUT?
Según 20261206T125745Z_C09_diagnosticar.txt (V$LOCKED_OBJECT y V$SESSION), cuando falló el ALTER TABLE la tabla estaba cogida por la sesión SID 19 (MODULE L8-C09, ACTION cobros), que estaba INACTIVE desde hace 9 segundos con el modo RX(3) (Row Exclusive) porque su SELECT ... FOR UPDATE bloquea las filas igual que un UPDATE aunque no modifique datos. Como el parámetro DDL_LOCK_TIMEOUT valía 0, el DDL no esperó ni un segundo al necesitar la tabla en exclusiva (TM) y chocó al instante con el RX(3) de la sesión 19 lanzando ORA-00054 sobre la tabla (a diferencia del ORA-00054 con ORA-40097 de 20261206T125742Z_C09_entender.txt, que era sobre una fila TX de la transacción 1.3.871).
2. ¿Qué filas cogió el segundo cobrador con SKIP LOCKED y cuántos segundos esperó el ALTER TABLE con DDL_LOCK_TIMEOUT = 60? ¿Qué diferencia hay entre NOWAIT, WAIT n y SKIP LOCKED?
En 20261206T125755Z_C09_solucionar.txt, el segundo cobrador con SKIP LOCKED cogió los pagos 3, 4, 5 y 6 (saltándose el 1 y el 2 que tenía bloqueados la otra sesión), y el ALTER TABLE con DDL_LOCK_TIMEOUT = 60 esperó 5,19 segundos a que terminara el cobro para modificar la columna sin fallar (ESTADO = VARCHAR2(12) y 0 sesiones bloqueando en 20261206T125826Z_C09_validar.txt). Sobre las cláusulas de SELECT ... FOR UPDATE:

NOWAIT: si la fila está ocupada, falla al instante devolviendo ORA-00054.

WAIT n: espera hasta n segundos y solo lanza ORA-00054 si pasado ese tiempo sigue bloqueada.

SKIP LOCKED: ni espera ni falla, simplemente se salta las filas bloqueadas y devuelve las que estén libres para procesar colas de trabajo en paralelo.

A diferencia de estas cláusulas, DDL_LOCK_TIMEOUT es el parámetro que hace el papel equivalente a WAIT n pero aplicado a sentencias DDL.

## Parte B · C13 · SAVEPOINT y LOCK TABLE
1. Saldos de 501, 502 y 503 antes y después del arreglo. ¿Qué deshace ROLLBACK TO SAVEPOINT, qué deja y por qué la transacción sigue abierta?
Antes del arreglo (20261206T122206Z_C13_entender.txt), al saltar el error el ROLLBACK del manejador deshizo toda la transacción y dejó los saldos como al principio: 501 en 1000, 502 en 1000 y 503 en 0. Después de corregirlo (20261206T122520Z_C13_validar.txt), la cuenta 501 quedó en 900, la 502 en 1100 y la 503 en 0, mientras que los 2 € de comisión se guardaron en la tabla PAGO_PENDIENTE (id_pago 7, cuenta 503, concepto COMISION, visto en 20261206T122523Z_C13_observar.txt). La sentencia ROLLBACK TO SAVEPOINT deshace solo lo posterior al punto de guardado (en el diagnóstico el +100 de la cuenta 502, y en el código ya arreglado el intento de cobrar la comisión en la 503), manteniendo los cambios anteriores pendientes sin confirmar. La transacción sigue abierta porque volver a un savepoint no la cierra, como se ve en el diagnóstico donde el ID 9.30.846 sigue activo; para terminarla de verdad hace falta un COMMIT o un ROLLBACK completo.
2. ¿Por qué S2, que ya esperaba la fila 502, siguió esperando tras el ROLLBACK TO, y S3 sí la obtuvo? ¿Qué modo TM tenía la tabla y por qué SHARE NOWAIT dio ORA-00054 y ROW SHARE no?
En 20261206T122309Z_C13_diagnosticar.txt se ve que S2 (SID 56) estaba esperando a S1 (SID 176) por el evento enq: TX - row lock contention. Aunque el ROLLBACK TO soltó el bloqueo de la fila 502, S2 no la consiguió hasta el segundo 11,7, cuando S1 ejecutó un ROLLBACK, porque en Oracle la cola de espera apunta a la transacción completa de S1 y no a la fila suelta; en cambio, S3 llegó en el segundo 8,4 (después del ROLLBACK TO) y la pilló al momento con NOWAIT porque la fila ya estaba libre y no estaba en cola. Sobre la tabla CUENTA, la sesión 176 tenía un bloqueo TM en modo RX(3) (Row Exclusive), que es el que ponen las sentencias UPDATE. Ese modo RX es compatible con ROW SHARE porque ambos permiten que otras sesiones trabajen con distintas filas de la tabla sin bloquearla entera, mientras que SHARE exige que nadie la esté modificando, y como la 176 ya tenía cambiada la 501, chocó y saltó el error ORA-00054 al momento por el NOWAIT.

## Parte B · C14 · Lectura consistente del cuadre
1. DIFERENCIA con READ COMMITTED, con SERIALIZABLE y con READ ONLY. ¿Por qué cambia, si cada consulta es consistente por sí sola?
La diferencia entre las dos sumas del informe fue de 500 con READ COMMITTED (20261206T130129Z_C14_entender.txt), mientras que bajó a 0 con SERIALIZABLE (20261206T130137Z_C14_diagnosticar.txt, bloque 2) y también dio 0 con READ ONLY (20261206T130146Z_C14_validar.txt). Aunque cada consulta es consistente por sí sola, en READ COMMITTED cada SELECT ve lo confirmado al arrancar esa sentencia concreta: como el ingreso de 500 se confirmó en el segundo 2,2 (entre la primera consulta del 1,0 y la segunda del 4,0), se produce una lectura no repetible con dos fotos distintas. En cambio, SERIALIZABLE y READ ONLY garantizan consistencia de transacción fijando una única foto desde que empieza el bloque gracias a los datos de undo (reconstruyendo los bloques sin bloquear al escritor, que confirmó la cuenta 1 en 1500 con 0 esperas).
2. ¿Qué error dio el UPDATE dentro de READ ONLY? ¿Qué precio tiene alargar una transacción de solo lectura (piensa en el undo y en ORA-01555)?
Al intentar lanzar un UPDATE dentro de una transacción READ ONLY (20261206T130137Z_C14_diagnosticar.txt, bloque 3), Oracle devolvió el error ORA-01456 porque este modo prohíbe cualquier operación de escritura (INSERT, UPDATE o DELETE), lo que lo hace ideal para informes al dejar explícito que no modifica datos. El precio de alargar demasiado una transacción de solo lectura es que necesita que el undo siga disponible para reconstruir una foto cada vez más antigua frente a todos los cambios concurrentes, pero esa lectura no lo protege; en nuestro entorno UNDO_RETENTION está fijado en 900 segundos (15 minutos) en UNDOTBS1 (bloque 1), aunque ese valor es solo un objetivo y no una garantía (sin RETENTION GUARANTEE), por lo que si el tablespace de undo es pequeño y Oracle reutiliza los bloques antes de tiempo, la consulta acabará fallando igualmente con ORA-01555 (snapshot too old).

## Parte C · C05 · ORA-01555
1. Tamaño del undo, AUTOEXTENSIBLE, UNDO_RETENTION y a qué segundo falló el informe. ¿Qué dicen MAXQUERYLEN y SSOLDERRCNT de V$UNDOSTAT?
Según 20261206T130444Z_C05_provocar.txt, el tablespace UNDO_L8 tenía 10 MB con AUTOEXTENSIBLE = NO y UNDO_RETENTION = 900 s, pero el informe falló con ORA-01555 a los 20,29 segundos tras leer solo 1 fila, señalando el error el segmento _SYSSMU14_144623389$ cuyo undo ya se había reutilizado (20261206T130507Z_C05_entender.txt, registrado en el alert log a las 13:05:07). En V$UNDOSTAT (20261206T130518Z_C05_diagnosticar.txt y 20261206T130616Z_C05_observar.txt), SSOLDERRCNT = 1 contabiliza ese error ORA-01555 en la franja 13:04-13:05, mientras que MAXQUERYLEN = 0 se explica porque lo más probable es que Oracle solo apunte ahí las consultas que llegan a terminar, y la nuestra cayó a medias. Además, el undo tenía 9 MB UNEXPIRED y TUNED_UNDORETENTION cayó de 96 s a 20 s, lo que demuestra que sin espacio libre Oracle no podía cumplir los 900 s y tuvo que pisar las imágenes antiguas.
2. ¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?
El error ORA-01555 lo sufre el lector (el informe), porque intenta mantener la foto del SCN inicial, pero lo provocan los escritores (los lotes, que terminaron bien en 4,32 s), ya que al hacer COMMIT cada 1000 filas liberan sus bloques de undo y, al haber solo 10 MB fijos, Oracle los reutiliza enseguida (confirmar muy a menudo empeora el problema). Activar RETENTION GUARANTEE no es gratis porque obliga a no sobrescribir el undo dentro del tiempo de retención; eso salva al lector, pero si se llena el tablespace hace fallar a los escritores con ORA-30036 al quedarse sin sitio para escribir undo nuevo, cambiando un fallo por otro. Por eso la solución real (20261206T130541Z_C05_solucionar.txt y 20261206T130608Z_C05_validar.txt) fue subir UNDO_RETENTION a 1800 s y ampliar el espacio a 200 MB con AUTOEXTEND ON (máx. 2 GB), logrando leer las 200000 filas sin errores.

## Parte C · C06 · ORA-30036
1. Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.
Según 20261206T131007Z_C06_validar.txt (V$TRANSACTION.USED_UBLK), el UPDATE masivo de 200 000 filas necesitaba 5651 bloques de undo, que son 44,1 MB (más de cuatro veces el tamaño disponible). Cuando falló (20261206T130907Z_C06_provocar.txt y 20261206T130912Z_C06_entender.txt), el tablespace UNDO_L8 tenía solo 10 MB con AUTOEXTENSIBLE = NO y, además, en 20261206T130926Z_C06_diagnosticar.txt se ve que 8,4 MB ya estaban ocupados como UNEXPIRED (y 0,6 MB EXPIRED), por lo que apenas quedaba espacio libre. Por eso la sentencia saltó a los 1,94 segundos con ORA-30036 («unable to extend segment by 8»), quedando reflejado en V$UNDOSTAT como NOSPACEERRCNT = 1 en la franja 13:04 (junto al 1 de ORA-01555 que venía del caso anterior), mientras que Oracle deshizo todo lo llevado hasta ese punto por atomicidad de sentencia para no dejar la tabla a medias.
2. ¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?
Si partieras la carga en lotes haciendo COMMIT intermedios se rompería la atomicidad del proceso completo: dejaría de ser «todo o nada» y, si el trabajo fallara a mitad, los lotes ya confirmados no se podrían deshacer con un ROLLBACK, dejando los datos a medias y obligando a gestionar desde qué punto reanudar. Además, confirmar tan seguido libera los bloques de undo mucho antes y traslada el problema a los lectores largos que estén consultando la tabla a la vez, provocando errores ORA-01555 como vimos en C05 al confirmar cada 1000 filas. Solo aceptaría partirlo por lotes si el proceso fuera reanudable o idempotente (con una marca de progreso clara), se ejecutara en una ventana de mantenimiento sin lectores concurrentes y fuera imposible ampliar el tablespace; si el negocio exige integridad total, la solución real es dimensionar el undo para la transacción más grande con margen (200 MB autoextensible en 20261206T130941Z_C06_solucionar.txt).

## Parte C · C12 · Recuperación de la instancia
1. ¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.
Tras la caída y el arranque (20261206T131321Z_C12_validar.txt), la cuenta 1 quedó en 1111 y la cuenta 2 volvió a 1000. La cuenta 1 sobrevive por durabilidad: al confirmar con COMMIT antes de la caída (20261206T131208Z_C12_provocar.txt), el proceso LGWR bajó su redo al disco antes de dar el ok, así que el cambio estaba a salvo aunque el bloque de datos siguiera en memoria; en cambio, el 2222 de la cuenta 2 no tenía COMMIT, así que por atomicidad Oracle lo deshizo con el undo al recuperar. En el alert log (20261206T131230Z_C12_diagnosticar.txt y 20261206T131315Z_C12_solucionar.txt) se ve la caída brusca y la recuperación automática (excluyendo la PDB 2, que es PDB$SEED y estaba limpia):

Shutting down Oracle instance (abort)
Instance terminated by USER
Started redo application
Completed redo application of 3.92MB
Completed crash recovery
2. ¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?
La recuperación tras un fallo de instancia sigue el orden roll forward → abrir base → roll back. Primero, en el roll forward, Oracle reaplica los 3,92 MB de redo en línea (20261206T131315Z_C12_solucionar.txt), rehaciendo todos los cambios (incluido el 2222 sin confirmar y sus bloques de undo asociados) para dejar los ficheros exactamente igual que justo antes del SHUTDOWN ABORT. Luego abre la base y SMON (o cualquier sesión que toque esas filas) ejecuta el roll back usando ese undo recién reconstruido para deshacer lo que no tenía COMMIT, devolviendo la cuenta 2 a 1000 (20261206T131321Z_C12_validar.txt). No hizo falta restaurar ninguna copia de seguridad ni aplicar archivelogs porque el ABORT solo mata la memoria y los procesos de la instancia, dejando los datafiles y el redo en línea intactos en disco (con FAST_START_MTTR_TARGET = 0, es decir, el límite de tiempo de recuperación desactivado, y un ESTIMATED_MTTR de 6 segundos estimados por Oracle).

## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?
Según 20261206T131625Z_C15_provocar.txt y 20261206T131628Z_C15_entender.txt, antes del borrado había 20 movimientos en la cuenta 77 y se anotó el SCN 11584292; tras ejecutar y confirmar el DELETE quedaron 0 filas (por lo que ya no servía un ROLLBACK), pero lanzando una consulta Flashback con AS OF SCN 11584292 (20261206T131634Z_C15_diagnosticar.txt, bloque 1) se volvieron a ver los 20 registros originales y se recuperaron mediante INSERT ... SELECT ... AS OF SCN (20 rows created en 20261206T131644Z_C15_solucionar.txt, regenerándose su ID IDENTITY). Esta recuperación es posible mientras la imagen anterior de las filas siga viva en el undo: en nuestro entorno UNDO_RETENTION está en 900 segundos (15 minutos), aunque al estar en NOGUARANTEE es solo un objetivo y si el espacio se llenara y Oracle reutilizara esos bloques antes de tiempo, la consulta AS OF SCN fallaría con ORA-01555 (garantizarlo con RETENTION GUARANTEE evitaría esa pérdida a costa de arriesgar a los escritores a un ORA-30036).
2. Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?
Al cargar las 20 000 filas en la tabla temporal (20261206T131634Z_C15_diagnosticar.txt, bloque 2), con TEMP_UNDO_ENABLED = FALSE se generaron 124 816 bytes de redo, mientras que con TEMP_UNDO_ENABLED = TRUE bajó a solo 280 bytes; esto ocurre porque con FALSE el undo de la tabla temporal se escribe en el tablespace de undo normal (UNDOTBS1), que sí genera redo, y con TRUE se desvía al tablespace temporal (TEMP), ahorrando redo y E/S en disco. Por otro lado, al cambiar UNDO_TABLESPACE en caliente (bloque 3), el tablespace antiguo UNDOTBS1 quedó con sus 10 segmentos en estado OFFLINE y el nuevo UNDO_L8B pasó a tener sus 10 segmentos ONLINE (solo puede haber un undo activo por PDB); en nuestra prueba UNDOTBS1 pasó directamente a OFFLINE y no a PENDING OFFLINE porque en ese instante no había transacciones activas usándolo, estado intermedio que sí habría aparecido si hubiera quedado alguna transacción sin confirmar impidiendo borrar el tablespace antiguo hasta su cierre.

## Parte D · Incidente 1 · INC-8NN
- **Síntoma (con números):**
- **Pasos del PB-8 seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**

## Parte D · Incidente 2 · INC-8NN
- **Síntoma (con números):**
- **Pasos del PB-8 seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**

## Parte E · Reflexión
1. De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?
2. Un caso sin ★ (C07, C08, C10 o C11) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
