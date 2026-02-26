# dim_stores

| Información ||
|--------|----|
| Descripción | Dimensión de tiendas |
| Origen | `alcampo-data-gold.core.dim_stores` |
| Grano | Una fila por `store_id` sin duplicados |
| Jerarquía | No definida |
| Vista base | `/views/basic/core/dim_stores.view.lkml` |
| Vista lógica | `/views/logic/core/dim_stores.view.lkml` |

## Campos

### Campos Base

#### Identificación de la Tienda

| Campo | `store_id` |
|-|-|
| Descripción | ID de tienda |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Clave primaria | Sí |
| Definición | `${TABLE}.store_id` |

| Campo | `store_code` |
|-|-|
| Descripción | Código de tienda |
| Tipo de objeto | `dimension` |
| Tipo de dato | `number` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.store_code` |

| Campo | `store_desc` |
|-|-|
| Descripción | Descripción de tienda |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.store_desc` |

| Campo | `store_desc_short` |
|-|-|
| Descripción | Descripción corta de tienda |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.store_desc_short` |

#### Ubicación

| Campo | `store_address` |
|-|-|
| Descripción | Dirección |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.store_address` |

| Campo | `store_city_desc` |
|-|-|
| Descripción | Ciudad |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.store_city_desc` |

| Campo | `store_postal_code` |
|-|-|
| Descripción | Código postal |
| Tipo de objeto | `dimension` |
| Tipo de dato | `zipcode` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.store_postal_code` |

| Campo | `store_province_code` |
|-|-|
| Descripción | Código de provincia |
| Tipo de objeto | `dimension` |
| Tipo de dato | `number` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.store_province_code` |

| Campo | `store_province_desc` |
|-|-|
| Descripción | Descripción de provincia |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.store_province_desc` |

| Campo | `store_autonomous_community_code` |
|-|-|
| Descripción | Código de comunidad autónoma |
| Tipo de objeto | `dimension` |
| Tipo de dato | `number` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.store_autonomous_community_code` |

| Campo | `store_autonomous_community_desc` |
|-|-|
| Descripción | Descripción de comunidad autónoma |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.store_autonomous_community_desc` |

| Campo | `store_latitude` |
|-|-|
| Descripción | Latitud |
| Tipo de objeto | `dimension` |
| Tipo de dato | `number` |
| Visible | No (oculto) |
| Filtrable | Si |
| Definición | `${TABLE}.store_latitude` |

| Campo | `store_longitude` |
|-|-|
| Descripción | Longitud |
| Tipo de objeto | `dimension` |
| Tipo de dato | `number` |
| Visible | No (oculto) |
| Filtrable | Si |
| Definición | `${TABLE}.store_longitude` |

#### Geografía

| Campo | `store_region_code` |
|-|-|
| Descripción | Código de región |
| Tipo de objeto | `dimension` |
| Tipo de dato | `number` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.store_region_code` |

| Campo | `store_region_desc` |
|-|-|
| Descripción | Descripción de región |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.store_region_desc` |

| Campo | `store_cluster_id` |
|-|-|
| Descripción | ID de cluster |
| Tipo de objeto | `dimension` |
| Tipo de dato | `number` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.store_cluster_id` |

| Campo | `store_cluster_desc` |
|-|-|
| Descripción | Descripción de cluster |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.store_cluster_desc` |

| Campo | `life_zone_id` |
|-|-|
| Descripción | ID de zona de vida |
| Tipo de objeto | `dimension` |
| Tipo de dato | `number` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.life_zone_id` |

| Campo | `life_zone_name` |
|-|-|
| Descripción | Nombre de zona de vida |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.life_zone_name` |

#### Clasificación Comercial

| Campo | `store_format_code` |
|-|-|
| Descripción | Código de formato |
| Tipo de objeto | `dimension` |
| Tipo de dato | `number` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.store_format_code` |

| Campo | `store_format_name` |
|-|-|
| Descripción | Nombre de formato |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.store_format_name` |

| Campo | `store_type_code` |
|-|-|
| Descripción | Código de tipo |
| Tipo de objeto | `dimension` |
| Tipo de dato | `number` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.store_type_code` |

| Campo | `store_type_desc` |
|-|-|
| Descripción | Descripción de tipo |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.store_type_desc` |

| Campo | `store_status_code` |
|-|-|
| Descripción | Código de estado |
| Tipo de objeto | `dimension` |
| Tipo de dato | `number` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.store_status_code` |

| Campo | `store_status_name` |
|-|-|
| Descripción | Nombre de estado |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.store_status_name` |

#### Flags

| Campo | `is_active_flg` |
|-|-|
| Descripción | Centro activo |
| Tipo de objeto | `dimension` |
| Tipo de dato | `yesno` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.is_active_flg` |

| Campo | `is_comparable` |
|-|-|
| Descripción | Centro comparable |
| Tipo de objeto | `dimension` |
| Tipo de dato | `yesno` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.is_comparable` |

| Campo | `is_square` |
|-|-|
| Descripción | Centro square |
| Tipo de objeto | `dimension` |
| Tipo de dato | `yesno` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.is_square` |

| Campo | `is_franchise` |
|-|-|
| Descripción | Centro franquiciado |
| Tipo de objeto | `dimension` |
| Tipo de dato | `yesno` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.is_franchise` |

#### Atributos Físicos

| Campo | `store_surface` |
|-|-|
| Descripción | Superficie |
| Tipo de objeto | `dimension` |
| Tipo de dato | `number` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.store_surface` |

| Campo | `store_cash_register_count` |
|-|-|
| Descripción | Número de cajas |
| Tipo de objeto | `dimension` |
| Tipo de dato | `number` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.store_cash_register_count` |

### Campos Calculados

| Campo | `store_location` |
|-|-|
| Descripción | Localización en mapa |
| Tipo de objeto | `dimension` |
| Tipo de dato | `location` |
| Visible | Si |
| Definición | Combinación de `store_latitude` y `store_longitude` |

```yaml
dimension: store_location {
  label: "Localizacion"
  type: location
  sql_latitude: ${store_latitude} ;;
  sql_longitude: ${store_longitude} ;;
}
```

### Sets

| Set | `dim_stores_ids_set` |
|-|-|
| Descripción | IDs de centros comerciales |
| Campos incluidos | `life_zone_id`, `store_cluster_id`, `store_code`, `store_format_code` |

```yaml
set: dim_stores_ids_set {
  fields: [
    dim_stores.life_zone_id,
    dim_stores.store_cluster_id,
    dim_stores.store_code,
    dim_stores.store_format_code,
  ]
}
```

| Set | `dim_stores_desc_set` |
|-|-|
| Descripción | Descripciones de centros comerciales |
| Campos incluidos | `life_zone_name`, `store_cluster_desc`, `store_desc`, `store_format_name`, `is_square`, `is_comparable`, `is_franchise` |

```yaml
set: dim_stores_desc_set {
  fields: [
    dim_stores.life_zone_name,
    dim_stores.store_cluster_desc,
    dim_stores.store_desc,
    dim_stores.store_format_name,
    dim_stores.is_square,
    dim_stores.is_comparable,
    dim_stores.is_franchise,
  ]
}
```
