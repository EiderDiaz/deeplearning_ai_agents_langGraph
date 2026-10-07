# `reduce_messages` vs `operator.add`

> **Resumen en una línea:** `operator.add` **siempre agrega** mensajes al final. `reduce_messages` **reemplaza** el mensaje si ya existe uno con el mismo `id`, y si no, lo agrega.

Todos los resultados de este documento salen de código ejecutado en este repo, no de suposiciones.

---

## 1. ¿Qué es un reducer?

En LangGraph, un nodo **no sobrescribe** el estado. Devuelve un *cambio*, y el **reducer** decide cómo combinar ese cambio con lo que ya había.

```python
class AgentState(TypedDict):
    messages: Annotated[list[AnyMessage], <REDUCER>]
    #                                      ^^^^^^^^^
    #                 función (lo_que_había, lo_nuevo) -> resultado
```

```mermaid
flowchart LR
    A["Estado actual<br/>(left)"] --> R{{"REDUCER<br/>f(left, right)"}}
    B["Lo que devuelve el nodo<br/>(right)"] --> R
    R --> C["Estado nuevo"]
```

Cada vez que un nodo hace `return {"messages": [...]}`, LangGraph llama a:

```python
estado["messages"] = REDUCER(estado["messages"], lo_que_devolvió_el_nodo)
```

Lo mismo pasa cuando **tú** llamas a `graph.update_state(...)`. Este punto es clave y lo retomo en la sección 5.

---

## 2. `operator.add`: siempre agrega

`operator.add(a, b)` es exactamente `a + b`. Con listas, las **concatena**.

```python
import operator
operator.add([1, 2], [3])   # → [1, 2, 3]
```

```mermaid
flowchart LR
    subgraph left["left (estado actual)"]
        L1["Human: hola<br/>id=1"]
        L2["AI: busco SF<br/>id=2"]
    end
    subgraph right["right (nuevo)"]
        R1["AI: busco LA<br/>id=2"]
    end
    left --> P(("+"))
    right --> P
    P --> out
    subgraph out["resultado"]
        O1["Human: hola<br/>id=1"]
        O2["AI: busco SF<br/>id=2"]
        O3["AI: busco LA<br/>id=2 ⚠️ duplicado"]
    end
```

**No mira el `id`.** Aunque el mensaje nuevo tenga el mismo `id` que uno existente, lo agrega al final.

---

## 3. `reduce_messages`: reemplaza o agrega

Es el código del notebook 5, explicado línea por línea:

```python
def reduce_messages(left, right):
    # PASO 1: a cada mensaje nuevo sin id le asigna uno aleatorio
    for message in right:
        if not message.id:
            message.id = str(uuid4())

    # PASO 2: parte de una copia de lo que había
    merged = left.copy()

    # PASO 3: por cada mensaje nuevo...
    for message in right:
        for i, existing in enumerate(merged):
            if existing.id == message.id:   # ¿ya existe ese id?
                merged[i] = message         #   sí → lo REEMPLAZA en su posición
                break
        else:                               # (el else del for: no hubo break)
            merged.append(message)          #   no → lo AGREGA al final
    return merged
```

> El `for ... else` de Python confunde a mucha gente. El bloque `else` se ejecuta **solo si el `for` terminó sin `break`**, es decir, si no se encontró ningún mensaje con ese `id`.

```mermaid
flowchart TD
    S["Mensaje nuevo"] --> Q1{"¿Tiene id?"}
    Q1 -- No --> G["Le asigna uuid4()"] --> Q2
    Q1 -- Sí --> Q2{"¿Hay un mensaje en el<br/>estado con ese mismo id?"}
    Q2 -- Sí --> REP["🔁 REEMPLAZA<br/>(misma posición)"]
    Q2 -- No --> APP["➕ AGREGA<br/>al final"]
```

Con el mismo ejemplo de antes:

```mermaid
flowchart LR
    subgraph left["left (estado actual)"]
        L1["Human: hola<br/>id=1"]
        L2["AI: busco SF<br/>id=2"]
    end
    subgraph right["right (nuevo)"]
        R1["AI: busco LA<br/>id=2"]
    end
    left --> P(("reduce"))
    right --> P
    P --> out
    subgraph out["resultado"]
        O1["Human: hola<br/>id=1"]
        O2["AI: busco LA<br/>id=2 ✅ reemplazado"]
    end
```

---

## 4. Lado a lado con salida real

Estado inicial para todos los casos:

```python
a = [HumanMessage("hola", id="1"), AIMessage("busco SF", id="2")]
```

