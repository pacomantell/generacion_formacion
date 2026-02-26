# Manifest.lkml

Archivo de configuración global del proyecto.

## Ubicación

```
manifest.lkml
```

## Contenido

```yaml
project_name: "alcampo-data2-dev"
```

## Variables globales (Constants)

### db_conn

**Propósito:** Conexión a BigQuery

```yaml
constant: db_conn {
  value: "alcampo_data2_dev"
  export: override_required
}
```

**Uso:** Referenciado en `config/connection.lkml`
```lookml
connection: "@{db_conn}"
```

---

### db_schema

**Propósito:** Dataset en BigQuery

```yaml
constant: db_schema {
  value: "alcampo-data-gold-dev"
  export: override_required
}
```

**Uso:** Referenciado en las definiciones `sql_table_name` de las vistas `basic/`
```lookml
sql_table_name: @{db_schema}.dim_calendar ;;
```

---

### env_label

**Propósito:** Etiqueta de ambiente visible a usuarios

```yaml
constant: env_label {
  value: "DEV"
  export: override_required
}
```

**Uso:** Appended a labels de explores:
```lookml
explore: sales {
  label: "Ventas @{env_label}"  # Resultado: "Ventas DEV"
}
```

## Multi-ambientes

Todas las constantes tienen `export: override_required`, permitiendo:

1. **DEV** (actual)
   - `db_conn: alcampo_data2_dev`
   - `db_schema: alcampo-data-gold-dev`
   - `env_label: DEV`

2. **UAT** (importaría este proyecto y overridearía)
   ```yaml
   constant: db_schema { value: "alcampo-data-gold-uat" ... }
   constant: env_label { value: "UAT" ... }
   ```

3. **PROD** (ídem con valores prod)
   ```yaml
   constant: db_schema { value: "alcampo-data-gold-prod" ... }
   constant: env_label { value: " " ... }
   ```

No requiere cambios en vistas ni explores.
