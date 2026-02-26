# fact_sales_items

| Información ||
|--------|----|
| Descripción | Tabla de hechos de ventas |
| Origen | `alcampo-data-gold.sales.fact_sales_items` |
| Grano | Una fila por `transaction_date_local`, `store_id`, `label_reference_id`, `transaction_id`, `line_number` sin duplicados |
| Vista base | `/views/basic/sales/fact_sales_items.view.lkml` |
| Vista lógica | `/views/logic/sales/fact_sales_items.view.lkml` |

## Campos

### Campos Base

#### Identificación de Transacción

| Campo | `transaction_date_local` |
|-|-|
| Descripción | Fecha de transacción local |
| Tipo de objeto | `dimension` |
| Tipo de dato | `date` |
| Visible | No (hidden en logic layer) |
| Filtrable | Si |
| Definición | `${TABLE}.transaction_date_local` |

| Campo | `transaction_id` |
|-|-|
| Descripción | ID de transacción |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | No (hidden en logic layer) |
| Filtrable | Si |
| Definición | `${TABLE}.transaction_id` |

| Campo | `line_number` |
|-|-|
| Descripción | Número de línea del ticket |
| Tipo de objeto | `dimension` |
| Tipo de dato | `number` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.line_number` |

| Campo | `activity` |
|-|-|
| Descripción | Actividad (tipo de transacción) |
| Tipo de objeto | `dimension` |
| Tipo de dato | `number` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.activity` |

#### Tienda

| Campo | `store_id` |
|-|-|
| Descripción | ID de tienda (grain key) |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | No (hidden en logic layer) |
| Filtrable | Si |
| Definición | `${TABLE}.store_id` |

| Campo | `ordering_store_code` |
|-|-|
| Descripción | Código de tienda ordenante |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | No (hidden en logic layer) |
| Filtrable | Si |
| Definición | `${TABLE}.ordering_store_code` |

| Campo | `fulfillment_store_code` |
|-|-|
| Descripción | Código de tienda de cumplimiento |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | No (hidden en logic layer) |
| Filtrable | Si |
| Definición | `${TABLE}.fulfillment_store_code` |

#### Producto

| Campo | `label_reference_id` |
|-|-|
| Descripción | ID de etiqueta/producto (grain key) |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | No (hidden en logic layer) |
| Filtrable | Si |
| Definición | `${TABLE}.label_reference_id` |

#### Clasificación

| Campo | `item_sales_type` |
|-|-|
| Descripción | Tipo de venta del artículo |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.item_sales_type` |

| Campo | `ticket_sales_type` |
|-|-|
| Descripción | Tipo de venta del ticket |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.ticket_sales_type` |

