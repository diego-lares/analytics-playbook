# XLOOKUP vs. Power Query Merge vs. Modelo en Estrella + DAX (Excel)

## Problema
Cuando un análisis requiere cruzar 5 tablas (2 de hechos y 3 de dimensiones), depender de fórmulas de búsqueda en la hoja se vuelve frágil. En este caso de compras hospitalarias (`2.500` líneas de pedido), un `XLOOKUP` rápido sirve para una consulta puntual, pero devuelve `0 €` en las `20` líneas sin precio pactado (`0,80 %`), falseando la desviación si no se filtran, y no escala de forma limpia cuando necesitas cruzar pedidos con presupuesto sin duplicar columnas.

- **Datos de origen:** 5 archivos CSV (`Fact_Pedidos_Compras`, `Fact_Presupuesto_Mensual`, `Dim_Materiales`, `Dim_Centros` y `Dim_Proveedores`).
- **Objetivo:** Comparar tres formas de cruzar datos en Excel según la escala del problema y detectar qué centros pagan por encima del precio pactado.

## Archivos
- **Datos originales (5 CSV):** [Descargar todos en `datos_compras_hospitalarias.zip`](datos_compras_hospitalarias.zip), o por separado:
  - [`Fact_Pedidos_Compras.csv`](data/Fact_Pedidos_Compras.csv)
  - [`Fact_Presupuesto_Mensual.csv`](data/Fact_Presupuesto_Mensual.csv)
  - [`Dim_Materiales.csv`](data/Dim_Materiales.csv)
  - [`Dim_Centros.csv`](data/Dim_Centros.csv)
  - [`Dim_Proveedores.csv`](data/Dim_Proveedores.csv)
- **Solución:** [Descargar `solucion.xlsx`](solucion.xlsx) (libro resuelto con las consultas parametrizadas `Ruta_Carpeta`, el modelo relacional y las medidas DAX).
- **Capturas:** carpeta `img/` con las capturas de los tres métodos y del análisis final.

## Cómo reproducirlo
1. **Método 1 — `XLOOKUP` (`BUSCARX`):** Cruza `Fact_Pedidos_Compras` con `Dim_Materiales` por `material_id` para traer `precio_unico_grupo` y calcular la desviación unitaria (`facturado - pactado`). Útil para una comprobación puntual, pero exige controlar los valores sin tarifa vigente para evitar ceros falsos.
2. **Método 2 — Left Outer Join en Power Query (*Merge*):** Une `Fact_Pedidos_Compras` con `Dim_Materiales` por `material_id`, expande descripción, categoría y precio único, y conserva los `20` registros sin precio como `null`. El cruce queda automatizado y auditable al actualizar.
3. **Método 3 — Modelo en estrella + DAX (Power Pivot):** Conecta las 3 dimensiones (`1:*`) con las 2 tablas de hechos por sus claves y crea la medida `Impacto Económico Desviación` con `SUMX`, `FILTER` y `NOT(ISBLANK(RELATED(...)))` para excluir los `20` nulos y cruzar gasto real (`79.335,75 €`) frente a presupuesto (`95.559,52 €`) sin duplicar columnas.

> **Nota al abrir `solucion.xlsx`:** El libro ya incluye los datos cargados para revisarlo directamente. Si quieres actualizar las consultas desde tu equipo, abre el editor de Power Query, cambia el valor del parámetro **`Ruta_Carpeta`** por la ruta local donde descargaste `data/` y pulsa **Actualizar todo**.

## Resultado e insight
Gastar por debajo de lo presupuestado no significa comprar bien: **Lanzarote** gasta un **20,17 %** menos de lo previsto (`5.902,73 €` de holgura presupuestaria), pero es el **único centro de los 10** que paga por encima del precio pactado (**`+928,28 €`**), explicado por la categoría de *Equipamiento médico* (`+1.003,82 €`). Los otros 9 centros ahorran frente a tarifa (liderados por Madrid con `-815,22 €`), cerrando el impacto neto del grupo en **`-1.079,62 €`**.


![Método 1: XLOOKUP en Excel|435](img/1_resultado.png)

![Método 2: Left Outer Join en Power Query|433](img/2_resultado.png)

![Método 3: Modelo en estrella y DAX|433](img/3_resultado.png)
## Fuente de datos
Dataset sintético de compras hospitalarias (5 tablas relacionales, 2.500 líneas de pedido y 60 materiales).

---
[Ver publicación original en LinkedIn](https://lnkd.in/p/eXqxaDVi)