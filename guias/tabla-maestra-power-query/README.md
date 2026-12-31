# Tablas maestras en Power Query: limpia typos sin duplicar reglas

Guía visual de una página aplicable por igual a **Excel** y **Power BI**: cómo normalizar variantes de texto mediante una tabla maestra externa con *Left Outer Join*, auditar la calidad tras el cruce y mantener limpia la Vista de Modelo con `Enable Load = Off`.

> **Principio base:** sustituir errores tipográficos a mano con cadenas largas de *Replace Values* obliga a editar el código de Power Query cada vez que aparece una variante nueva. Centralizar las equivalencias (`Raw → Oficial`) en una hoja externa separa las reglas de negocio de la lógica de transformación.

## Vista previa

![Tablas maestras en Power Query: normalización con Left Outer Join, control tras el cruce y arquitectura de carga al modelo](img/tabla_maestra_power_query_4x5.png)

## Las cuatro reglas del flujo

1. **Maestro externo (`Raw → Oficial`):** reúne las variantes crudas (`"Madrid"`, `"Madird"`, `"MADRID "`) en una hoja externa o tabla de referencia y crúzala contra el origen mediante *Left Outer Join* (*Combinar*) en lugar de apilar pasos de *Replace Values*.
2. **Higiene y clave única en ambos lados:** Power Query distingue mayúsculas y espacios. Aplica *Recortar* (`Trim`) y *Minúsculas* (`Lowercase`) tanto en el origen como en la columna `Raw` del maestro, y elimina duplicados (`1 fila/variante`) en `Raw`. Si una misma clave aparece repetida en el maestro, el cruce genera un *fan-out* silencioso que duplica filas e infla los totales.
3. **Control tras el *Left Outer Join* (`filas + null`):** justo después de combinar y expandir la columna oficial, comprueba dos señales rápidas:
   - **Mismas filas** que antes del cruce (confirma que `Raw` no tiene duplicados).
   - **Cero `null`** al traer el valor oficial (cualquier `null` funciona como una cola automática de pendientes: añades la variante nueva al maestro y refrescas sin tocar la consulta).
4. **Arquitectura limpia (`Enable Load = Off`):** desactiva la carga en la tabla maestra de mapeo y en las consultas intermedias de limpieza para que vivan solo en Power Query sin ensuciar la Vista de Modelo.

## Qué se carga al modelo y qué no

| Capa | Carga al modelo | Tablas habituales | Motivo |
| :--- | :--- | :--- | :--- |
| **Limpieza y mapeo** | No (`Enable Load = Off`) | Tabla maestra de mapeo, consultas intermedias de *staging* | Alimentan las dimensiones limpias sin poblar la Vista de Modelo con tablas que nadie debe usar en visuales. |
| **Modelo analítico** | Sí | Dimensiones limpias (`Dim_Ciudad`, `Dim_Calendario`), varias tablas de hechos (`Fact_Ventas`, `Fact_Presupuesto`) y tablas auxiliares (`Parámetros`) | Mantienen un modelo en estrella limpio (`1:*` dirección única) preparado para escenarios y comparativas dinámicas. |

## Matices clave en producción

- **Espacio duro `#(00A0)`:** en exportaciones desde web, PDF o ERPs es habitual encontrar espacios no separables que `Trim` no elimina. Antes del *Left Outer Join*, añade un paso de *Replace Values* sustituyendo `#(00A0)` por un espacio normal (o cadena vacía) y aplica después `Trim`, `Clean` y `Lowercase` en ambos lados del cruce.
- **Auditar conflictos antes de deduplicar:** *Remove Duplicates* en `Raw` evita multiplicar ventas, pero no decide qué nombre oficial es el correcto. Audita antes con *Keep Duplicates* si una misma variante `Raw` apunta a dos valores `Oficial` distintos y corrige el conflicto en la hoja externa.
- **Coste de refresco con `Enable Load = Off`:** desactivar la carga omite la tabla del modelo tabular, pero Power Query sigue evaluándola al refrescar cuando otra consulta cargada la referencia. En tablas de mapeo pequeñas o medianas el coste es mínimo; si el volumen crece sobre una base SQL, conviene valorar tablas de referencia en origen (o `Table.Buffer` solo sobre maestros pequeños sin *query folding*).
- **Cuándo usar *Fuzzy Merge*:** es útil para descubrir candidatos de equivalencia la primera vez sobre un histórico sucio; en producción conviene validar el diccionario y dejar un *Left Outer Join* exacto con claves únicas en `Raw` y alerta de `null`.

## Dónde aplicarlo en el playbook

Esta técnica pertenece al motor común de **Power Query**, por lo que aplica de forma directa tanto a **Excel** como a **Power BI**:

- **En Excel • Cruces y modelo relacional:** [XLOOKUP vs. Power Query Merge vs. Modelo en Estrella + DAX](../../excel/04-metodo-de-join/README.md) (uso práctico de *Left Outer Join* en Power Query y separación en hechos y dimensiones `Fact_*` / `Dim_*`).
- **En Excel • Flujo completo de limpieza:** [Excel Workflow Cheat Sheet](../../excel/05-clean-sheet-excel/README.md) (Etapa 2: limpieza repetible y detección de *typos* en Power Query).
- **En Power BI:** el mismo flujo en lenguaje M y el criterio de `Enable Load = Off` se trasladan sin cambios al alimentar un modelo en estrella en Power BI Desktop *(próxima serie de casos prácticos de [Power BI](https://github.com/diego-lares/analytics-playbook/tree/main/power-bi) en preparación)*.
- **Criterio de herramienta:** [Cómo elegir herramienta de datos: SQL vs. Power BI vs. Excel](../sql-vs-powerbi-vs-excel/README.md) (cuándo dejar la limpieza en Power Query o bajarla a SQL en origen).

## Archivos
<div class="dl-file-grid">
  <a class="dl-file-card" href="img/tabla_maestra_power_query_4x5.pdf" download>
    <span class="dl-file-card__top">
      <span class="dl-file-badge">PDF • 4:5</span>
      <span class="dl-file-action">Descargar ↓</span>
    </span>
    <span class="dl-file-card__body">
      <strong class="dl-file-title">Tablas maestras en Power Query (Modo oscuro)</strong>
      <span class="dl-file-meta">PDF vectorial • 1 página • tabla_maestra_power_query_4x5.pdf</span>
    </span>
  </a>
  <a class="dl-file-card" href="img/tabla_maestra_power_query_4x5.png" download>
    <span class="dl-file-card__top">
      <span class="dl-file-badge">PNG • 4:5</span>
      <span class="dl-file-action">Descargar ↓</span>
    </span>
    <span class="dl-file-card__body">
      <strong class="dl-file-title">Lámina en alta resolución (1080 × 1350 px)</strong>
      <span class="dl-file-meta">Imagen 4:5 lista para consulta • tabla_maestra_power_query_4x5.png</span>
    </span>
  </a>
</div>
