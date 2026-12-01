# Nudo: documento general (2026-11-26)

Contexto completo de la app, de punta a punta. Es la **fuente de verdad del producto**. Diseño: [diseno.md](diseno.md). Solución técnica: [solucion.md](solucion.md). Plan de entregas: [mvps.md](mvps.md). Reglas de código: [codigo-limpio.md](codigo-limpio.md). Referencias: [benchmark](referencias/benchmark.md), [notificaciones](referencias/notificaciones.md) y [mockups originales](referencias/mockups/) (anti-referencia visual).

Estados: **Declarado** (lo decidió Fer), **Propuesto** (sugerencia de Claude o de los agentes, pendiente), **A verificar** (dato externo sin confirmar).

## 1. Qué es
Nudo es una app móvil (Expo, Android) para registrar **todos los gastos e ingresos** con el mínimo esfuerzo y saber en qué se va la plata. Cada categoría tiene un **límite en soles** que se va llenando con los gastos; la app avisa antes de que se llene; lo que sobra al cerrar el ciclo se vuelve **ahorro**. Más adelante captura sola los gastos desde las notificaciones de Yape, Interbank y Plin.

| Dato | Valor | Estado |
|---|---|---|
| Nombre | **Nudo**, por el nudo del quipu inca (cuerdas con nudos para llevar cuentas). Antes "Quipu" y "Kipu"; "Micoin" descartado. Repo: `haui-ju/nudo` | Declarado (2026-12-01) |
| Usuarios | Primero Fer; después, publicación para otros peruanos | Declarado |
| Plataforma | Android, Expo (React Native) | Declarado |
| Moneda e idioma | Soles (S/), español de Perú | Declarado |
| Riesgo de marca | "Quipu" chocaba con "Quipuk" (app peruana de finanzas) y "Khipu" (pagos, Chile): por eso se cambió. "Nudo" es una palabra común y puede haber otras apps con ese nombre: revisar Play Store e INDECOPI antes de publicar | A verificar |
| Publicación en Play Store | Cuota única de US$25. Las cuentas personales nuevas necesitan una prueba cerrada con ≥ 12 testers durante 14 días seguidos antes de producción. Mientras tanto: APK directo al teléfono, gratis | Confirmado (soporte de Google, 2026-11-28) |

## 2. Dolor y métrica de éxito
| Punto | Detalle | Estado |
|---|---|---|
| Dolor | Olvida en qué gasta; no sabe en qué se le va la plata | Declarado |
| Velocidad de registro | **Monto + 2 toques, en menos de 5 s** (teclear "18.50" ya son 5 toques; "3 toques" no era honesto) | Declarado |
| Métrica estrella | % de días del ciclo **cerrados** en la revisión nocturna. Meta ≥ 80 % | Declarado |
| Métricas de control | Ahorro confirmado en cuenta por ciclo; % de gastos marcados "apuro" (desde el MVP2) | Declarado |
| Hueco de mercado | Ninguna app peruana junta Yape, Plin y bancos en un presupuesto ni lee sus notificaciones (benchmark) | Declarado |

## 3. Modelo de dinero
| Concepto | Regla | Estado |
|---|---|---|
| Ingreso | Es un **movimiento de tipo ingreso** con un campo **fuente** (sueldo, extra, gratificación, préstamo, otro). Es **referencia**: ningún gasto lo descuenta | Declarado |
| Categoría | Tiene un **límite fijo en soles** por ciclo. Es única (no está en dos agrupadores). **No existe modo %** | Declarado |
| Categoría fija | Siempre existe, no se borra, sí se renombra. Es una categoría más, con límite en soles (ej. universidad S/900) | Declarado |
| Agrupador | Solo visual: suma categorías, sin límite propio | Declarado |
| Gasto | Se asigna a una categoría y se **acumula**; no resta nada. Consumo = suma de gastos; % usado = consumo ÷ límite. El saldo se **calcula**, no se guarda | Declarado |
| Exceso | Una categoría puede pasarse de su límite y el gasto total puede superar el ingreso. Nunca se bloquea | Declarado |
| Aviso | Al 90 % y al 100 % de cada categoría. Umbral configurable en Ajustes | Declarado |
| Ciclo | Empieza el día que el usuario define en la app (fin de mes, quincena, etc.) | Declarado |
| Préstamo | Entra como ingreso (fuente "préstamo"); cada pago o cuota es un gasto programado en su fecha | Declarado |
| Reversión | Todo registro se puede revertir; deshacer de 5 s tras guardar | Declarado |
| Puedes gastar hoy | (límites de categorías variables − gastado en ellas) ÷ días que quedan del ciclo. Es la cifra principal de Inicio | Declarado |
| Aviso de límites vs ingreso | Si los límites suman más que el ingreso del ciclo: "Tus límites suman S/ 3,500 y tu ingreso es S/ 3,000" | Declarado |

