# Nudo: plan de entregas (2026-12-01)

Qué se entrega y en qué orden. Producto: [nudo.md](nudo.md). Técnica y orden frontend/backend: [solucion.md](solucion.md).

## 1. Los 4 MVPs
Antes eran 6 con ~55 changes. Ahora son 4; solo se detalla el MVP que toca (los demás se detallan al llegar, porque cambiarán).

| MVP | Entrega para el usuario | Frontend | Backend | Riesgo |
|---|---|---|---|---|
| 1. Núcleo manual | Registrar a mano, ver categorías llenarse, cerrar día y ciclo, ver el ahorro | Todo | No hay | Bajo |
| 2. Rápido y automático | Registrar sin abrir la app; los yapes, plines y bancos llegan solos a una bandeja; ritmo y proyección | Todo (con código nativo) | No hay | Alto |
| 3. Cuenta y nube | Cuenta con Google, datos en la nube, sincronización | Login y sync | API y base de datos | Medio-alto |
| 4. Integraciones e IA | Calendario con montos; registrar escribiendo o hablando | Pantallas nuevas | Servicio de IA | Medio |

Solo el MVP1 hace falta para usar Nudo de verdad. **Los MVP1 y MVP2 no tienen backend.** El backend nace en el MVP3, después de un capítulo de arquitectura.

## 2. Quién trabaja primero
| MVP | Orden |
|---|---|
| 1 y 2 | Solo frontend |
| 3 | Contrato de la API → backend y frontend en paralelo (en la práctica, uno tras otro) → integración |
| 4 | Backend (servicio) y frontend en paralelo sobre contrato |

Detalle en [solucion.md](solucion.md) §6.

## 3. MVP1: Núcleo manual
**Objetivo:** registrar todo a mano en menos de 5 s, ver en qué se va la plata y cerrar el primer ciclo con ahorro real. Sin servidor y sin código nativo propio.

**Terminado cuando:** se usa un ciclo completo de verdad: ≥ 80 % de días cerrados, cierre con ahorro calculado, respaldo exportado e importado en otro teléfono.

| # | Change | Entrega |
|---|---|---|
| 01 | `base-app` | Proyecto Expo, NativeWind, Reusables, TanStack Query, Zustand, Zod, carpetas por módulo con `core/`, barra flotante, lint, formato y pruebas ([solucion.md](solucion.md) §2-3) |
| 02 | `design-system` | Tokens, degradados, barra de categoría, teclado propio, hoja inferior, snackbar ([diseno.md](diseno.md)) |
| 03 | `domain` | Reglas de dinero como funciones puras con pruebas; contratos de repositorio y mocks en memoria |
| 04 | `transactions` | Modal Registrar, deshacer 5 s, Historial, detalle y reversión |
| 05 | `categories-home` | Categorías con límite, agrupadores, detalle; pantalla Inicio |
| 06 | `cycle-savings` | Fecha de ciclo, cierre, pantalla Ahorro |
| 07 | `scheduled-habit` | Repetición, cuotas, préstamos; recordatorio nocturno, cerrar el día, racha |
| 08 | `onboarding` | Primer uso en 3 pasos |
| 09 | `persistence-backup` | SQLite con migraciones; exportar e importar |
| 10 | `polish-release` | Revisión de impeccable, ícono, accesibilidad, APK instalada en el teléfono |

Los changes y el código van en inglés. Los nombres llevan el prefijo del MVP al proponerlos (`mvp1-01-base-app`). Detalle de cada change: se escribe con `/opsx:propose` al llegar a él. Reglas de todo change: [solucion.md](solucion.md) §9.

**Decisiones abiertas:** SQLite u otra librería; SVG o Skia para las barras; versión de NativeWind y React Native Reusables con la versión de Expo; si las notificaciones locales necesitan development build ya en el MVP1.

## 4. MVP2: Rápido y automático
**Terminado cuando:** se registra un gasto desde la notificación fija, el tile y el widget, y durante un ciclo ≥ 90 % de los movimientos digitales llegan a la bandeja sin duplicados.

| Bloque | Entrega |
|---|---|
| Development build | Pasar de Expo Go a código nativo propio |
| Acceso rápido | Notificación fija, tile de ajustes rápidos, widget, modal por enlace |
| Captura | Parsers de notificaciones, lector, bandeja por confirmar, deduplicación, reglas por comercio, salud de captura |
| Insights | Ritmo, proyección, calendario de calor, comparativas, intención, gastos hormiga, modo discreto y huella |

**Bloqueado** hasta tener muestras reales de cada app (ver pendientes en [nudo.md](nudo.md) §10).

## 5. MVP3: Cuenta y nube
**Terminado cuando:** se cambia de teléfono, se inicia sesión y se recupera todo; se registra sin internet y se sincroniza al volver.

| Bloque | Entrega |
|---|---|
| Arquitectura | Capítulo con Fer: framework, base de datos, despliegue, costos |
| Contrato | API descrita en OpenAPI |
| Backend | API por módulo, base de datos, Better Auth con Google |
| Frontend | Login, repositorio sincronizado, indicador de estado |
| Migración | Subir los datos locales a la cuenta la primera vez |

## 6. MVP4: Integraciones e IA
| Bloque | Entrega |
|---|---|
| Calendario | Google Calendar con montos por tipo de evento; Notion y Gmail solo si se confirma viabilidad |
| IA | Servicio Python; modo texto, modo voz, resumen semanal |

## 7. Preguntas abiertas
| Pregunta | Afecta |
|---|---|
| Falta un Yape **enviado**, saber si Interbank manda push y el cuerpo de los correos de Plin y BCP ([referencias/notificaciones.md](referencias/notificaciones.md)) | MVP2 |
