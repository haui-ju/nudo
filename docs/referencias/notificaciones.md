# Muestras reales de notificaciones (2026-11-28)

Insumo del MVP2 (captura automática). Producto: [../nudo.md](../nudo.md). Fer pasó capturas de pantalla; aquí van **anonimizadas** (`<CONTRAPARTE>` = otra persona, `<TITULAR>` = Fer). Las capturas no se guardan en el repo porque llevan nombres reales.

## 1. Muestras
| # | Fuente | Canal | Título / remitente | Texto visible | Tipo | Monto visible | Estado |
|---|---|---|---|---|---|---|---|
| 1 | Yape | Notificación push de Android (app Yape) | `Confirmación de Pago` | `Yape! <CONTRAPARTE> te envió un pago por S/ 10` | Ingreso (te pagaron) | Sí | Confirmado (captura) |
| 2 | Plin (Interbank) | **Correo** (Gmail), no push | `Interbank Servicio al Cliente` / asunto `Constancia de Pago Plin` | `Hola, <TITULAR>, te enviamos tu Constancia de Pago Plin Te enviamo...` (cortado) | Pago Plin (gasto o ingreso: no se ve) | **No** en la vista previa | Confirmado (captura) |
| 3 | Interbank | Correo (Gmail) | `Interbank` / `Solicitud de acceso a Banca por Internet` | `Hola <TITULAR>, Recibimos tu solicitud de acceso a Banca por Intern...` | **No es movimiento** (ruido) | — | Confirmado (captura) |
| 4 | BCP (tarjeta de débito) | Correo (Gmail) | `BCP Notificaciones` / `Realizaste un consumo con tu Tarjeta de Débito BCP - Servicio...` | `Hola <TITULAR>, Realizaste un consumo de S/ 8.90 con tu T...` | Gasto (consumo con débito) | Sí | Confirmado (captura) |

## 2. Hallazgos
| Hallazgo | Consecuencia | Estado |
|---|---|---|
| Solo Yape llegó como notificación push; Plin, Interbank y BCP llegaron como **correo** | El lector de notificaciones (MVP2) solo ve el correo si Gmail lanza una notificación, y ahí viene recortado. Leer correos (hoy un spike del MVP4) gana importancia | Estimado (de las capturas) |
| La muestra de Yape es un **ingreso**. Falta un pago **enviado** | El caso principal (gasto con Yape) sigue sin muestra. No se sabe si Yape avisa con push de lo que tú pagas | A verificar |
| El correo de Plin no muestra monto en la vista previa | Hace falta el cuerpo completo del correo | Pendiente |
| BCP (tarjeta de débito) aparece como fuente y no estaba en el plan (Yape, Interbank, Plin) | Agregar BCP como fuente del MVP2 | Propuesto |
| Hay correos de banco que no son movimientos | El parser debe descartarlos; sirven como casos negativos de prueba | Propuesto |
| Formato de montos: `S/ 10` (sin decimales) y `S/ 8.90` | El parser acepta ambos | Confirmado (captura) |

## 3. Pendiente
| Falta | Cómo conseguirlo |
|---|---|
| Notificación de un Yape **enviado** | Hacer un yape de S/ 1 y capturar lo que llega (o confirmar que no llega nada) |
| Si la app de Interbank manda push (consumo con tarjeta, Plin) | Revisar los ajustes de notificaciones de la app Interbank y hacer un pago de prueba |
| Cuerpo completo de los correos de Plin y BCP | Abrir el correo y copiar el texto, con los nombres cambiados |
| Cómo se ve la notificación de Gmail en Android para esos correos | Captura del panel de notificaciones (no de la bandeja de Gmail) |
