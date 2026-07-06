# 08 · Streaming

## Objetivos de aprendizaje

- Entender qué es el **streaming** y por qué mejora la experiencia y la robustez.
- Usar el helper `client.messages.stream()` del SDK.
- Manejar distintos tipos de bloque (texto, thinking) en un stream.
- Obtener el mensaje final acumulado con `get_final_message()`.

---

## 1. ¿Qué es el streaming?

Sin streaming, esperas a que el modelo genere **toda** la respuesta y luego la recibes de golpe. Con **streaming**, recibes la respuesta **token a token** conforme se genera, vía Server-Sent Events (SSE).

Ventajas:

- **UX**: el usuario ve texto apareciendo de inmediato, en vez de una pausa larga.
- **Robustez**: para salidas largas (`max_tokens` alto), evita timeouts HTTP. El SDK incluso *exige* streaming para valores grandes de `max_tokens`.

Este es el objetivo del milestone M2 (junto con la conversación multi-turno).

---

## 2. El helper `messages.stream()`

La forma recomendada en Python:

```python
with client.messages.stream(
    model="claude-opus-4-8",
    max_tokens=64000,
    messages=[{"role": "user", "content": "Explica el bucle de tool use."}],
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
```

- `stream.text_stream` produce solo los **deltas de texto** (lo más común para una CLI).
- `flush=True` fuerza a la terminal a mostrar cada fragmento al instante.
- El `with` gestiona el ciclo de vida de la conexión.

En el REPL con `rich`, puedes ir imprimiendo los deltas o usar `Live` para un render fluido.

---

## 3. Manejar distintos tipos de bloque

Una respuesta puede incluir bloques de **thinking** (razonamiento) además de **texto**. Si iteras los eventos crudos, distingue por tipo:

```python
with client.messages.stream(
    model="claude-opus-4-8",
    max_tokens=64000,
    messages=[{"role": "user", "content": "Analiza este problema"}],
) as stream:
    for event in stream:
        if event.type == "content_block_delta":
            if event.delta.type == "text_delta":
                print(event.delta.text, end="", flush=True)
            elif event.delta.type == "thinking_delta":
                # razonamiento (si está habilitado y visible)
                print(event.delta.thinking, end="", flush=True)
```

### Tipos de eventos del stream

| Evento | Cuándo ocurre |
|---|---|
| `message_start` | Una vez, al inicio (metadatos) |
| `content_block_start` | Empieza un bloque (texto / tool_use) |
| `content_block_delta` | Fragmento incremental de contenido |
| `content_block_stop` | Termina un bloque |
| `message_delta` | Contiene `stop_reason` y `usage` |
| `message_stop` | Una vez, al final |

Para la mayoría de los casos de una CLI, `stream.text_stream` es suficiente; los eventos crudos son para control fino.

---

## 4. Obtener el mensaje final

Aunque hagas streaming, muchas veces necesitas el objeto `Message` completo (por ejemplo, para leer `stop_reason`, `usage`, o bloques `tool_use`):

```python
with client.messages.stream(
    model="claude-opus-4-8",
    max_tokens=64000,
    messages=[{"role": "user", "content": "Hola"}],
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)

    final = stream.get_final_message()
    print(f"\n\nTokens usados: {final.usage.output_tokens}")
    print(f"stop_reason: {final.stop_reason}")
```

Este patrón es clave para combinar streaming con el bucle de tool use ([tema 10](10-agent-loop-tool-use.md)): transmites el texto al usuario y, al final, inspeccionas `stop_reason` para saber si el modelo pidió herramientas.

---

## 5. Streaming en el bucle agéntico

El tool runner de Python devuelve mensajes completos; para streaming token a token con herramientas se usa un **bucle manual** con `messages.stream()` + `get_final_message()`:

```python
with client.messages.stream(
    model="claude-opus-4-8",
    max_tokens=64000,
    tools=tools,
    messages=messages,
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
    response = stream.get_final_message()

# Si response.stop_reason == "tool_use", ejecuta las herramientas y continúa el bucle
```

---

## 6. Manejo de errores en streams

```python
import anthropic

try:
    with client.messages.stream(...) as stream:
        for text in stream.text_stream:
            print(text, end="", flush=True)
except anthropic.APIConnectionError:
    print("\nConexión perdida. Reintenta.")
except anthropic.RateLimitError:
    print("\nRate limited. Espera y reintenta.")
```

---

## Errores comunes

- ❌ **No usar streaming con `max_tokens` grande**: el SDK puede lanzar error o sufrir timeout.
- ❌ **Olvidar `flush=True`**: el texto no aparece de inmediato en la terminal.
- ❌ **Asumir que todo delta es texto**: puede haber `thinking_delta` u otros.
- ❌ **No leer el mensaje final** cuando necesitas `stop_reason`/`usage`/`tool_use`.

---

## Ejercicios de autoevaluación

1. ¿Qué dos beneficios aporta el streaming?
2. ¿Qué produce `stream.text_stream` frente a iterar los eventos crudos?
3. ¿Por qué necesitas `get_final_message()` en el bucle agéntico?
4. ¿Qué evento del stream contiene `stop_reason` y `usage`?
5. ¿Por qué el proyecto recomienda `max_tokens` ~64000 para streaming?

---

## Fuentes

- [Anthropic — Streaming](https://platform.claude.com/docs/en/build-with-claude/streaming)
- [Anthropic — SDK de Python (streaming)](https://github.com/anthropics/anthropic-sdk-python#streaming-responses)
