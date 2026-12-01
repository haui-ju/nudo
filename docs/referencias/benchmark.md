# Benchmark de apps de gastos para Nudo (2026-11-26)

Fuente de verdad del producto: [docs/nudo.md](../nudo.md) (el benchmark se hizo cuando la app se llamaba Kipu). Las reseñas citadas vienen de tiendas, Trustpilot, Reddit (vía agregadores) y blogs; varios blogs son de competidores o afiliados, así que se toman como señal, no como medición. Precios: no se citan (cambian y las fuentes se contradicen).

## 1. Tabla de apps

| App | Enfoque | Funciones destacadas | Patrón de UI destacado | Qué odian los usuarios | Fuente |
|---|---|---|---|---|---|
| YNAB | Presupuesto base cero | "Ready to Assign", metas (targets) guiadas en lenguaje simple, "edad del dinero" | Lista de categorías con saldo disponible y color por estado | Subidas de precio "sin funciones nuevas", curva de aprendizaje, app móvil más pobre que la web | [Trustpilot](https://www.trustpilot.com/review/youneedabudget.com), [G2](https://www.g2.com/products/you-need-a-budget/reviews), [TechRadar](https://www.techradar.com/computing/websites-apps/ynab) |
| Copilot Money | Automático + diseño (solo Apple) | "Free to Spend", línea de ritmo ideal vs real, bandeja "To Review", **Rebalance** de presupuestos | Barras que cambian verde → amarillo/naranja → rojo según ritmo; mismo color en barras y gráficos | Fallos de sincronización bancaria (Plaid), no hay Android | [Help: dashboard](https://help.copilot.money/en/articles/6045480-dashboard-tab), [Rebalance](https://help.copilot.money/en/articles/6206302-rebalance-budgets), [Penny Hoarder](https://www.thepennyhoarder.com/budgeting/budgeting-copilot-money-review/) |
| Monarch Money | Finanzas del hogar, multiplataforma | Web + iOS + Android con la misma lógica | Diseño "donde esperas que esté", sin florituras | Menos pulido que Copilot | [Origin](https://useorigin.com/resources/blog/copilot-vs-monarch-which-is-better-for-your-financial-life) |
| Rocket Money | Suscripciones y cancelaciones | Detecta suscripciones, negocia facturas | Lista de suscripciones recurrentes | Cobros tras cancelar, Premium "sin querer", difícil apagarlo | [Trustpilot](https://www.trustpilot.com/review/rocketmoney.com?page=5), [BBB](https://prod.bbb.org/us/md/silver-spring/profile/billing-services/rocket-money-inc-0241-236043013/complaints) |
| Wallet (BudgetBakers) | Manual gratis + sync bancaria de pago | Registro manual sin límites en gratis | Dashboard de tarjetas configurables | Sync bancaria que deja de funcionar, soporte lento | [Trustpilot](https://es.trustpilot.com/review/budgetbakers.com), [Guiding Tech](https://www.guidingtech.com/best-android-apps-for-budgeting-in-2026/) |
| Spendee | Presupuestos y billeteras compartidas | Sync bancaria (Premium) | Gráficos coloridos | "La sync casi nunca funciona", se desloguea | [Capterra](https://www.capterra.com/p/238829/Spendee/reviews/), [Trustpilot](https://uk.trustpilot.com/review/spendee.com) |
| Monefy | Registro ultrarrápido | Tocar el ícono de categoría = registrar | **Dona central con íconos de categoría alrededor**; <5 s por registro | Presupuesto muy básico, anuncios en gratis | [ScreensDesign](https://screensdesign.com/showcase/monefy-money-tracker), [Neowin](https://www.neowin.net/news/these-are-the-best-budgeting-apps-for-android/) |
| Money Manager (Realbyte) | Libro contable personal | Calendario con ingreso/gasto diario por color, calculadora en el campo monto | Vista calendario mensual | No intuitivo al inicio, letra pequeña, se apretuja con muchas categorías | [App Store](https://apps.apple.com/us/app/id560481810) |
| Money Lover | Funcional "todo en uno" | Recurrentes, multi-billetera, compra de por vida | Billeteras como tarjetas | Pérdida de datos tras actualizaciones, sync irregular | [JustUseApp](https://justuseapp.com/en/app/486312413/money-lover-expense-manager/reviews), [Kimola](https://kimola.com/reports/unlock-insights-with-our-money-lover-feedback-analysis-report-google-play-en-144753) |
| Cashew | Open source, Android-first (Flutter) | Límite por categoría dentro de un presupuesto, historial de presupuestos pasados, tipos "próximo/suscripción/prestado/prestaste", títulos que autoasignan categoría, 4 widgets | **Material You**, inicio personalizable | Pocas quejas; precio/funciones gratis confusos | [GitHub](https://github.com/jameskokoska/Cashew), [AlternativeTo](https://alternativeto.net/software/cashew--expense-budget-tracker/about) |
| Bluecoins | Contabilidad completa, pago único | Recordatorios de facturas, proyecciones, muchos reportes | Docenas de gráficos | Todo manual, sync y manejo de datos complicados | [AlternativeTo](https://alternativeto.net/software/bluecoins/about), [FAQ](https://www.bluecoinsapp.com/?p=720) |
| Goodbudget | Sobres (envelopes) | Sobres compartidos, sin conexión bancaria | Sobres como barras que se vacían | Reportes limitados, flujo rígido | [Experian](https://www.experian.com/blogs/ask-experian/goodbudget-budgeting-app-review/) |
| Actual Budget | Local-first, open source | Archivo en el dispositivo, offline, sync cifrada opcional | Estilo YNAB | Curva de aprendizaje | [actualbudget.org](https://actualbudget.org/) |
| Emma | Agregador (UK) | Detecta suscripciones, presupuestos ilimitados | Insights en tarjetas | Gratis muy limitado, difícil cancelar, hay que recategorizar | [Household Money Saving](https://www.householdmoneysaving.com/emma-app-review/), [Trustpilot](https://www.trustpilot.com/review/emma-app.com?page=7) |
| Cleo | Chatbot con humor | "Roast mode" que critica tus compras | Chat como interfaz principal | Adelantos de efectivo, soporte; acuerdo de US$17 M con la FTC (2025); marcó una hipoteca como "exceso" | [Penny Hoarder](https://www.thepennyhoarder.com/budgeting/cleo-app-review/), [Inquirer](https://usa.inquirer.net/199039/cleo-app-reviews) |
| Fintonic | Agregador (ES, CL, MX) | Categoriza cuentas de varios bancos | Diseño limpio | Spam de ofertas de préstamo, soporte, desconfianza por acceso a cuentas | [Chilat](https://www.chilat.com/blog/1991691291684896769) |
| axio (ex Walnut) | Lee SMS bancarios (India) | Detecta gastos y facturas por SMS | Feed automático | La app empuja préstamos; dudas de privacidad por permiso SMS | [getfinny](https://getfinny.app/blog/sms-expense-tracking-app), [appwisp](https://appwisp.com/app/android/com.daamitt.walnut.app) |
| Mobills / Organizze | Control de gastos (Brasil) | Importan **notificaciones de apps bancarias y SMS** | Organizze: simple; Mobills: retos (52 semanas) | Gratis cada vez más limitado | [Canaltech](https://canaltech.com.br/apps/organizze-ou-mobills-qual-aplicativo-melhor-para-controlar-gastos/) |
| Pocket Clear | Lector de notificaciones (Android) | Elige qué apps leer, procesa en el teléfono, deduplica | Lista "Recent captures": tocar edita, mantener deshace | No lee moneda extranjera | [Blog](https://pocketclear.app/blog/android-expense-tracker-bank-notifications-no-bank-linking.html) |
| BBVA Perú | Banca | "Mi Día a Día" categoriza; "Mis presupuestos" por categoría con aviso al llegar al límite | Gráfico por categoría, "Cambiar categoría" | Solo ve dinero de BBVA | [Mis presupuestos](https://www.bbva.pe/personas/productos/cuentas/servicios/mis-presupuestos.html), [Día a Día](https://www.bbva.pe/personas/productos/cuentas/servicios/dia-a-dia.html) |
| Interbank | Banca | Categorías personalizables en Smart; alertas de consumo | — | No se encontró módulo de presupuesto | [Blog Interbank](https://dxp.dev.interbank.pe/blog/interbank-para-mi/interbank-app-el-tiempo-en-tus-manos) |
| Yape / BCP | Billetera / banca | No se encontró presupuesto nativo; solo cursos del BCP | — | — | [Campus BCP](https://www.viabcp.com/campus-abc-univ-inst/organiza-tu-dinero-con-yape-curso) |
| Quipuk (Ica) | Finanzas + impuestos | Promete declarar ante SUNAT; estado actual a verificar | — | — | [RPP (publirreportaje)](https://rpp.pe/campanas/publirreportaje/quipuk-la-app-peruana-que-te-ayuda-a-controlar-tus-finanzas-y-declarar-tus-impuestos-noticia-1690762) |

**Ojo con el nombre**: Quipuk (Perú) y Khipu (pasarela de pagos chilena con apps en Play Store) eran los riesgos de colisión del nombre anterior ("Quipu"); con "Nudo" ya no aplican, pero hay que revisar colisión en Play Store antes de publicar.

## 2. Patrones de UI que se repiten (2025-2026)

| Tema | Patrón | Quién |
|---|---|---|
| Navegación | 4-5 pestañas abajo con acción central; ajustes fuera de las pestañas | Copilot, Cashew, Wallet |
| Registro rápido | Teclado numérico grande primero, categoría después con 1 toque; o tocar la categoría directamente | Monefy, Money Manager |
| Límites | Barra por categoría con color por **ritmo** (no solo por %); "disponible para gastar" como número héroe | Copilot, YNAB |
| Ritmo | Línea ideal punteada vs gasto real en el ciclo | Copilot |
| Revisión | Bandeja "por revisar" con "marcar todo revisado" | Copilot, Pocket Clear |
| Onboarding | Metas en lenguaje simple, guiado paso a paso; demo con datos falsos | YNAB, Copilot |
| Material You | Color dinámico del fondo de pantalla, acento personalizable, claro/oscuro | Cashew; Android 16 Material 3 Expressive ([Google](https://blog.google/products/android/material-3-expressive-android-wearos-launch/)) |
| Widgets | Varios tamaños: registrar y ver saldo | Cashew (4 widgets) |
| Notificaciones vivas | Android 16 "Live Updates": progreso en pantalla de bloqueo (pensado para entregas; para Nudo, a verificar si aplica) | [9to5Google](https://9to5google.com/2025/05/13/android-16-material-3-expressive-redesign/) |
| Tono | Microcopia con personalidad (roast) | Cleo |

## 3. Ideas robables para Nudo

| # | Idea | Origen | Por qué encaja con Nudo | MVP |
|---|---|---|---|---|
| 1 | Número héroe "Puedes gastar hoy S/ X" + línea de ritmo ideal vs real del ciclo | Copilot | Nudo ya tiene "saldo diario permitido"; la línea lo hace visible sin leer tablas | 1 |
| 2 | Color de la barra por ritmo (vas adelantado vs el día del ciclo), no solo por % | Copilot | Avisa antes del 90 %: con 50 % gastado el día 5 de 30 ya hay problema | 1 |
| 3 | Rebalancear: mover límite de una categoría a otra con vista previa, solo este ciclo o en adelante | Copilot | Los límites son fijos en soles; esto evita que el usuario los abandone al pasarse | 1 |
| 4 | Registro: teclado numérico primero y cuadrícula de categorías con 1 toque | Monefy, Money Manager | Cumple "3 toques / 5 s": monto → categoría → guardado automático | 1 |
| 5 | Calendario mensual con gasto diario coloreado | Money Manager | Encaja con la pestaña Historial y anticipa el MVP5 | 1 |
| 6 | Historial de ciclos cerrados por categoría (cuánto sobró, cuánto se pasó) | Cashew | Es exactamente la "foto del ciclo" que alimenta Ahorro | 1 |
| 7 | Tipos "prestado / presté" con marcar como cobrado | Cashew | Nudo ya modela préstamos; agrega lo que Fer presta | 1 |
| 8 | Onboarding con plantillas en soles editables y lenguaje simple | YNAB | Primer ciclo útil en 1 minuto | 1 |
| 9 | Widget en varios tamaños (registrar + "te quedan S/ X hoy") | Cashew | Menos aperturas de app | 2 |
| 10 | Bandeja "Por revisar" con confirmar todo, editar al tocar, deshacer al mantener | Copilot, Pocket Clear | Es la bandeja por confirmar del MVP3 | 3 |
| 11 | Selector de apps a leer (Yape, Interbank, Plin) + pago de prueba para validar | Pocket Clear | Transparencia de permisos y prueba de que la captura funciona | 3 |
| 12 | Título del comercio → categoría aprendida | Cashew, Pocket Clear | Base de "reglas por comercio" | 3 |
| 13 | Detectar si el lector se desconectó (Android lo desvincula al actualizar la app sin avisar) | Reporte de un desarrollador hallado en la búsqueda (fuente exacta sin confirmar: a verificar en la documentación de Android) | Alimenta el indicador "último movimiento hace X" | 3 |
| 14 | Resumen semanal con tono directo, opcional | Cleo | A Fer le gusta lo directo; sin humillar | 6 |

## 4. Antipatrones a evitar

| Antipatrón | Visto en | Lección para Nudo |
|---|---|---|
| Depender de sync bancaria frágil | Wallet, Spendee, Copilot | Lo local + notificaciones es más robusto; nunca prometer captura perfecta |
| Pérdida de datos en actualizaciones | Money Lover | Respaldo automático antes de migrar la base; exportación probada desde el MVP1 |
| Captura silenciosamente rota | Lectores de notificaciones | Indicador de salud visible y alerta si no hay capturas en X días |
| Monetizar con préstamos / spam | axio, Fintonic, Cleo | Ni ofertas ni anuncios |
| Cancelación difícil y cobros sorpresa | Rocket Money, Emma | Si algún día se cobra, cancelar en 2 toques |
| Curva de aprendizaje alta | YNAB, Money Manager, Actual | Sin jerga contable; el modelo "límite que se llena" se entiende solo |
| Categorización que juzga mal | Cleo (hipoteca como exceso) | Programados (alquiler, universidad) no deben contar como "exceso de ritmo" |
| UI que se apretuja con muchas categorías, letra pequeña | Money Manager | Cuadrícula con scroll, respetar tamaño de fuente del sistema |
| Gratis cada vez más recortado | Mobills, Emma | No aplica (uso personal), pero no esconder funciones básicas |

## 5. Hueco de mercado

1. **Nadie en Perú integra Yape + Plin + bancos en un solo presupuesto.** BBVA solo ve BBVA; Interbank categoriza pero no se encontró presupuesto; Yape/BCP solo ofrecen cursos. El gasto real de un limeño se reparte entre billeteras y bancos.
2. **No se encontró app que lea notificaciones de Yape/Plin.** Lo más cercano: Kiovo (lista de espera) que lee correos de Gmail ([Tally](https://tally.so/r/81leYO)). Mobills/Organizze prueban que el patrón funciona en Brasil.
3. **Modelo de límite fijo + sobrante que se vuelve ahorro con historia.** Las apps con sobres (YNAB, Goodbudget) exigen asignar cada sol; las de registro (Monefy) no tienen límites serios. Nudo queda en medio: límites simples y ahorro que se genera solo al cerrar el ciclo.
4. **Privacidad local sin conexión bancaria.** Leer en el teléfono sin credenciales (como Pocket Clear) evita la desconfianza que genera Fintonic.
5. **Ciclo de quincena / fecha de pago peruana** y programados como cuotas de préstamos y universidad, poco cubiertos por apps globales.

Pendiente: formato real de notificaciones de Yape, Interbank y Plin (Fer debe pegar ejemplos); revisar Ctrl+Live (Play Store) y Quipuk, que no se pudieron leer completas; colisión del nombre Nudo en Play Store.
