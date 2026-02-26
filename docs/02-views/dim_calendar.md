# dim_calendar

| Información ||
|--------|----|
| Descripción | Dimensión de calendario |
| Origen | `alcampo-data-gold.core.dim_calendar` |
| Grano | Una fila por `dcl_date` sin duplicados |
| Vista base | `/views/basic/core/dim_calendar.view.lkml` |
| Vista lógica | `/views/logic/core/dim_calendar.view.lkml` |

## Campos

### Campos Base

#### Fecha

| Campo | `dcl_date` |
|-|-|
| Descripción | Fecha |
| Tipo de objeto | `dimension` |
| tipo de dato | `date` |
| Visible | Si |
| Filtrable | No |
| Definición | `${TABLE}.dcl_date` |

| Campo | `dcl_comparative_date_ly` |
|-|-|
| Descripción | Fecha para cálculos de LY |
| Tipo de objeto | `dimension` |
| tipo de dato | `date` |
| Visible | Si |
| Filtrable | Si |
| Definición | `$${TABLE}.dcl_comparative_date_ly` |


#### Semana

| Campo | `week_code` |
|-|-|
| Descripción | Código de la semana (0, ..., 52) |
| Tipo de objeto | `dimension` |
| tipo de dato | `number` |
| Visible | Si |
| Filtrable | Si |
| Definición | `$${TABLE}.week_code` |

| Campo | `weekday_code` |
|-|-|
| Descripción | Código del día de la semana |
| Tipo de objeto | `dimension` |
| tipo de dato | `number` |
| Visible | Si |
| Filtrable | Si |
| Definición | `$${TABLE}.weekday_code` |

| Campo | `weekday_desc` |
|-|-|
| Descripción | Descripción del día de la semana |
| Tipo de objeto | `dimension` |
| tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `$${TABLE}.weekday_desc` |

| Campo | `weekday_desc_short` |
|-|-|
| Descripción | Descripción del día de la semana |
| Tipo de objeto | `dimension` |
| tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `$${TABLE}.weekday_desc_short` |

#### Mes

| Campo | `month_code` |
|-|-|
| Descripción | Código del mes (1,..., 12) |
| Tipo de objeto | `dimension` |
| tipo de dato | `number` |
| Visible | Si |
| Filtrable | No |
| Definición | `$${TABLE}.month_code` |

| Campo | `month_desc` |
|-|-|
| Descripción | Descripción del mes |
| Tipo de objeto | `dimension` |
| tipo de dato | `string` |
| Visible | Si |
| Filtrable | No |
| Definición | `$${TABLE}.month_desc` |

| Campo | `month_desc_short` |
|-|-|
| Descripción | Descripción abreviada del mes |
| Tipo de objeto | `dimension` |
| tipo de dato | `string` |
| Visible | Si |
| Filtrable | No |
| Definición | `$${TABLE}.month_desc_short` |

#### Año

| Campo | `year_code` |
|-|-|
| Descripción | Código del año |
| Tipo de objeto | `dimension` |
| tipo de dato | `number` |
| Visible | Si |
| Filtrable | No |
| Definición | `$${TABLE}.year_code` |

| Campo | `year_month_code` |
|-|-|
| Descripción | Código año-mes (202501, ..., 202512) |
| Tipo de objeto | `dimension` |
| tipo de dato | `number` |
| Visible | Si |
| Filtrable | No |
| Definición | `$${TABLE}.year_month_code` |

| Campo | `year_week_code` |
|-|-|
| Descripción | Código año-semana (202501, ..., 202552) |
| Tipo de objeto | `dimension` |
| tipo de dato | `number` |
| Visible | Si |
| Filtrable | No |
| Definición | `$${TABLE}.year_week_code` |

### Campos Calculados

| Campo | `dcl_date_group` |
|-|-|
| Descripción | Campo de jerarqúia de fecha nativo de Looker |
| Tipo de objeto | `dimension_group` |
| tipo de dato | `date` |
| Definición | `${dcl_date}` |

```yaml
dimension_group: dcl_date_group {
    label: "Jerarquía de Fecha Looker"
    type: time
    timeframes: [raw, date, week, month]
    convert_tz: no
    datatype: date
    sql: ${dcl_date} ;;
  }
```

| Campo | `date_selector` |
|-|-|
| Descripción | Campo para selección de fecha en Looker Studio |
| Tipo de objeto | `dimension` |
| tipo de dato | `string` |
| Definición | `${dcl_date}` |

```yaml
dimension: date_selector {
    label: "Seleccion de fecha"
    type: string
    sql: CASE
        WHEN ${dcl_date} = CURRENT_DATE() THEN 'Hoy'
        WHEN ${dcl_date} = DATE_SUB(CURRENT_DATE(), INTERVAL 1 DAY) THEN 'Ayer'
        ELSE CAST(${dcl_date} AS STRING)
      END
      ;;
  }
```

| Campo | `date_filter` |
|-|-|
| Descripción | Filtro de fecha |
| Tipo de objeto | `filter` |
| tipo de dato | `date` |
| Definición | `dcl_date_group_date` |

```yaml
filter: date_filter {
    type: date
    label: "Fecha"
    suggest_explore: calendar
    suggest_dimension: dcl_date_group_date
  }
```