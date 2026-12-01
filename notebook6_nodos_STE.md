# Notebook 6: los nodos del Essay Writer

Este documento explica los nodos de `6_Essay_writer.ipynb`. Aplica las reglas de escritura de **ASD-STE100**, adaptadas al español.

---

## 0. Reglas STE aplicadas

| Regla | Aplicación en este documento |
|---|---|
| Una idea por frase | Cada frase dice una sola cosa. |
| Frases cortas | Máximo 20 palabras en procedimientos. Máximo 25 palabras en descripciones. |
| Voz activa | "El nodo escribe el plan". No "el plan es escrito". |
| Tiempo presente | El documento describe lo que el código hace ahora. |
| Un término = un significado | Los términos están en el glosario (sección 1). No hay sinónimos. |
| Imperativo en procedimientos | "Ejecute la celda 25". |
| Párrafos cortos | Máximo 6 frases por párrafo. |

---

## 1. Glosario de términos controlados

| Término | Significado único |
|---|---|
| **grafo** | El objeto `graph`. Conecta los nodos. |
| **nodo** | Una función de Python que el grafo ejecuta. |
| **estado** | El diccionario `AgentState`. Todos los nodos leen el estado. |
| **campo** | Una clave del estado. Ejemplo: `plan`. |
| **modelo** | El LLM. En este notebook es Nemotron en NVIDIA NIM. |
| **tarea** | El tema del ensayo. Es el campo `task`. |
| **plan** | El esquema del ensayo. Es el campo `plan`. |
| **contenido** | Los textos de Tavily. Es el campo `content`. |
| **borrador** | El ensayo escrito. Es el campo `draft`. |
| **crítica** | La evaluación del borrador. Es el campo `critique`. |
| **consulta** | Una búsqueda para Tavily. |
| **revisión** | Un contador de borradores. Es el campo `revision_number`. |

---

## 2. Vista general del grafo

```
  tarea (task)
       │
       ▼
  ┌──────────┐
  │ planner  │  ── escribe el plan
  └────┬─────┘
       ▼
  ┌───────────────┐
  │ research_plan │  ── busca en Tavily con la tarea
  └────┬──────────┘
       ▼
  ┌──────────┐     revisión > max_revisions
  │ generate │ ─────────────────────────────▶  END
  └────┬─────┘
       │ revisión ≤ max_revisions
       ▼
  ┌──────────┐
  │ reflect  │  ── escribe la crítica
  └────┬─────┘
       ▼
  ┌───────────────────┐
  │ research_critique │  ── busca en Tavily con la crítica
  └────┬──────────────┘
       │
       └──────────▶ generate   (el ciclo empieza otra vez)
```

El grafo tiene 5 nodos. El grafo tiene 1 condición. La condición está después de `generate`.

---

## 3. El estado

```
AgentState
├── task             str        ── entrada del usuario
├── plan             str        ── escrito por planner
├── content          List[str]  ── escrito por research_plan y research_critique
├── draft            str        ── escrito por generate
├── critique         str        ── escrito por reflect
├── revision_number  int        ── escrito por generate
└── max_revisions    int        ── entrada del usuario
```

Cada nodo devuelve un diccionario. El diccionario contiene solo los campos que el nodo cambia. LangGraph reemplaza esos campos en el estado.

---

## 4. Los nodos

### 4.1 `planner` → `plan_node`

```
  task ──▶ [ PLAN_PROMPT + task ] ──▶ modelo ──▶ plan
```

| | |
|---|---|
| **Lee** | `task` |
| **Escribe** | `plan` |
| **Usa el modelo** | Sí, 1 vez |
| **Usa Tavily** | No |

**Función:**
1. El nodo envía `PLAN_PROMPT` como mensaje de sistema.
2. El nodo envía la tarea como mensaje del usuario.
3. El modelo devuelve un esquema del ensayo.
4. El nodo guarda el esquema en `plan`.

---

### 4.2 `research_plan` → `research_plan_node`

```
  task ──▶ modelo (salida estructurada) ──▶ Queries [máximo 3 consultas]
                                                │
                                                ▼
                                     Tavily (2 resultados por consulta)
                                                │
                                                ▼
                                     content  (máximo 6 textos nuevos)
```

| | |
|---|---|
| **Lee** | `task`, `content` |
| **Escribe** | `content` |
| **Usa el modelo** | Sí, 1 vez, con `with_structured_output(Queries)` |
| **Usa Tavily** | Sí, 1 vez por consulta |

**Función:**
1. El nodo envía `RESEARCH_PLAN_PROMPT` y la tarea al modelo.
2. El modelo devuelve un objeto `Queries`. El objeto contiene una lista de consultas.
3. El nodo envía cada consulta a Tavily.
4. Tavily devuelve 2 resultados por consulta.
5. El nodo agrega el texto de cada resultado a `content`.

