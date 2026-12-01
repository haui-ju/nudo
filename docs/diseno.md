# Nudo: diseño (2026-12-01)

Cómo debe verse y sentirse la app. Producto: [nudo.md](nudo.md). Técnica: [solucion.md](solucion.md).

**Referencia visual de Fer:** [referencias/desing/image.png](referencias/desing/image.png) (app "ToyCad"). Fer quiere "una app así, con esos colores y esa modernidad". Esto **reemplaza** la dirección anterior "Manto Nocturno" (Paracas, tonos añil apagados), que queda descartada.

## 1. Qué se toma de la referencia
| Rasgo de la referencia | Cómo se traduce en Nudo |
|---|---|
| Fondo negro con acentos fosforescentes (lima, amarillo) | Fondo casi negro; **lima** como color de acción; **amarillo** para el ahorro |
| Tarjeta blanca enorme con titular gigante, apretado y en negrita | La cifra **"Puedes gastar hoy"** vive en una tarjeta blanca de Inicio con texto negro de 56-64 sp |
| Botón píldora lima con ícono ("Get Started", "Subscribe") | Botón principal: píldora con `gradient.action`, texto negro, ícono a la izquierda |
| Selector segmentado (Start / My Recent) | Filtros de Historial y cambio Gasto / Ingreso en el modal |
| Barra inferior flotante en píldora, con botón blanco circular al centro | Barra flotante con 4 destinos y **"+" blanco circular al centro** (decisión de Fer; reemplaza al FAB) |
| Tarjetas oscuras redondeadas con fecha pequeña arriba y título grande | Tarjetas de categoría y de movimiento reciente |
| Insignia naranja ("-40 %") sobre fondo claro | Insignias de estado: "90 %", "+S/ 25.40" |
| Logo de guijarros de colores | El **nudo** del quipu en colores; ícono de la app |
| Listas con checks verdes en círculo | Checks de onboarding y de "día cerrado" |
| Fondo de la presentación en facetas lima, verde y amarillo | Solo en onboarding, cierre de ciclo y pantalla de ahorro (momentos de celebración); el resto es negro |

**No se toma:** el 3D de los juguetes (sin equivalente en finanzas) ni los fondos de color que cansan en uso nocturno.

## 2. Principios
| # | Principio |
|---|---|
| 1 | Negro profundo con color puro: pocos colores a la vez, todos saturados, ninguno apagado |
| 2 | Una sola cosa grande por pantalla (la cifra, el ahorro, el monto); lo demás es pequeño |
| 3 | Formas redondas y táctiles: tarjetas de 28 dp, botones en píldora, nada de esquinas rectas |
| 4 | El gasto no es una falta: gastar es blanco o neutro; el rojo-naranja es solo para el exceso |
| 5 | El estado nunca depende solo del color: también por forma e ícono |
| 6 | Se usa de noche: lo blanco y lo fosforescente se concentran en poco espacio para no deslumbrar |

## 3. Color
Los hex salen **estimados de la imagen** y ajustados para contraste (calculado con la fórmula WCAG 2.x el 2026-12-01). Se afinan al crear los tokens.

### Tema oscuro (único en el MVP1)
| Rol | Hex | Contraste sobre el fondo | Uso |
|---|---|---|---|
| Fondo | `#0B0B0C` | — | Pantalla |
| Superficie 1 | `#1A1A1C` | — | Tarjetas, barra flotante |
| Superficie 2 | `#26262A` | — | Pistas de las barras, chips, teclado |
| Tarjeta héroe | `#FFFFFF` | texto negro 19.7 | Cifra principal de Inicio, titulares de onboarding |
| Texto | `#F5F5F0` | 18.0 | Montos, títulos |
| Texto secundario | `#A8A8A0` | 8.2 (7.3 sobre superficie 1) | Etiquetas, fechas |
| Acción (lima) | `#C6F135` | 15.0; texto negro encima 15.0 | Botón principal, selección, "+" activo |
| Ahorro (amarillo) | `#FFD426` | 13.8 | Pestaña y cierre de Ahorro |
| Ingreso (verde) | `#2ED47A` | 10.1 | Montos que entran, checks |
| Aviso 90 % (naranja) | `#FF9A2E` | 9.3 | Barra y texto al cruzar el 90 % |
| Exceso (rojo-naranja) | `#FF5A3C` | 6.4 | Solo el exceso |

### Colores de categoría
Vivos, como los guijarros del logo. Solo en barras e íconos, nunca en texto largo.
| Color | Hex | Contraste |
|---|---|---|
| Azul | `#5AA9FF` | 8.0 |
| Rosa | `#FF7AB6` | 8.2 |
| Violeta | `#B08CFF` | 7.5 |
| Verde | `#2ED47A` | 10.1 |
| Amarillo | `#FFD426` | 13.8 |
| Naranja | `#FF9A2E` | 9.3 |