| Caso | Entrada nueva | `operator.add` | `reduce_messages` |
|---|---|---|---|
| **A. id nuevo** | `AIMessage("nuevo", id="3")` | `hola(1), busco SF(2), nuevo(3)` | `hola(1), busco SF(2), nuevo(3)` |
| **B. id repetido** | `AIMessage("busco LA", id="2")` | `hola(1), busco SF(2), busco LA(2)` ⚠️ | `hola(1), busco LA(2)` ✅ |
| **C. sin id** | `HumanMessage("sin id")` | se agrega con `id=None` | se agrega con `id="a81ebdc2-…"` (generado) |

**Conclusión del cuadro:**
- En el uso normal (caso A) **los dos dan el mismo resultado**. Por eso en los notebooks 2–4 bastaba con `operator.add`.
- **Solo se diferencian en el caso B:** cuando llega un mensaje con un `id` que ya existe.

---

## 5. ¿Por qué el notebook 5 *necesita* `reduce_messages`?

Por la sección **"Modify State"**:

```python
current_values = abot.graph.get_state(thread)            # 1. leo el estado
current_values.values['messages'][-1].tool_calls = [...]  # 2. edito el último AIMessage
abot.graph.update_state(thread, current_values.values)    # 3. lo guardo
```

El paso 3 **no sobrescribe** el estado: pasa por el reducer, como si un nodo hubiera devuelto *toda la lista de mensajes*.

Lo reproduje con un grafo mínimo. Estado antes: `[Human "clima?", AI "busco SF"]`. Edito el AI a "busco LA" y llamo a `update_state`:

```mermaid
sequenceDiagram
    participant Tú
    participant Grafo as Grafo (checkpoint)
    participant R as Reducer

    Tú->>Grafo: get_state() → [Human, AI "busco SF"]
    Note over Tú: Edito el AI → "busco LA"<br/>(mismo id)
    Tú->>Grafo: update_state([Human, AI "busco LA"])
    Grafo->>R: reducer(left=[Human, AI SF], right=[Human, AI LA])
    alt operator.add
        R-->>Grafo: [Human, AI SF, Human, AI LA] ❌
    else reduce_messages
        R-->>Grafo: [Human, AI LA] ✅
    end
```

**Salida real:**

```text
add    after update_state: [Human 'clima?', AI 'busco SF', Human 'clima?', AI 'busco LA']
reduce after update_state: [Human 'clima?', AI 'busco LA']
```

Con `operator.add`, **toda la conversación queda duplicada**: el modelo vería la pregunta dos veces y dos respuestas distintas. Con `reduce_messages` queda exactamente lo que querías: el mensaje editado en su lugar.

Lo mismo aplica a **"Go back in time and edit"** (`update_state(to_replay.config, ...)`).

---

## 6. ¿Y "Add message to a state at a given time"?

Ahí se agrega un `ToolMessage` **nuevo** (sin `id`) con `as_node="action"`:

```python
state_update = {"messages": [ToolMessage(tool_call_id=_id, content="54 degree celcius", ...)]}
abot.graph.update_state(to_replay.config, state_update, as_node="action")
```

Con `reduce_messages`, el mensaje no tiene `id`, así que se le genera uno y se **agrega** (caso C). Aquí `operator.add` habría funcionado igual. La diferencia solo aparece al **editar**.

---

## 7. Regla para recordar

```mermaid
flowchart TD
    Q{"¿Vas a EDITAR mensajes<br/>que ya están en el estado?<br/>(update_state, time travel)"}
    Q -- No, solo agrego --> ADD["operator.add<br/>alcanza"]
    Q -- Sí --> RED["reduce_messages<br/>(o add_messages de LangGraph)"]
```

| | `operator.add` | `reduce_messages` |
|---|---|---|
| Qué hace | `left + right` | reemplaza por `id`, si no, agrega |
| Mira el `id` | ❌ | ✅ |
| Asigna `id` a mensajes sin id | ❌ | ✅ (`uuid4`) |
| Permite editar un mensaje | ❌ lo duplica | ✅ |
| Costo | O(n) | O(n × m), irrelevante con pocos mensajes |
| Se usa en | Notebooks 2, 4 | Notebook 5 |

---

## 8. Dato extra: LangGraph ya trae uno hecho

`reduce_messages` es una versión didáctica de un reducer que LangGraph incluye:

```python
from langgraph.graph.message import add_messages

class AgentState(TypedDict):
    messages: Annotated[list[AnyMessage], add_messages]
```

Hace lo mismo (reemplazar por `id` o agregar) y además permite **borrar** mensajes con `RemoveMessage`. El curso escribe el suyo para que veas cómo funciona por dentro.