**Nota:** en la primera ejecución, `content` no existe en el estado. Por eso el código usa `state.get('content') or []`.

---

### 4.3 `generate` → `generation_node`

```
  content ──┐
  task    ──┼──▶ [ WRITER_PROMPT(content) + task + plan ] ──▶ modelo ──▶ draft
  plan    ──┘
                                                           revision_number + 1
```

| | |
|---|---|
| **Lee** | `content`, `task`, `plan`, `revision_number` |
| **Escribe** | `draft`, `revision_number` |
| **Usa el modelo** | Sí, 1 vez |
| **Usa Tavily** | No |

**Función:**
1. El nodo une todos los textos de `content` en un solo texto.
2. El nodo inserta ese texto en `WRITER_PROMPT`.
3. El nodo envía la tarea y el plan como mensaje del usuario.
4. El modelo devuelve el ensayo.
5. El nodo guarda el ensayo en `draft`.
6. El nodo suma 1 a `revision_number`.

> ⚠️ **Observación:** `generate` **no lee** el campo `critique`. El prompt dice "if the user provides critique", pero el código nunca envía la crítica al modelo. La crítica tiene efecto solo de una forma: `research_critique` agrega contenido nuevo.

---

### 4.4 Condición → `should_continue`

```
                  ┌── revision_number > max_revisions ──▶ END
  generate ──▶ ◇ ─┤
                  └── revision_number ≤ max_revisions ──▶ reflect
```

| | |
|---|---|
| **Lee** | `revision_number`, `max_revisions` |
| **Escribe** | Nada |
| **Usa el modelo** | No |

**Función:** la condición compara dos números. Si `revision_number` es mayor que `max_revisions`, el grafo termina. Si no, el grafo ejecuta `reflect`.

---

### 4.5 `reflect` → `reflection_node`

```
  draft ──▶ [ REFLECTION_PROMPT + draft ] ──▶ modelo ──▶ critique
```

| | |
|---|---|
| **Lee** | `draft` |
| **Escribe** | `critique` |
| **Usa el modelo** | Sí, 1 vez |
| **Usa Tavily** | No |

**Función:**
1. El nodo envía `REFLECTION_PROMPT` como mensaje de sistema. El prompt le da al modelo el rol de profesor.
2. El nodo envía el borrador como mensaje del usuario.
3. El modelo devuelve una evaluación con recomendaciones.
4. El nodo guarda la evaluación en `critique`.

---

### 4.6 `research_critique` → `research_critique_node`

```
  critique ──▶ modelo (salida estructurada) ──▶ Queries [máximo 3 consultas]
                                                   │
                                                   ▼
                                        Tavily (2 resultados por consulta)
                                                   │
                                                   ▼
                      content = content anterior + máximo 6 textos nuevos
```

| | |
|---|---|
| **Lee** | `critique`, `content` |
| **Escribe** | `content` |
| **Usa el modelo** | Sí, 1 vez, con `with_structured_output(Queries)` |
| **Usa Tavily** | Sí, 1 vez por consulta |

**Función:** este nodo es igual a `research_plan`, con 2 diferencias:
1. El nodo usa la **crítica**, no la tarea, para crear las consultas.
2. El nodo usa `RESEARCH_CRITIQUE_PROMPT`.

El nodo **agrega** textos a `content`. El nodo no borra los textos anteriores.

---

## 5. Ejecución real de la celda 25

Valores de entrada: `revision_number = 1`, `max_revisions = 2`.

```
 paso  nodo                revision_number   condición
 ────  ──────────────────  ────────────────  ─────────────────
  1    planner                   1
  2    research_plan             1
  3    generate             1 → 2            2 > 2 ? No  → reflect
  4    reflect                   2
  5    research_critique         2
  6    generate             2 → 3            3 > 2 ? Sí  → END
```

El grafo escribe **2 borradores**. El grafo escribe **1 crítica**. Esta secuencia es la salida real de la ejecución con Nemotron (2 min 8 s).

**Para cambiar el número de borradores:**
1. Busque `"max_revisions": 2` en la celda 25.
2. Cambie el valor. Con `max_revisions = 3`, el grafo escribe 3 borradores.

---

## 6. Resumen: quién lee y quién escribe

```
                    task  plan  content  draft  critique  revision
 ─────────────────  ────  ────  ───────  ─────  ────────  ────────
 planner             L     E
 research_plan       L            L E
 generate            L     L      L        E                L E
 reflect                                   L       E
 research_critique                L E               L
 should_continue                                            L

 L = lee    E = escribe
```

| Nodo | Llamadas al modelo | Llamadas a Tavily |
|---|---|---|
| `planner` | 1 | 0 |
| `research_plan` | 1 | máximo 3 |
| `generate` | 1 | 0 |
| `reflect` | 1 | 0 |
| `research_critique` | 1 | máximo 3 |
