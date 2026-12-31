# DESIGN.md — Analytics Playbook (Sistema Oficial V2.1 Dual)

> **Autor e identidad:** `Diego Lares` (`Newsreader Bold 700`) • `ECONOMÍA • DATOS • ESTRATEGIA`
> **Sistema visual:** **V2.1 Dual Calibrado** — *Obsidiana Violácea* (Dark, defecto) ↔ *Velo Amatista* (Light)
> **Fuente de verdad en código:** `web/overrides/assets/stylesheets/diego_v2.css`, `web/overrides/main.html`, `web/overrides/partials/source.html`
> **Superficie:** Documentación técnica y portafolio editorial-tech en MkDocs Material (`Read` + `Experience`).

---

## 1. Escalera de Superficies y Paleta 100 % Mono-Acento (WCAG AA+/AAA)

Solo existe **1 morado propietario por modo**. Prohibido mezclar varios morados en el mismo tema o volver a superficies planas V2.0 (`#140F20`, `#F7F5FC`, `#E5E0F5`, `#64748B`).

| Rol | Token CSS | Oscuro (`slate`) | Claro (`default`) | Uso |
| :--- | :--- | :--- | :--- | :--- |
| **Nivel 0 · Lienzo** | `--bg-canvas` | `#000000` | `#FFFFFF` | Fondo maestro OLED puro / Papel 0 % tinta |
| **Nivel 1 · Bento** | `--bg-bento` | `#171324` | `#F1EFF8` | Tarjetas principales, hero, KPIs y descargas |
| **Nivel 2 · Sub-superficie** | `--bg-surface-2` | `#231D36` | `#E6E3F2` | Chips `H2`, código inline, blockquotes, `:hover` web |
| **Pozo Exclusivo (`Well`)** | `--bg-well` | `#0E0B18` | `#FFFFFF` | **Solo** tablas numéricas, bloques de código, gráficas y capturas |
| **Borde Sutil (`1 px`)** | `--border-subtle` | `#382E55` | `#CFC9E4` | Contorno de tarjetas, pozos y capturas |
| **Borde Fuerte (`1 px`)** | `--border-strong` | `#54467E` | `#ACA1D0` | Cierre/output (`05`), `:hover` y `prefers-contrast: more` |
| **Divisor Hairline (`1 px`)** | `--border-divider` | `#2A2242` | `#DDD8EC` | Cabeceras `H2`, filas de tabla y separadores internos |
| **Glass Chrome (Solo Navbar)** | `--glass-chrome-bg` | `rgba(14, 11, 24, 0.82)` | `rgba(241, 239, 248, 0.88)` | Exclusivo para `.md-header` con `backdrop-filter: blur(18px) saturate(160%)` |
| **Texto Primario** | `--text-primary` | `#F5F5F7` | `#0F1117` | Titulares, firma `Diego Lares`, encabezados `H2` y KPIs |
| **Texto Secundario** | `--text-secondary` | `#AFB6CA` | `#404556` | Cuerpo de lectura y descripciones |
| **Texto Terciario (`Muted`)** | `--text-muted` | `#8E94B0` | `#575C71` | Metadatos, ejes, pies y etiquetas (`AA+`) |
| **Mono-Acento** | `--brand-accent` | `#A78BFA` | `#5B21B6` | Énfasis *Italic*, chips `H2`, enlaces y CTA sólido |
| **Texto sobre Mono-Acento** | `--brand-on-accent` | `#000000` (`7,72:1 AAA`) | `#FFFFFF` (`8,98:1 AAA`) | **Nunca** texto blanco sobre `#A78BFA` |

### Semántica Analítica (4 estados estrictos, solo para datos)
- **Positivo:** texto `#34D399` / fondo `#0B261E` (oscuro) · texto `#046C4E` / fondo `#E6F7F0` (claro)
- **Negativo:** texto `#FCA5A5` / fondo `#2F1319` (oscuro) · texto `#B91C1C` / fondo `#FCECEC` (claro)
- **Atención:** texto `#FCD34D` / fondo `#2D210B` (oscuro) · texto `#9A4B06` / fondo `#FEF5E0` (claro)
- **Neutro:** texto `#B0B7CC` / fondo `#222133` (oscuro) · texto `#434A5E` / fondo `#E8E9F0` (claro)

