# alcampo-data2-dev.model

Modelo principal del proyecto.

## Ubicación

```
models/alcampo-data2-dev.model.lkml
```

## Includes

```yaml
include: "/config/connection.lkml"
include: "/config/datagroups.lkml"

# Logic layer explores
include: "/explores/logic/*.explore.lkml"

# Consumption layer explores  
include: "/explores/consume/**/*.explore.lkml"
```

## Includes detallados

### Config
- `connection.lkml` → Conexión BigQuery
- `datagroups.lkml` → Refresh policies

### Logic Layer (hidden: yes)

```
explores/logic/
  ├── calendar.explore.lkml        → Calendarios
  ├── stores.explore.lkml          → Tiendas
  ├── sales.explore.lkml           → Ventas TY
  ├── sales_ly_aux.explore.lkml    → Ventas LY auxiliar
  ├── sales_yoy.explore.lkml       → Ventas YoY (base)
  └── sales_tickets_yoy.explore.lkml → Tickets YoY
```

### Consumption Layer (hidden: no)

```
explores/consume/
  ├── reporting/
  │   └── sales_by_store.explore.lkml      → End-user: Ventas tienda
  └── self_service/
      └── sales_self_service.explore.lkml  → End-user: Self-service
```

## Proyecto

```yaml
project_name: "alcampo-data2-dev"
```

## Variables globales

Referenciadas desde `manifest.lkml`:
- `@{db_conn}` → Conexión
- `@{db_schema}` → Dataset
- `@{env_label}` → Etiqueta ambiente

## Capa de vistas

Las vistas se incluyen automáticamente via explore includes:
- `include: "/views/logic/**/**.view.lkml"`

No hay include explícito de `/views/` en el modelo.

## Flujo

```
manifest.lkml (constantes)
    ↓
models/alcampo-data2-dev.model.lkml (proyecto principal)
    ├─ config/connection.lkml
    ├─ config/datagroups.lkml
    ├─ explores/logic/*.explore.lkml (6 explores)
    │   ├─ views/logic/**/**.view.lkml (incluidas dentro)
    │   └─ views/basic/**/**.view.lkml (base layer)
    └─ explores/consume/**/*.explore.lkml (2 explores públicos)
```

## Ambientes

Para crear proyecto en otro ambiente:

1. **Clonar** este proyecto
2. **Override** constantes en nuevo manifest:
   ```yaml
   constant: db_schema { value: "dataset-stg" ... }
   constant: env_label { value: "STG" ... }
   ```
3. **Incluir** este modelo o adaptar includes

No requiere cambios en explores/views.
