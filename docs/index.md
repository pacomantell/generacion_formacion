# Alcampo Looker - Documentación Técnica

Manual técnico del modelo LookML de la plataforma Data2 de Alcampo. Cubre:

- Estructura de carpetas y archivos
- Views (dimensiones y hechos)
- Explores (análisis disponibles)
- PDTs/NDTs (tablas persistidas)
- Configuración de persistencia

## Contenido

1. [Estructura](01-estructura/carpetas.md) - Carpetas y archivos
2. [Views](02-views/dim_calendar.md) - Dimensiones y hechos
3. [Explores](03-explores/consume/sales_self_service.md) - Análisis disponibles
    1. [Logic](03-explores/logic/calendar.md) - Explores Base
    2. [Consume](03-explores/consume/sales_self_service.md) - Explores de Consumo
4. [PDTs](04-pdts/ndt_sales_yoy.md) - Tablas persistidas
5. [Persistencia](05-persistencia/datagroups.md) - Refresh strategy
6. [Modelos](06-modelos/alcampo-data2-dev.md) - Configuración

---

## 🔧 Configuración Local para visualizar la documentación

### Requisitos
- Python 3.8+
- pip

### Instalar MkDocs

```bash
pip install mkdocs mkdocs-material pymdown-extensions
```

### Ejecutar Local

```bash
cd es-ares-data-lookerml-data2
mkdocs serve
```

Accede a `http://localhost:8000`

### Compilar Site Estático

```bash
mkdocs build
```

Genera carpeta `site/` con HTML estático.

---

## 📜 Información del Documento

- **Versión:** 1.0
- **Fecha:** 19 de febrero de 2026
- **Próxima Revisión:** 30 de marzo de 2026
- **Autor:** Analytics Documentation Team
- **Licencia:** Internal Use Only

---

¡Bienvenido a la documentación oficial de Alcampo Data2 Looker! 🎉