### Tipos de movimiento
| Tipo | ¿Llena categoría? | ¿Cuenta en ahorro? |
|---|---|---|
| Gasto | Sí | Resta vía exceso/flujo |
| Ingreso (con fuente) | No | Suma al flujo (excepto fuente "préstamo") |
| Transferencia propia | No | No |
| Reembolso | Resta del consumo de su categoría | Sí, vía categoría |
| Aporte a ahorro | No | Suma al ahorro acumulado |
| Retiro de ahorro | No | Resta del ahorro acumulado |

### Ahorro
| Regla | Detalle | Estado |
|---|---|---|
| Ahorro del ciclo | **mín(Σ sobrantes − Σ excesos, ingresos del ciclo sin préstamos − gastos del ciclo)**, con piso en 0 | Declarado (2026-11-26) |
| Por qué el mínimo | Evita ahorro ficticio: si los límites suman más que el ingreso, la app no puede marcar ahorro donde hubo déficit | Declarado |
| Sin ingreso registrado | Se usa solo la parte de categorías y se marca "sin respaldo de ingreso" | Declarado |
| Dinero sin asignar | Si el flujo supera lo de categorías, al cerrar se **ofrece** (sin forzar) un aporte por la diferencia | Declarado |
| Aporte y retiro | Movimientos manuales sobre el ahorro acumulado | Declarado |
| En cuenta vs en la app | Al cerrar, el usuario confirma si pasó el ahorro a su cuenta | Declarado |

| Caso | Ingreso | Gasto | Por categorías | Flujo | Ahorro del ciclo |
|---|---|---|---|---|---|
| Límites (S/3,500) mayores que el ingreso | S/3,000 | S/3,200 | S/300 | −S/200 | **S/0** y aviso "gastaste S/200 más de lo que entró" |
| Con préstamo de S/1,000 | S/3,000 + 1,000 | S/3,200 | S/300 | −S/200 (el préstamo no cuenta) | **S/0** |
| Caso sano | S/3,500 | S/3,100 | S/250 | S/400 | **S/250** |

## 4. Hábito nocturno
| Pieza | Regla | MVP |
|---|---|---|
| Recordatorio | Notificación local a las 00:30 (configurable): "¿Registraste lo de hoy?" | 1 |
| Cerrar el día | Abre Historial en "Hoy"; botón **Cerrar el día** marca el día como revisado | 1 |
| Racha | Días cerrados seguidos, con 1 día de gracia por semana. Premia registrar, no dejar de gastar | 1 |
| Intención | En el cierre del día, pregunta opcional "necesario / gusto / apuro" | 2 |

## 5. Fuentes de movimientos
| Fuente | Qué hace | MVP |
|---|---|---|
| Manual | Modal con teclado propio | 1 |
| Programados | Gastos fijos, cuotas y pagos de préstamos con frecuencia y hora. Se generan al llegar la fecha o al abrir la app (Android no garantiza tareas con la app cerrada); se pueden revertir | 1 |
| Acceso rápido | Notificación fija, Quick Settings tile y widget abren el modal | 2 |
| Notificaciones de Yape, Interbank, Plin | Van a una **bandeja por confirmar** con fecha, hora, monto, contraparte, fuente y categoría sugerida. No cuentan hasta confirmar | 2 |
| Calendario (Google, Notion) | Eventos (cumpleaños S/100, fiestas S/200 por defecto) como recordatorios que se concilian con el pago real | 4 |
| Correo (Gmail) | Solo si se verifica viable | 4 (a verificar) |
| Modo IA | Texto en lenguaje natural o voz | 4 |

## 6. Pantallas
Navegación: **barra flotante con 4 destinos** (Inicio, Historial, Categorías, Ahorro) y un **"+" central** para registrar. Ajustes desde el avatar. Detalle visual en [diseno.md](diseno.md).

