# Excel Workflow Cheat Sheet: flujo de análisis de datos

Guía visual de una página que resume el flujo práctico de análisis de datos en Excel en **5 etapas y 3 procesos** (`ETL (Power Query) → Consultas y Cálculos → Output (Resumen y Gráficos)`): desde la ingesta reproducible hasta el *insight* conectado.

> **Principio base:** separa siempre los datos crudos, la transformación, los cálculos y el resumen. Cuando todo convive en la misma hoja, cada actualización obliga a rehacer rangos a mano y multiplica los errores silenciosos.

## Vista previa

![Excel Workflow Cheat Sheet: el flujo del análisis de datos en Excel, desde la ingesta al insight](img/05_Excel_Workflow_Cheat_Sheet_A4.png)

## Fases del flujo

1. **Ingesta (`Conectar`):** conecta sin copiar ni pegar con Power Query (`Data → Get Data`) para archivos locales o fuentes externas, o con `=IMPORTCSV(path)` y `=IMPORTTEXT(path, ";")` en Windows Beta (útil cuando el delimitador es `;`, junto con `Ctrl + Shift + C` para copiar la ruta). Revisa siempre formato regional (*Locale*) y tipos de datos al entrar, sin editar el archivo crudo para garantizar reproducibilidad con *Refresh All*.
2. **Limpieza y transformación (`Power Query`):** lleva los pasos repetibles a Power Query —*Home* (`Headers`, `Keep/Remove Rows`, `Split`, `Replace`, `Append/Merge`) y *Transform* (`Unpivot/Pivot`, `Transpose`, `Fill`, `Format`, `Extract`)— auditando errores y duplicados con *Keep Rows* antes de eliminarlos, y deja ajustes puntuales en la hoja (`TRIM`, `TEXTSPLIT`, `TEXTBEFORE`/`TEXTAFTER`, `NUMBERVALUE`). Cambia siempre `Data Preview` de 1.000 filas a `entire data set` para detectar errores, tipos raros y *typos* ocultos.
3. **Cruces y cálculo (`Fórmulas`):** convierte la tabla limpia en Tabla oficial (`Ctrl + T`) para que crezca sola y calcula sin alterar la base: `XLOOKUP` para cruces controlando claves ausentes, matrices dinámicas (`FILTER`, `SORT`, `UNIQUE`) con `Data Validation` dinámica (`List =celda#`) para cuidar la integridad del dato, y agregaciones condicionales (`SUMIFS`, `COUNTIFS`, `AVERAGEIFS`) simplificadas con `LET`.
4. **Resumen (`Pivot Tables` vs. `GROUPBY` / `PIVOTBY`):** elige motor según el objetivo y cuadra siempre filas y totales frente a la tabla de origen:
    - **Pivot Tables:** exploración interactiva con *Slicers*, *Show Values As* (% del total), *Calculated Field / Item*, formato tabular limpio (*Show in Tabular Form*, sin subtotales) y agrupación rápida (*Group*) en fechas o números. Requiere *Refresh All* (`Ctrl + Alt + F5`).
    - **`GROUPBY` y `PIVOTBY` (Microsoft 365):** resúmenes ligeros en una sola celda que recalculan solos en rango dinámico `#` sin pulsar *Refresh*, admiten totales, orden y filtros en la fórmula y combinan métricas con `HSTACK` (`SUM`, `AVERAGE`, `COUNT`) o `PERCENTOF`.
5. **Visualización conectada (`Output`):** elimina rangos estáticos vinculando *PivotChart* (`Alt + F1`, ocultando *Field Buttons*) o gráficos sobre rangos `#` con 2 nombres `INDEX` en *Name Manager*, y destaca KPIs en tabla con *Conditional Formatting* (*Data Bars*, *Color Scales*, *Icons*). Elige el gráfico según la pregunta (*Line Chart*, *Clustered Bar*, *Box & Whisker* en tabla *Long* o *XY Scatter* con X e Y separadas) y prioriza etiquetas directas y títulos con la conclusión sin *gridlines* verticales ni bordes.

## Casos prácticos relacionados

Esta lámina sintetiza y conecta los casos aplicados de la serie de Excel del playbook:

- **Etapa 1 • Ingesta y *Locale*:** [Corrección de decimales anglosajones en CSV](../02-decimales-in-csv/README.md) • [Consolidación automática de CSV desde carpeta](../03-dataset-en-carpeta/README.md)
- **Etapa 2 • Reestructuración *wide ↔ long* y limpieza:** [De formato Wide a Long con Power Query](../01-wide-to-long/README.md) • [Tablas maestras en Power Query](../../guias/tabla-maestra-power-query/README.md)
- **Etapa 3 • Cruces y escala del modelo:** [XLOOKUP vs. Power Query Merge vs. Modelo en Estrella + DAX](../04-metodo-de-join/README.md)
- **Criterio de herramienta:** [SQL vs. Power BI vs. Excel](../../guias/sql-vs-powerbi-vs-excel/README.md)

## Archivos
<div class="dl-file-grid">
  <a class="dl-file-card" href="img/05_Excel_Workflow_Cheat_Sheet_A4.pdf" download>
    <span class="dl-file-card__top">
      <span class="dl-file-badge">PDF • A4</span>
      <span class="dl-file-action">Descargar ↓</span>
    </span>
    <span class="dl-file-card__body">
      <strong class="dl-file-title">Excel Workflow Cheat Sheet (A4 • Modo oscuro)</strong>
      <span class="dl-file-meta">PDF vectorial • 1 página • 05_Excel_Workflow_Cheat_Sheet_A4.pdf</span>
    </span>
  </a>
</div>
