# Servidores MCP y Herramientas del Ecosistema SoS

El sistema integra **8 servidores MCP** con un total de **75 herramientas estructuradas** registradas nativamente en LibreChat. Cada servidor atiende un dominio metodológico especializado de la cienciometría y la Science of Science (SoS).

---

## 1. Catálogo de Servidores MCP Registrados

| Nombre en LibreChat | Tipo Transporte | Endpoint / URL | Herramientas | Dominio Principal |
| :--- | :--- | :--- | :---: | :--- |
| **`ClickHouse-OpenAlex`** | Streamable HTTP | `http://clickhouse-mcp:8000/mcp` | 3 | Ejecución segura de consultas SQL directas en ClickHouse (`rag`). |
| **`sos_openalex`** | SSE | `http://host.docker.internal:8015/sse` | 19 | Recuperación, búsqueda semántica y entidades líderes de México. |
| **`sos_sinapsisai`** | SSE | `http://host.docker.internal:8011/sse` | 7 | Padrón SNII 2026 e histórico; analítica en DuckDB (14 tablas precalculadas). |
| **`sos_knomap`** | SSE | `http://host.docker.internal:8010/sse` | 20 | Mapas Autoorganizados de Kohonen (SOM con CUDA en RTX 4090) y comunidades Leiden/Louvain. |
| **`sos_plmetrix`** | SSE | `http://host.docker.internal:8012/sse` | 13 | Leyes bibliométricas (Lotka, Bradford, Price) e índices de impacto (H, G, m, Gini). |
| **`sos_revistaslatam`** | SSE | `http://host.docker.internal:8013/sse` | 3 | Catálogo Latindex 2.0, Acceso Abierto Diamante vs Gold APC y balance multilingüe. |
| **`sos_topics`** | SSE | `http://host.docker.internal:8014/sse` | 5 | Detección de Frentes de Investigación (Research Fronts v5), linajes AMI y Salton país-país. |
| **`sos_openproject`** | SSE | `http://host.docker.internal:8016/sse` | 5 | Gestión de paquetes de trabajo, hitos y bitácora de proyectos. |

---

## 2. Herramientas Especializadas de `sos_openalex`

El microservicio `sos_openalex` actúa como puerta de enlace inteligente hacia los 1.65M de publicaciones científicas y 2.57M de autores en ClickHouse. Sus herramientas han sido optimizadas para resolver analíticas avanzadas sin degradar la memoria ni recurrir a costosos cruces relacionales.

### A. `openalex_top_entities`
Identifica las instituciones e investigadores líderes en un tema o subcampo científico mediante agregación columnar directa sobre `rag.works_academic_all`.

* **Búsqueda Multicampo:** Evalúa coincidencias en `title`, `subfield`, `topic`, `keywords` y `abstract`.
* **Métricas Avanzadas de Impacto:**
  - `total_works`: Volumen total de producción científica.
  - `total_citations`: Citas acumuladas.
  - `avg_fwci`: Field-Weighted Citation Impact promedio (normalizado mundialmente por año y disciplina).
  - `pct_top_10`: Porcentaje de artículos en el percentil superior del 10% más citado.
  - `pct_top_1`: Porcentaje de artículos en la élite del 1% superior mundial.
* **Metadatos Enriquecidos:**
  - Para autores: Devuelve `openalex_id` canónico y las **últimas 2 instituciones de afiliación conocidas**.
  - Para instituciones: Devuelve `openalex_id` canónico y código oficial `ror` (`https://ror.org/...`).

### B. `openalex_semantic_search`
Permite realizar búsqueda conceptual en lenguaje natural sin requerir coincidencia exacta de palabras clave, empleando un modelo local de embeddings de 768 dimensiones (Nomic / LM Studio) y cálculo de similitud coseno en ClickHouse.

* **Soporte Unificado de Objetivos (`target`):**
  1. `target: "works"` $\rightarrow$ Devuelve publicaciones individuales ordenadas por similitud semántica con DOI, FWCI, año y vía OA.
  2. `target: "institutions"` $\rightarrow$ Agrupa los trabajos más afines semánticamente por institución, calculando volumen, citas, FWCI, Top 10%, Top 1% y código ROR.
  3. `target: "authors"` $\rightarrow$ Agrupa por autor, devolviendo el ranking de investigadoras/es más activos en el concepto, con sus identificadores ORCID/OpenAlex y últimas afiliaciones.

