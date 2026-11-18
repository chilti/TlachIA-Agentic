# Plantillas Maestras para Estudios Cienciométricos y Publicaciones Académicas (Agente Único)

Este documento detalla el catálogo de **Plantillas Maestras** desarrolladas para el entorno de **`agentic-data-stack`** (ubicadas en `templates/`), inspiradas en los generadores avanzados de Co-Scientist y especializadas para la ejecución mediante un **agente único** en LibreChat conectado a la suite de 8 servidores MCP.

---

## 1. El Desafío del Agente Único y la Solución Metodológica

A diferencia de entornos multi-agente donde múltiples modelos se reparten la generación, el arbitraje, el ranking dialéctico y la redacción, en LibreChat **un solo agente** asume la ejecución del estudio completo.

Para que el modelo (como `gpt-oss-120b` en C3 UNAM o `openai/gpt-oss-20b` en LM Studio) genere documentos con la profundidad, rigor cuantitativo y sofisticación editorial de los estudios institucionales de la UNAM (ej. *Instituto de Neurobiología*) o artículos publicables en revistas Q1 (ej. *Polaritones*), las plantillas proporcionan:
1. **Directivas Operativas MCP:** Instrucciones explícitas de qué herramientas invocar en cada etapa (`sos_openalex`, `sos_sinapsisai`, `sos_topics`, `sos_plmetrix`, `sos_knomap`, etc.).
2. **Estructuras Canónicas Prescritas:** Secciones numeradas obligatorias, tablas en Markdown que deben ser calculadas y figuras conceptuales Mermaid.
3. **Regla de Lenguaje Moderado:** Prohibición estricta de superlativos e hipérboles mercadotécnicas, asegurando un tono sobrio fundamentado exclusivamente en distribuciones empíricas.
4. **Zero-Scaffolding Leakage:** El producto final se lee como un manuscrito formal elaborado por cienciómetras profesionales, sin fugas de prompts o código.

---

## 2. Catálogo de Plantillas Disponibles (`templates/`)

| Archivo de Plantilla | Tipología Documental | Inspiración / Caso de Referencia | Audiencia / Destino | Herramientas MCP Clave |
| :--- | :--- | :--- | :--- | :--- |
| [`00-protocolo-orquestacion-agente-unico.md`](../templates/00-protocolo-orquestacion-agente-unico.md) | **Protocolo Operativo** | Metodología de orquestación en 5 fases (*Plan-then-Execute*) | Todo el stack / Agente único | Las 63 herramientas de los 8 servidores MCP |
| [`01-informe-tecnico-evaluacion-institucional.md`](../templates/01-informe-tecnico-evaluacion-institucional.md) | **Informe Técnico Institucional** | Diagnóstico cienciométrico institucional (estilo *Instituto de Neurobiología - INB UNAM / ICN / INCan*) | Rectorías, Directores de Instituto, Consejos Técnicos | `sos_openalex`, `sos_sinapsisai`, `sos_plmetrix`, `ClickHouse-OpenAlex` |
| [`02-articulo-cientifico-imryd-frentes.md`](../templates/02-articulo-cientifico-imryd-frentes.md) | **Artículo de Investigación Original (IMRyD)** | Estudios de frentes de investigación y cinéticas bibliométricas (estilo *Polaritones / Exciton-Polaritons*) | Revistas Q1/Q2 (*Journal of Informetrics*, *Scientometrics*, *QSS*) | `sos_topics`, `sos_plmetrix`, `sos_knomap`, `ClickHouse-OpenAlex` |
| [`03-reporte-frentes-investigacion-topics.md`](../templates/03-reporte-frentes-investigacion-topics.md) | **Radar de Inteligencia Tecnológica** | Cartografía temático-multimodal, linajes AMI y alineación ODS | Observatorios de prospectiva, agencias de financiamiento | `sos_topics`, `sos_knomap`, `sos_openalex` |
| [`04-policy-brief-gobernanza-cyt.md`](../templates/04-policy-brief-gobernanza-cyt.md) | **Policy Brief Ejecutivo (2–4 pp.)** | Resúmenes de evidencia y trade-offs de política pública | Titulares de ministerios (SECIHTI), comités legislativos | `sos_openalex`, `sos_sinapsisai`, `sos_revistaslatam` |

### 2.1. Catálogo de Agent Skills de Plantilla (`.agents/skills/template-*`, Modo Secuencial o `/teamwork`)

Además de las plantillas para LibreChat en `templates/`, el repositorio incluye en [`.agents/skills/`](../.agents/skills/) las **Agent Skills maestras** portables (*OpenAlex-first* + acelerador opcional ClickHouse) compatibles con ejecución autónoma (`/goal`) o en paralelo mediante enjambre (`/teamwork` / `swarm`) y trazabilidad *Full Evidence-First*:

