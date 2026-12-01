# Nudo: solución técnica (2026-12-01)

Cómo se construye. Qué hace la app: [nudo.md](nudo.md). Cómo se ve: [diseno.md](diseno.md). Cómo se escribe el código: [codigo-limpio.md](codigo-limpio.md). Qué se entrega y cuándo: [mvps.md](mvps.md).

## 1. Repo y carpetas
Nudo es un **repo independiente** (`projects/nudo/`), fuera del git de FUTURO.

| Carpeta | Contenido | Desde |
|---|---|---|
| `frontend/` | App Expo (React Native + TypeScript + Expo Router), solo Android | MVP1 |
| `backend/` | API | MVP3 |
| `database/` | Esquema y migraciones del servidor | MVP3 |
| `docs/` | Estos documentos y las referencias | Hoy |
| `openspec/` | Specs y changes (OpenSpec) | Hoy |
| `.claude/` | Skills de OpenSpec e impeccable, para trabajar con Claude Code | Hoy |

## 2. Stack
Todo el código, los nombres y los archivos van **en inglés**; solo los textos que ve el usuario están en español de Perú (ver [codigo-limpio.md](codigo-limpio.md) §4).

| Necesidad | Elección | Estado |
|---|---|---|
| App | Expo + React Native + TypeScript estricto + Expo Router | Declarado |
| Estilos | **NativeWind** (Tailwind para React Native) | Declarado (2026-12-01), versión a verificar |
| Componentes | shadcn/ui no corre en React Native; su equivalente es **React Native Reusables** (mismo modelo: componentes copiados al repo, sobre NativeWind) | Propuesto, a verificar con la versión de Expo |
| Datos (lectura y escritura) | **TanStack Query** sobre los servicios | Declarado |
| Estado de UI | **Zustand** (solo estado de cliente: filtros, modal abierto, borrador del teclado). Los datos del dominio viven en Query, no en Zustand | Declarado |
| Formularios | **React Hook Form** + **Zod** (`@hookform/resolvers`) | Declarado |
| Validación | **Zod** en todos los bordes: formularios, importar respaldo, respuestas de la API, parsers de notificaciones | Declarado |
| Listas largas | **FlashList** (`@shopify/flash-list`). TanStack Virtual está pensado para el DOM y no es la herramienta de React Native: se usa solo si hay versión web | Propuesto, a verificar |
| Tablas | **TanStack Table** (sin interfaz propia, solo el modelo de datos) cuando aparezca una vista tabular, como comparar ciclos. Una app de teléfono casi no tiene tablas; no se instala hasta que haga falta | Propuesto |
| Datos en el teléfono | Repositorios detrás de contratos; primero memoria (mock), luego `expo-sqlite` (a confirmar) | Declarado / a confirmar |
| Animación | Reanimated; barras con `react-native-svg` o Skia (se decide midiendo en el primer build) | A decidir |
| Código nativo | Development build con config plugins desde el MVP2 | Declarado |
| Backend | Framework, base de datos y despliegue: capítulo de arquitectura antes del MVP3 | Pendiente |
| Login | Better Auth con Google | Declarado |
| IA | Servicio en Python (MVP4) | Declarado |
| Pruebas | Jest (servicios y repositorios) | Propuesto |

## 3. Estructura del frontend
Cada módulo vive en `frontend/src/modules/<module>/` con una carpeta **`core/`** que agrupa lo que no es pantalla: `services`, `queries` y `types`.

```
src/
  modules/
    <module>/
      index.ts            single public door
      core/
        types/            types, Zod schemas, repository contracts
        services/         domain rules (pure) and repository implementations
        queries/          TanStack Query hooks and query keys
      store/              Zustand store (UI state only)
      ui/                 screens and components
  shared/                 design-system components, utils (money, dates), providers
  app/                    Expo Router routes (thin: they only compose modules)
```

| Capa | Qué hace | Puede importar |
|---|---|---|
| `ui` | Pantallas y componentes; solo dibujan | `queries`, `store`, `shared` |
| `queries` | Hooks de TanStack Query que llaman a los servicios | `services`, `types` |
| `store` | Estado de UI con Zustand | `types` |
| `services` | Reglas de [nudo.md](nudo.md) §3 como funciones puras y repositorios | `types` |
| `types` | Tipos, esquemas Zod y contratos | nada |

Dependencias en una sola dirección. Las rutas de `app/` solo componen módulos. Si la estructura que usas en tus otros proyectos (rpx) difiere en algo, se ajusta aquí antes del primer change.

## 4. Módulos como cajas negras
Cada módulo tiene una sola puerta (`index.ts`) y habla con los demás por contratos. Reglas completas en [codigo-limpio.md](codigo-limpio.md) §1. Nombres en inglés.

