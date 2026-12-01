# Product

<!-- impeccable:product-schema 1 -->

Documento completo del producto: [../docs/nudo.md](../docs/nudo.md). Este archivo es el registro corto que lee impeccable.

## Platform

android

## Stack
Expo (React Native), solo Android, development build desde el MVP2. Datos locales en el MVP1; backend desde el MVP4 (Better Auth, servicio Python para IA en el MVP6). Elegido por Fer.

## Users
Primero Fer: dev de 3 años en Lima, trabaja 8-18, estudia 18-23, llega a casa entre las 12 y la 1am y revisa su dinero de noche. Paga con Yape, Plin, Interbank y efectivo. Después, la app se publicará para otros peruanos con el mismo patrón (billeteras + bancos, sueldo de fin de mes o quincena), así que el onboarding y los textos deben servir a alguien que no es Fer.

## Product Purpose
Que el usuario sepa en qué se le va la plata. Registra gastos e ingresos en segundos, cada categoría tiene un límite en soles que se va llenando, la app avisa antes de llenarse y lo que sobra al cerrar el ciclo se vuelve ahorro. Éxito: % de días del ciclo cerrados en la revisión nocturna (meta ≥ 80 %).

## Positioning
Ninguna app peruana junta Yape, Plin y bancos en un solo presupuesto ni lee sus notificaciones (MVP3). El modelo es simple: límite fijo que se llena, sin contabilidad ni sobres, con ahorro que se genera solo al cerrar el ciclo.

## Operating Context
Uso de noche (12-1am) en la cama, con poca luz: cierre del día en 60 s. Uso de día en la calle: registrar un gasto en menos de 5 s (monto + 2 toques), muchas veces con una mano. El ciclo empieza el día de cobro que define el usuario.

## Capabilities and Constraints
Categorías con límite en soles (sin modo %), agrupadores solo visuales, gastos que se acumulan (no restan), exceso permitido, aviso al 90 % y al 100 %, cierre de ciclo con ahorro = mín(sobrantes − excesos, ingresos sin préstamos − gastos) con piso en 0, todo registro revertible. Moneda: soles (S/). Idioma: español de Perú.

## Brand Commitments
Nombre: Nudo (por el nudo del quipu inca, cuerdas con nudos para llevar cuentas). Tema oscuro por defecto. Fer pidió una UI moderna, llamativa y con mucho color, como la referencia `docs/referencias/desing/image.png`: fondo casi negro, acentos lima y amarillo, tarjetas blancas con titulares gigantes, botones en píldora y barra inferior flotante con "+" central. Dirección completa en `docs/diseno.md`. Los mockups originales (`docs/referencias/mockups`) son anti-referencia: su look genérico azul se descarta.

## Evidence on Hand
No hay usuarios, testimonios ni datos reales todavía. Los montos de ejemplo deben marcarse como ilustrativos. Riesgo de marca: "Nudo" es una palabra común; verificar Play Store e INDECOPI antes de publicar.

## Product Principles
1. Registrar primero: si el usuario no registra, ninguna cifra es verdad.
2. El gasto no es una falta: el rojo es solo para el exceso.
3. Control del usuario: nada se bloquea y todo se puede deshacer.
4. Decir la verdad con números: el ahorro nunca puede superar lo que realmente entró menos lo que salió.
5. Lo nocturno manda: el uso real es a la 1am, a oscuras.

## Accessibility & Inclusion
Objetivos táctiles ≥ 48 dp, texto en sp que respete el tamaño de fuente del sistema, estado nunca solo por color, contraste AA en ambos temas, respetar "Quitar animaciones" de Android.