---

## 2. Tipografía y Reglas Editoriales

- **Triada fija:** `Inter` (titulares, cuerpo, KPIs `tabular-nums`) + `Newsreader` (**solo** `Bold 700` en la firma `Diego Lares` e `Italic 500` en 1 concepto ancla del hero) + `JetBrains Mono` (índices `H2`, fórmulas, código, metadatos, pills semánticas).
- **Cero Serif en datos:** nunca usar `Newsreader` en cifras, porcentajes, años, divisas (`€`), tablas ni ejes.
- **Separador oficial:** punto medio grueso **`•`** (`U+2022`).
- **Signo menos tipográfico:** usar `−` (`U+2212`) en KPIs y deltas negativos.

---

## 3. Anatomía de Componentes (Máximo 2 Niveles)

1. **Cabeceras `H2` en tarjetas de portada:** chip numérico cuadrado redondeado (`radius 6px`, `N2` + `--border-subtle`) + título libre en `Inter Bold` + divisor `1 px` (`--border-divider`). La tarjeta de cierre (`05`) usa chip sólido `--brand-accent` + `--brand-on-accent` y borde `--border-strong`.
2. **Diccionario cerrado de *pills* (`9999px`):** prohibidas en cabeceras o kickers decorativos. Permitidas únicamente en **(a)** CTAs interactivos reales (`.dl-cta`, `.dl-btn`, pills de header) y **(b)** micro-estados semánticos de datos (`.dl-sem-pill`).
3. **KPIs ejecutivos:** tarjetas sobre Bento neutro `N1` (`--bg-bento`), gran cifra en `--text-primary` (`tabular-nums`, tracking `-0.03em`) y el color semántico reservado a la *pill* de estado inferior.
4. **Notas / Blockquotes:** sin barra lateral coloreada (`border-left`) sobre cajas redondeadas; usar superficie `N2` + borde perimetral limpio de `1 px`.
5. **Integridad de capturas originales:** prohibido aplicar filtros (`brightness`, `contrast`, `invert`) o recolorear capturas de Excel/BI/Python. Integrarlas únicamente dentro de un `Well` (`--bg-well` + `1px solid --border-subtle` + `radius 14px`); las láminas oscuras nativas (Cheat Sheet A4, GIF de guía) van a sangre limpia sin marco extra.
6. **Cierre uniforme de casos:** libertad en el desarrollo analítico, pero al final siempre **Fuente de datos → Archivos** (con nota de apertura debajo cuando aplica) **→ enlace al post en LinkedIn** (si existe).

---

## 4. Interacción, Accesibilidad y Cero Saltos (CLS)

- **Curva estándar:** `--ease-out: cubic-bezier(0.23, 1, 0.32, 1)` (`160 ms` en hover/estado, `120–140 ms` en press). Prohibido `transition: all`.
- **Hover reactivo con borde iluminado:** todo `:hover` va dentro de `@media (hover: hover) and (pointer: fine)` — las tarjetas Bento y de descarga elevan a `N2` con borde iluminado `--brand-accent`, micro-aro `1 px` (`--brand-pill-border`) y leve elevación `translateY(-2px)`; los botones de cabecera y CTAs iluminan borde/anillo y responden al instante.
- **Navegación al pie (`Anterior / Siguiente`):** estilo ligero de índice lateral (transparente sobre lienzo con etiqueta mono + título + flecha deslizante y borde `--brand-accent` en `:hover`, sin cajas Bento pesadas).
- **Feedback táctil inmediato:** `transform: scale(0.97)` en `:active` sobre CTAs y botones.
- **Teclado y preferencias del sistema:** `:focus-visible` visible (`2.5px` + anillo `--brand-focus-ring`), `@media (prefers-reduced-motion: reduce)`, `@media (prefers-reduced-transparency: reduce)` y `@media (prefers-contrast: more)`.
- **Prevención de CLS:** bordes transparentes reservados en enlaces de navegación (`.md-nav__link`), cifras tabulares (`tabular-nums`) y fuentes de respaldo con ajuste métrico (`size-adjust`).
