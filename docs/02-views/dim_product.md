# dim_product

| Información ||
|--------|----|
| Descripción | Dimensión de producto y jerarquía de producto |
| Origen | `alcampo-data-gold.core.dim_product` |
| Grano | Una fila por `label_reference_id` sin duplicados |
| Jerarquía | Universo/Sector → Mercado → Categoria → Familia → Etiqueta |
| Vista base | `/views/basic/core/dim_product.view.lkml` |
| Vista lógica | `/views/logic/core/dim_product.view.lkml` |

## Campos

### Campos Base

#### Etiqueta

| Campo | `label_reference_id` |
|-|-|
| Descripción | Etiqueta Universal |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Clave primaria | Sí |
| Definición | `${TABLE}.label_reference_id` |

| Campo | `label_code` |
|-|-|
| Descripción | Código de etiqueta |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.label_code` |

| Campo | `label_desc` |
|-|-|
| Descripción | Descripción de etiqueta |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.label_desc` |

| Campo | `label_long_desc` |
|-|-|
| Descripción | Descripción larga de etiqueta |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.label_long_desc` |

| Campo | `label_short_desc` |
|-|-|
| Descripción | Descripción corta de etiqueta |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.label_short_desc` |

| Campo | `label_primary_ean` |
|-|-|
| Descripción | EAN primario |
| Tipo de objeto | `dimension` |
| Tipo de dato | `number` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.label_primary_ean` |

| Campo | `label_sale_format` |
|-|-|
| Descripción | Formato de venta |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.label_sale_format` |

#### Artículo

| Campo | `article_label_code` |
|-|-|
| Descripción | Código de artículo |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.article_label_code` |

| Campo | `article_desc` |
|-|-|
| Descripción | Descripción del artículo |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.article_desc` |

| Campo | `is_active_label` |
|-|-|
| Descripción | Etiqueta activa |
| Tipo de objeto | `dimension` |
| Tipo de dato | `yesno` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.is_active_label` |

#### Universo

| Campo | `universe_id` |
|-|-|
| Descripción | ID del universo |
| Tipo de objeto | `dimension` |
| Tipo de dato | `number` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.universe_id` |

| Campo | `universe_desc` |
|-|-|
| Descripción | Descripción del universo |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.universe_desc` |

#### Sector

| Campo | `sector_id` |
|-|-|
| Descripción | ID del sector |
| Tipo de objeto | `dimension` |
| Tipo de dato | `number` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.sector_id` |

| Campo | `sector_desc` |
|-|-|
| Descripción | Descripción del sector |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.sector_desc` |

#### Mercado

| Campo | `market_id` |
|-|-|
| Descripción | ID del mercado |
| Tipo de objeto | `dimension` |
| Tipo de dato | `number` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.market_id` |

| Campo | `market_desc` |
|-|-|
| Descripción | Descripción del mercado |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.market_desc` |

#### Categoría

| Campo | `category_id` |
|-|-|
| Descripción | ID de la categoría |
| Tipo de objeto | `dimension` |
| Tipo de dato | `number` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.category_id` |

| Campo | `category_desc` |
|-|-|
| Descripción | Descripción de la categoría |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.category_desc` |

#### Familia

| Campo | `family_id` |
|-|-|
| Descripción | ID de la familia |
| Tipo de objeto | `dimension` |
| Tipo de dato | `number` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.family_id` |

| Campo | `family_desc` |
|-|-|
| Descripción | Descripción de la familia |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.family_desc` |

#### Necesidad del Consumidor

| Campo | `consumer_need_id` |
|-|-|
| Descripción | ID de la necesidad del consumidor |
| Tipo de objeto | `dimension` |
| Tipo de dato | `number` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.consumer_need_id` |

| Campo | `consumer_need_desc` |
|-|-|
| Descripción | Descripción de la necesidad del consumidor |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.consumer_need_desc` |

#### Marca

| Campo | `brand_name` |
|-|-|
| Descripción | Nombre de marca |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.brand_name` |

| Campo | `brand_type_id` |
|-|-|
| Descripción | ID de tipo de marca |
| Tipo de objeto | `dimension` |
| Tipo de dato | `number` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.brand_type_id` |

#### Gama y Otros

| Campo | `gama_id` |
|-|-|
| Descripción | ID de gama |
| Tipo de objeto | `dimension` |
| Tipo de dato | `string` |
| Visible | Si |
| Filtrable | Si |
| Definición | `${TABLE}.gama_id` |

| Campo | `vat_type_id` |
|-|-|
| Descripción | ID de tipo de IVA |
| Tipo de objeto | `dimension` |
| Tipo de dato | `number` |
| Visible | No (oculto) |
| Filtrable | Si |
| Definición | `${TABLE}.vat_type_id` |

### Campos Calculados

| Campo | `exclude_services` |
|-|-|
| Descripción | Exclusión de servicios |
| Tipo de objeto | `dimension` |
| Tipo de dato | `yesno` |
| Visible | No (oculto en logic layer) |
| Definición | `${sector_id} != 800` |

```yaml
dimension: exclude_services {
  label: "Excluir Servicios"
  hidden: yes
  type: yesno
  sql: ${sector_id} != 800 ;;
}
```
