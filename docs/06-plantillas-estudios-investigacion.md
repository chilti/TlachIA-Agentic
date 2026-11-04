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

## 4. Garantía de Calidad y Verificación

1. **Tablas en Markdown en el Chat:** Todas las tablas de datos numéricos se muestran directamente en el mensaje para facilitar su lectura y copiado.
2. **Artefactos Gráficos en el Panel Lateral:** Cuando el agente invoque herramientas de visualización (`openalex_plot_timeseries`, `openalex_plot_oa_donut`, etc.) o genere código Plotly.js / Mermaid, LibreChat desplegará los gráficos interactivos en el panel lateral de artefactos con capacidad de desacoplamiento (*undocking*).
3. **Reproducibilidad Computacional y Agéntica (Material Suplementario):** Cada estudio genera y documenta su paquete de reproducibilidad (`supplementary/` o `scripts/` con scripts Python deterministas, archivo `som_state.json`, semillas fijas `random_state=42` y manifiesto agéntico) junto con las declaraciones formales de disponibilidad de datos y código exigidas por revistas internacionales Q1. Esto permite que cualquier investigador reproduzca el estudio de forma humana (ejecutando los scripts) o agéntica (proporcionando la skill a otro agente con el manifiesto).
