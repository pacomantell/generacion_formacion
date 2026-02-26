# pdt_sales_by_store

Tabla agregada (PDT): pre-agregación para dashboards sales_by_store.

| Información ||
|--------|----|
| Descripción | Tabla agregada para consultas del explore `sales_by_store` |
| Origen | `sales_by_store.explore` |
| Grano | Una fila por `transaction_date_local`, `store_id`, `universe_id`, `sector_id` sin duplicados |
| Ruta | `/pdts/pdt_sales_by_store.view.lkml` |
| Materialización | `daily_refresh` datagroup |
| Particionamiento | `transaction_date_local` |
| Clustering | `date_selector` |

Ésta PDT se construye a partir de la siguiente query:

```yaml
query: {
      dimensions: [
        dim_stores.is_comparable,
        dim_stores.is_square,
        dim_stores.life_zone_name,
        dim_stores.store_cluster_desc,
        dim_stores.store_desc,
        dim_stores.store_format_name,
        dim_stores.store_location,
        dim_product.universe_desc,
        dim_product.sector_desc,
        sales_yoy.date_for_filtering,
        dim_calendar.date_selector
      ]
      measures: [
        sales_yoy.avg_pvp,
        sales_yoy.avg_pvp_ly,
        sales_yoy.sales_split,
        sales_yoy.total_sales,
        sales_yoy.total_sales_diff_ly,
        sales_yoy.total_sales_ly,
        sales_yoy.total_sales_quantity,
        sales_yoy.total_sales_quantity_ly,
        sales_yoy.var_avg_pvp,
        sales_yoy.var_sales,
        sales_yoy.var_sales_quantity
        ]

    }
```
