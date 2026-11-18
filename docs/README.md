# Documentación del Ecosistema Agentic Data Stack

Bienvenido a la documentación técnica del **Agentic Data Stack**, el entorno analítico para Science of Science (SoS), cienciometría de precisión y evaluación del impacto de la ciencia en México, impulsado por LibreChat, ClickHouse y la suite de microservicios MCP.

---

## Índice de Documentos

1. [**01. Arquitectura General del Stack**](01-arquitectura-general.md)
   - Topología de capas: Interfaz LibreChat, observabilidad Langfuse, suite SOS MCP y almacenamiento en ClickHouse.
   - Conectividad de red Docker mediante `host.docker.internal`.
   - Tabla de procesos, contenedores y mapeo de puertos (3080, 8000, 8010-8016, 1234).

2. [**02. Servidores MCP y Herramientas del Ecosistema SoS**](02-servidores-mcp-y-herramientas.md)
   - Catálogo de los 8 servidores MCP y sus 63 herramientas estructuradas.
   - Mejoras avanzadas en `sos_openalex`: `openalex_top_entities` (búsqueda multicampo, FWCI, Top 10%, Top 1%) y `openalex_semantic_search` (targets unificados `works`, `institutions` y `authors` con embeddings Nomic 768d).
   - Regla estricta de Cero JOINs en ClickHouse y optimización columnar.

3. [**03. Protocolo de Desambiguación Human-in-the-Loop**](03-protocolo-desambiguacion-homonimos.md)
   - Diagnóstico del problema de homónimos hispanos y dependencias compartidas.
   - Solución en 3 capas de defensa:
     * Capa 1: Retorno estructurado con `disambiguation_required: true` e `instruction_for_agent`.
     * Capa 2: Regla de detención en los docstrings de las herramientas MCP.
     * Capa 3: Directiva sintética en los system prompts de los presets en `librechat.yaml`.
   - Flujo de interacción verificado con casos reales (ej. *"Natalia Carrillo"*).

4. [**04. Artefactos y Visualización de Gráficas en LibreChat**](04-artefactos-y-visualizacion.md)
   - Soporte nativo de Generative UI / Artifacts en LibreChat.
   - Habilitación de `artifactUndocking: true` (ventanas flotantes independientes) y `artifacts: true` en presets.
   - Gráficas interactivas con Plotly.js, diagramas Mermaid nativos y reportes HTML del stack (`sos_knomap` y `openalex-mexico-visualizer`).

5. [**05. Modelos, Presets y Metodología de Planeación Previa**](05-modelos-presets-y-planeacion.md)
   - Inventario de modelos: `gpt-oss-120b` (C3 UNAM) y modelos locales en GPU RTX 4090 (`gpt-oss-20b`, `qwen3.8-27b`).
   - Configuración de los 8 presets de usuario (`openalex-20b`, `openalex-120b`, `experto-sos-completo`, etc.).
   - Metodología *Plan-then-Execute* (Fase 1: Plan sin llamadas a herramientas $\rightarrow$ Fase 2: Confirmación y ejecución).

6. [**06. Plantillas Maestras para Estudios Cienciométricos y Publicaciones Académicas**](06-plantillas-estudios-investigacion.md)
   - Catálogo dual: plantillas para Agente Único en `templates/` (LibreChat) y **Agent Skills maestras** en `.agents/skills/template-*` (`template-articulo-cientifico-imryd` con modo `/teamwork` acotado, `template-estudio-cienciometrico-exhaustivo` en 4 Olas, Informe Técnico Institucional, Radar de Frentes y Policy Brief).
   - Protocolo *Plan-then-Execute* + trazabilidad *Full Evidence-First* (`exploration_scorecard.csv`, `diagnostic_scorecard.csv`, `*_cluster_eval.csv`, `*_partition_eval.csv`).
   - Ejemplos prácticos de prompts para invocar estudios completos en LibreChat y entornos agénticos.

---

## Comandos Rápidos de Operación y Mantenimiento

### Estado de Microservicios MCP:
```bash
/home/ambientesPy/revistaslatam/bin/python /mnt/expansion/desplegados/sos-mcp-services/orchestrator.py status
```

### Reiniciar un Microservicio Específico (ej. `openalex`):
```bash
/home/ambientesPy/revistaslatam/bin/python /mnt/expansion/desplegados/sos-mcp-services/orchestrator.py restart openalex
```

### Reiniciar el Contenedor de LibreChat (tras cambios en `librechat.yaml`):
```bash
docker restart agentic-data-stack-librechat-1
```

### Inspeccionar Logs de LibreChat:
```bash
docker logs --tail 50 -f agentic-data-stack-librechat-1
```
