He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 8 · E035

<!--
CÓMO SE RELLENA (léelo y borra este comentario si quieres; el script de evaluación lo ignora)
- La PRIMERA línea es obligatoria y no se toca: «He leído la política de uso de IA de la asignatura.»
- Copia este archivo como docs/bitacora/lab8-ia.md (junto a lab8-respuestas.md) y pon tu código en el título.
  Cada laboratorio tiene el suyo: los de los Labs 6 y 7 no se tocan.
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
- **Herramienta:** Claude (Anthropic) 
- **Prompt (literal, copiado tal cual):**
```text
Tengo que realizar el laboratorio 8 de bases de datos sobre concurrencia y undo en Oracle, te iré pasando las salidas para que luego te pase mis respuestas con mis palabras y me corrijas si me equivoco en algo
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica
- **Dónde lo usé (parte, script o pregunta):** Partes B, C y D (preguntas de los casos y postmortems).
- **Propósito (para qué lo necesitaba):** Entender conceptos de concurrencia, bloqueos y recuperación, y revisar mis respuestas para corregir errores antes de subirlas al repositorio.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** No incluye código; me sirvió de guía paso a paso para interpretar las evidencias generadas en mi terminal y ajustar detalles técnicos (como la diferencia entre UNDO_RETENTION como objetivo frente a garantía o el funcionamiento de NOT IN con NULL).
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** no aplica

## Entrada 2
- **Herramienta:** Claude (Anthropic)
- **Prompt (literal, copiado tal cual):**
```text
¿Cómo diagnostico INC-808?
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
SELECT NVL(segmento, '(NULL)') AS segmento, COUNT(*) FROM u8.segmento_vetado GROUP BY segmento;
SET LONG 2000
SELECT text FROM dba_views WHERE owner = 'U8' AND view_name = 'V_CAMPANA';
SELECT NVL(segmento, '(NULL)') AS segmento, COUNT(*) FROM u8.cliente GROUP BY segmento ORDER BY 1;
```
- **Dónde lo usé (parte, script o pregunta):** Parte D, incidente INC-808 (diagnóstico)
- **Propósito (para qué lo necesitaba):** Ver los datos de la tabla de vetados, el código de la vista y el reparto de clientes por segmento para encontrar por qué salía vacía.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** 
Línea 1: cuenta cuántos registros hay por segmento en u8.segmento_vetado y usa NVL para que el valor nulo se vea escrito como (NULL) en pantalla en lugar de salir en blanco.

Línea 2: amplía a 2000 caracteres el límite de salida de SQL*Plus para que no corte el código de la vista.

Línea 3: consulta dba_views para mostrar la definición SQL exacta con la que está creada la vista V_CAMPANA.

Línea 4: agrupa la tabla u8.cliente por segmento (mostrando también los nulos con NVL) y cuenta cuántos clientes hay en cada grupo ordenados alfabéticamente.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** docs/bitacora/lab8/evidencia/incidentes/20261206T132847Z_INC-808_verificar.txt