| Módulo | Dominio (español) | Qué expone por fuera | Usa de otros | MVP |
|---|---|---|---|---|
| `transactions` | Movimientos | Registrar, editar, revertir, listar por día o categoría | `categories` (solo el id) | 1 |
| `categories` | Categorías | Crear, editar límite, agrupar, consumo y % usado | `transactions` (contrato de lectura) | 1 |
| `cycles` | Ciclos | Ciclo actual, cerrar ciclo, foto del ciclo cerrado | `transactions`, `categories` | 1 |
| `savings` | Ahorro | Ahorro del ciclo, aportes, retiros, total | `cycles` | 1 |
| `alerts` | Alertas | Estado de una categoría (normal, riesgo, excedida), avisos | `categories` | 1 |
| `scheduled` | Programados | Definir repetición, generar los que tocan | `transactions` | 1 |
| `habit` | Hábito | Recordatorio, cerrar el día, racha | `transactions` | 1 |
| `backup` | Respaldo | Exportar e importar CSV y JSON | contratos de repositorio | 1 |
| `onboarding` | Primer uso | Flujo de primer uso | `cycles`, `categories` | 1 |
| `quick-access` | Acceso rápido | Abrir el modal Registrar desde notificación, tile y widget | `transactions` | 2 |
| `capture` | Captura | Bandeja: texto de notificación → movimiento sugerido | `transactions` | 2 |
| `insights` | Insights | Ritmo, proyección, comparativas | `cycles`, `transactions` | 2 |
| `sync` | Sincronización | Subir y bajar cambios | contratos de repositorio | 3 |
| `calendar` | Calendario | Eventos con monto | `scheduled` | 4 |
| `ai` | IA | Texto o voz → movimiento sugerido | `transactions` | 4 |

Un módulo nunca importa el interior de otro. Si necesita un dato, lo pide por el contrato del otro.

## 5. Mock → real → reconectar
| Paso | Qué se hace |
|---|---|
| 1. Contrato | Se escribe la interfaz del repositorio en `core/types` (p. ej. `TransactionRepository`) |
| 2. Mock | Implementación en memoria en `core/services`; las pantallas se construyen sobre ella |
| 3. Real | Implementación SQLite con las mismas pruebas del mock |
| 4. Reconectar | Se cambia la implementación inyectada; ni las queries ni las pantallas se tocan |

En el MVP3, el repositorio sincronizado es una **cuarta implementación** del mismo contrato.

## 6. Frontend y backend: quién empieza y cuándo
| Etapa | Quién trabaja | Por qué |
|---|---|---|
| MVP1 y MVP2 | **Solo frontend** | No hay servidor: todo es local. El backend no existe todavía |
| Capítulo de arquitectura | Decisión con Fer | Define framework, base de datos, despliegue y costo antes de escribir backend |
| MVP3, paso 1 | **Contrato de la API** (OpenAPI) | Es lo que desbloquea el trabajo en paralelo; lo escriben juntos el frontend y el backend |
| MVP3, paso 2 | Backend y frontend **en paralelo** | Cada uno solo depende del contrato. El frontend usa su repo mock de la API; el backend se prueba con sus propias pruebas |
| MVP3, paso 3 | Integración | Se reconecta el frontend a la API y se prueba de punta a punta |

Fer trabaja un change a la vez: en la práctica el orden es contrato → backend → frontend. El paralelo solo aplica si hay dos personas o dos sesiones.

## 7. Datos locales
| Tema | Decisión |
|---|---|
| Dinero | Céntimos enteros en un tipo `Money`; el saldo se **calcula**, no se guarda |
| Fechas | Zona horaria de Lima; el ciclo empieza el día que define el usuario |
| Migraciones | Versionadas; respaldo automático antes de migrar |
| Respaldo | Exportar a CSV y JSON; importar JSON validado en el borde |
| Programados | Se generan al abrir la app o llegar la fecha (Android no garantiza tareas con la app cerrada) |

## 8. Requisitos técnicos conocidos
- Leer notificaciones requiere **development build** (no Expo Go); Android puede matar el servicio con el ahorro de batería y, según un reporte (a verificar), desvincula el lector al actualizar la app.
- Widget, tile y notificación fija requieren código nativo: viabilidad en Expo a verificar en el MVP2.
- Gmail y Calendar requieren OAuth; la verificación de Google para leer correo es exigente: a verificar.
- El modo IA necesita internet y una API de pago con la key en el servidor.

## 9. Trabajo con OpenSpec
| Punto | Regla |
|---|---|
| Dónde | `openspec/` de este repo; specs por capacidad en `openspec/specs/<capacidad>/spec.md` |
| Flujo | `/opsx:explore` si hay dudas → `/opsx:propose` → revisar → `/opsx:apply` → probar → `/opsx:archive` |
| Uno a la vez | Un change abierto a la vez; se detalla solo el change que toca |
| Tamaño | Un change se prueba solo; si `tasks.md` pasa de ~15 tareas, se parte |
| Fuente de verdad | [nudo.md](nudo.md) manda sobre las specs |
| Calidad | Todo change cumple [codigo-limpio.md](codigo-limpio.md) y, si tiene UI, [diseno.md](diseno.md) |

## 10. Pendiente
| Pendiente | Bloquea |
|---|---|
| Capítulo de arquitectura del backend (framework, base de datos, monolito o servicios, despliegue, costos) | MVP3 |
| SQLite u otra librería local | MVP1, change de persistencia |
| SVG o Skia para las barras | MVP1, sistema de diseño |
| Viabilidad en Expo de notificación fija, tile y widget | MVP2 |
