# XLOOKUP vs. Power Query Merge vs. Modelo en Estrella + DAX (Excel)

## Problema
Cuando un análisis requiere cruzar 5 tablas (2 de hechos y 3 de dimensiones), depender de fórmulas de búsqueda en la hoja se vuelve frágil. En este caso de compras hospitalarias (**2.500 líneas de pedido**), un `XLOOKUP` rápido sirve para una consulta puntual, pero devuelve **0 €** en las **20 líneas** sin precio pactado (**0,80 %**), falseando la desviación si no se filtran, y no escala de forma limpia cuando necesitas cruzar pedidos con presupuesto sin duplicar columnas.

- **Datos de origen:** 5 archivos CSV (`Fact_Pedidos_Compras`, `Fact_Presupuesto_Mensual`, `Dim_Materiales`, `Dim_Centros` y `Dim_Proveedores`).
- **Objetivo:** Comparar tres formas de cruzar datos en Excel según la escala del problema y detectar qué centros pagan por encima del precio pactado.

## Cómo reproducirlo
1. **Método 1 — `XLOOKUP` (`BUSCARX`):** Cruza `Fact_Pedidos_Compras` con `Dim_Materiales` por `material_id` para traer `precio_unico_grupo` y calcular la desviación unitaria (`facturado - pactado`). Útil para una comprobación puntual, pero exige controlar los valores sin tarifa vigente para evitar ceros falsos.
2. **Método 2 — Left Outer Join en Power Query (*Merge*):** Une `Fact_Pedidos_Compras` con `Dim_Materiales` por `material_id`, expande descripción, categoría y precio único, y conserva los 20 registros sin precio como `null`. El cruce queda automatizado y auditable al actualizar.
3. **Método 3 — Modelo en estrella + DAX (Power Pivot):** Conecta las 3 dimensiones (`1:*`) con las 2 tablas de hechos por sus claves y crea la medida `Impacto Económico Desviación` con `SUMX`, `FILTER` y `NOT(ISBLANK(RELATED(...)))` para excluir los 20 nulos y cruzar gasto real (**79.335,75 €**) frente a presupuesto (**95.559,52 €**) sin duplicar columnas.

## Resultado e insight
<div class="dl-kpi-grid">
  <div class="dl-kpi-card">
    <span class="dl-kpi-label">Holgura Lanzarote</span>
    <span class="dl-kpi-value">5.902,73 €</span>
    <span class="dl-sem-pill dl-sem-pill--neutral">−20,17 % vs. ppto.</span>
  </div>
  <div class="dl-kpi-card">
    <span class="dl-kpi-label">Sobrecoste Lanzarote</span>
    <span class="dl-kpi-value">+928,28 €</span>
    <span class="dl-sem-pill dl-sem-pill--neg">Único sobre tarifa</span>
  </div>
  <div class="dl-kpi-card">
    <span class="dl-kpi-label">Impacto neto grupo</span>
    <span class="dl-kpi-value">−1.079,62 €</span>
    <span class="dl-sem-pill dl-sem-pill--pos">9 centros ahorran</span>
  </div>
</div>

Gastar por debajo de lo presupuestado no significa comprar bien: **Lanzarote** gasta un **20,17 %** menos de lo previsto (**5.902,73 €** de holgura presupuestaria), pero es el **único centro de los 10** que paga por encima del precio pactado (<span class="dl-val-neg">+928,28 €</span>), explicado por la categoría de *Equipamiento médico* (<span class="dl-val-neg">+1.003,82 €</span>). Los otros 9 centros ahorran frente a tarifa (liderados por Madrid con <span class="dl-val-pos">−815,22 €</span>), cerrando el impacto neto del grupo en <span class="dl-val-pos">−1.079,62 €</span>.

![Método 1: XLOOKUP en Excel](img/1_resultado.png)

![Método 2: Left Outer Join en Power Query](img/2_resultado.png)

![Método 3: Modelo en estrella y DAX](img/3_resultado.png)

## Fuente de datos
Dataset sintético de compras hospitalarias (5 tablas relacionales, 2.500 líneas de pedido y 60 materiales).

## Archivos
<div class="dl-file-grid">
  <a class="dl-file-card" href="datos_compras_hospitalarias.zip" download>
    <span class="dl-file-card__top">
      <span class="dl-file-badge">ZIP • CSV</span>
      <span class="dl-file-action">Descargar ↓</span>
    </span>
    <span class="dl-file-card__body">
      <strong class="dl-file-title">Dataset completo</strong>
      <span class="dl-file-meta">5 tablas relacionales • 2.500 filas</span>
    </span>
  </a>
  <a class="dl-file-card" href="solucion.xlsx" download>
    <span class="dl-file-card__top">
      <span class="dl-file-badge dl-file-badge--xlsx">XLSX</span>
      <span class="dl-file-action">Descargar ↓</span>
    </span>
    <span class="dl-file-card__body">
      <strong class="dl-file-title">Libro resuelto (solucion.xlsx)</strong>
      <span class="dl-file-meta">XLOOKUP + Power Query + Modelo DAX</span>
    </span>
  </a>
  <a class="dl-file-card" href="https://github.com/diego-lares/analytics-playbook/tree/main/excel/04-metodo-de-join/data" target="_blank" rel="noopener">
    <span class="dl-file-card__top">
      <span class="dl-file-badge">GITHUB</span>
      <span class="dl-file-action">Explorar ↗</span>
    </span>
    <span class="dl-file-card__body">
      <strong class="dl-file-title">Archivos sueltos en el repositorio</strong>
      <span class="dl-file-meta">Inspecciona los 5 CSV individuales en data/</span>
    </span>
  </a>
</div>

<details class="dl-file-extra">
  <summary>Ver o descargar los 5 CSV por separado en GitHub</summary>
  <ul>
    <li><a href="https://github.com/diego-lares/analytics-playbook/blob/main/excel/04-metodo-de-join/data/Fact_Pedidos_Compras.csv" target="_blank" rel="noopener"><code>Fact_Pedidos_Compras.csv</code></a></li>
    <li><a href="https://github.com/diego-lares/analytics-playbook/blob/main/excel/04-metodo-de-join/data/Fact_Presupuesto_Mensual.csv" target="_blank" rel="noopener"><code>Fact_Presupuesto_Mensual.csv</code></a></li>
    <li><a href="https://github.com/diego-lares/analytics-playbook/blob/main/excel/04-metodo-de-join/data/Dim_Materiales.csv" target="_blank" rel="noopener"><code>Dim_Materiales.csv</code></a></li>
    <li><a href="https://github.com/diego-lares/analytics-playbook/blob/main/excel/04-metodo-de-join/data/Dim_Centros.csv" target="_blank" rel="noopener"><code>Dim_Centros.csv</code></a></li>
    <li><a href="https://github.com/diego-lares/analytics-playbook/blob/main/excel/04-metodo-de-join/data/Dim_Proveedores.csv" target="_blank" rel="noopener"><code>Dim_Proveedores.csv</code></a></li>
  </ul>
</details>

> **Nota al abrir `solucion.xlsx`:** El libro ya incluye los datos cargados para revisarlo directamente. Si quieres actualizar las consultas desde tu equipo, abre el editor de Power Query, cambia el valor del parámetro **`Ruta_Carpeta`** por la ruta local donde descargaste `data/` y pulsa **Actualizar todo**.

---
[Ver publicación original en LinkedIn](https://lnkd.in/p/eXqxaDVi)