### C. Herramientas Analíticas y de Consulta
* `openalex_search_authors`: Localización y desambiguación de perfiles en `rag.authors_seed_mexico` y `rag.academics_all` (Padrón SNII).
* `openalex_get_institution`: Mapeo y resolución de sedes institucionales y códigos ROR en `rag.institutions_seed_mexico`.
* `openalex_search_works`: Búsqueda detallada de publicaciones individuales con metadatos completos y filtros por año, ROR y estatus OA.
* `openalex_aggregate_mexico`: Distribución de las 6 vías de Acceso Abierto (Diamante, Dorada, Híbrida, Bronce, Verde, Cerrada), gasto comercial estimado en APC (USD) y series temporales anuales.
* `openalex_run_select_query`: Ejecución controlada de consultas SQL de sólo lectura con sanitización obligatoria de **CERO JOINs**.

### D. Herramientas Nativas de Visualización y Artefactos (12 Herramientas)
El microservicio incorpora un motor integrado de generación de artefactos interactivos HTML (Plotly.js / PyVis) y tarjetas estáticas PNG a 200 DPI:
1. `openalex_plot_timeseries`: Evolución cronológica dual (barras de producción + línea de FWCI relativo a la media mundial 1.00 + citas) con KPIs y tabla histórica.
2. `openalex_plot_oa_donut`: Gráfica Donut interactiva con las 6 vías de Acceso Abierto (paleta oficial) y cuantificación del gasto en APC (USD).
3. `openalex_plot_top_ranking`: Ranking de barras horizontales coloreado en escala Viridis por FWCI promedio + tabla interactiva con insignias.
4. `openalex_plot_sunburst`: Taxonomía multinivel concéntrica (Dominio $\rightarrow$ Campo $\rightarrow$ Subcampo $\rightarrow$ Tópico) con zoom interactivo.
5. `openalex_plot_sdg_grid`: Cuadrícula oficial de los 17 ODS de la ONU con colores oficiales y tabla de aportaciones científicas.
6. `openalex_plot_dossier_works`: Dossier interactivo con catálogo de publicaciones, insignias de coautoría nacional/internacional, DOI, revista y tópicos.
7. `openalex_plot_collaboration_network`: Grafo interactivo de red de coautoría científica o interinstitucional (PyVis).
8. `openalex_render_visualization_from_json`: Renderizador universal auto-detect que recibe la salida de cualquier consulta previa y despacha el artefacto idóneo.
9. `openalex_plot_quadrant_matrix`: Matriz de dispersión 2D de cuadrantes cienciométricos (Volumen vs. Impacto / Matriz BCG).
10. `openalex_plot_geopolitical_sankey`: Diagrama de flujo Sankey de coautoría internacional que conecta a México con bloques regionales y países aliados.
11. `openalex_plot_multidimensional_radar`: Radar / Araña cienciométrico comparativo de instituciones en 6 dimensiones normalizadas.
12. `openalex_plot_topic_dynamics`: Gráfico de áreas apiladas / Streamgraph de evolución temporal de las líneas de investigación prioritarias.

---

## 3. Regla Metodológica: Cero JOINs en ClickHouse

> [!IMPORTANT]
> ClickHouse almacena las obras en una estructura desnormalizada enriquecida (`rag.works_academic_all`) con arrays nativos (`authorships_names`, `authorships_institutions_names`, `keywords`, etc.). 
> **Queda estrictamente prohibido formular sentencias `JOIN` relacionales**, ya que colapsan la memoria del nodo. Las correlaciones complejas se resuelven mediante:
> 1. Funciones nativas de arrays vectoriales en ClickHouse (`has`, `arrayExists`, `splitByChar`, `arrayMap`).
> 2. Resoluciones de metadatos en dos pasos en memoria de Python (`_resolve_authors_metadata` y `_resolve_institutions_metadata`).
