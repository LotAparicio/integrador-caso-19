# Misión 2: Modelo de negocio — Farmacia (Caso 19)

La farmacia vende medicamentos y productos de cuidado personal al público. Cada producto puede tener varios lotes con caducidades distintas, por lo que se controla **cada lote por separado**. Los lotes que están por caducar se ponen en promoción o se devuelven al proveedor que los surtió, según los días que les quedan.

## Lienzo de modelo de negocio

| Bloque | Descripción |
| --- | --- |
| **Segmentos de clientes** | Pacientes y público general que compran medicamentos y productos de cuidado personal. |
| **Propuesta de valor** | Medicamentos de patente, genéricos y de venta libre, además de cuidado personal, siempre vigentes, y precios promocionales en lotes a los que les quedan de 31 a 60 días. |
| **Canales** | Venta en el mostrador de la farmacia. |
| **Relación con clientes** | Atención personal en mostrador e información clara sobre las promociones. |
| **Fuentes de ingreso** | Venta de productos (incluidos los lotes en promoción) y recuperación de dinero por devoluciones o notas de crédito del proveedor por los lotes a los que les quedan de 0 a 30 días. |
| **Recursos clave** | Inventario, registro de lotes con su caducidad y su proveedor (`flujo/lotes.csv`), personal de la farmacia y flujo automatizado en la nube (GitHub Actions). |
| **Actividades clave** | Registrar cada lote al recibirlo (con su proveedor), vender, revisar caducidades cada mañana, aplicar promociones (31 a 60 días), avisar a cada proveedor de los lotes que debe recoger en devolución (0 a 30 días), retirar los vencidos y enviar el reporte consolidado al encargado. |
| **Socios clave** | Distribuidores y laboratorios (políticas de devolución o canje, y reciben el aviso automático de devolución); Telegram y correo como servicios para enviar los avisos. |
| **Estructura de costos** | Compra de medicamentos, merma por caducidad, sueldos, gastos del local y operación del flujo automatizado (plan gratuito de GitHub Actions y Telegram). |

## Operación: antes y después

| Paso | Antes (manual) | Después (FarmaSys) |
| --- | --- | --- |
| Revisar caducidades | Una persona revisa lote por lote, calcula los días restantes y decide qué hacer | Cada mañana, por horario (07:00 de Ciudad de México), el sistema revisa todos los lotes de `flujo/lotes.csv` sin que nadie lo inicie |
| Clasificar | A mano, con riesgo de equivocarse en el cálculo de días | Vencido (menos de 0 días), Devolución (0 a 30), Promoción (31 a 60) o Vigente (61 o más), cada lote por separado |
| Avisar al proveedor | Alguien de la farmacia llama o escribe a cada proveedor | El sistema envía **a cada proveedor un aviso automático solo con sus lotes a devolver** (Telegram y, si está configurado, correo) |
| Informar al encargado | Se arma una nota a mano | El encargado recibe un reporte consolidado con vencidos, devoluciones, promociones, registros con errores y el estado del aviso a cada proveedor |
| Si algo falla | No queda registro | Si un aviso no se entrega o falta el inventario, la ejecución termina con error (rojo en GitHub Actions) |

El bot de Telegram **solo envía avisos**: no recibe órdenes ni registra lotes. Los contactos de proveedores que se usan en las pruebas son **ficticios** y se guardan en GitHub Secrets.

## Valor de la automatización

El sistema revisa cada mañana todos los lotes, marca para promoción los que tienen de 31 a 60 días, aparta para devolución los que tienen de 0 a 30 días y **avisa automáticamente a cada proveedor** cuáles debe recoger, retira de la venta los vencidos y envía el reporte consolidado al encargado. Así se reduce la merma, se recupera dinero por devoluciones a tiempo y baja el riesgo de vender productos caducados.

Evidencia en la nube: la corrida #13 (`workflow_dispatch`, ID 48691928137) entregó el aviso a dos proveedores ficticios, cada uno solo con su lote, y el consolidado al encargado; la corrida #15 (programada, `schedule`) también terminó en verde con avisos a 2 proveedores. Detalle en `7-calidad.md`.

## Ahorro

### Estimación inicial (antes de medir)

| Dato | Estimación |
| --- | --- |
| Operación | Revisar a mano un lote: comparar su fecha, clasificarlo y anotarlo en el reporte |
| Tiempo por operación | 3 minutos (supuesto) |
| Operaciones por semana | 35 (supuesto: 5 lotes diarios × 7 días) |
| **Tiempo ahorrado por semana** | **35 × 3 = 105 minutos (1.75 horas)** |

### Ahorro real (con la medición de la Misión 7)

En `7-calidad.md` (sección 1) se cronometró la revisión manual de los 7 registros de `flujo/lotes.csv`: **480 s (8 min), es decir, 68.6 s por registro**. La misma revisión en GitHub Actions tardó **9 s de corrida completa** y no requiere a ninguna persona.

| Dato | Valor | Origen |
| --- | --- | --- |
| Tiempo manual por lote | 68.6 s (480 s ÷ 7) | **Medido** (cronómetro, 10/12/2026) |
| Tiempo de una persona con FarmaSys | 0 s para revisar y clasificar (solo lee el reporte) | **Medido**: la corrida es automática (9 s en la nube) |
| Lotes por semana | 35 (5 diarios × 7 días) | Supuesto de operación, el mismo de la estimación |
| **Tiempo ahorrado por semana** | **35 × 68.6 s ≈ 2,401 s ≈ 40 minutos** | Cálculo con el tiempo medido |
| Tiempo ahorrado por mes | 40 min × 4.33 semanas ≈ **2.9 horas** | Cálculo |
| Errores de cálculo evitados | En la revisión manual hubo 1 día mal calculado (`LOTE-E5`: 40 en vez de 39); con FarmaSys, 0 | **Medido** (Misión 7) |

El ahorro real (≈ 40 min por semana) es menor que la estimación inicial (105 min), porque revisar un lote tomó 68.6 s y no 3 minutos. Es un **mínimo**: no incluye el tiempo de avisar a cada proveedor por teléfono o mensaje, que ahora también es automático y que no se cronometró. El tiempo que tarda el encargado en leer el reporte tampoco se midió.

### Merma evitada (estimación ilustrativa)

Con los datos de `flujo/lotes.csv` y un **precio supuesto de $40 MXN por pieza** (no es un dato medido; solo sirve para dar orden de magnitud):

| Acción | Lotes en la muestra | Piezas | Valor estimado |
| --- | --- | --- | --- |
| Devolución a proveedor (0 a 30 días) | `LOTE-A1`, `LOTE-D4` | 42 | 42 × $40 = **$1,680 MXN** que se pueden recuperar con nota de crédito si el proveedor recibe el aviso a tiempo |
| Promoción (31 a 60 días) | `LOTE-B2`, `LOTE-E5` | 70 | 70 × $40 = **$2,800 MXN** en producto que puede venderse antes de caducar |
| Vencido (ya es merma) | `LOTE-F6` | 8 | 8 × $40 = $320 MXN que se pierden y se retiran de la venta |

Estos montos son una **estimación**; el ahorro real en dinero depende de los precios de compra y de la política de devolución de cada proveedor.