| Campo | `payment_method_id` |
|-|-|
| Descripción | ID de método de pago |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.payment_method_id` |

| Campo | `delivery_mode` |
|-|-|
| Descripción | Modo de entrega |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | No (hidden en logic layer) |
| Filtrable | Si |
| Definición | `${TABLE}.delivery_mode` |

#### Hechos

| Campo | `gross_sales_line` |
|-|-|
| Descripción | Venta bruta de línea |
| Tipo de objeto | `dimension` |
| Tipo de dato | `number` |
| Visible | No (hidden - consumido por measures) |
| Filtrable | Si |
| Definición | `${TABLE}.gross_sales_line` |

| Campo | `sales_quantity` |
|-|-|
| Descripción | Cantidad de artículos vendidos |
| Tipo de objeto | `dimension` |
| Tipo de dato | `number` |
| Visible | No (hidden - consumido por measures) |
| Filtrable | Si |
| Definición | `${TABLE}.sales_quantity` |

| Campo | `gross_sales_unit_price` |
|-|-|
| Descripción | Precio unitario bruto |
| Tipo de objeto | `dimension` |
| Tipo de dato | `number` |
| Visible | No (hidden - consumido por measures) |
| Filtrable | Si |
| Definición | `${TABLE}.gross_sales_unit_price` |

| Campo | `gross_sales_base_price` |
|-|-|
| Descripción | Precio base bruto |
| Tipo de objeto | `dimension` |
| Tipo de dato | `number` |
| Visible | No (hidden - consumido por measures) |
| Filtrable | Si |
| Definición | `${TABLE}.gross_sales_base_price` |

### Campos Calculados

| Campo | `date_for_filtering` |
|-|-|
| Descripción | Campo para filtrado por fecha (para partition pushdown en BigQuery) |
| Tipo de objeto | `dimension` |
| Tipo de dato | `date` |
| Visible | No (oculto en logic layer) |
| Definición | `TIMESTAMP(${transaction_date_local})` |

```yaml
dimension: date_for_filtering {
  type: date
  sql: TIMESTAMP(${transaction_date_local}) ;;
}
```

### Medidas - Current Year (TY)

| Medida | `total_sales` |
|-|-|
| Descripción | Cifra de venta total |
| Tipo | `sum` |
| Etiqueta | CV |
| Definición | `SUM(${gross_sales_line})` |
| Formato | 2 decimales |

| Medida | `total_sales_quantity` |
|-|-|
| Descripción | Cantidad total de artículos vendidos |
| Tipo | `sum` |
| Etiqueta | Artículos |
| Definición | `SUM(${sales_quantity})` |
| Formato | 0 decimales |

| Medida | `avg_pvp` |
|-|-|
| Descripción | Precio medio de venta (PVP) |
| Tipo | `number` |
| Etiqueta | PVP Medio |
| Definición | `${total_sales} / NULLIF(${total_sales_quantity}, 0)` |
| Formato | 2 decimales |

| Medida | `count_tickets` |
|-|-|
| Descripción | Conteo de tickets únicos |
| Tipo | `number` |
| Etiqueta | Tickets |
| Definición | `COUNT(DISTINCT ${transaction_id})` |
| Formato | 0 decimales |

| Medida | `sales_split` |
|-|-|
| Descripción | Participación de venta (% del total) |
| Tipo | `percent_of_total` |
| Etiqueta | Participación |
| Definición | `${total_sales}` como porcentaje |
| Formato | 0.00% |

```yaml
measure: total_sales {
  label: "CV"
  type: sum
  sql: ${gross_sales_line} ;;
  value_format_name: decimal_2
}

measure: total_sales_quantity {
  label: "Articulos"
  type: sum
  sql: ${sales_quantity} ;;
  value_format_name: decimal_0
}

measure: avg_pvp {
  label: "PVP Medio"
  type: number
  sql: ${total_sales}/NULLIF(${total_sales_quantity},0) ;;
  value_format_name: decimal_2
}

measure: count_tickets {
  label: "Tickets"
  type: number
  sql: COUNT(DISTINCT ${transaction_id}) ;;
  value_format_name: decimal_0
}

measure: sales_split {
  label: "Participacion"
  type: percent_of_total
  sql: ${total_sales} ;;
  value_format: "0.00\%"
}
```

### Medidas - Last Year (LY) - Ocultas

Estas medidas se calculan referenciando `dcl_comparative_date_ly` de `dim_calendar` en las NDTs (Persistent Derived Tables). Se ocultan por defecto y se exponen selectivamente en los pipeline views según el nivel de granularidad.

| Medida | `total_sales_ly` |
|-|-|
| Descripción | Cifra de venta del año anterior |
| Tipo | `sum` |
| Visible | No (hidden) |
| Formato | 2 decimales |

| Medida | `total_sales_quantity_ly` |
|-|-|
| Descripción | Cantidad de artículos vendidos año anterior |
| Tipo | `sum` |
| Visible | No (hidden) |
| Formato | 2 decimales |

| Medida | `avg_pvp_ly` |
|-|-|
| Descripción | Precio medio de venta del año anterior |
| Tipo | `number` |
| Definición | `${total_sales_ly} / NULLIF(${total_sales_quantity_ly}, 0)` |
| Visible | No (hidden) |
| Formato | 2 decimales |

| Medida | `count_tickets_ly` |
|-|-|
| Descripción | Conteo de tickets único del año anterior |
| Tipo | `number` |
| Visible | No (hidden) |
| Formato | 0 decimales |

```yaml
measure: total_sales_ly {
  hidden: yes
  label: "CV AA"
  description: "Cifra de Venta en el Año Anterior"
  type: sum
  value_format_name: decimal_2
}

measure: total_sales_quantity_ly {
  hidden: yes
  label: "Articulos AA"
  description: "Articulos vendidos en el Año Anterior"
  type: sum
  value_format_name: decimal_2
}

