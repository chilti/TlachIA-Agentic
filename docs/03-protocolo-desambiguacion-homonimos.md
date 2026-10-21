# Protocolo de Desambiguación Human-in-the-Loop y Flexibilidad Decisional

Este documento describe el mecanismo diseñado e implementado para resolver el problema recurrente de homonimias en nombres hispanos y dependencias universitarias homónimas durante la interacción conversacional con agentes y modelos de lenguaje, manteniendo al mismo tiempo la **flexibilidad decisional** del modelo para evitar frenos innecesarios cuando la entidad es única o evidente.

---

## 1. Planteamiento del Problema

En sistemas de información cienciométrica existen dos escenarios contrapuestos que los modelos de lenguaje deben distinguir con precisión:

### Escenario A: Homonimia Genuina (Ambigüedad Real)
* Consulta: *"Analiza la producción científica de Natalia Carrillo"*
* Realidad en la base de datos: Existen 5 investigadoras con el mismo nombre (ej. una filósofa en el Instituto de Investigaciones Filosóficas de la UNAM y una médica investigadora en la Universidad de Oviedo/Madrid).
* **Riesgo:** Si el modelo adivina o promedia las 5 investigadoras, mezcla publicaciones de disciplinas incompatibles y arruina el análisis cienciométrico. **Aquí el modelo DEBE detenerse y preguntar.**

### Escenario B: Duplicados de Semilla o Coincidencia Canónica Evidente (Sin Ambigüedad)
* Consulta: *"Analiza la producción de la Universidad Veracruzana"*
* Realidad en la base de datos: La tabla `rag.institutions_seed_mexico` contenía 4 filas idénticas para la Universidad Veracruzana con el mismo ROR (`https://ror.org/03efxn362`) y mismo OpenAlex ID (`I147280213`).
* **Riesgo previo:** El sistema retornaba `len(institutions) == 4`, activando una orden rígida de detención. El modelo detenía la conversación para preguntarle al usuario a cuál de los 4 registros idénticos se refería. **Aquí el modelo NO debe frenar.**

---

## 2. Solución en 3 Capas con Flexibilidad Decisional

Para resolver ambos escenarios de manera óptima, se implementó una estrategia en tres niveles:

```mermaid
flowchart TD
    Q[Consulta del Usuario] --> Tool[openalex_get_institution / openalex_search_authors]
    Tool --> Dedup[Deduplicación por ROR, ID y Nombre Normalizado]
    Dedup --> EvalDistinct{¿Entidades distintas > 1?}
    
    EvalDistinct -- NO (1 sola entidad, ej. Univ. Veracruzana) --> Direct[disambiguation_required = False\nEl LLM procede directamente al análisis]
    
    EvalDistinct -- SÍ (Múltiples entidades) --> ContextCheck{¿La consulta identifica claramente al candidato?}
    ContextCheck -- SÍ (Contexto evidente o coincidencia canónica) --> Direct
    ContextCheck -- NO (Ambigüedad genuina, ej. Natalia Carrillo) --> Ask[disambiguation_required = True\nEl LLM presenta tabla comparativa y pregunta al usuario]
```

---

### Capa 1: Deduplicación y Retorno con Instrucción Flexible (`In-Context Steering`)

