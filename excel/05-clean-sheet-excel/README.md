# Excel Workflow Cheat Sheet: flujo de análisis de datos

Guía visual de una página que resume el flujo completo de análisis de datos en Excel: desde la ingesta reproducible hasta el resumen dinámico y la visualización conectada.

## Vista previa y descarga

![Excel Workflow Cheat Sheet: flujo de análisis de datos](img/05%20%C2%B7%20Excel%20Workflow%20Cheat%20Sheet%20A4.png)

- [Descargar Excel Workflow Cheat Sheet (PDF A4)](img/05_Excel_Workflow_Cheat_Sheet_A4.pdf)

## Fases del flujo

1. **Ingesta:** conexión sin copiar ni pegar mediante Power Query (`Get Data`) o fórmulas rápidas (`=IMPORTCSV`, `=IMPORTTEXT`), verificando siempre la configuración regional (*Locale*) y los tipos de datos.
2. **Limpieza y transformación:** reestructuración reproducible en Power Query (*Headers*, *Split*, *Replace*, *Append/Merge*, *Unpivot/Pivot*) y limpieza puntual en hoja (`TRIM`, `TEXTSPLIT`, `TEXTBEFORE`/`TEXTAFTER`, `NUMBERVALUE`).
3. **Cruces y cálculo:** consultas y métricas sobre tablas oficiales (`Ctrl + T`) con `XLOOKUP`, matrices dinámicas (`FILTER`, `SORT`, `UNIQUE`, validación de datos) y agregaciones condicionales (`SUMIFS`, `COUNTIFS`, `AVERAGEIFS`, `LET`).
4. **Resumen (Pivot vs. `GROUPBY` / `PIVOTBY`):** exploración interactiva con tablas dinámicas y *slicers* frente a resúmenes reactivos en una sola celda que recalculan automáticamente sin pulsar *Refresh*.
5. **Visualización conectada:** gráficos vinculados a resúmenes dinámicos (*PivotChart* o rangos de desbordamiento `#` vía Administrador de nombres), formato condicional para KPIs y selección del gráfico según la pregunta analítica.

## Archivos

- [Descargar vista previa (`05 · Excel Workflow Cheat Sheet A4.png`)](img/05%20%C2%B7%20Excel%20Workflow%20Cheat%20Sheet%20A4.png): imagen en alta resolución.
- [Descargar lámina imprimible (`05_Excel_Workflow_Cheat_Sheet_A4.pdf`)](img/05_Excel_Workflow_Cheat_Sheet_A4.pdf): PDF en formato A4 listo para consulta rápida.
