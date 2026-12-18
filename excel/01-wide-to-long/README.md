# De formato Wide a Long con Power Query (Excel)

## Problema
Las tablas descargadas de organismos públicos suelen llegar en formato *wide* (países en filas y años en columnas). Este diseño sirve para consultar un dato puntual, pero impide construir gráficos de distribución, tablas dinámicas limpias o preparar un panel de datos para un modelo econométrico.

- **Antes (wide):** `País | 2019 | 2020 | 2021`
- **Después (long):** `País | Año | Cuota de empleo (%)`

## Archivos
- **Datos originales:** [Descargar `egi_em1$defaultview_spreadsheet.xlsx`](data/egi_em1$defaultview_spreadsheet.xlsx) (archivo original de Eurostat en formato *wide*).
- **Solución:** [Descargar `solucion.xlsx`](solucion.xlsx) (libro resuelto con las pestañas `Datos_Wide` y `Resultados`, consulta de Power Query y gráfico).
- **Capturas:** carpeta `img/` con la captura del resultado final.

## Cómo reproducirlo
1. Convierte el rango de datos originales en tabla (`Ctrl + T`) y cárgalo en Power Query (**Datos → Desde una tabla o rango**).
2. Elimina filas de totales, notas al pie o encabezados sobrantes.
3. Selecciona la columna **País** → pestaña **Transformar** → **Anular dinamización de otras columnas** (*Unpivot Other Columns*).
4. Reemplaza los valores `:` (dato no disponible en Eurostat) por `null`, filtra los nulos y asigna los tipos de dato correctos (`Año` como número entero y `Cuota de empleo (%)` como decimal).
5. Renombra las columnas y carga el resultado en la hoja `Resultados`. Al usar *Unpivot Other Columns*, si en el futuro añades nuevos años al archivo original, bastará con pulsar **Actualizar**.

## Resultado e insight
Con la tabla en formato tabular (*long*) es directo generar un diagrama de caja (*boxplot*) anual (2014–2023): en la mayoría de los países europeos crece la cuota de empleo en filiales extranjeras, concentrándose en torno al 20 % y con menor dispersión tras la pandemia. El siguiente paso analítico sería investigar qué explica ese cambio en la distribución.

![Cuota de empleo en filiales extranjeras (2014–2023)](img/resultado.png)

## Fuente de datos
Extracto adaptado a partir de datos de Eurostat: *Share of employment in foreign-controlled enterprises* (código `egi_em1`, periodo 2014–2023).

---
[Ver publicación original en LinkedIn](https://lnkd.in/p/ecmg2KAT)