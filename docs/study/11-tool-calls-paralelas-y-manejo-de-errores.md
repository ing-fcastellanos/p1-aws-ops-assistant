# 11 · Llamadas paralelas y manejo de errores de herramientas

## Objetivos de aprendizaje

- Entender las **llamadas paralelas** a herramientas y cómo procesarlas.
- Devolver **errores de herramienta** como `tool_result` para que el modelo se recupere.
- Usar `tool_choice` para controlar cuándo/qué herramienta se usa.
- Diseñar handlers robustos.

Este tema completa el milestone M3 (issue #9).

---

## 1. Llamadas paralelas a herramientas

En una sola respuesta, Claude puede pedir **varias herramientas a la vez**. Por ejemplo, ante *"Dame el estado general: instancias, RDS y hallazgos de seguridad"*, puede emitir tres bloques `tool_use` en el mismo mensaje.

```python
# response.content puede contener varios bloques tool_use:
# [ToolUseBlock(name="list_ec2_instances", ...),
#  ToolUseBlock(name="get_rds_status", ...),
#  ToolUseBlock(name="list_guardduty_findings", ...)]
```

### Reglas para procesarlas

1. **Ejecuta todas** las herramientas pedidas (idealmente en paralelo si son de solo lectura y seguras).
2. **Devuelve TODOS los `tool_result` en UN solo mensaje `user`.** No los repartas en varios mensajes.

```python
tool_use_blocks = [b for b in response.content if b.type == "tool_use"]

tool_results = []
for block in tool_use_blocks:
    result = tool_dispatch(block.name, block.input)
    tool_results.append({
        "type": "tool_result",
        "tool_use_id": block.id,
        "content": json.dumps(result, default=str),
    })

# Un único mensaje user con todos los resultados
messages.append({"role": "user", "content": tool_results})
```

### Ejecución realmente concurrente (opcional)

Como los handlers son de solo lectura y hacen I/O de red (AWS), puedes ejecutarlos en paralelo con hilos para reducir latencia:

```python
from concurrent.futures import ThreadPoolExecutor

def run_all(tool_use_blocks, tool_dispatch):
    with ThreadPoolExecutor(max_workers=5) as pool:
        futures = {
            pool.submit(safe_dispatch, tool_dispatch, b): b
            for b in tool_use_blocks
        }
        results = []
        for future in futures:
            block = futures[future]
            content, is_error = future.result()
            results.append({
                "type": "tool_result",
                "tool_use_id": block.id,
                "content": content,
                "is_error": is_error,
            })
        return results
```

> Como las herramientas son **de solo lectura**, ejecutarlas en paralelo es seguro: ninguna muta estado. Esta es una de las razones para usar herramientas dedicadas ([tema 09](09-tool-use-definiciones-json-schema.md)).

Puedes desactivar el paralelismo con `disable_parallel_tool_use: true` en `tool_choice` si prefieres una herramienta por respuesta.

---

## 2. Manejo de errores: devuélvelos al modelo

La lección más importante de este tema:

> Cuando una herramienta falla, **no revientes el programa**. Devuelve el error como `tool_result` con `is_error: true`. Así Claude puede reaccionar: reintentar con otros argumentos, probar otra herramienta o explicar al usuario que no pudo obtener el dato.

```python
def safe_dispatch(tool_dispatch, block):
    try:
        result = tool_dispatch(block.name, block.input)
        return json.dumps(result, default=str), False
    except Exception as e:
        return f"Error ejecutando {block.name}: {e}", True
```

```python
tool_results.append({
    "type": "tool_result",
    "tool_use_id": block.id,
    "content": "Error: la región 'xyz' no es válida. Indica una región AWS correcta.",
    "is_error": True,
})
```

Claude, al ver el error, típicamente lo reconoce y ajusta su enfoque. Este patrón hace al agente **robusto**: los fallos de una herramienta no tumban la conversación.

### Ejemplos de errores a manejar

- Credenciales de AWS inválidas o permisos insuficientes (`AccessDenied`).
- Región inexistente o recurso no encontrado.
- Throttling de la API de AWS (ver [tema 15](15-robustez-retries-backoff-paginacion.md)).
- Respuestas vacías (no es error, pero devuélvelo claramente: *"no se encontraron instancias"*).

---

## 3. `tool_choice`: controlar el uso de herramientas

`tool_choice` controla cómo decide Claude usar herramientas:

| Valor | Comportamiento |
|---|---|
| `{"type": "auto"}` | Claude decide (por defecto) |
| `{"type": "any"}` | Debe usar al menos una herramienta |
| `{"type": "tool", "name": "..."}` | Debe usar esa herramienta concreta |
| `{"type": "none"}` | No puede usar herramientas |

```python
response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=16000,
    tools=tools,
    tool_choice={"type": "auto"},   # lo habitual para este proyecto
    messages=messages,
)
```

Para AWS Ops Assistant, `auto` es lo adecuado: dejas que Claude decida qué herramientas necesita para responder. `any` o `tool` son útiles en flujos donde quieres forzar una consulta.

---

## 4. Errores de la API vs errores de herramienta

Distingue dos capas:

- **Error de herramienta** (tu handler `boto3` falla): se devuelve como `tool_result` con `is_error: true` y el bucle continúa.
- **Error de la API de Anthropic** (429, 5xx, red): lo maneja el bucle con reintentos/backoff (el SDK reintenta automáticamente; ver [tema 15](15-robustez-retries-backoff-paginacion.md)).

No los confundas: el primero es "datos de vuelta al modelo"; el segundo es "reintentar la llamada HTTP".

---

## Errores comunes

- ❌ **Lanzar la excepción y tumbar el REPL** en vez de devolver `is_error`.
- ❌ **Repartir los `tool_result` en varios mensajes** cuando hubo llamadas paralelas.
- ❌ **Ejecutar en paralelo herramientas que mutan estado** (no aplica aquí porque son de solo lectura, pero es el principio general).
- ❌ **Confundir error de herramienta con error de la API**.

---

## Ejercicios de autoevaluación

1. ¿Cómo devuelves los resultados de tres herramientas pedidas en paralelo?
2. ¿Por qué es seguro paralelizar las herramientas de este proyecto?
3. Escribe un `tool_result` de error para una región inválida.
4. ¿Qué pasa si tu handler lanza una excepción y no la capturas?
5. ¿Cuándo usarías `tool_choice={"type": "tool", "name": ...}`?

---

## Fuentes

- [Anthropic — Tool use (parallel + errores)](https://platform.claude.com/docs/en/agents-and-tools/tool-use/implement-tool-use)
- [Anthropic — Tool choice](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- [`concurrent.futures` — Python docs](https://docs.python.org/3/library/concurrent.futures.html)
