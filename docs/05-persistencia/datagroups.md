# Datagroups

Configuración de caché y refresh para PDTs/NDTs.

## Ubicación

```
config/datagroups.lkml
```

## Datagroup: daily_refresh

### Propósito

Trigger para refresh diario de todas las tables persistidas (NDTs y agregaciones).

### Configuración

```yaml
datagroup: daily_refresh {
  label: "Recargas Diarias en @{env_label}"
  description: "Datagroup para recargar PDTs diariamente"
  max_cache_age: "24 hours"
  sql_trigger: SELECT EXTRACT(DATE FROM DATETIME_SUB(CURRENT_DATETIME("Europe/Madrid"), INTERVAL 4 HOUR)) ;;
}
```

### Detalles

| Parámetro | Valor | Razón |
|-----------|-------|-------|
| `max_cache_age` | 24 horas | Fallback si trigger falla |
| `sql_trigger` | EXTRACT(DATE con -4h) | Detecta cambio de fecha a las 4 AM (hora Madrid) |
| `INTERVAL 4 HOUR` | -4 horas | Offset para zona Madrid |
| `CURRENT_DATETIME("Europe/Madrid")` | Zona Madrid | Sincroniza con ETL local |

### Lectura del SQL Trigger

```
CURRENT_DATETIME("Europe/Madrid")  → Ej: 2024-02-15 03:00:00
        ↓
DATETIME_SUB(..., INTERVAL 4 HOUR)  → 2024-02-14 23:00:00
        ↓
EXTRACT(DATE ...)  → 2024-02-14
```

Cuando cambia la fecha (a las 4 AM), Looker detecta el cambio y **rebuild**.

### Timing

- **Refresh:** 4:00 AM hora Madrid (timezone local)
- **Cache:** 24 horas (cobertura hasta siguiente refresh)

Si ETL corre a las 4 AM, datagroup se actualiza automáticamente.

## Referencias

### Usado por NDTs

```yaml
ndt_sales_yoy {
  datagroup_trigger: daily_refresh
}
```

### Usado por PDTs

```yaml
pdt_sales_by_store {
  persist_for: "24 hours"
  datagroup_trigger: daily_refresh
}
```

## Validación

Para verificar que el datagroup funciona:

1. Abre Looker Settings → Caches
2. Busca `daily_refresh`
3. Verifica "Last rebuild" y "Next rebuild"

Si está desactualizado:
- Verifica que ETL/Big Query dataset se actualizó
- Fuerza refresh manual desde LookML (Development mode)
