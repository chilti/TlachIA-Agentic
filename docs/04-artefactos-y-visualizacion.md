# Artefactos y Visualización de Gráficas en LibreChat

LibreChat incorpora soporte nativo para **Artefactos (Generative UI)**, una arquitectura inspirada en Claude Artifacts que permite renderizar código ejecutable, interfaces visuales y gráficas interactivas en un panel lateral independiente mientras la conversación continúa en el área principal.

---

## 1. Configuración de Artefactos en `librechat.yaml`

Para habilitar la generación de artefactos y la visualización de datos, se realizaron los siguientes ajustes en la configuración del stack:

### A. Desacople de Ventana (*Undocking*)
En la sección `interface:` se añadió la propiedad `artifactUndocking: true`, permitiendo al usuario separar el panel de artefactos a una ventana flotante o monitor secundario:

```yaml
interface:
  fileCitations: true
  modelSelect: true
  parameters: true
  presets: true
  artifactUndocking: true # Permite desacoplar el visor de artefactos a una ventana propia
```

### B. Habilitación en el 100% de los Presets (Model Specs)
En la totalidad de los 8 presets del sistema (`openalex-20b`, `openalex-120b`, `autores-instituciones`, `experto-sos-completo`, `qwen-27b`, `hermes-8b`, `bonsai-8b` y `c3-gpt-oss-120b`) se activó explícitamente la bandera `artifacts: true`:

```yaml
modelSpecs:
  list:
    - name: "openalex-20b"
      artifacts: true
      ...
    - name: "openalex-120b"
      artifacts: true
      ...
    - name: "autores-instituciones"
      artifacts: true
      ...
    - name: "experto-sos-completo"
      artifacts: true
      ...
    - name: "c3-gpt-oss-120b"
      artifacts: true
      ...
```

### C. Regla de Presentación de Tablas vs. Artefactos
Para evitar que el modelo mude innecesariamente tablas de datos y texto al panel lateral de artefactos:
* **Tablas en el Chat:** Todas las tablas de datos, rankings, resúmenes cienciométricos e indicadores se presentan **directamente en el cuerpo del chat** en formato Markdown.
* **Uso exclusivo de Artefactos:** Los artefactos se reservan exclusivamente para gráficas interactivas (Plotly.js), diagramas Mermaid o dashboards visuales cuando el usuario lo solicite explícitamente. Solo se generará un artefacto de tabla si el usuario pide literalmente *"genera un artefacto con la tabla"*.

### D. Directrices Estrictas de Calidad Visual en el System Prompt
Para evitar fallas de renderizado (tales como omisión de años mediante comentarios, encimamiento de múltiples escalas Y en la misma coordenada, o manchas negras en el eje X), se calibraron directivas estrictas de diseño cienciométrico:

```markdown
DIRECTRICES PARA ARTEFACTOS Y VISUALIZACIONES INTERACTIVAS:
- Cuando el usuario solicite gráficas, evolución, distribuciones o dashboards, genera un artefacto interactivo (`type="text/html"`) usando Plotly.js (CDN: `https://cdnjs.cloudflare.com/ajax/libs/plotly.js/2.30.0/plotly.min.js`).
- INTEGRIDAD DE DATOS (PROHIBIDO OMITIR AÑOS CON COMENTARIOS):
  * NUNCA escribas comentarios como `// ... omitir por brevedad` en el array de datos JavaScript.
  * Si la serie histórica supera 15-20 años, selecciona una ventana temporal continua (ej. 2005-2026 o los últimos 15 años) e incluye CADA año sin saltos ni omisiones.
- ESCALAS Y SUBPANELES (MÁXIMO 2 EJES Y POR PANEL):
  * NUNCA encimes 3 o 4 ejes Y en un solo panel (`yaxis3`, `yaxis4` en la misma coordenada derecha se solapan e inutilizan la gráfica).
  * Si graficas volumen (publicaciones/citas) e impacto (FWCI/% Top 10%), utiliza DOS subgráficas verticales (`grid: {rows: 2, columns: 1, pattern: independent}`):
    - Subplot 1 (Superior): Publicaciones (barras) y Citas (línea secundaria).
    - Subplot 2 (Inferior): FWCI medio (línea) y % Top 10% (línea).
  * O bien, muestra una gráfica limpia enfocada en las dos variables principales con máximo 2 ejes (izq/der).
- LEGIBILIDAD DEL EJE X:
  * Evita empalmes en el eje X: utiliza `tickmode: auto` o `dtick: 2` para mostrar los años claramente espaciados.