| # | Pantalla | Tipo | Contenido | MVP |
|---|---|---|---|---|
| 1 | Onboarding | Flujo (3 pasos) | Ciclo, ingreso, categorías con plantillas en soles y la fija | 1 |
| 2 | Inicio | Destino | "Puedes gastar hoy S/X", hasta 3 categorías en riesgo, próximo programado, racha | 1 |
| 3 | Historial | Destino | Por día con total diario, búsqueda, filtro por tipo y fuente, vista "Hoy" con "Cerrar el día" | 1 |
| 4 | Registrar | Modal (hoja) | Teclado propio, chips de las 5 categorías más usadas (por defecto la última usada), tipo, fuente, nota, fecha, interruptor "repetir", aviso previo "llegará a 92 %" | 1 |
| 5 | Categorías | Destino | Barras por categoría, agrupadores, crear y editar | 1 |
| 6 | Detalle de categoría | Pantalla | Barra grande, movimientos, editar límite | 1 |
| 7 | Detalle de movimiento | Hoja | Editar, revertir | 1 |
| 8 | Ahorro | Destino | Total, cuerda de ciclos cerrados, aportes y retiros | 1 |
| 9 | Cierre de ciclo | Flujo | Ahorro del ciclo, sobrantes y excesos, confirmar aporte | 1 |
| 10 | Ajustes | Lista | Ciclo, programados, umbral, recordatorio, tema, respaldo | 1 |
| — | Bandeja por confirmar, reglas por comercio, salud de captura | Pantallas | Captura automática | 2 |
| — | Login, estado de sincronización | Flujo / indicador | Cuenta | 3 |
| — | Calendario | Pantalla | Eventos con monto | 4 |
| — | Modo IA, resumen semanal | Modal / vista | IA | 4 |

**Eliminadas respecto a los mockups:** Proyecciones (repetía Inicio), Ingresos y fuentes (es un tipo de movimiento), campana de alertas, comparativas y filtros mes/semana/año en el MVP1, "¿Factura?", pantalla propia de programados, "¿Me alcanza?" como pantalla (vive en el modal).

## 7. Características por MVP
| Característica | MVP |
|---|---|
| Registro manual, categorías con límite, agrupadores, ciclo y cierre con ahorro, programados, hábito nocturno, respaldo CSV/JSON, tema oscuro | 1 |
| Acceso rápido (notificación fija, tile, widget), captura de notificaciones con bandeja, deduplicación, reglas por comercio, salud de captura, medio de pago, prestado/presté, ritmo y proyección, calendario de calor, comparativas, intención, gastos hormiga, modo discreto, huella | 2 |
| Backend, Better Auth (Google), sincronización, respaldo en la nube | 3 |
| Calendario, Gmail (si es viable), modo IA (texto y voz), resumen semanal | 4 |
| Metas con barra y reparto de ingresos extraordinarios | Sin MVP hasta que metas.md tenga montos |

**Fuera del producto:** modo %, rankings contra otros, racha de "días sin gastar", bloqueo al 100 %, scraping o login bancario, OCR de recibos, consejos de inversión o AFP, anuncios u ofertas de préstamos, rebalanceo de límites (basta editarlos), bolsillo de efectivo, gasto "fuera de presupuesto".

## 8. Arquitectura
La solución técnica (carpetas, stack, capas, módulos como cajas negras, orden frontend/backend) vive en [solucion.md](solucion.md). Las reglas de código, en [codigo-limpio.md](codigo-limpio.md).

## 9. Pendientes del producto
| Pendiente | Bloquea |
|---|---|
| Muestras que faltan: Yape enviado, push de Interbank, cuerpo de los correos de Plin y BCP ([referencias/notificaciones.md](referencias/notificaciones.md)) | MVP2 |
| Hallazgo: Plin, Interbank y BCP avisan por **correo**, no por push. Revisar si Gmail sube de prioridad (hoy es un spike del MVP4) | MVP2 / MVP4 |
| Viabilidad en Expo de notificación fija, tile y widget | MVP2 |
| Capítulo de arquitectura del backend (framework, despliegue, costos) | MVP3 |
| API de Notion Calendar y requisitos de Google | MVP4 |
| Montos objetivo de las metas (carro, tesis, etc.) | Metas |
| Nombre definitivo y verificación en Play Store e INDECOPI | Crear el proyecto y publicar |
| Futuro: alerta mensual de rentabilidad de AFP | — |
