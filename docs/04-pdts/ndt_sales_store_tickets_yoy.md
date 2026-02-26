# ndt_sales_yoy

| Información ||
|--------|----|
| Descripción | Pipeline para cálculo de progresiones YoY |
| Origen | Explore source |
| Extensión | `fact_sales_items` |
| Grano | Una fila por `transaction_date_local`, `store_id`, `activity` sin duplicados |
| Ruta | `/pdts/ndt_sales_yoy.view.lkml` |

El pipeline se compone de los siguientes pasos

## Paso 1: ndt_sales_ty

| Información ||
|--------|----|
| Descripción | CTE para año actual |
| Origen | `sales.explore` |
| Extensión | `fact_sales_items` |
| Grano | Una fila por `transaction_date_local`, `store_id`, `activity`  sin duplicados |
| Ruta | `/pdts/ndt_sales_yoy.view.lkml` |

En ésta CTE se define el siguiente hecho:

- `tickets_ty` → Conteo de tickets por `transaction_date_local`, `store_id`, `activity` a partir de `count_tickets`

A partir de él se define la medida "base" para el conteo de tickets agregado, ya que pasará de un `COUNT DISTINCT` a un `SUM`:

```yaml
measure: count_tickets_ty {
    type: sum
    sql: ${tickets_ty} ;;
  }
```

## Paso 2: ndt_sales_ly

| Información ||
|--------|----|
| Descripción | CTE para año actual |
| Origen | `sales_ly.explore` |
| Extensión | `fact_sales_items` |
| Grano | Una fila por `transaction_date_local`, `store_id`, `activity`  sin duplicados |
| Ruta | `/pdts/ndt_sales_yoy.view.lkml` |

En ésta CTE se definen los siguientes hechos:

- `gross_sales_line_ly` → Ventas del año anterior agregadas a partir de `total_sales`
- `sales_quantity_ly` → Unidades vendidas del año anterior agregadas a partir de `total_sales_quantity`
- `tickets_ly` → Conteo de tickets del año anterior por `transaction_date_local`, `store_id`, `activity` a partir de `count_tickets`

A partir de ellos se definen las medidas LY "base":

```yaml
measure: total_sales_ly {
    hidden: no
    sql: ${gross_sales_line_ly} ;;
  }
  measure: total_sales_quantity_ly {
    hidden: no
    sql: ${sales_quantity_ly} ;;
  }
  measure: avg_pvp_ly {
    hidden: no
  }
  measure: count_tickets_ly {
    hidden: no
    type: sum
    sql: ${tickets_ly} ;;
  }
```

## Paso 3: ndt_sales_yoy_base

| Información ||
|--------|----|
| Descripción | CTE para unir la información de año actual y anterior |
| Origen | `sales_yoy_aux.explore` |
| Extensión | `fact_sales_items` |
| Grano | Una fila por `transaction_date_local`, `store_id`, `activity`  y sus homólogos de año anterior |
| Ruta | `/pdts/ndt_sales_yoy.view.lkml` |

En ésta CTE se definen los siguientes hechos:

- `gross_sales_line_ly` → Ventas del año anterior agregadas a partir de `total_sales`
- `sales_quantity_ly` → Unidades vendidas del año anterior agregadas a partir de `total_sales_quantity`
- `tickets_ty` → Total tickets del año actual a partir de `count_tickets_ty`, definido en el paso anterior
- `tickets_ly` → Total tickets del año actual a partir de `count_tickets_ly`, definido en el paso anterior

A partir de ellos se definen las medidas LY "base":

```yaml
measure: total_sales_ly {
    hidden: no
    sql: ${gross_sales_line_ly} ;;
  }
  measure: total_sales_quantity_ly {
    hidden: no
    sql: ${sales_quantity_ly} ;;
  }
  measure: count_tickets_ty {
    hidden: no
    type: sum
    sql: ${tickets_ty} ;;
  }
  measure: count_tickets_ly {
    hidden: no
    type: sum
    sql: ${tickets_ly} ;;
  }
```
Además, se define el grano final del siguiente modo:

```yaml
dimension: activity {
    sql: COALESCE(${activity_ty},${activity_ly}) ;;
  }
  dimension: store_id {
    sql: COALESCE(${store_id_ty}, ${store_id_ly}) ;;
  }
  dimension: transaction_date_local {
    type: date
    sql: COALESCE(${transaction_date_local_ty}, ${transaction_date_local_ly}) ;;
  }
```

## Paso 4: ndt_sales_yoy

| Información ||
|--------|----|
| Descripción | Tabla final materializada |
| Origen | `fact_sales_yoy.explore` |
| Extensión | `fact_sales_items` |
| Grano | Una fila por `transaction_date_local`, `store_id`, `activity`  y sus homólogos de año anterior |
| Ruta | `/pdts/ndt_sales_yoy.view.lkml` |
| Materialización | `daily_refresh` datagroup |
| Particionamiento | `transaction_date_local` |

Campos disponibles:

- `transaction_date_local`
- `store_id`
- `activity`
- `count_tickets`
- `total_sales`
- `total_sales_quantity`
- `avg_pvp`
- `sales_split`
- `count_tickets_ly`
- `total_sales_ly`
- `total_sales_quantity_ly`
- `avg_pvp`
- `var_total_sales`
- `var_total_sales_quantity`
- `var_avg_pvp`
- `var_tickets`