- RESPONSIVIDAD:
  * El contenedor debe tener `width: 100%; height: 85vh;` con `Plotly.newPlot(chart, ..., layout, {responsive: true})`.
```

---

## 2. Tipos de Visualizaciones Soportadas

### 1. Gráficas Web Interactivas (HTML + Plotly.js / Chart.js)
El modelo puede encapsular código HTML completo dentro de un bloque de artefacto cargando CDN de librerías modernas de datos:
* **Plotly.js:** Ideal para series temporales de producción/citas, diagramas de dispersión de impacto normalizado (FWCI vs. Citas) y gráficos de dona para Acceso Abierto Diamante vs. Gold APC.
* **Interactividad:** El usuario puede hacer zoom, ocultar o mostrar series haciendo clic en la leyenda, inspeccionar valores mediante tooltips en hover y descargar la gráfica como PNG directamente desde la barra de herramientas de Plotly.

### 2. Diagramas Mermaid Nativos
Tanto dentro del flujo del chat como en el panel lateral de artefactos, el sistema interpreta bloques ````mermaid````:
* **Diagramas de flujo:** Pasos metodológicos y protocolos analíticos.
* **Líneas de tiempo (`timeline` / `gantt`):** Trayectoria temporal de investigadoras/es e hitos en el padrón SNII.
* **Grafos de relaciones:** Redes de colaboración institucional y coautoría.

### 3. Gráficos Vectoriales SVG
Para diagramas esquemáticos, mapas conceptuales o representaciones geométricas escalables sin dependencias externas.

---

## 3. Integración con los Visualizadores Científicos del Stack

Además de los artefactos generados al vuelo por el LLM, el stack dispone de potentes motores visuales especializados en el backend mediante herramientas MCP estructuradas:

1. **`sos_openalex` (12 Herramientas Nativas de Visualización y Artefactos):**
   - `openalex_plot_timeseries`: Evolución cronológica dual (barras de producción + línea FWCI vs media mundial 1.00 + citas) con KPIs y tabla histórica.
   - `openalex_plot_oa_donut`: Gráfica Donut interactiva de 6 vías OA (paleta oficial) y gasto comercial en APC (USD).
   - `openalex_plot_top_ranking`: Ranking de barras horizontales coloreado por escala Viridis según FWCI promedio.
   - `openalex_plot_sunburst`: Taxonomía concéntrica multinivel (Dominio $\rightarrow$ Campo $\rightarrow$ Subcampo $\rightarrow$ Tópico) con zoom interactivo.
   - `openalex_plot_sdg_grid`: Cuadrícula oficial de los 17 Objetivos de Desarrollo Sostenible (ONU).
   - `openalex_plot_dossier_works`: Dossier interactivo con catálogo de publicaciones y badges de coautoría nacional/internacional.
   - `openalex_plot_collaboration_network`: Grafo interactivo de red de coautoría científica o interinstitucional (PyVis).
   - `openalex_render_visualization_from_json`: Renderizador universal auto-detect a partir de datos JSON.
   - `openalex_plot_quadrant_matrix`: Matriz de dispersión 2D de cuadrantes cienciométricos (Volumen vs. Impacto / Matriz BCG).
   - `openalex_plot_geopolitical_sankey`: Diagrama de flujo Sankey de coautoría internacional que conecta a México con bloques globales y países aliados.
   - `openalex_plot_multidimensional_radar`: Radar cienciométrico comparativo de instituciones en 6 dimensiones normalizadas.
   - `openalex_plot_topic_dynamics`: Streamgraph / Áreas apiladas de evolución temporal de las líneas de investigación prioritarias.

2. **`sos_knomap`:**
   - `knomap_render_alluvial_diagram`: Diagramas aluviales para linajes temáticos y transiciones de cohortes.
   - `knomap_render_dumbbell_chart`: Gráficos de mancuerna para comparar crecimiento y evolución de indicadores entre periodos.
   - `knomap_render_exploration_dashboard`: Tablero analítico completo para exploración de redes y conglomerados neuronales.
   - `knomap_render_umatrix_3d`: Visualización tridimensional de la matriz de distancias U-Matrix del SOM.

Todos los reportes generados por estas herramientas se guardan de forma persistente en `./reports/*.html` (acompañados de tarjetas estáticas `./reports/*.png` a 200 DPI) y pueden visualizarse inmediatamente en cualquier navegador o en el panel de LibreChat.
