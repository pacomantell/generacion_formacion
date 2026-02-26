# Estructura de Carpetas

El proyecto se estructura en base a los difeentes tipos de archivo y capas planteados en la propuesta de Arquitectura y CI / CD. De éste modo, se tiene la siguiente estructura de ficheros:

* Config: fichero donde se ubicarán los archivos relacionados con la configuración general del proyecto, como conexión, permisos (Access_grants), etc.
* Explores: fichero donde se ubicarán cada uno de los explores. Posee varios subficheros:
* Logic: incluirá explores base que reflejen la lógica general de negocio.
* Consume: incluirá explores específicos para los diferentes casos de uso, los cuales se identificarán como subficheros por departamento.
* Models: fichero que contiene todos los modelos de desarrollo. En principio, bastará con un único fichero de modelo en éste stage.
* Views: fichero que contiene todas las vistas necesarias. Posee varios subficheros:
* Base: incluye la definición de las vistas tal y como se representan en BD, sin aplicar transformaciones
* Logic: amplía las vistas de base, añadiendo la lógica de negocio (labels, descriptions, definición de medidas, filtros, etc)
* Consume: incluye vistas específicas para casos de uso, creadas adHoc para el mismo.
* Adicionalmente, se podrán tener ficheros para definir las pdts, dashboards, y demás elementos, de modo que la estructura comentada sea fácilmente escalable.

## Layout del proyecto

La estructura actual del proyecto es la siguiente:

```
es-ares-data-lookerml-data2/
├── config/
│   ├── connection.lkml      → Conexión a BigQuery
│   └── datagroups.lkml      → Datagroups para caches y PDTs
├── models/
│   └── alcampo-data2-dev.model.lkml  → Modelo DEV
├── views/
│   ├── basic/               → Capa 1:1 con Gold
│   │   ├── core/
│   │   │   ├── dim_calendar.view.lkml
│   │   │   ├── dim_product.view.lkml
│   │   │   └── dim_stores.view.lkml
│   │   └── sales/          → Hechos sin procesar
│   │       └── fact_sales_items.view.lkml
│   └── logic/               → Capa Lógica, con medidas y labels
│       ├── core/          
│       │   ├── dim_calendar.view.lkml
│       │   ├── dim_product.view.lkml
│       │   └── dim_stores.view.lkml
│       └── sales/          
│           └── fact_sales_items.view.lkml
├── explores/
│   ├── logic/               → Explores internos (hidden: yes)
│   │   ├── calendar.explore.lkml
│   │   ├── stores.explore.lkml
│   │   ├── sales.explore.lkml
│   │   ├── sales_ly_aux.explore.lkml
│   │   ├── sales_yoy.explore.lkml
│   │   └── sales_tickets_yoy.explore.lkml
│   └── consume/             → Explores públicos (end-user)
│       ├── reporting/
│       │   └── sales_by_store.explore.lkml
│       └── self_service/
│           └── sales_self_service.explore.lkml
├── pdts/
│   ├── ndt_sales_yoy.view.lkml             
│   ├── ndt_sales_store_tickets_yoy.view.lkml 
│   └── pdt_sales_by_store.view.lkml         
├── manifest.lkml            → Variables globales
└── mkdocs.yml               → Configuración MkDocs
```

## Patrones de arquitectura

### Patrón Basic + Logic

Cada vista tiene dos capas:

1. **Basic Layer** (`/views/basic/`) 

   - Espejo directo de tablas BD
   - SQL sin transformación
   - Sin etiquetas de usuario

2. **Logic Layer** (`/views/logic/`)

   - Extiende basic con `include:` + `+view_name`
   - Agrega etiquetas
   - Define medidas

## Convenciones de nombres

| Prefijo | Significado | Ejemplo |
|---------|------------|---------|
| `dim_` | Dimensión | `dim_calendar` |
| `fact_` | Tabla de hechos | `fact_sales_items` |
| `ndt_` | Tabla persistida (NDT) | `ndt_sales_yoy` |
| `pdt_` | Tabla agregada (PDT) | `pdt_sales_by_store` |

## Variables globales (manifest.lkml)

```yaml
db_conn: "alcampo_data2_dev"        # Conexión BigQuery
db_schema: "alcampo-data-gold-dev"  # Dataset
env_label: "DEV"                    # Etiqueta para usuarios
```

Todas marcadas como `export: override_required` para multi-ambientes.
