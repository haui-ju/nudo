# Nudo: reglas de código limpio (2026-12-01)

Reglas obligatorias para todo el código del repo, escritas o generadas. Si un change las contradice, se corrige el change. Fer prioriza el **orden**: cada pieza es una **caja negra** que se arma con las demás sin depender de sus entrañas.

## 1. Caja negra
| Regla | Detalle |
|---|---|
| Un módulo es una caja negra | Por fuera solo se ve su **interfaz pública**; por dentro puede tener toda la lógica que necesite |
| Una sola puerta | Cada módulo expone todo desde su `index.ts`. Importar un archivo interno de otro módulo está prohibido |
| Depender de contratos | Los módulos hablan por **interfaces** (tipos), no por implementaciones. Ejemplo: un servicio recibe un `TransactionRepository`, no sabe si es memoria, SQLite o API |
| Una responsabilidad | Si para describir un módulo hace falta "y", son dos módulos |
| Dependencias en una sola dirección | `ui → queries / store → services → types`. Los servicios de dominio no importan nada de React, Expo ni de la base de datos |
| Sin ciclos | Si A necesita a B y B a A, se extrae un tercer módulo o un contrato |
| Se puede cambiar por dentro | Reescribir las entrañas de un módulo sin tocar la interfaz no rompe nada fuera. Esa es la prueba de que está bien hecho |
| Inyección | Las dependencias entran por parámetros o por un contenedor, no se crean dentro con `new` ni se importan como globales |

## 2. Diccionarios en lugar de if / switch
Más de 2 ramas por valor → **tabla de búsqueda** (objeto tipado), no cadena de `if` ni `switch`.

```ts
const ALERT_BY_STATUS: Record<CategoryStatus, Alert> = {
  normal: NO_ALERT,
  atRisk: NINETY_PERCENT_ALERT,
  exceeded: EXCEEDED_ALERT,
};

const alert = ALERT_BY_STATUS[status];
```

| Regla | Detalle |
|---|---|
| Claves tipadas | `Record<Union, Valor>` hace que el compilador avise si falta un caso |
| Comportamiento por tipo | Diccionario de funciones (`STRATEGY_BY_TYPE[type](data)`), no `switch (type)` |
| Un `if` está bien | Para una condición simple o una guarda al inicio; no para clasificar valores |
| Sin `else` tras `return` | Se sale temprano (guard clauses); el flujo feliz queda sin sangría |

## 3. Comentarios
| Regla | Detalle |
|---|---|
| **Sin comentarios** por defecto | El código se explica con nombres. Si hace falta un comentario, primero se mejora el nombre o se extrae una función |
| Prohibido | Código comentado, `TODO` sueltos, comentarios que repiten lo que hace la línea, banners y separadores |
| Excepciones permitidas | 1) Directivas de herramientas (`// @ts-expect-error` con motivo, licencias). 2) **Una línea** que explique un *por qué* no evidente (workaround de Android o de una librería) que el código no puede expresar. Se justifican en la revisión |
| Dónde va el resto del "por qué" | En el change de OpenSpec (`design.md`) |

## 4. Idioma y nombres
| Regla | Detalle |
|---|---|
| **Todo el código en inglés** | Variables, funciones, tipos, archivos, carpetas, commits y mensajes de error internos |
| Texto de usuario en español de Perú | Solo lo que ve el usuario, en un diccionario `strings` por módulo (no suelto en los componentes) |
| Vocabulario del dominio | `Transaction` (movimiento), `Category`, `Cycle`, `Savings`, `Scheduled`, `Habit`. Mapa completo en [solucion.md](solucion.md) §4 |
| Funciones = verbo | `calculateSavings`, `closeCycle`. Booleanos con `is`, `has`, `can` |
| Sin abreviaturas | `category`, no `cat`; salvo `id` |
| Sin números mágicos | `DEFAULT_ALERT_THRESHOLD = 0.9`, no `0.9` suelto; las constantes viven junto al módulo que las usa |
| Archivos | Un concepto por archivo, con el nombre del concepto (`calculateSavings.ts`); componentes en `PascalCase` |

## 5. Funciones y archivos
| Regla | Detalle |
|---|---|
| Pequeñas | Una función hace una cosa; si pasa de ~20 líneas, se parte |
| Pocos parámetros | Más de 3 → un objeto con nombre |
| Puras donde se pueda | Las reglas del dominio son funciones puras: mismos datos, mismo resultado, sin efectos |
| Archivos cortos | Más de ~150 líneas → se parte en piezas |
| Sin duplicar | Tercera repetición → se extrae. Dos veces todavía se tolera |
| Sin código muerto | Lo que no se usa se borra; git guarda la historia |
| Componentes | Un componente de UI solo dibuja. La lógica va en un hook o en la capa de aplicación |

## 6. Tipos y errores
| Regla | Detalle |
|---|---|
| TypeScript estricto | `strict: true`; **prohibido `any`**; los tipos se importan, no se repiten |
| Dinero | Nunca como `number` con decimales flotantes: un tipo `Money` (céntimos enteros) con funciones propias |
| Fechas | Una sola utilidad de fechas; el ciclo y el cierre del día usan la zona horaria de Lima |
| Errores | Se devuelven o lanzan con tipos propios; nada de `catch` vacío; la UI traduce el error a un mensaje en español |
| Datos externos | Se validan en el borde (importar respaldo, API) antes de entrar al dominio |

## 7. Estructura de un módulo
Detalle y capas en [solucion.md](solucion.md) §3. Los servicios, las queries y los tipos viven dentro de `core/`.

```
module/
  index.ts          single public door
  core/
    types/          types, Zod schemas, repository contracts
    services/       pure domain rules and repository implementations
    queries/        TanStack Query hooks and query keys
  store/            Zustand (UI state only)
  ui/               screens and components
```

| Regla de la estructura | Detalle |
|---|---|
| Datos del dominio | En TanStack Query, nunca copiados a Zustand |
| Zustand | Solo estado de UI (filtros, modal abierto, borrador) |
| Formularios | React Hook Form con esquema Zod del módulo |
| Zod | Se valida en cada borde: formularios, importar respaldo, API, parsers |
| Componentes | Solo dibujan; la lógica va en `queries` o `services` |
| Estilos | NativeWind con los tokens de [diseno.md](diseno.md); sin estilos sueltos con valores fijos |

## 8. Pruebas
| Regla | Detalle |
|---|---|
| Los servicios siempre se prueban | Cada regla de [nudo.md](nudo.md) §3 (consumo, % usado, ahorro con techo, cierre) tiene prueba con los montos de sus tablas |
| Se prueba la interfaz | Se prueba lo que sale por el `index.ts`, no los detalles internos |
| Una tarea no se cierra con pruebas rotas | Las pruebas van en la misma tarea que el código |
| Sin lógica en pruebas | Datos explícitos, resultado esperado explícito |

## 9. Herramientas que lo hacen cumplir
| Herramienta | Qué vigila | Cuándo se configura |
|---|---|---|
| ESLint (con importaciones restringidas) | Importar archivos internos de otro módulo, `any`, comentarios, ciclos, texto en español fuera de `strings` | Change 01 del MVP1 |
| Prettier | Formato, sin discusión | Change 01 |
| TypeScript estricto | Tipos | Change 01 |
| Jest | Pruebas | Change 01 |

La revisión de cada change (`/opsx:apply` y `/code-review`) comprueba este documento punto por punto.