measure: avg_pvp_ly {
  hidden: yes
  label: "PVP Medio AA"
  description: "Precio medio de venta en el Año Anterior"
  type: number
  sql: ${total_sales_ly}/NULLIF(${total_sales_quantity_ly},0) ;;
  value_format_name: decimal_2
}

measure: count_tickets_ly {
  hidden: yes
  label: "Tickets AA"
  value_format_name: decimal_0
}
```

### Medidas - Year-over-Year (YoY) - Ocultas

Varianzas y cambios porcentuales calculados en las NDTs (`ndt_sales_yoy`, `ndt_sales_tickets_yoy`). Se ocultan por defecto y se exponen en el último paso de persistencia.

| Medida | `var_sales` |
|-|-|
| Descripción | Variación porcentual de ventas |
| Tipo | `number` |
| Etiqueta | % Progresión CV |
| Definición | `(${total_sales} - ${total_sales_ly}) / NULLIF(${total_sales_ly}, 0)` |
| Visible | No (hidden) |
| Formato | Porcentaje 2 decimales |

| Medida | `var_sales_quantity` |
|-|-|
| Descripción | Variación porcentual de cantidad |
| Tipo | `number` |
| Etiqueta | % Progresión Artículos |
| Definición | `(${total_sales_quantity} - ${total_sales_quantity_ly}) / NULLIF(${total_sales_quantity_ly}, 0)` |
| Visible | No (hidden) |
| Formato | Porcentaje 2 decimales |

| Medida | `var_avg_pvp` |
|-|-|
| Descripción | Variación porcentual de PVP medio |
| Tipo | `number` |
| Etiqueta | % Progresión PVP Medio |
| Definición | `(${avg_pvp} - ${avg_pvp_ly}) / NULLIF(${avg_pvp_ly}, 0)` |
| Visible | No (hidden) |
| Formato | Porcentaje 2 decimales |

| Medida | `total_sales_diff_ly` |
|-|-|
| Descripción | Diferencia absoluta de venta vs año anterior |
| Tipo | `number` |
| Etiqueta | Incremento CV |
| Definición | `${total_sales} - ${total_sales_ly}` |
| Visible | No (hidden) |
| Formato | 2 decimales |

| Medida | `var_tickets` |
|-|-|
| Descripción | Variación porcentual de tickets |
| Tipo | `number` |
| Etiqueta | % Progresión Tickets |
| Definición | `(${count_tickets} - ${count_tickets_ly}) / NULLIF(${count_tickets_ly}, 0)` |
| Visible | No (hidden) |
| Formato | Porcentaje 2 decimales |

```yaml
measure: var_sales {
  hidden: yes
  label: "% Progresion CV"
  type: number
  sql: (${total_sales} - ${total_sales_ly}) / NULLIF(${total_sales_ly}, 0) ;;
  value_format_name: percent_2
}

measure: var_sales_quantity {
  hidden: yes
  label: "% Progresion Articulos"
  type: number
  sql: (${total_sales_quantity} - ${total_sales_quantity_ly}) / NULLIF(${total_sales_quantity_ly},0) ;;
  value_format_name: percent_2
}

measure: var_avg_pvp {
  hidden: yes
  label: "% Progresion PVP Medio"
  type: number
  sql: (${avg_pvp} - ${avg_pvp_ly}) / NULLIF(${avg_pvp_ly},0) ;;
  value_format_name: percent_2
}

measure: total_sales_diff_ly {
  hidden: yes
  label: "Incremento CV"
  type: number
  sql: ${total_sales} - ${total_sales_ly} ;;
  value_format_name: decimal_2
}

measure: var_tickets {
  hidden: yes
  label: "% Progresion Tickets"
  type: number
  sql: (${count_tickets} - ${count_tickets_ly}) / NULLIF(${count_tickets_ly},0) ;;
  value_format_name: percent_2
}
```

## Nota sobre arquitectura

Esta tabla de hechos **nunca se consulta directamente**. Se consume exclusivamente a través de explores que realizan joins con las dimensiones (`dim_calendar`, `dim_product`, `dim_stores`). Las medidas LY y YoY se calculan en el pipeline de NDTs (Persistent Derived Tables) donde se realizan los joins apropiados con `dim_calendar.dcl_comparative_date_ly` para hacer comparaciones año anterior.