| Agent Skill | Modo de Ejecución | Alcance y Granularidad | Trazabilidad y Salidas Clave |
| :--- | :--- | :--- | :--- |
| [`template-articulo-cientifico-imryd`](../.agents/skills/template-articulo-cientifico-imryd/SKILL.md) | `/goal` (secuencial) o `/teamwork` **acotado** (hasta 3–4 *workers* en `./lab_exploration/`) | Artículo Q1/Q2 dirigido por hipótesis ($RQ_1 \dots RQ_k$), **2–3 escalas focales** (`min_docs >= 3–5`) y poda a **3–5 bloques** curados | `exploration_scorecard.csv`, `exploration_log.md`, `*_cluster_eval.csv`, `*_partition_eval.csv`, `QE`/`TE`, agenda dual (*Author-Signaled Future Work* vs. *Unexplored Paths*), auditoría 1:1 OpenAlex y `.md`/`.docx`/`.pdf` |
| [`template-informe-tecnico-institucional`](../.agents/skills/template-informe-tecnico-institucional/SKILL.md) | `/goal` | Evaluación cienciométrica institucional y benchmarking con pares especializados | Batería de 42+ indicadores sin truncamiento, auditoría OA/APC, censo SNII, Big SOM comparativo y `.md`/`.docx`/`.pdf` |
| [`template-policy-brief-gobernanza`](../.agents/skills/template-policy-brief-gobernanza/SKILL.md) | `/goal` | Síntesis ejecutiva de 2–4 páginas para rectoría/SECIHTI/legisladores | 3–4 hallazgos más contundentes, trade-offs de OA/APC y ODS, matriz de recomendaciones y `.md`/`.docx`/`.pdf` |
| [`template-radar-frentes-investigacion`](../.agents/skills/template-radar-frentes-investigacion/SKILL.md) | `/boost` + `/goal` | Cartografía de frentes emergentes, linajes aluviales AMI y revisión nuclear | Competencia `coupling`/`cocitation`/`topics`, `alluvial_lineages.html`, cinética de crecimiento y `.md`/`.docx`/`.pdf` |
| [`template-estudio-cienciometrico-exhaustivo`](../.agents/skills/template-estudio-cienciometrico-exhaustivo/SKILL.md) | `/teamwork` **en 4 Olas** (propiedad disjunta en `./evidence_vault/`) o `/goal` | Estudio maestro de espectro completo (~39 skills) en **todas las escalas aplicables** (`country`, `institution`, `source`, `author_core`, `topic`, `front`) | `skills_execution_matrix.csv` (*Capability & Scope Gate*), `diagnostic_scorecard.csv`, bóveda `./evidence_vault/`, Big SOM multiescala (`--norm divmax --max-k 15`) y monografía `.md`/`.docx`/`.pdf` |

> **Regla de Frontera:** Usa `template-articulo-cientifico-imryd` cuando busques un manuscrito Q1 con tesis central única y exploración acotada (incluso acelerada en paralelo con `/teamwork`); escala a `template-estudio-cienciometrico-exhaustivo` únicamente cuando necesites auditar todas las escalas y técnicas del ecosistema sin preselección.

---

## 3. Guía de Uso en LibreChat: Cómo Lanzar un Estudio

Para ejecutar un estudio cienciométrico con el máximo nivel de detalle, sigue estos sencillos pasos en LibreChat:

### Paso 1: Seleccionar el Preset Adecuado
Se recomienda usar uno de los presets con acceso a todos los servidores y alta capacidad de razonamiento:
- **`C3 UNAM (120B)`** (Máxima capacidad cognitiva, ideal para artículos IMRyD y reportes institucionales complejos).
- **`Experto SoS Completo`** (Entorno analítico ágil con todas las herramientas activas).

### Paso 2: Invocar la Plantilla en el Chat
Copia y pega la directiva inicial indicando la entidad objetivo y la plantilla a seguir.

