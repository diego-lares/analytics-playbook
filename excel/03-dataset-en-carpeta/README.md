# Consolidación automática de CSV desde carpeta con Power Query (Excel)

## Problema
Consolidar 12 cierres mensuales a mano consume tiempo y, ante cualquier descuadre, impide saber de qué archivo proviene cada fila. Además, en entornos reales las carpetas suelen mezclar los cierres con archivos intrusos (notas `.txt`, borradores `.xlsx` o catálogos con otra estructura) que rompen la carga si se intentan apilar de golpe.

- **Antes:** 12 CSV mensuales sueltos + 3 archivos intrusos en la carpeta.
- **Después:** 1 tabla anual consolidada en Excel con trazabilidad (**206 pedidos • 543.688 €**).

## Cómo reproducirlo
1. Ve a **Datos → Obtener datos → De un archivo → De una carpeta** (*From Folder*), selecciona la carpeta `data/` y pulsa **Transformar datos**.
2. Filtra la columna `Name` por texto (**Contiene** `ventas`) para aislar únicamente los CSV de cierres y descartar los archivos intrusos.
3. Pulsa **Combinar archivos** (`↓↓`) en la columna `Content`, indicando codificación **UTF-8** y delimitador **coma**.
4. Conserva la columna `Source.Name` para mantener la trazabilidad del archivo de origen de cada fila, comprueba los tipos de datos y carga el resultado en Excel como tabla.
5. A partir de ahí, cualquier nuevo CSV mensual que añadas a la carpeta se incorporará con un clic en **Actualizar todo**.

## Resultado e insight
Con la serie anual consolidada, el gráfico muestra de un vistazo la estacionalidad del negocio: julio, agosto y diciembre concentran el **37,2 %** de la facturación anual (~70.000 €/mes frente a ~29.000 €/mes en primavera).

![Facturación mensual consolidada (2025)](img/resultado.png)

## Fuente de datos
Dataset sintético de ventas *retail* (2025) generado para simular cierres mensuales con archivos intrusos en carpeta.

## Archivos
<div class="dl-file-grid">
  <a class="dl-file-card" href="data/ventas_2025.zip" download>
    <span class="dl-file-card__top">
      <span class="dl-file-badge">ZIP • CSV</span>
      <span class="dl-file-action">Descargar ↓</span>
    </span>
    <span class="dl-file-card__body">
      <strong class="dl-file-title">Carpeta completa (ventas_2025.zip)</strong>
      <span class="dl-file-meta">12 CSV mensuales de ventas + 3 archivos intrusos</span>
    </span>
  </a>
  <a class="dl-file-card" href="solucion.xlsx" download>
    <span class="dl-file-card__top">
      <span class="dl-file-badge dl-file-badge--xlsx">XLSX</span>
      <span class="dl-file-action">Descargar ↓</span>
    </span>
    <span class="dl-file-card__body">
      <strong class="dl-file-title">Libro resuelto (solucion.xlsx)</strong>
      <span class="dl-file-meta">Consulta parametrizada Ruta_Carpeta + gráfico anual</span>
    </span>
  </a>
  <a class="dl-file-card" href="https://github.com/diego-lares/analytics-playbook/tree/main/excel/03-dataset-en-carpeta/data/ventas_2025" target="_blank" rel="noopener">
    <span class="dl-file-card__top">
      <span class="dl-file-badge">GITHUB</span>
      <span class="dl-file-action">Explorar ↗</span>
    </span>
    <span class="dl-file-card__body">
      <strong class="dl-file-title">Archivos sueltos en el repositorio</strong>
      <span class="dl-file-meta">Inspecciona los 15 archivos de data/ventas_2025</span>
    </span>
  </a>
</div>

> **Nota al abrir `solucion.xlsx`:** El libro ya incluye la tabla cargada para revisarlo directamente. Si quieres probar la actualización en tu equipo, abre el editor de Power Query, cambia el valor del parámetro **`Ruta_Carpeta`** por la ruta local donde descargaste `data/` y pulsa **Actualizar todo**.

---
[Ver publicación original en LinkedIn](https://lnkd.in/p/e-8rkQTh)