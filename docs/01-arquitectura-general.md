# Arquitectura General del Stack Científico SoS (Agentic Data Stack)

Este documento describe la arquitectura técnica, los componentes de software, la topología de red y los flujos de comunicación del **Agentic Data Stack**, un entorno analítico integral para Science of Science (SoS) y cienciometría avanzada con modelos de lenguaje locales y de alto rendimiento.

---

## 1. Topología del Sistema

El ecosistema integra cuatro capas desacopladas:
1. **Capa de Interfaz de Usuario y Orquestación de Agentes:** LibreChat (desplegado en contenedor Docker).
2. **Capa de Observabilidad y Trazabilidad:** Langfuse (registro de traces, latencia, costos y llamadas a herramientas).
3. **Capa de Datos y Servidores MCP (Model Context Protocol):**
   - ClickHouse MCP Server (acceso SQL columnar seguro sobre el corpus de 1.65M de publicaciones de México).
   - SOS MCP Gateway (suite de 7 microservicios SSE en host Linux que exponen 60+ herramientas metodológicas).
4. **Capa de Inferencia de Modelos (LLMs & Embeddings):**
   - **LM Studio Local:** Modelos cuantizados en GPU RTX 4090 (`openai/gpt-oss-20b`, `qwen3.8-27b`, `hermes-3-llama-3.1-8b`, `bonsai-8b`) y servidor de embeddings Nomic de 768d.
   - **C3 UNAM Remoto:** Modelo de gran escala `gpt-oss-120b` para razonamiento de alta complejidad cienciométrica.

```mermaid
flowchart TB
    subgraph UI ["Capa de Usuario (Puerto 3080)"]
        LC["LibreChat v1.3.1\n(Docker: agentic-data-stack-librechat-1)"]
        UI_PANEL["Panel Lateral de Artefactos\n(Plotly.js, Mermaid, HTML)"]
        LC --- UI_PANEL
    end

    subgraph INFERENCE ["Capa de Inferencia (LLMs & Embeddings)"]
        LMS["LM Studio Local (Puerto 1234)\n• gpt-oss-20b\n• qwen3.8-27b\n• Nomic Embeddings 768d"]
        C3["C3 UNAM Inferencia (Remoto)\n• gpt-oss-120b"]
    end

    subgraph OBSERVABILITY ["Capa de Observabilidad"]
        LF["Langfuse Server\n(Docker: langfuse-server / web)"]
    end

    subgraph MCP_SERVERS ["Capa de Protocolo de Contexto (MCP)"]
        CH_MCP["ClickHouse MCP Server (Puerto 8000)\nDocker: clickhouse-mcp"]
        subgraph SOS_SUITE ["SOS MCP Services (Host Linux: 8010-8016)"]
            KNO["sos_knomap (8010)\nSOM CUDA & Louvain"]
            SIN["sos_sinapsisai (8011)\nSNII 2026 & DuckDB"]
            PLM["sos_plmetrix (8012)\nLeyes Bibliométricas"]
            REV["sos_revistaslatam (8013)\nCatálogo Latindex & OA"]
            TOP["sos_topics (8014)\nResearch Fronts & AMI"]
            OPX["sos_openalex (8015)\nOpenAlex México & Nomic"]
            OPJ["sos_openproject (8016)\nGestión de Proyectos PM"]
        end
    end

    subgraph DATA ["Capa de Almacenamiento & Cómputo"]
        CH[("ClickHouse Local\n1.65M Obras (rag.works_academic_all)\n2.57M Autores (rag.authors_seed_mexico)\nInstituciones & SNII")]
        DUCK[("DuckDB Analytics Cache\n(analytics_cache.duckdb 5.9GB)")]
    end

    LC -->|API / SSE| CH_MCP
    LC -->|SSE host.docker.internal| SOS_SUITE
    LC -->|OpenAI API| LMS
    LC -->|OpenAI API| C3
    LC -.->|Traces & Prompts| LF

    CH_MCP -->|Consultas Seguras CERO JOIN| CH
    OPX -->|Array Functions & Embeddings| CH
    SIN -->|Consultas Analíticas| DUCK
```

---

## 2. Red y Conectividad Docker

LibreChat se ejecuta en una red puente (*bridge*) de Docker llamada `agentic-data-stack_default`. Para conectarse a los servicios que corren en el host del sistema operativo Linux sin exponer sockets de dominio, se utiliza el alias de red canónico:

```yaml
host.docker.internal
```

Configurado en `docker-compose.yml` / `librechat-compose.yml`:
```yaml
extra_hosts:
  - "host.docker.internal:host-gateway"
```

Esto permite a LibreChat acceder a:
* `http://host.docker.internal:1234/v1` $\rightarrow$ LM Studio (LLMs y embeddings locales).
* `http://host.docker.internal:8010/sse` a `8016/sse` $\rightarrow$ Microservicios SOS MCP.
* `http://clickhouse-mcp:8000/mcp` $\rightarrow$ Servidor ClickHouse MCP en la red interna de contenedores.

---

## 3. Estado de Procesos y Puertos del Ecosistema

| Servicio | Tipo | Contenedor / Host | Puerto | Protocolo |
| :--- | :--- | :--- | :--- | :--- |
| **LibreChat Web** | Frontend / Backend | `agentic-data-stack-librechat-1` | `3080` | HTTP / WebSocket |
| **ClickHouse MCP** | Servidor MCP | `agentic-data-stack-clickhouse-mcp-1` | `8000` | Streamable HTTP |
| **Langfuse Web** | UI Observabilidad | `agentic-data-stack-langfuse-web-1` | `3000` | HTTP |
| **LM Studio** | Servidor LLM | Host Linux nativo | `1234` | OpenAI Compatible HTTP |
| **sos_knomap** | Microservicio MCP | Host Linux (`orchestrator.py`) | `8010` | Server-Sent Events (SSE) |
| **sos_sinapsisai**| Microservicio MCP | Host Linux (`orchestrator.py`) | `8011` | Server-Sent Events (SSE) |
| **sos_plmetrix** | Microservicio MCP | Host Linux (`orchestrator.py`) | `8012` | Server-Sent Events (SSE) |
| **sos_revistaslatam**| Microservicio MCP | Host Linux (`orchestrator.py`) | `8013` | Server-Sent Events (SSE) |
| **sos_topics** | Microservicio MCP | Host Linux (`orchestrator.py`) | `8014` | Server-Sent Events (SSE) |
| **sos_openalex** | Microservicio MCP | Host Linux (`orchestrator.py`) | `8015` | Server-Sent Events (SSE) |
| **sos_openproject**| Microservicio MCP | Host Linux (`orchestrator.py`) | `8016` | Server-Sent Events (SSE) |
| **ClickHouse DB**| Motor Columnar | Host Linux (Servicio local) | `8123` / `9000` | HTTP / Nativo TCP |

---

## 4. Archivos Clave del Stack

* `/mnt/expansion/desplegados/agentic-data-stack/librechat.yaml`: Configuración maestra de LibreChat (endpoints, presets, modelSpecs, servidores MCP, capacidades y directivas del sistema).
* `/mnt/expansion/desplegados/agentic-data-stack/librechat-compose.yml`: Definición Docker Compose de LibreChat y MongoDB.
* `/mnt/expansion/desplegados/agentic-data-stack/.env`: Variables de entorno, llaves de API, tokens de autenticación y rutas.
* `/mnt/expansion/desplegados/sos-mcp-services/orchestrator.py`: Gestor y monitor de ciclo de vida de los 7 microservicios MCP en Python.
