# sales_self_service.explore

| Información ||
|--------|----|
| Descripción | Explore para autoservicio de datos de Ventas |
| Extensión | Sí. Extiende explore base `sales_yoy` |
| Visibilidad | Visible |
| Joins | No |
| Vistas empleadas | `ndt_sales_yoy`, `dim_stores`,`dim_calendar`, `dim_product` |
| Filtros | `sql_always_where`, `always_filter` |
| Ruta | `/explores/consume/self_service/sales_self_service.explore.lkml` |

## Campos disponibles

- `dim_calendar.date_filter` 
- `dim_calendar.dcl_date` 
- `dim_calendar.month_code` 
- `dim_calendar.month_desc` 
- `dim_stores.dim_stores_ids_set*` → Todos los campos del set `dim_stores_ids_set`
- `dim_stores.dim_stores_desc_set*` → Todos los campos del set `dim_stores_desc_set`
- `dim_product.universe_id`,
- `dim_product.universe_desc`,
- `dim_product.sector_id`,
- `dim_product.sector_desc`,
- `dim_product.consumer_need_id`,
- `dim_product.consumer_need_desc`,
- `dim_product.market_id`,
- `dim_product.market_desc`,
- `dim_product.gama_id`,
- `dim_product.family_id`,
- `dim_product.family_desc`,
- `dim_product.category_id`,
- `dim_product.category_desc`,
- `dim_product.label_reference_id`,
- `dim_product.label_desc`,
- `dim_product.exclude_services`,
- `sales_yoy*` → Todos los campos de la vista `ndt_sales_yoy`

## Filtros

- `sql_always_where`

    ```yaml
    sql_always_where:
      {% condition dim_calendar.date_filter %} TIMESTAMP(${sales_yoy.transaction_date_local}) {% endcondition %}
      AND
      ${dim_product.label_reference_id} NOT IN ("0009000000", "0009010000")
      ;;
    ```
  
  - Obliga a filtrar por fecha de partición de la tabla de hechos
  - Excluye productos de tipo pago a cuenta

- `always_filter`

    ```yaml
    always_filter: {
        filters: [
          dim_calendar.date_filter: "2026-02-10",
          dim_stores.is_franchise: "No",
          dim_product.exclude_services: "Yes"
          ]
      }
    ```
  
  - Fecha fija
  - Exluye tiendas franquiciadas
  - Excluye servicios

## Querys pre-construidas

- Plantilla Ventas PVM por Sector, excluyendo pagos a cuenta, franquiciados y sector servicios

    ```yaml
    query: sector_query {
        label: "Ventas PVM Sector"
        description: "Plantilla Ventas PVM por Sector, excluyendo pagos a cuenta, franquiciados y sector servicios"
        dimensions: [
          dim_product.sector_id,
          dim_product.sector_desc
          ]
        measures: [
          sales_yoy.total_sales_quantity,
          sales_yoy.var_sales_quantity,
          sales_yoy.total_sales,
          sales_yoy.total_sales_diff_ly,
          sales_yoy.var_sales,
          sales_yoy.sales_split,
          sales_yoy.avg_pvp,
          sales_yoy.var_avg_pvp
        ]
        filters: [
          dim_calendar.date_filter: "2026-02-10",
          dim_stores.is_franchise: "No",
          dim_product.exclude_services: "Yes"
        ]
      }
    ```

- Plantilla Ventas PVM por Universo, excluyendo pagos a cuenta, franquiciados y sector servicios

    ```yaml
    query: universe_query {
        label: "Ventas PVM Universo"
        description: "Plantilla Ventas PVM por Universo, excluyendo pagos a cuenta, franquiciados y sector servicios"
        dimensions: [
          dim_product.universe_id,
          dim_product.universe_desc
        ]
        measures: [
          sales_yoy.total_sales_quantity,
          sales_yoy.var_sales_quantity,
          sales_yoy.total_sales,
          sales_yoy.total_sales_diff_ly,
          sales_yoy.var_sales,
          sales_yoy.sales_split,
          sales_yoy.avg_pvp,
          sales_yoy.var_avg_pvp
        ]
        filters: [
          dim_calendar.date_filter: "2026-02-10",
          dim_stores.is_franchise: "No",
          dim_product.exclude_services: "Yes"
        ]
      }
    ```

- Plantilla de Ventas por Centro, excluyendo pagos a cuenta, franquiciados y sector servicios

    ```yaml
    query: sales_by_store {
        label: "Ventas por Centro"
        description: "Plantilla de Ventas por Centro, excluyendo pagos a cuenta, franquiciados y sector servicios"
        dimensions: [
          dim_stores.store_code,
          dim_stores.store_desc
          ]
        measures: [
          sales_yoy.total_sales_quantity,
          sales_yoy.var_sales_quantity,
          sales_yoy.total_sales,
          sales_yoy.total_sales_diff_ly,
          sales_yoy.var_sales,
          sales_yoy.sales_split,
          sales_yoy.avg_pvp,
          sales_yoy.var_avg_pvp
          ]
        filters: [
          dim_calendar.date_filter: "2026/02/10",
          dim_product.exclude_services: "Yes",
          dim_stores.is_franchise: "No"
        ]
      }
    ```