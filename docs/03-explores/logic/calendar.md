# calendar.explore

| Información ||
|--------|----|
| Descripción | Soporte para sugerencias de filtros de fecha |
| Visibilidad | Oculto |
| Joins | No |
| Vistas empleadas | `dim_calendar` |
| Filtros | `sql_always_where` |
| Ruta | `/explores/logic/calendar.explore.lkml` | 

### Filtros

```yaml
sql_always_where:
 dcl_date BETWEEN DATE_SUB(DATE_TRUNC(CURRENT_DATE(), WEEK), INTERVAL 1 YEAR) AND CURRENT_DATE() - 1 ;;
```