# sales.explore

| Información ||
|--------|----|
| Descripción | Explore básico de ventas. Sirve como source para el cálculo de las ventas YoY |
| Visibilidad | Oculto |
| Joins | Sí |
| Vistas empleadas | `fact_sales_items`, `dim_stores`,`dim_calendar`, `dim_product` |
| Filtros | No |
| Ruta | `/explores/logic/sales.explore.lkml` |

## Joins

| Vista | Tipo | Relación | Clave |
|-------|------|----------|-------|
| `fact_sales_items` | (base) | - | - |
| `dim_stores` | `INNER` | many_to_one | `store_id` |
| `dim_calendar` | `INNER` | many_to_one | `transaction_date_local = dcl_date` |
| `dim_product` | `INNER` | many_to_one | `label_reference_id` |

## Campos disponibles

Todos los campos visibles de las vistas que lo componen.

## Uso

Upstream source para NDT en `sales_yoy.explore`.

Consultas para validaciones.
