He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 7 · E035

<!--
CÓMO SE RELLENA (léelo y borra este comentario si quieres; el script de evaluación lo ignora)
- La PRIMERA línea es obligatoria y no se toca: «He leído la política de uso de IA de la asignatura.»
- Copia este archivo como docs/bitacora/lab7-ia.md (junto a lab7-respuestas.md) y pon tu código en el título.
  Cada laboratorio tiene el suyo: el del Lab 6 (lab6-ia.md) no se toca.
- Si NO has usado IA: deja solo la línea «No he usado IA.» y borra la entrada de ejemplo.
- Si la has usado: borra la línea «No he usado IA.» y escribe UNA entrada por cada uso, con los 7 campos.
  Un campo vacío es una entrada incompleta (D3: −0,5 por entrada).
- Preguntar a la IA como tutor o corregir la ortografía de un texto propio está permitido: decláralo también.
  Si no copiaste código, escribe «no aplica» en «Código recibido» y en «Evidencia de ejecución» (no cuentan como vacíos).
  Los demás campos son siempre obligatorios.
- Una entrada con TODOS los campos vacíos (la de ejemplo sin tocar) no cuenta: se ignora.
- El código copiado de una IA puntúa si lo EJECUTAS en tu contenedor, lo EXPLICAS con tus palabras,
  dices para qué lo usaste y adjuntas aquí el código y el prompt LITERAL.
-->



## Entrada 1
- **Herramienta:** Claude
- **Prompt (literal, copiado tal cual):**
```text
Página HTML con los comandos de la guía organizados por partes y acompañados de una breve descripción de cada uno.
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```text
Una página con las órdenes de la guía del Lab 7 organizadas por partes, con una breve explicación de cada comando.
```
- **Dónde lo usé (parte, script o pregunta):** Partes A a H
- **Propósito (para qué lo necesitaba):** Tener todos los comandos de la práctica organizados en un mismo sitio, agilizar su consulta durante el laboratorio y conservarlos para poder revisarlos y utilizarlos como referencia una vez finalizada la práctica.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Recopila y organiza los comandos de la guía en una página, permitiendo consultarlos y copiarlos individualmente, además de entender mejor para qué sirve cada uno gracias a sus breves descripciones.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** docs/bitacora/lab7/evidencia/
## Entrada 2
- **Herramienta:** Claude
- **Prompt (literal, copiado tal cual):**
```text
Quiero arreglar mis 3 errores (C08, C14 y C18).
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
UPDATE tiendasur.cliente SET ciudad = 'Ciudad' || LPAD(MOD(id_cliente, 2000), 4, '0') WHERE ciudad <> 'Lorca';
UPDATE tiendasur.pedido SET fecha_pedido = fecha_pedido + INTERVAL '365' DAY(3);
UPDATE tiendasur.pedido SET estado = CASE WHEN id_pedido > 980000 THEN 'P' ELSE 'C' END WHERE id_pedido > 980000 OR estado = 'P';
COMMIT;
```
- **Dónde lo usé (parte, script o pregunta):** Esquema TIENDASUR, antes de caso --preparar, para repetir C08, C14 y C18
- **Propósito (para qué lo necesitaba):** Ajustar los datos de mi TIENDASUR, generados con mi V004 (200 ciudades sin ceros, pedidos hasta 2025 y estados repartidos), a la distribución que esperan los casos C08, C14 y C18.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** UPDATE 1 (ciudades): cambia la ciudad de los clientes (salvo Lorca) a «Ciudad» más un número de 0 a 1999, rellenado con ceros hasta cuatro dígitos, para pasar de 200 ciudades a unas 2.000 con unos 50 clientes cada una. UPDATE 2 (fechas): suma 365 días a la fecha de cada pedido, pasando de 2023-2025 a 2024-2026, de modo que existen pedidos a partir del 1 de enero de 2026, que son los que busca C14; el (3) de DAY(3) es necesario porque 365 tiene tres dígitos. UPDATE 3 (estados): pone en pendiente ('P') los 20.000 pedidos más recientes (id mayor de 980000) y pasa a completado ('C') los demás que estaban en 'P'; los estados 'E' y 'D' no cambian, y así los pendientes quedan agrupados al final de la tabla y el índice de ESTADO lee unos 200 bloques en vez de unos 5.000. COMMIT: guarda los tres cambios en la base de datos.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** docs/bitacora/lab7/evidencia/casos/20261130T185534Z_00_preparar.txt, 20261130T190015Z_C08_entender.txt, 20261130T190117Z_C14_entender.txt y 20261130T190913Z_C18_entender.txt
