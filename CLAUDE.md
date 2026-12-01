# CLAUDE.md

Repo independiente de la app **Nudo** (Android, Expo). Responder en **español**, montos en soles (S/).

## Léelo primero
| Documento | Para qué |
|---|---|
| [docs/nudo.md](docs/nudo.md) | Producto: reglas de dinero, pantallas. **Manda sobre todo lo demás** |
| [docs/solucion.md](docs/solucion.md) | Técnica: carpetas, capas, módulos como cajas negras, frontend/backend |
| [docs/codigo-limpio.md](docs/codigo-limpio.md) | **Obligatorio** en todo el código: cajas negras, diccionarios en vez de if/switch, sin comentarios |
| [docs/diseno.md](docs/diseno.md) | Cómo se ve: negro con lima y amarillo, degradados suaves de un matiz (referencia: `docs/referencias/desing/image.png`) |
| [docs/mvps.md](docs/mvps.md) | Qué se entrega y en qué orden |

## Reglas
- **Todo el código en inglés** (variables, archivos, commits); solo el texto de usuario va en español de Perú.
- Stack: NativeWind + React Native Reusables, TanStack Query, Zustand, React Hook Form + Zod. Cada módulo lleva `core/` con `services`, `queries` y `types` ([docs/solucion.md](docs/solucion.md) §3).
- Trabajar con OpenSpec (`openspec/`, skills y comandos `/opsx:*` en `.claude/`). Un change abierto a la vez.
- No ejecutar git (commit, push, ramas) salvo que Fer lo pida expresamente en ese momento: cada permiso vale solo para esa vez.
- No copiar datos personales (DNI, dirección, teléfono, correo) a ningún archivo del repo: se publicará en GitHub.
- Cifras externas (límites de Android, precios, tasas): verificar en fuente actual o marcar "a verificar".
- Lo que no se sabe va en **Pendiente**, no se rellena con supuestos.
- Si lo que dice Fer contradice un documento, decírselo con números o con la cita.
- Claro y directo, sin positividad falsa. El contexto personal de Fer vive en el repo FUTURO, no aquí.
- No usar el modo `live` de impeccable (no tiene hook).