El naranja y el amarillo de categoría se parecen al aviso y al ahorro: una categoría nunca los usa mientras esté en aviso, y el estado se refuerza con forma (ver §6). Con más de 6 categorías se reutilizan colores con otro ícono.

Los tokens de degradado van en la tabla de §4.

Tema claro: pospuesto (no hay en el MVP1; se decide al final). Se implementa con **roles de color** (tokens), no hex sueltos, para poder agregarlo sin tocar pantallas.

## 4. Degradados y profundidad
Medido sobre la imagen de referencia. La sensación "sencillo pero profesional" sale de **no usar sombras**: la profundidad la dan degradados muy suaves, de un solo matiz, y superficies translúcidas. Ningún degradado es llamativo por sí mismo.

| Dónde lo usa la referencia | Qué se ve (medido) | Token en Nudo |
|---|---|---|
| Botón principal "Get Started" | Lima de izquierda a derecha: `#C6DF47` → `#E1FA54` | `gradient.action`: `#C8E63A` → `#E1FA54`, horizontal |
| Selector activo "My Recent" | Menta pálida a verde salvia: `#D4E6DC` → `#92BDA3` | `gradient.segmentActive`: `#D4E6DC` → `#92BDA3`, horizontal |
| Tarjetas claras de tutorial | Blanco a crema: `#FFFFFF` → `#FFFAF1` (la otra, menta `#D2E4D7`) | `gradient.cardLight`: `#FFFFFF` → `#FFFAF1`, vertical |
| Tarjeta seleccionada "Yearly" | Lima pálido casi plano: `#D8EDAF` → `#E2FDAB` | `gradient.cardSelected`: `#D8EDAF` → `#E2FDAB`, vertical |
| Panel de precios | Vidrio oscuro translúcido sobre el fondo de color: olivo `#70722D` arriba → verde oscuro `#34433A` abajo | `glass.panel`: negro al 55-70 % con desenfoque; deja ver el fondo |
| Fondo de la presentación | Facetas planas diagonales: amarillo `#FFDF00`, ámbar `#FFC400`, lima `#97D420`, verde | `backdrop.celebration`: 4 polígonos planos, sin degradado |
| Tarjetas oscuras | Planas: `#282828` sobre negro `#000` | `surface.1` (sin degradado) |

**Reglas**
| # | Regla |
|---|---|
| 1 | Degradado de **un solo matiz**: sube o baja la luz entre 10 y 20 %, no cambia de color (lima → lima claro, blanco → crema) |
| 2 | Lineal y en una sola dirección: horizontal en botones y selectores, vertical en tarjetas |
| 3 | Sirve para dar volumen a lo **interactivo o destacado** (botón, selección, tarjeta héroe). Lo demás es plano |
| 4 | El vidrio (translúcido + desenfoque) se reserva para **un panel por pantalla** (p. ej. el resumen del cierre de ciclo) y solo sobre fondo de color |
| 5 | Los fondos de color son facetas planas, nunca degradados arcoíris ni mezclas de azul y morado |
| 6 | Nada de sombras: la separación sale del tono, del degradado y del radio |
| 7 | Los degradados se definen como tokens de NativeWind (`expo-linear-gradient`); ningún componente escribe colores sueltos |
| 8 | El texto siempre sobre el extremo **más oscuro** del degradado al calcular contraste (negro sobre `#C8E63A` ≥ 13) |

**Sencillez:** una cifra o un botón grande por pantalla, mucho aire, tarjetas con un solo título y un dato, íconos en trazo medio. Cuando dudes, quita un elemento, no agregues un efecto.

## 5. Tipografía
| Rol | Fuente | Detalle |
|---|---|---|
| Cifra héroe y titulares | **Inter**, 800, espaciado de letras −3 % | 56-64 sp en la cifra; titulares de 32-40 sp con interlineado cerrado, como "Discover ToyCad's Full Potential" |
| Montos en listas | Inter 600, **números tabulares** | Alineados a la derecha; no "bailan" al animarse |
| Cuerpo y etiquetas | Inter 400-500, 14-16 sp | Fechas pequeñas sobre el título de la tarjeta |

A verificar en el primer build: que Inter active números tabulares en Android con React Native; si no, se usa Roboto Flex. Todo en **sp**.

## 6. Forma, elevación y movimiento
| Tema | Decisión |
|---|---|
| Radios | 28 dp tarjetas y hojas; píldora completa en botones, chips, barra y selector |
| Elevación | Sin sombras: por tono, degradado suave (§4) y radio. La barra flotante usa superficie 1 translúcida con borde de 1 dp en superficie 2 |
| Íconos | Trazo medio, redondeados, dentro de un círculo del color de la categoría al 16 % |
| Táctil | Mínimo 48×48 dp; teclas del teclado propio ≥ 64 dp |
| Guardar un gasto | La hoja baja con resorte; la barra de la categoría se llena con animación + háptico ligero (250 ms) |
| Cruzar el 90 % | El borde de la barra pasa a naranja con un pequeño rebote (300 ms) |
| Cerrar el día | El check verde se dibuja (400 ms) |
| Montos | Conteo animado al cambiar |
| Accesibilidad | Con "Quitar animaciones" de Android todo pasa a corte o fundido |