#### Ejemplo A: Para un Informe Técnico Institucional (estilo Neurobiología / INB):
```text
Actúa como Consultor Senior en Cienciometría y Gobernanza Científica.
Quiero que elabores un INFORME TÉCNICO DE EVALUACIÓN INSTITUCIONAL completo para el Instituto de Neurobiología de la UNAM (Campus Juriquilla), cubriendo el periodo 2018–2026.

Sigue rigurosamente la plantilla "01-informe-tecnico-evaluacion-institucional.md":
1. Ejecuta primero las consultas MCP necesarias (padrón SNII en sos_sinapsisai, producción y ROR en sos_openalex, cálculo tripartito e hiperautoría, vías de Acceso Abierto y estimación de gasto en APC en USD).
2. Desarrolla todas las secciones sin omitir ni resumir ninguna:
   - Sección 1: Resumen ejecutivo con la Tabla 1 (Semáforo de Desempeño: Verde/Amarillo/Rojo).
   - Sección 2: Análisis Tripartito obligatorio (Régimen A Total vs Régimen B Autónomo <=20 autores vs Régimen C Mega-consorcios) con el Diagrama Mermaid y la Tabla 2.
   - Sección 3: Batería de indicadores de liderazgo (% First Author, % Corresponding Author) e impacto Top 10%.
   - Sección 4: Auditoría de las 6 vías OA con la Tabla 3 y cálculo de fuga financiera en APC.
   - Sección 5: Claustro y Padrón SNII por niveles y relevo generacional.
   - Sección 6: Matriz Operativa de Recomendaciones a 1, 3 y 5 años (Tabla 4).
3. Mantén un lenguaje sobrio y moderado (sin superlativos) y presenta todas las tablas en Markdown.
```

#### Ejemplo B: Para un Artículo Científico IMRyD (estilo Polaritones / Frentes):
```text
Actúa como Investigador Principal y Especialista en Metaciencia.
Quiero redactar un ARTÍCULO CIENTÍFICO DE INVESTIGACIÓN ORIGINAL con formato canónico IMRyD para someter a una revista Q1 en cienciometría.
Tema: Dinámica temporal, cinéticas de crecimiento exponencial y linajes temáticos en el frente de investigación de [Polaritones / Exciton-Polaritons].

Sigue con exactitud la plantilla "02-articulo-cientifico-imryd-frentes.md":
1. Cosecha los datos con ClickHouse-OpenAlex, sos_topics y sos_plmetrix (ajuste de la ley de Price con td = ln(2)/alpha, ley de productividad de Lotka fraccionada/completa, Coseno de Salton).
2. Desarrolla el manuscrito formal completo:
   - Título formal bilingüe y Resumen estructurado (Objetivo, Metodología, Resultados, Conclusiones/Valor).
   - 1. Introducción y marco teórico de metaciencia.
   - 2. Revisión sistemática con la Tabla Comparativa de Investigaciones Similares y Gap Analysis.
   - 3. Metodología con formulación matemática completa y Diagrama Causal Mermaid.
   - 4. Resultados empíricos con Tabla 1 (Parámetros cinéticos) y Tabla 2 (Métricas diferenciales), identificando el quiebre estructural tau.
   - 5. Discusión profunda sobre paradojas métricas (Goodhart), asimetrías Sur-Norte y fuga en APC.
   - 6. Conclusiones y Referencias en APA.
```

---

## 4. Garantía de Calidad y Verificación (*Full Evidence-First*)

1. **Tablas en Markdown sin Columnas Vacías (`N/D` / `N/A`):** Todas las tablas numéricas reportan exclusivamente indicadores calculados con evidencia real en disco.
2. **Artefactos Gráficos en el Panel Lateral y 300 DPI:** Cuando el agente invoque herramientas de visualización (`openalex_plot_timeseries`, `openalex_plot_oa_donut`, etc.) o genere código Plotly.js / Mermaid, LibreChat desplegará los gráficos interactivos en el panel lateral; en las *Agent Skills*, las figuras se embeben a 300 DPI en `.md`, `.docx` y `.pdf`.
3. **Trazabilidad Completa (*Full Evidence-First*):** Los flujos analíticos conservan las curvas completas de evaluación (`*_cluster_eval.csv/.png` para $K=2 \dots 15$ verificando máximos locales $K>2$ ante particiones triviales de $K=2$, métricas `QE`/`TE` y normalización `--norm divmax`; `*_partition_eval.csv` y resúmenes AMI), sus manifiestos (`*_run_manifest.json`) y las tablas comparativas (`exploration_scorecard.csv` o `diagnostic_scorecard.csv`) documentando tanto señales ganadoras como corridas descartadas.
4. **Síntesis Dual de Agenda Futura y Auditoría 1:1 en OpenAlex:** En artículos de investigación y revisiones profundas, se distingue explícitamente entre el **trabajo futuro señalado por los propios autores** y los **caminos no explorados detectados analíticamente** por redes y SOM, con verificación 1:1 de cada DOI frente a OpenAlex.
5. **Reproducibilidad Computacional y Agéntica (Material Suplementario):** Cada estudio genera y documenta su paquete de reproducibilidad (`supplementary/` o `./evidence_vault/` con `som_state.json`, semillas fijas `random_state=42` y manifiestos) junto con las declaraciones formales de disponibilidad de datos y código exigidas por revistas Q1.
