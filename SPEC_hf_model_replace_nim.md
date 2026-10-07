# SPEC: Modelo de Hugging Face para reemplazar NVIDIA NIM

**Estado:** investigación terminada, sin implementar
**Fecha de los datos:** 2026-10-07
**Alcance:** `Lesson_4_Student.ipynb`, celda 8 (hoy usa `z-ai/glm-5.3` en NIM)

## Recomendación

**`zai-org/GLM-5.3-Flash` con el proveedor `together`.**

- Es de la misma familia que el modelo que usas hoy en NIM, así que debería comportarse parecido con el prompt y con las tool calls.
- Cuesta $0.15 por millón de tokens de entrada y $0.50 por millón de salida. El GLM-5.3 completo en HF cuesta entre 6 y 9 veces más.
- Según el catálogo, el primer token llega en ~190 ms y genera ~97 tokens por segundo. En NIM gratis cada llamada tardaba ~40 s.
- Soporta tool calling y tiene 1M de tokens de contexto.

## Por qué cambiar NIM

1. **Lento:** cada llamada a GLM-5.3 en NIM gratis tarda unos 40 s, así que el notebook 4 tarda entre 10 y 15 minutos.
2. **Inestable:** dio `504` (timeout) en la celda 11. Por eso agregamos `max_retries=5`.

## Cómo se hizo la investigación

Descargué el catálogo público del router de HF (`GET https://router.huggingface.co/v1/models`): 137 modelos. Para cada proveedor el catálogo trae precio, si soporta tools, latencia y velocidad.

Filtros:
- proveedor con `status: live`
- `supports_tools: true`, porque el agente de LangGraph necesita tool calling (`bind_tools`)
- precio publicado

Quedan **94 modelos**. Abajo están los finalistas.

## Finalistas

Precios en USD por millón de tokens. TTFT es el tiempo hasta el primer token. tok/s es la velocidad de generación.

| # | Modelo | Proveedor más conveniente | Entrada | Salida | TTFT | tok/s | Contexto |
|---|---|---|---|---|---|---|---|
| 1 | `zai-org/GLM-5.3-Flash` | together | 0.15 | 0.50 | 191 ms | 97 | 1M |
| 2 | `openai/gpt-oss-120b` | novita (más barato) / groq (más rápido) | 0.05 / 0.15 | 0.25 / 0.75 | 599 / 377 ms | 57 / 409 | 131k |
| 3 | `deepseek-ai/DeepSeek-V4-Flash` | deepinfra | 0.09 | 0.18 | 351 ms | 22 | 1M |
| 4 | `Qwen/Qwen3-30B-A3B` | deepinfra | 0.12 | 0.50 | 174 ms | 133 | 41k |
| — | `zai-org/GLM-5.3` (igual al de NIM) | deepinfra | 0.90 | 4.00 | 646 ms | 13 | 1M |

**Ventajas y desventajas:**
1. **GLM-5.3-Flash:** es el mejor equilibrio. Mismo estilo que el modelo actual, barato y rápido.
2. **gpt-oss-120b:** es el más barato en novita. En groq o cerebras es mucho más rápido (409 y 1152 tok/s) pero cuesta entre 3 y 7 veces más. Tiene muchos proveedores, así que conviene si uno se cae.
3. **DeepSeek-V4-Flash:** es el más barato por token de salida, pero su único proveedor rápido para el primer token (deepinfra) genera solo 22 tok/s.
4. **Qwen3-30B-A3B:** es el más rápido entre los baratos, pero tiene **solo 41k de contexto**. En la última ejecución la celda 11 ya mandaba ~13k tokens por llamada, así que en conversaciones largas el margen se acaba.
5. **GLM-5.3 completo:** es el reemplazo exacto de NIM, pero es el más caro y genera solo 13 tok/s en el proveedor más barato.

**Descartados:**
- `prism-ml/Ternary-Bonsai-27B-*`: el catálogo lo muestra a $0, lo cual es sospechoso, y es un modelo poco conocido.
- `Llama-3.1-8B` y `Qwen3-4B`: son muy baratos, pero ya vimos en el notebook 2 que el 8B se equivoca con tools.

## Costo estimado por ejecución del notebook 4

La estimación supone unos 80k tokens de entrada y 3k de salida por ejecución completa. Sale de la última ejecución con NIM: unas 12 llamadas, y el historial crece con cada búsqueda.

| Modelo | Costo aprox. por ejecución |
|---|---|
| gpt-oss-120b (novita) | ~$0.005 |
| GLM-5.3-Flash (together) | ~$0.014 |
| GLM-5.3 completo (deepinfra) | ~$0.08 |

Tus créditos gratis de HF ya se acabaron una vez con los notebooks 1 y 2. **Verifica en huggingface.co/settings/billing cuánto te da tu plan al mes.** El monto no está en el catálogo, así que no lo pude confirmar.

## Plan de implementación (unos 10 min, más una ejecución de ~2 min)

### Paso 1: cambiar la celda 8

```python
# Hugging Face Inference Providers expone una API compatible con OpenAI
model = ChatOpenAI(
    model="zai-org/GLM-5.3-Flash:together",
    base_url="https://router.huggingface.co/v1",
    api_key=os.environ["HF_API_KEY"],
    max_retries=5,
)
```

- El sufijo `:together` fija el proveedor. Sin sufijo, HF elige uno por su cuenta y la velocidad puede variar mucho: deepinfra tarda 3.8 s en dar el primer token y genera 12 tok/s.
- Para cambiar a otro finalista solo se cambia el string, por ejemplo `"openai/gpt-oss-120b:novita"`.

### Paso 2: verificar

Ejecutar el notebook completo y comprobar que:
- las celdas 11 a 14 hacen tool calls y la memoria por thread funciona (igual que con NIM)
- la celda 17 hace streaming de tokens
- termina en menos de 3 minutos

## Riesgos y cosas sin verificar

1. **Nada de esto se probó en vivo.** Los créditos de HF están agotados (`402`), así que los datos vienen solo del catálogo.
2. **La latencia y la velocidad del catálogo son medidas de HF** y cambian con el tiempo. Hay que medir de nuevo al implementar.
3. **El catálogo marca `supports_tools: true`, pero eso no garantiza que el modelo use bien las herramientas.** Lo que sí está probado es que el GLM-5.3 de NIM las usó bien.
4. **Requiere créditos de HF** (recarga o plan PRO). Sin eso, el cambio falla con `402`.

## Fuera de alcance (YAGNI)

- Lógica de fallback automático entre proveedores.
- Cambiar los notebooks 1–3.
- Benchmarks propios de calidad.
