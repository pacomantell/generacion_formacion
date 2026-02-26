# sales_by_store.explore

| Información ||
|--------|----|
| Descripción | Explore para reporting de Ventas por Centro |
| Extensión | Sí. Extiende explore base `sales_yoy` |
| Visibilidad | Visible |
| Joins | No |
| Vistas empleadas | `ndt_sales_yoy`, `dim_stores`,`dim_calendar`, `dim_product` |
| Filtros | `sql_always_where` |
| Ruta | `/explores/consume/reporting/sales_by_store.explore.lkml` |

## Campos disponibles

- `dim_stores.dim_stores_desc_set*` → Todos los campos del set `dim_stores_desc_set`
- `dim_stores.store_location`
- `dim_product.universe_desc`
- `dim_product.sector_desc`
- `sales_yoy*` → Todos los campos de la vista `ndt_sales_yoy`
- `dim_calendar.date_selector`

## Filtros

- `sql_always_where`

    ```yaml
    sql_always_where:
      ${dim_stores.is_franchise} IS FALSE
      AND
      ${date_for_filtering} BETWEEN DATE_SUB(DATE_TRUNC(CURRENT_DATE(), WEEK), INTERVAL 1 YEAR) AND CURRENT_DATE() - 1;;
    ```
  
  - Solo año actual y anterior
  - Excluye centros franquiciados

## Aceleración

Usa agregación PDT `pdt_sales_by_store` para queries rápidas.

## Caso de uso

Dashboards ejecutivos de tiendas, análisis de performance.