## 7. Barra de categoría (reemplaza a la "banda bordada")
Es la pieza funcional que más se repite. Aplica el estilo de la referencia a una barra de progreso.

| Elemento | Regla |
|---|---|
| Pista | Píldora en superficie 2; su largo total es el límite del ciclo |
| Relleno | Píldora del color de la categoría; su largo es el consumo. Las **puntadas** (un segmento por gasto) se mantienen como separaciones finas, y se funden en una barra continua con más de 24 gastos |
| Marca 90 % | Muesca fija en la pista; al cruzarla el relleno se vuelve **naranja** y aparece la insignia "90 %" |
| Marca 100 % | Muesca al final |
| Exceso | El relleno sigue **fuera de la pista** en rojo-naranja con rayas diagonales y la insignia "+S/ 25.40" |
| Programados | Segmento **punteado** de color tenue: lo ya comprometido |

Estado por forma: sólido = normal, punteado = programado, rayado = exceso.

## 8. Navegación
| Elemento | Decisión |
|---|---|
| Barra | Píldora flotante en la parte baja: **Inicio, Historial | + | Categorías, Ahorro**; el destino activo se resalta con relleno lima |
| Registrar | Botón **"+" blanco circular** al centro de la barra, más grande que los demás |
| Ajustes | Desde el avatar de la parte superior de Inicio |
| Back | El gesto Back del sistema siempre funciona |
| Pantalla completa | Borde a borde, con la barra flotante por encima de la barra de gestos |

> Cambio frente a lo anterior: se vuelve al "+" central dentro de la barra (patrón de la referencia) en lugar de FAB. Es decisión de Fer.

## 9. Pantallas (primera vista)
| Pantalla | Primera vista |
|---|---|
| Inicio | Logo (nudo) y avatar. **Tarjeta blanca**: "Puedes gastar hoy S/ 42.50" gigante, "Quedan 12 días · S/ 1,240 libres" pequeño y botón lima "Registrar gasto". Debajo, selector **Categorías / Recientes**: hasta 3 categorías en riesgo y próximo programado. Racha como nudos |
| Historial | Selector Todos / Gastos / Ingresos, búsqueda, lista por día con el total del día a la derecha, "Cerrar el día" en lima |
| Categorías | Total del ciclo; tarjetas oscuras de 2 columnas con fecha, nombre grande y barra |
| Detalle de categoría | Barra grande con puntadas tocables y movimientos |
| Ahorro | Fondo de facetas amarillo y verde (momento de celebración), total gigante, un nudo por ciclo cerrado |
| Cierre de ciclo | Tarjeta blanca "Este ciclo ahorraste S/ 60", sobrantes y excesos, botón lima "Confirmar aporte" |
| Registrar | Hoja inferior: monto enorme, teclado propio, chips de categoría, botón lima "Guardar S/ 18.50 en Comida", aviso previo "Comida llegará a 92 %" |
| Onboarding | 3 pasos con titular grande en tarjeta blanca y checks verdes; fondo de bloques de color |

Los montos de las primeras versiones son **ilustrativos**.

## 10. Voz
Español de Perú, directo, sin regaño ni festejo vacío: "Puedes gastar hoy", "Quedan S/ 630", "Comida llegará a 92 %", "Te pasaste S/ 25.40 en Salidas". Sin "¡Ups!" ni emojis en la interfaz.

## 11. Accesibilidad
Contraste AA en todo texto (tabla de §3). Estado por forma y texto, no solo color. Texto en sp hasta 200 %. Etiquetas de lector de pantalla por barra ("Comida, gastado 270 de 900 soles, 30 por ciento"). Verificar en emulador con `font_scale` 1.3 y "Quitar animaciones".

## 12. Prohibido
Gráficos de dona, rojo para cualquier gasto, degradados de varios matices, sombras, texto lima sobre blanco (contraste insuficiente), datos repetidos entre pantallas, colores apagados o pasteles, más de un fondo de color por pantalla.

## 13. Pendiente de diseño
| Pendiente | Cuándo |
|---|---|
| Probar el degradado y el vidrio en el teléfono real (rendimiento del desenfoque) | Change de sistema de diseño |
| Afinar los hex con la imagen real en pantalla OLED | Change de sistema de diseño |
| Números tabulares de Inter en Android | Primer build |
| SVG o Skia para las barras con rayas | Primer build, midiendo 60 fps con 20 categorías |
| Ícono: el nudo en colores | MVP1, pulido |
| Tema claro | Después del MVP1 |
| Revisión final con impeccable y `frontend/DESIGN.md` con tokens reales | Al terminar las pantallas del MVP1 |