En [mexico_tools.py](file:///mnt/expansion/desplegados/sos-mcp-services/services/openalex/tools/mexico_tools.py):

1. **Deduplicación por Llave Canónica:**
   Tanto en `openalex_get_institution` como en `openalex_search_authors`, las filas redundantes con idéntico `openalex_id`, `ror` y nombre normalizado se fusionan automáticamente en memoria:
   ```python
   seen_keys = set()
   for r in res.result_rows:
       dedup_key = (inst_id, ror_canonical, _normalize_entity_key(r[1]))
       if dedup_key in seen_keys:
           continue
       seen_keys.add(dedup_key)
   ```
   *Caso Universidad Veracruzana:* Las 4 filas de ClickHouse se reducen a **1 única entidad canónica**. Como `distinct_entities == 1`, `disambiguation_required` se establece en `False` y no se emite ninguna orden de detención.

2. **Instrucción de Evaluación Flexible para el Agente:**
   Si existen múltiples entidades verdaderamente distintas (`distinct_entities > 1`), la instrucción ya no es una orden ciega de parada, sino una directiva de evaluación inteligente:
   ```python
   response["instruction_for_agent"] = (
       f"Se encontraron {distinct_entities} instituciones o sedes coincidentes. "
       "EVALUACIÓN: Si la consulta del usuario identifica con claridad a una de ellas "
       "(o si una es la institución matriz evidente y las demás son sedes o duplicados), "
       "puedes decidir proceder directamente con el análisis usando su ROR u OpenAlex ID sin detenerte. "
       "Solo si existe una ambigüedad genuina sobre cuál institución o sede desea analizar el usuario, "
       "presenta la lista de opciones y pregúntale a cuál se refiere antes de continuar."
   )
   ```

---

### Capa 2: Docstrings y Definición de Herramientas MCP

Los contratos de las herramientas orientan al modelo hacia la discriminación de contexto:
* **`openalex_get_institution`:**
  > *"Si el resultado contiene múltiples entidades distintas y la consulta es ambigua, solicita confirmación al usuario antes de proceder. Si es una entidad única o evidente, procede con su ROR/ID."*
* **`openalex_search_authors`:**
  > *"Si existen múltiples candidatos verdaderamente distintos y no es claro a cuál se refiere la consulta, solicita confirmación al usuario antes de buscar sus obras. Si el perfil es evidente, procede con su ID."*

---

### Capa 3: Directiva en System Prompts (`librechat.yaml`)

En todos los presets analíticos de LibreChat, el bloque de desambiguación guía al modelo con reglas claras de decisión:

```markdown
PROTOCOLO DE DESAMBIGUACIÓN (HUMAN-IN-THE-LOOP):
- Ante búsquedas de autor, investigador o institución:
  1. EVALÚA si los resultados corresponden a la misma entidad unificada (mismo ROR/ID o coincidencia canónica evidente como "Universidad Veracruzana"): en este caso, PROCEDE directamente con el análisis sin frenar innecesariamente.
  2. Si la consulta del usuario identifica con claridad a uno de los candidatos (por área, institución o contexto), puedes decidir proceder directamente con el análisis.
  3. Solo si existen 2 o más entidades verdaderamente distintas (homónimos en disciplinas diferentes, o instituciones/sedes independientes) y la consulta del usuario es ambigua sobre a cuál se refiere:
     a. DETÉN las llamadas a herramientas adicionales.
     b. Presenta al usuario una tabla comparativa con los candidatos (Nombre, Institución/Sede, ROR/ORCID y Trabajos).
     c. Pregunta al usuario a cuál de ellos se refiere antes de continuar.
```

---

## 3. Resultados Prácticos Verificados

| Caso de Prueba | Búsqueda | Entidades Distintas | Comportamiento del Sistema |
| :--- | :--- | :---: | :--- |
| **Universidad Veracruzana** | `"universidad veracruzana"` | **1** | Deduplicado a 1 registro único. `disambiguation_required: false`. El modelo pasa directamente al análisis de producción, FWCI y Acceso Abierto sin frenar. |
| **Natalia Carrillo** | `"natalia carrillo"` | **5** | Homónimos reales (Medicina vs. Filosofía). `disambiguation_required: true`. El modelo frena, presenta tabla comparativa con ORCID/afiliación y pide confirmación al usuario. |
| **Universidad Autónoma** | `"autónoma"` | **Múltiples** | Universidades independientes (UAP, Antonio Narro, etc.). El modelo evalúa y, ante ambigüedad, solicita aclarar la sede o institución deseada. |
