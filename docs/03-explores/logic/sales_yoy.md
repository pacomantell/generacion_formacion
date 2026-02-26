# sales_yoy.explore

| Información ||
|--------|----|
| Descripción | Pipeline para cálculos YoY a nivel etiqueta |
| Visibilidad | Parcial. Sólo visible explore final |
| Joins | Sí |
| Vistas empleadas | `ndt_sales_ty`, `ndt_sales_ly`, `ndt_sales_yoy_base`, `ndt_sales_yoy`, `dim_stores`,`dim_calendar`, `dim_product` |
| Filtros | No |
| Ruta | `/explores/logic/sales_yoy.explore.lkml` |

El pipeline se compone de los siguientes pasos

## Paso 1: ndt_sales_ty.explore

| Información ||
|--------|----|
| Descripción | Agregación de año actual |
| Visibilidad | Oculto |
| Joins | No |
| Vistas empleadas | `ndt_sales_ty` |
| Filtros | No |
| Ruta | `/explores/logic/sales_yoy.explore.lkml` |

## Paso 2: ndt_sales_ly.explore

| Información ||
|--------|----|
| Descripción | Agregación de año anterior |
| Visibilidad | Oculto |
| Joins | No |
| Vistas empleadas | `ndt_sales_ly` |
| Filtros | No |
| Ruta | `/explores/logic/sales_yoy.explore.lkml` |

## Paso 3: sales_yoy_aux.explore

| Información ||
|--------|----|
| Descripción | Explore auxiliar para progresiones YoY |
| Visibilidad | Oculto |
| Joins | Sí |
| Vistas empleadas | `ndt_sales_ty`, `ndt_sales_ly` |
| Filtros | No |
| Ruta | `/explores/logic/sales_yoy.explore.lkml` |

### Joins

| Vista | Tipo | SQL |
|-------|------|-----|
| `ndt_sales_ty` | (base) | - |
| `ndt_sales_ly` | `FULL OUTER` | `transaction_date_local`, `store_id`, `activity`, `label_reference_id` |

## Paso 4: fact_sales_yoy.explore

| Información ||
|--------|----|
| Descripción | Explore para persistencia de la tabla final de progresión YoY |
| Visibilidad | Oculto |
| Joins | No |
| Vistas empleadas | `ndt_sales_yoy_base` |
| Filtros | No |
| Ruta | `/explores/logic/sales_yoy.explore.lkml` |

## Paso 5: sales_yoy.explore

| Información ||
|--------|----|
| Descripción | Explore final para progresiones YoY |
| Visibilidad | Oculto |
| Joins | Sí |
| Vistas empleadas | `ndt_sales_yoy`, `dim_stores`,`dim_calendar`, `dim_product` |
| Filtros | `sql_always_where` |
| Ruta | `/explores/logic/sales_yoy.explore.lkml` |

### Joins

| Vista | Tipo | Relación | Clave |
|-------|------|----------|-------|
| `ndt_sales_yoy` | (base) | - | - |
| `dim_stores` | `INNER` | many_to_one | `store_id` |
| `dim_calendar` | `INNER` | many_to_one | `transaction_date_local = dcl_date` |
| `dim_product` | `INNER` | many_to_one | `label_reference_id` |

### Filtros

```yaml
sql_always_where:
 {% condition dim_calendar.date_filter %} TIMESTAMP(${sales_yoy.transaction_date_local}) {% endcondition %} ;;
```

### Campos disponibles

Todos los campos visibles de las vistas que lo componen.