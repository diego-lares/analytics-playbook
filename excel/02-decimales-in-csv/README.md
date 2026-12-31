# Corrección de decimales anglosajones en CSV con Power Query (Excel)

## Problema
Al importar archivos CSV en Excel configurado en español, los decimales con formato anglosajón (punto) suelen romperse durante la autodetección de tipos: Excel elimina el punto decimal y multiplica valores por 10 o 100. Además de distorsionar los gráficos con caídas o picos artificiales de hasta el 90 %, el fallo pasa desapercibido en funciones de agregación (sumas o promedios) y arruina el análisis.

- **Antes (España):** `2014 = 122 | 2015 = 1262 | 2017 = 134`
- **Después (España):** `2014 = 12,2 | 2015 = 12,62 | 2017 = 13,4`

## Cómo reproducirlo
1. Importa el archivo CSV en Power Query (**Datos → Desde el texto/CSV**).
2. En el panel **Pasos aplicados**, elimina el paso automático **Tipo cambiado** (*Changed Type*) para recuperar el texto original con los puntos decimales.
3. Haz clic derecho sobre la columna con decimales → **Cambiar tipo → Usando configuración regional** (*Using Locale*).
4. Selecciona tipo de datos **Número decimal** y configuración regional en inglés (por ejemplo, **Inglés (Estados Unidos)** o **Inglés (Reino Unido)**). Power Query interpretará el punto como separador de origen y lo convertirá a tu formato local con coma.
5. Carga el resultado en Excel.

## Resultado e insight
Con la escala corregida, la serie temporal (2014–2023) recupera coherencia y muestra cómo la cuota de empleo en filiales extranjeras (%) en España converge progresivamente hacia la media europea (UE-27).

![Cuota de empleo en filiales extranjeras: España vs. UE-27 (2014–2023)](img/Resultado.png)

## Fuente de datos
Extracto adaptado a partir de datos de Eurostat: *Share of employment in foreign-controlled enterprises* (periodo 2014–2023).

## Archivos
<div class="dl-file-grid">
  <a class="dl-file-card" href="data/egi_em1$defaultview_linear_2_0.csv" download>
    <span class="dl-file-card__top">
      <span class="dl-file-badge">CSV • EUROSTAT</span>
      <span class="dl-file-action">Descargar ↓</span>
    </span>
    <span class="dl-file-card__body">
      <strong class="dl-file-title">Datos originales (CSV con punto decimal)</strong>
      <span class="dl-file-meta">egi_em1$defaultview_linear_2_0.csv</span>
    </span>
  </a>
  <a class="dl-file-card" href="resultados.xlsx" download>
    <span class="dl-file-card__top">
      <span class="dl-file-badge dl-file-badge--xlsx">XLSX</span>
      <span class="dl-file-action">Descargar ↓</span>
    </span>
    <span class="dl-file-card__body">
      <strong class="dl-file-title">Libro resuelto (resultados.xlsx)</strong>
      <span class="dl-file-meta">Transformación Using Locale en Power Query + gráfico</span>
    </span>
  </a>
</div>

> **Nota al abrir `resultados.xlsx`:** Si actualizas la consulta desde tu equipo, edita el paso **Origen** en Power Query para apuntar a la ruta local donde hayas descargado el CSV de la carpeta `data/`.

---
[Ver publicación original en LinkedIn](https://lnkd.in/p/e6xrXzK6)
