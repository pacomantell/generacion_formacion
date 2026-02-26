# sales_ly_aux.explore

| Información ||
|--------|----|
| Descripción | Explore auxiliar: soporte para cálculo NDT |
| Visibilidad | Oculto |
| Joins | Sí |
| Vistas empleadas | `fact_sales_items`, `dim_stores`,`dim_calendar`, `dim_product` |
| Filtros | No |
| Ruta | `/explores/logic/sales_ly_aux.explore.lkml` |

## Joins

| Vista | Tipo | Relación | Clave |
|-------|------|----------|-------|
| `fact_sales_items` | (base) | - | - |
| `dim_stores` | `INNER` | many_to_one | `store_id` |
| `dim_calendar` | `LEFT OUTER` | many_to_one | `transaction_date_local = dcl_comparative_date_ly` |
| `dim_product` | `INNER` | many_to_one | `label_reference_id` |

### Campos disponibles

Todos los campos visibles de las vistas que lo componen.

## Uso

Resultado intermedio que alimenta persistencia en NDT.

No debe usarse directamente en creación de documentos/dashboards.
