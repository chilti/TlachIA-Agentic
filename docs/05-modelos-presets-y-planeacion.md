# Modelos, Presets y Metodología de Planeación Previa

Este documento detalla los modelos de lenguaje integrados en el stack, la configuración de los presets de usuario en LibreChat y la metodología para implementar flujos de trabajo de **Planeación Previa y Ejecución (*Plan-then-Execute*)**.

---

## 1. Modelos Disponibles y Asignación de Roles

| Modelo | Entorno | Hardware / Alojamiento | Rol Metodológico |
| :--- | :--- | :--- | :--- |
| **`gpt-oss-120b`** | Endpoint Remoto (`C3 UNAM`) | Clúster de GPU C3 UNAM | **Razonamiento Superior y Meta-Planeación:** Diseño de pipelines analíticos complejos, formulación de hipótesis cienciométricas y síntesis multidimensional. |
| **`openai/gpt-oss-20b`** | LM Studio Local | Host Linux (GPU NVIDIA RTX 4090 24GB) | **Análisis y Ejecución Rápida:** Extracción de datos, llamadas directas a herramientas MCP y consultas interactivas de alta velocidad. |
| **`qwen3.8-27b`** | LM Studio Local | Host Linux (GPU NVIDIA RTX 4090) | **Consultas Analíticas y Código:** Excelente para formulación SQL segura y manipulación de datos tabulares. |
| **`hermes-3-llama-3.1-8b`** | LM Studio Local | Host Linux (GPU NVIDIA RTX 4090) | **Operaciones Ágiles:** Tareas puntuales de formateo y consultas ligeras. |
| **`bonsai-8b`** | LM Studio Local | Host Linux (GPU NVIDIA RTX 4090) | **Modelo Base Alternativo:** Pruebas y validaciones de latencia. |
| **`nomic-embed-text` (768d)** | LM Studio Local | Host Linux (GPU NVIDIA RTX 4090) | **Motor Vectorial:** Generación de embeddings semánticos para `openalex_semantic_search`. |

---

## 2. Presets Configurados en `librechat.yaml` (100% con Artefactos Activos)

Todos los presets de usuario en LibreChat tienen habilitada la capacidad de **Artefactos (`artifacts: true`)**, lo que garantiza que cualquiera de los modelos pueda renderizar interfaces visuales, gráficas interactivas con Plotly.js/Chart.js o diagramas Mermaid en el panel lateral.

1. **`OpenAlex (20B)` (`openalex-20b`):**
   - **Propósito:** Recuperación de literatura científica, búsqueda semántica y métricas de impacto con OpenAlex México (20B).
   - **Default:** Preset por defecto del sistema al abrir una nueva conversación (`default: true`).
   - **Modelo Base:** `openai/gpt-oss-20b` (LM Studio Local).
   - **Servidores MCP:** `sos_openalex`, `ClickHouse-OpenAlex`.
   - **Skills:** `openalex-mexico-works-search`, `openalex-mexico-semantic-search`, `openalex-mexico-visualizer`.
   - **Artefactos:** **Activos** (`artifacts: true`).

2. **`OpenAlex (120B)` (`openalex-120b`):**
   - **Propósito:** Recuperación de literatura científica, búsqueda semántica y métricas de impacto con razonamiento avanzado de 120B.
   - **Modelo Base:** `gpt-oss-120b` (C3 UNAM).
   - **Servidores MCP:** `sos_openalex`, `ClickHouse-OpenAlex`.
   - **Skills:** `openalex-mexico-works-search`, `openalex-mexico-semantic-search`, `openalex-mexico-visualizer`.
   - **Artefactos:** **Activos** (`artifacts: true`).

3. **`Autores e Instituciones` (`autores-instituciones`):**
   - **Propósito:** Resolución de identidad de investigadoras/es, verificación en el Padrón SNII (2026 e histórico), códigos ROR y agregaciones de dependencias universitarias.
   - **Servidores MCP:** `sos_sinapsisai`, `sos_openalex`, `ClickHouse-OpenAlex`.
   - **Modelo Base:** `openai/gpt-oss-20b` (LM Studio Local).
   - **Artefactos:** **Activos** (`artifacts: true`).

4. **`Experto SoS Completo` (`experto-sos-completo`):**
   - **Propósito:** Entorno analítico integral con acceso completo a las 63 herramientas de los 8 servidores MCP y todas las skills metodológicas.
   - **Servidores MCP:** Los 8 servidores MCP activos.
   - **Modelo Base:** `openai/gpt-oss-20b` (LM Studio Local).
   - **Artefactos:** **Activos** (`artifacts: true`).

