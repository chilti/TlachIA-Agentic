# Protocolo Metodológico de Orquestación para Agente Único (Single-Agent Architecture)

Este documento establece el marco operativo para que un **único agente inteligente** en el stack de LibreChat / `agentic-data-stack` (utilizando modelos locales en LM Studio como `openai/gpt-oss-20b` o remotos como `gpt-oss-120b` en C3 UNAM) pueda ejecutar **estudios cienciométricos exhaustivos de grado publicable** (como los reportes institucionales del Instituto de Neurobiología o artículos de investigación Q1 como el de Polaritones), emulando la profundidad y rigor de sistemas multi-agente complejos (como Co-Scientist).

---

## 1. La Asimetría Estructural: Multi-Agente vs. Agente Único

En sistemas multi-agente como Co-Scientist, existen roles especializados independientes:
- **Supervisor:** Planificación y control de presupuesto.
- **Generation & Reflection:** Generación dialéctica y arbitraje por pares simulado.
- **Tournament & Ranking:** Torneos Elo de contrastación empírica.
- **Section Crafter & Meta-Review:** Redacción modular por secciones especializadas.

En **`agentic-data-stack`**, un **solo agente** asume la totalidad del ciclo epistémico. Sin una directiva explícita, los modelos de lenguaje tienden a resumir, truncar secciones o emitir llamadas superficiales a herramientas. 

Para evitar esto, el agente debe operar bajo un **Protocolo de 5 Fases Estrictas**:

```mermaid
graph TD
    A[Fase 1: Meta-Planeación y Delimitación] --> B[Fase 2: Cosecha Sistemática de Datos MCP]
    B --> C[Fase 3: Modelado Cuantitativo y Normalización]
    C --> D[Fase 4: Redacción Exhaustiva por Secciones]
    D --> E[Fase 5: Generación de Artefactos y Visualizaciones]
    E --> F[Fase 6: Auditoría Editorial y Lenguaje Moderado]
```

---

## 2. Las 5 Fases de Ejecución del Agente Único

### Fase 1: Meta-Planeación y Delimitación (*Plan-then-Execute*)
Antes de ejecutar llamadas masivas a herramientas:
1. **Identificar la Entidad o Frente Temático:** Resolver identificadores unívocos:
   - Instituciones: Código ROR (ej. UNAM: `01tmp8f25`), adscripciones y sedes estatales.
   - Autores / Claustro: Nombres canónicos, variantes hispanas compuestas y padrón SNII.
   - Temas: Subcampos temáticos, palabras clave y códigos de Topics / Research Fronts.
2. **Definir la Ventana Temporal:** Ventana histórica (10-15 años) vs. Ventana reciente (últimos 5 años).
3. **Seleccionar las Herramientas MCP Específicas:** Delimitar qué servidores invocar (`sos_openalex`, `sos_sinapsisai`, `sos_plmetrix`, etc.).
4. **Pausa de Control:** Si el usuario solicita validación previa, presentar el plan en 4 puntos y esperar visto bueno antes de emitir consultas.

### Fase 2: Cosecha Sistemática de Datos (MCP Tool Harvesting)
El agente debe cosechar los datos de forma ordenada y sin saturar la ventana de contexto:
1. **Censo y Claustro Académico:** Invocar `sos_sinapsisai` (`resolve_snii_identity`, `query_snii_census_overview`) para fijar el número de investigadores por nivel.
2. **Producción e Impacto Normalizado:** Invocar `sos_openalex` (`openalex_search_works`, `openalex_aggregate_mexico`) para extraer volumen, citas, FWCI y decil Top 10%.
3. **Filtro de Hiperautoría:** Aislar la producción autónoma ($\le 20$ autores) de mega-colaboraciones ($> 20$ autores).
4. **Vías de Acceso Abierto y Costos:** Extraer la distribución porcentual de las 6 vías OA y calcular el gasto comercial en APC (USD).
5. **Frentes de Investigación y Redes:** Invocar `sos_topics` / `sos_knomap` para acoplamiento bibliográfico y frentes emergentes.

### Fase 3: Modelado Cuantitativo y Normalización
El agente debe calcular parámetros matemáticos explícitos:
- **Cinéticas de Crecimiento:** Tasa exponencial $\alpha$ y tiempo de duplicación $t_d = \frac{\ln(2)}{\alpha}$.
- **Distribución de Productividad:** Parámetro $\alpha$ de la ley de Lotka con conteo fraccionado y completo.
- **Concentración:** Coeficiente de Gini o índice de Herfindahl-Hirschman de la producción.
- **Soberanía y Liderazgo:** Porcentaje de primer autor (% First Author) y autor de correspondencia (% Corresponding Author).

### Fase 4: Redacción Exhaustiva por Secciones (Modular Drafting)
El agente redacta el documento siguiendo con fidelidad absoluta la plantilla seleccionada:
- **Sin omisiones:** Cada acápite, subtítulo y tabla obligatoria debe desarrollarse con rigor.
- **Densidad de datos:** Citar valores numéricos exactos, años, nombres de dependencias y fuentes auditables.
- **Tablas en Markdown en el chat:** Todas las tablas de datos (Semáforo, Tripartito, Vías OA, Recomendaciones) se presentan formateadas en Markdown en el cuerpo del mensaje.

### Fase 5: Generación de Artefactos y Visualizaciones
- **Diagramas Conceptuales Mermaid:** Insertar diagramas de arquitectura institucional o grafos causales (````mermaid ... ````) directamente en el cuerpo del reporte.
- **Gráficas Interactivas Plotly.js:** Invocar las herramientas nativas de visualización (`openalex_plot_timeseries`, `openalex_plot_oa_donut`, `openalex_plot_top_ranking`) o generar artefactos interactivos HTML en el panel lateral de LibreChat.

---

## 3. Reglas Editoriales Estrictas (Zero-Scaffolding & Lenguaje Moderado)

1. **PROHIBICIÓN TOTAL DE ADJETIVOS SUPERLATIVOS O HIPERBÓLICOS:**
   * Queda terminantemente prohibido el uso de términos promocionales o mercadotécnicos: *"sin precedentes"*, *"revolucionario"*, *"espectacular"*, *"abrumador"*, *"extraordinario"*, *"inédito"*, *"monumental"*, *"pionero"*, *"asombroso"*, *"drástico"*.
   * Todo fenómeno debe describirse con métricas y cautela científica: *"se observa un incremento relativo del X%"*, *"el quiebre estructural se localiza en el punto temporal $\tau = \dots$"*, *"la tasa de duplicación estimada es de $t_d$ años"*.
2. **CERO FUGAS DE ANDAMIAJE (ZERO-SCAFFOLDING LEAKAGE):**
   * El documento final debe leerse como un manuscrito formal redactado por cienciómetras y analistas de política científica para rectores o comités editoriales internacionales.
   * NUNCA mencionar instrucciones de prompts, nombres de herramientas MCP, tokens, endpoints ni mecánicas de software.
3. **TRAZABILIDAD Y RIGOR:**
   * Todas las afirmaciones deben respaldarse en los datos extraídos de ClickHouse, OpenAlex, SNII o los cálculos matemáticos ejecutados.
