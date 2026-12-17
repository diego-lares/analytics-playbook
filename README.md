# Analytics Playbook

Casos prácticos reproducibles de análisis de datos en **Excel**, **Power BI**, **SQL** y **Python**, con datasets de ejemplo, soluciones paso a paso y criterios de decisión aplicables a problemas reales de negocio.

🌐 **Versión web (MkDocs Material):** [diego-lares.github.io/analytics-playbook](https://diego-lares.github.io/analytics-playbook/)

---

## Excel

1. [De formato Wide a Long con Power Query](excel/01-wide-to-long/README.md) — Transformación de tablas anchas (*wide*) de Eurostat a formato tabular (*long*) mediante *Unpivot Other Columns*.
2. [Corrección de decimales anglosajones en CSV](excel/02-decimales-in-csv/README.md) — Importación segura de CSV con punto decimal usando configuración regional (*Using Locale*) en Power Query.
3. [Consolidación automática de CSV desde carpeta](excel/03-dataset-en-carpeta/README.md) — Apilado automatizado de cierres mensuales filtrando archivos intrusos y conservando trazabilidad de origen.
4. [XLOOKUP vs. Power Query Merge vs. Modelo en Estrella + DAX](excel/04-metodo-de-join/README.md) — Comparativa práctica de tres métodos para cruzar 5 tablas relacionales de compras hospitalarias.
5. [Excel Workflow Cheat Sheet: flujo de análisis de datos](excel/05-clean-sheet-excel/README.md) — Guía visual en PDF con el flujo completo en Excel: desde la ingesta hasta la visualización conectada.

## Guías

- [Cómo elegir herramienta de datos: SQL vs. Power BI vs. Excel](guias/sql-vs-powerbi-vs-excel/README.md) — Marco práctico para decidir cuándo usar SQL, Power BI o Excel y cómo encadenarlos en un mismo flujo.