5. **`Qwen 3.8 27B` (`qwen-27b`):**
   - **Propósito:** Consultas analíticas y generación de código/SQL con el modelo Qwen 3.8 de 27B parámetros.
   - **Modelo Base:** `qwen3.8-27b` (LM Studio Local).
   - **Artefactos:** **Activos** (`artifacts: true`).

6. **`Hermes 3 8B` (`hermes-8b`):**
   - **Propósito:** Inferencia ultrarrápida con Hermes 3 (Llama 3.1 8B).
   - **Modelo Base:** `hermes-3-llama-3.1-8b` (LM Studio Local).
   - **Artefactos:** **Activos** (`artifacts: true`).

7. **`Bonsai 8B` (`bonsai-8b`):**
   - **Propósito:** Consultas ligeras con el modelo Bonsai 8B.
   - **Modelo Base:** `bonsai-8b` (LM Studio Local).
   - **Artefactos:** **Activos** (`artifacts: true`).

8. **`C3 UNAM (120B)` (`c3-gpt-oss-120b`):**
   - **Propósito:** Máxima capacidad cognitiva y rigor cienciométrico sobre el ecosistema completo de 8 servidores MCP.
   - **Modelo Base:** `gpt-oss-120b` en clúster C3 UNAM.
   - **Artefactos:** **Activos** (`artifacts: true`).

---

## 3. Metodología de Planeación Previa (*Plan-then-Execute*)

Al igual que en asistentes avanzados de programación (como Antigravity), el usuario puede requerir que el modelo **no ejecute llamadas a herramientas de inmediato**, sino que primero elabore un plan metodológico, lo exponga al usuario y espere su visto bueno.

```mermaid
stateDiagram-v2
    [*] --> SolicitudUsuario: Usuario formula consulta compleja
    SolicitudUsuario --> FasePlanificacion: LLM activa Modo Planificación
    FasePlanificacion --> PresentacionPlan: Desglose de Fases, Herramientas y Filtros
    PresentacionPlan --> EsperaConfirmacion: LLM pregunta "¿Deseas proceder con este plan?"
    EsperaConfirmacion --> AjustePlan: Usuario solicita cambios en variables/métricas
    AjustePlan --> FasePlanificacion
    EsperaConfirmacion --> EjecucionHerramientas: Usuario responde "Procede" / "Adelante"
    EjecucionHerramientas --> GeneracionArtefactos: Llamadas MCP + Renderizado de Gráficas
    GeneracionArtefactos --> [*]
```

### Protocolo de 2 Fases

1. **Fase 1: Planteamiento y Planificación (Sin llamadas a herramientas):**
   - El modelo desglosa:
     * **Objetivo de la investigación:** Qué pregunta o hipótesis se busca responder.
     * **Fuentes y Herramientas MCP seleccionadas:** Qué servicios se invocarán (`sos_openalex`, `sos_sinapsisai`, `sos_topics`, etc.) y por qué.
     * **Filtros y parámetros metodológicos:** Ventana temporal de años, instituciones normalizadas (códigos ROR), nivel SNII y tipos de acceso abierto.
     * **Visualizaciones y Artefactos previstos:** Qué tablas y gráficas se generarán al final.
   - **Freno de Turno:** El modelo concluye su mensaje preguntando: *`"¿Deseas que proceda con este plan o prefieres ajustar algún parámetro?"`* y no emite ninguna llamada a herramienta.

2. **Fase 2: Ejecución y Síntesis:**
   - Una vez que el usuario confirma con un mensaje breve (ej. *"Procede"*, *"Adelante"*, *"Sí"*), el modelo ejecuta las herramientas secuencialmente, sintetiza los datos en tablas ejecutivas y despliega los artefactos gráficos interactivos en el panel lateral.

### Cómo usarlo en LibreChat

* **Bajo demanda:** En cualquier conversación, basta con anteponer la instrucción:
  > *"Antes de llamar a cualquier herramienta, elabora y preséntame tu plan de acción metodológico paso a paso, y espera a que te dé el visto bueno antes de ejecutarlo."*
* **Comportamiento según el modelo:**
  - El modelo **120B** posee una capacidad sobresaliente de autorregulación: respeta la pausa de turno, estructura el plan en fases rigurosas y genera diagramas Mermaid del flujo analítico en el panel de artefactos.
  - El modelo **20B** es excelente para ejecutar el plan una vez validado, garantizando respuestas rápidas con latencia reducida.
