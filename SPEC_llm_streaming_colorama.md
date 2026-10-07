# SPEC: Mensajes de streaming coloreados con colorama

**Estado:** implementado (2026-10-07), opción A
**Alcance:** solo `Lesson_4_Student.ipynb`

## Objetivo

Que cada tipo de mensaje se imprima de un color distinto cuando el agente hace streaming:

| Tipo | Color |
|---|---|
| `HumanMessage` | Azul (`Fore.BLUE`) |
| `SystemMessage` | Amarillo (`Fore.YELLOW`) |
| `AIMessage` | Verde (`Fore.GREEN`) |
| `ToolMessage` | Cyan (`Fore.CYAN`) |

El rojo queda libre para errores.

## Hallazgos de la investigación

1. **Hoy el stream solo devuelve `AIMessage` y `ToolMessage`.** `graph.stream(...)` usa por defecto `stream_mode="updates"`, que solo emite lo que *devuelve cada nodo*:
   - el nodo `llm` devuelve `AIMessage`
   - el nodo `action` devuelve `ToolMessage`
   - el `HumanMessage` es la entrada, así que no lo devuelve ningún nodo y nunca aparece
2. **`SystemMessage` nunca está en el estado.** `call_openai` (celda 6) lo agrega a la lista justo antes de llamar al modelo, pero no lo guarda. Por eso ningún modo de stream lo muestra.
3. **Jupyter interpreta colores ANSI de forma nativa.** El notebook 3 ya imprime JSON coloreado con códigos ANSI de pygments. En macOS + Jupyter no hace falta `colorama.init()`: solo se usan las constantes `Fore` y `Style`.
4. **Los mensajes de LangChain tienen `pretty_repr()`.** Devuelve un texto legible con un encabezado tipo `===== Ai Message =====`. Es más fácil de leer que el `repr` crudo que se imprime hoy.
5. **El streaming de tokens (celda 16) solo produce `AIMessageChunk`.** `AIMessageChunk` es subclase de `AIMessage`, así que si se usa el mismo helper sale en verde.
6. `colorama` no está instalado en `.venv`.

## Plan

### Paso 1: instalar la dependencia (1 min)

```bash
uv add colorama
```

### Paso 2: celda nueva con el helper (5 min)

Se agrega justo después de la celda de imports (celda 2):

```python
from colorama import Fore, Style
from langchain_core.messages import AIMessage

COLORS = {
    HumanMessage: Fore.BLUE,
    SystemMessage: Fore.YELLOW,
    AIMessage: Fore.GREEN,
    ToolMessage: Fore.CYAN,
}

def print_message(message):
    color = next((c for t, c in COLORS.items() if isinstance(message, t)), "")
    print(color + message.pretty_repr() + Style.RESET_ALL)
```

- Se usa `isinstance` para que `AIMessageChunk` también salga verde.
- Si llega un tipo que no está en la tabla, se imprime sin color en vez de fallar.

### Paso 3: usar el helper en las celdas de stream (5 min)

En las celdas 10 a 13, reemplazar `print(v['messages'])` / `print(v)` por:

```python
for event in abot.graph.stream({"messages": messages}, thread):
    for v in event.values():
        for m in v['messages']:
            print_message(m)
```

### Paso 4: verificar (unos 10 min, porque NIM tarda ~40 s por llamada)

Ejecutar el notebook y comprobar que las respuestas del modelo salen en verde y los resultados de Tavily en cyan.

**Total estimado:** unos 20 minutos.

## Decisión abierta (necesita tu respuesta antes de implementar)

Con el plan anterior **solo se ven verde y cyan**, por los hallazgos 1 y 2. Para ver los 4 colores hay tres opciones:

| Opción | Cambio | Contra |
|---|---|---|
| **A. Mantener `updates` (recomendada por YAGNI)** | Ninguno extra | Azul y amarillo quedan definidos pero no aparecen en el stream. Se ven si llamas `print_message(...)` a mano |
| B. `stream_mode="values"` | Una línea por celda | Cada paso reimprime *todo* el historial, así que la salida se repite mucho |
| C. Imprimir la entrada antes del loop | `print_message(messages[0])` antes del `for` | Muestra el `HumanMessage` en azul. El `SystemMessage` sigue sin aparecer |

Mostrar el `SystemMessage` exigiría guardarlo en el estado del grafo, y eso cambia el comportamiento del agente. Queda fuera de alcance.

## Fuera de alcance (YAGNI)

- Colorear el streaming token por token de la celda 16. Ya es solo texto del AI y se puede hacer después.
- Un módulo `.py` reutilizable para los notebooks 1–3.
- Colores configurables, temas o soporte para Windows (`colorama.init()`).
- Colorear las líneas `Calling:` / `Back to the model!` de `take_action`.
