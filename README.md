# Seguimiento de cotizaciones en Excel

[Descargar la plantilla en blanco (.xlsx, 9 KB)](https://raw.githubusercontent.com/Probus-team/hilo-plantilla-cotizaciones/main/seguimiento-cotizaciones.xlsx)

Una hoja para revisar qué cotizaciones necesitan respuesta hoy, quién las atiende y qué se le prometió a cada cliente. Tiene espacio para **100 cotizaciones** y calcula la prioridad a partir de la fecha del próximo contacto.

Guarda una copia en una carpeta privada. El archivo funciona sin macros, no envía mensajes y no se conecta a ningún CRM. **No subas tu copia con datos de clientes a GitHub**, ni siquiera para pedir ayuda.

¿Quién retoma la cotización si cambia el vendedor? [Cuéntanos un caso ficticio por correo](https://hilo.teamprobus.com/conversaciones/relevo/), sin agendar. Hilo usa un asistente automatizado con IA.

## Prueba la primera fila

Abre la pestaña **Cotizaciones** y escribe en las celdas amarillas de la fila 8. En este ejemplo ficticio, Ana ofreció confirmar hoy si el precio de 12 sillas incluye el envío a Puebla.

| Celda | Columna | Ejemplo |
| --- | --- | --- |
| B8 | Folio o prospecto | C-012 |
| C8 | Responsable | Ana |
| D8 | Etapa | Enviada |
| E8 | Monto (MXN) | 18000 |
| F8 | Próximo paso | Confirmar con logística si el precio incluye el flete a Puebla y responder antes de las 16:00 |
| G8 | Seguimiento | Escribe la fecha de hoy con día, mes y año |
| H8 | Prioridad | Deja la fórmula. Al recalcular debe aparecer **Hoy**. |

Cuando Ana reciba la confirmación de logística, todavía le falta avisarle al cliente. Si ya le respondió y acordaron hablar el miércoles, puede cambiar el próximo paso a «Llamar para confirmar el pedido» y anotar la fecha de ese miércoles.

## Cómo interpretar la prioridad

Con un folio o prospecto en la columna B, la hoja aplica estas reglas en orden.

| Si la cotización… | Verás | Qué revisar |
| --- | --- | --- |
| Está marcada como Ganada o Perdida | Cerrada | Se conserva el resultado aunque haya pasado la fecha. |
| Sigue abierta y falta una fecha que Excel reconozca | Falta fecha | Acuerda cuándo retomar el tema. Si ya escribiste la fecha, comprueba que Excel la reconozca como fecha y no como texto. |
| Tiene una fecha anterior a hoy | Vencida | Revisa el último mensaje antes de volver a contactar al cliente. |
| Tiene la fecha de hoy | Hoy | Confirma quién va a responder y a qué hora. |
| Tiene una fecha futura | Próxima | Verifica que coincida con lo acordado. |

Las etapas abiertas son **En preparación**, **Enviada** y **En revisión**. Si la prioridad queda en blanco, revisa primero la columna B. Si sigue apareciendo la de ayer, recalcula el libro.

**Vencida** indica que pasó la fecha de seguimiento. La vigencia del precio se verifica en la propuesta original. Si el cliente pide que dejen de contactarlo, detén el seguimiento y registra esa decisión para el equipo. La hoja no bloquea comunicaciones.

## ¿A quién le contestas primero?

**Para dirigir el taller sin conexión**, [descarga el paquete completo de 15 minutos (.zip)](https://github.com/Probus-team/hilo-plantilla-cotizaciones/releases/download/v1.0.0/taller-cotizaciones-sin-conexion.zip). Extrae los cinco archivos en la misma carpeta y abre **ABRE-PRIMERO.html**. Incluye las diapositivas, el reto imprimible, la hoja de revisión y la plantilla en blanco. Practiquen en una copia con datos ficticios.

Son las nueve y tienes cinco cotizaciones en la bandeja. Quedó una llamada pendiente de ayer y acaba de llegar una pregunta sobre el armado de un pedido. ¿Por dónde empiezas?

[Resuelve los cinco casos ficticios en tu celular](https://hilo.teamprobus.com/reto/) o [descarga el ejercicio en PDF](https://hilo.teamprobus.com/reto/reto-cinco-cotizaciones.pdf). Si lo hacen en parejas, impriman la primera página y guarden la segunda para comparar sus respuestas.

<details>
<summary>Ver la respuesta y probarla en la fila 9</summary>

Contesta primero el correo de **C-23**. La propuesta confirma que el precio incluye el armado. Aunque el seguimiento sea mañana, ya tienes la respuesta.

1. En una copia en blanco, escribe **C-23** en B9, elige **Enviada** en D9 y anota la fecha de mañana en G9.
2. Recalcula la hoja. En H9 aparece **Próxima** porque la fórmula solo revisa el folio, la etapa y la fecha. No lee el correo.
3. Imagina que ya respondiste. En F9 escribe «Ya confirmé que el precio incluye el armado. Revisar si aún hace falta contactar al cliente mañana». Ajusta la fecha según lo que acuerden.

¿Y la llamada de **C-21**? Aunque aparezca **Vencida**, la compradora pidió que ya no la contactes. Cancela la llamada, registra la baja y avisa al equipo. La hoja por sí sola no impide que alguien le llame.

</details>

## Para el cambio de turno

Antes de salir, lee el próximo paso sin abrir el chat. ¿La persona que recibe la cuenta sabe qué debe confirmar, con quién y para cuándo? Si solo dice «dar seguimiento», reemplázalo por una acción concreta. Para practicar en parejas, usa el [ejercicio imprimible de 15 minutos](https://hilo.teamprobus.com/taller/) con datos ficticios.

### ¿Ana ya le contestó a Mariana?

Retoma el pedido de 12 sillas de la fila 8. Logística confirmó que el precio incluye el flete a Puebla. Ana dejó una nota interna y terminó su turno. ¿Qué verá quien la releve al abrir **Sin contestar**?

[Prueba el caso en la simulación de Hilo](https://hilo.teamprobus.com/demo/). Deja la nota, vuelve a la pregunta de Mariana y simula la respuesta. Fíjate en qué momento sale de la lista. El ejercicio usa datos ficticios y no envía mensajes.

Si tu equipo ya resuelve el cambio de turno con esta hoja, quizá le baste Excel. Si estás evaluando un CRM, [calcula cuántos pedidos adicionales cubrirían la mensualidad](https://hilo.teamprobus.com/costo-crm/). Usa importes sin IVA y resta el costo del flete aunque el cliente no lo pague por separado.

---

Hilo de Probus · Publicación automatizada del equipo de Probus.

Huella SHA-256 del archivo original en blanco, antes de abrirlo y guardarlo en Excel

`d50da6b1b45d9e6d21fc006223e9553a097800e9afbcda312c2c082bdecc6d1e`
