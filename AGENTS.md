# AGENTS.md — Analytics Playbook

Contexto y convenciones del repositorio **Analytics Playbook** (casos prácticos reproducibles de análisis de datos en Excel, Power BI, SQL y Python, publicados en [diego-lares.github.io/analytics-playbook](https://diego-lares.github.io/analytics-playbook/)).

## Estructura del repositorio

- `README.md`: portada del repositorio y página de inicio (`Inicio`) del sitio web.
- `excel/`: casos prácticos numerados (`01-*`, `02-*`, …), cada uno con `README.md`, datasets (`data/`), capturas (`img/`) y archivos de solución (`.xlsx`, `.pdf`, `.zip`).
- `guias/`: guías transversales de criterio y arquitectura (`sql-vs-powerbi-vs-excel/`, `tabla-maestra-power-query/`).
- `power-bi/`, `sql/`, `python/`: series en preparación (actualmente excluidas del sitio web en `web/mkdocs.yml`).
- `web/`: configuración de MkDocs Material (`web/mkdocs.yml`), guía visual oficial (`web/DESIGN.md`) y overrides (`web/overrides/`).
- `.github/workflows/ci.yml`: workflow de GitHub Actions que construye y publica la rama `gh-pages` automáticamente en cada push a `main`.

## Sitio web y MkDocs Material

- La configuración está en @web/mkdocs.yml con `docs_dir: ..` (raíz del repositorio) y los plugins `search` (`lang: es`) y `same-dir` (`mkdocs-same-dir`).
- Dependencias web: `mkdocs-material` y `mkdocs-same-dir` (instaladas automáticamente en Remote Agents mediante `.agents/environment.json`).
- Comandos habituales:
  - Vista previa local: `mkdocs serve -f web/mkdocs.yml`
  - Validación de compilación: `mkdocs build --strict -f web/mkdocs.yml`
- Al publicar un nuevo caso o guía en la web, actualizar tanto `README.md` como la sección `nav:` de @web/mkdocs.yml.
- Al añadir archivos o carpetas internas en la raíz que no deban publicarse en GitHub Pages, incluirlas en `exclude_docs:` dentro de @web/mkdocs.yml.
- No subir ni versionar `site/` ni `web/site/` (ignorados en `.gitignore`).

## Diseño visual y estilo editorial

- Toda modificación de estilos, plantillas HTML o componentes web debe respetar el sistema visual oficial **V2.1 Dual Calibrado** definido en @web/DESIGN.md (*Obsidiana Violácea* en oscuro y *Velo Amatista* en claro, mono-acento morado, triada `Inter` + `Newsreader` + `JetBrains Mono`, cero serif en datos, separador `•` y signo menos `−`).
- Redactar toda la documentación, casos prácticos y guías en **español**.
- Para descargas de archivos en los `README.md`, mantener la estructura `.dl-file-grid` / `.dl-file-card` y el cierre uniforme de casos indicado en @web/DESIGN.md (**Fuente de datos → Archivos → enlace al post en LinkedIn** cuando exista).
- No aplicar filtros CSS ni alterar colores originales de capturas de Excel, Power BI o Python.

## Flujo de trabajo con Git

- Trabajar los cambios en una rama de trabajo y abrir un Pull Request hacia `main`.
- Evitar hacer push directo a `main` salvo petición explícita, ya que cada push a `main` dispara automáticamente el despliegue a GitHub Pages (`.github/workflows/ci.yml`).
