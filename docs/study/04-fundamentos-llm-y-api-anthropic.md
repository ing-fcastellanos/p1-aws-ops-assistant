# 04 · Fundamentos de LLM y la API de Anthropic

## Objetivos de aprendizaje

- Entender qué es un **LLM** y cómo se interactúa con él vía API.
- Conocer la **Messages API** de Anthropic y el SDK de Python.
- Configurar la **autenticación** y hacer el **primer request**.
- Entender la anatomía de una respuesta (`content`, `stop_reason`, `usage`).

---

## 1. ¿Qué es un LLM?

Un **Large Language Model** (modelo de lenguaje grande) es un modelo entrenado para predecir texto. Dado un texto de entrada (el *prompt*), produce una continuación probable. "Claude" es la familia de LLMs de Anthropic.

Puntos mentales clave:

- **No tiene estado ni memoria entre llamadas.** Cada request es independiente; si quieres continuidad, tú reenvías el historial (ver [tema 07](07-conversacion-multiturno-y-estado.md)).
- **No ejecuta código ni accede a internet o a tu AWS por sí mismo.** Solo genera texto. Las "herramientas" (tool use) son un protocolo para que *pida* acciones que tu código ejecuta (Módulo 4).
- **Trabaja en tokens**, no en caracteres ni palabras (ver [tema 06](06-tokens-y-ventana-de-contexto.md)).

---

## 2. La Messages API

Todo pasa por un único endpoint: `POST /v1/messages`. Le envías:

- `model`: qué modelo usar (p. ej. `claude-opus-4-8`).
- `max_tokens`: tope de tokens de salida.
- `messages`: la conversación (lista de turnos con `role` y `content`).
- Opcionalmente: `system` (instrucciones), `tools` (herramientas), `thinking`, etc.

Y te devuelve un mensaje del asistente.

Tool use, salidas estructuradas y otras capacidades **no son endpoints separados**: son características de este mismo endpoint.

---

## 3. Instalación y autenticación

```bash
uv add anthropic
```

La autenticación se hace con la variable de entorno `ANTHROPIC_API_KEY`. El cliente la lee automáticamente:

```python
import anthropic

# Lee ANTHROPIC_API_KEY del entorno. No hardcodees la clave.
client = anthropic.Anthropic()

# (solo si necesitas inyectar una clave concreta)
client = anthropic.Anthropic(api_key="sk-ant-...")
```

> ⚠️ Nunca escribas la clave en el código ni la commitees. Usa `.env` (ver [tema 01](01-python-moderno-y-uv.md)).

---

## 4. El primer request

```python
import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "¿Cuál es la capital de Francia?"}
    ],
)

# response.content es una lista de bloques. Comprueba el tipo antes de leer .text
for block in response.content:
    if block.type == "text":
        print(block.text)
```

### Anatomía de la respuesta

Un objeto `Message` trae, entre otros:

| Campo | Qué es |
|---|---|
| `content` | Lista de **bloques** (`text`, `tool_use`, `thinking`, ...). No es un string plano. |
| `stop_reason` | Por qué paró el modelo: `end_turn`, `max_tokens`, `tool_use`, `refusal`, ... |
| `usage` | Tokens de entrada y salida (para costos, ver [tema 17](17-control-de-costos-y-seleccion-de-modelo.md)) |
| `model` | Qué modelo produjo la respuesta |
| `id` | Identificador del mensaje |

**`content` es una lista de bloques, no un string.** Este es un error clásico: `response.content[0].text` puede fallar si el primer bloque no es de tipo `text` (p. ej. cuando hay thinking o tool use). Itera y comprueba `block.type`.

---

## 5. Modelos de Claude (referencia)

Los IDs de modelo evolucionan. Al momento de escribir esta guía, algunos vigentes:

| Modelo | Model ID | Contexto | Entrada $/1M | Salida $/1M |
|---|---|---|---|---|
| Claude Opus 4.8 | `claude-opus-4-8` | 1M | $5.00 | $25.00 |
| Claude Sonnet 5 | `claude-sonnet-5` | 1M | $3.00 | $15.00 |
| Claude Haiku 4.5 | `claude-haiku-4-5` | 200K | $1.00 | $5.00 |

> ⚠️ **Verifica siempre los IDs y precios vigentes** en la [documentación de modelos](https://platform.claude.com/docs/en/about-claude/models/overview). No inventes IDs ni les añadas sufijos de fecha; usa los alias exactos. La comparación de modelos (Haiku vs Sonnet vs Opus) es el objeto del [tema 17](17-control-de-costos-y-seleccion-de-modelo.md) (milestone M5).

Para descubrir capacidades en tiempo de ejecución existe la Models API:

```python
m = client.models.retrieve("claude-opus-4-8")
print(m.max_input_tokens, m.max_tokens)
```

---

## 6. Manejo de errores del SDK

El SDK expone excepciones tipadas. Captúralas de la más específica a la más general:

```python
import anthropic

try:
    response = client.messages.create(...)
except anthropic.AuthenticationError:
    print("Clave de API inválida.")
except anthropic.RateLimitError as e:
    retry_after = int(e.response.headers.get("retry-after", "60"))
    print(f"Rate limited. Reintenta en {retry_after}s.")
except anthropic.APIStatusError as e:
    print(f"Error de API {e.status_code}: {e.message}")
except anthropic.APIConnectionError:
    print("Error de red.")
```

Detalle importante: el SDK **reintenta automáticamente** errores 429 y 5xx con backoff exponencial (por defecto `max_retries=2`). Profundizaremos en [tema 15](15-robustez-retries-backoff-paginacion.md).

---

## Errores comunes

- ❌ **`response.content[0].text` a ciegas**: falla si el primer bloque no es texto.
- ❌ **Hardcodear la API key** en el código.
- ❌ **Inventar model IDs** o añadirles sufijos de fecha a los alias.
- ❌ **Pensar que el modelo recuerda** conversaciones previas: no lo hace, es sin estado.
- ❌ **Olvidar `max_tokens`**: es obligatorio; si es muy bajo, la salida se trunca.

---

## Ejercicios de autoevaluación

1. ¿Por qué `content` es una lista de bloques y no un string?
2. ¿Qué información trae `usage` y para qué la usarás más adelante?
3. Escribe el código del primer request pidiendo un haiku, con `max_tokens=100`.
4. ¿Qué hace el SDK automáticamente ante un error 429?
5. ¿Por qué se dice que la API es "sin estado"?

---

## Fuentes

- [Anthropic — Messages API](https://platform.claude.com/docs/en/api/messages)
- [Anthropic — SDK de Python](https://github.com/anthropics/anthropic-sdk-python)
- [Anthropic — Modelos](https://platform.claude.com/docs/en/about-claude/models/overview)
- [Anthropic — Errores](https://platform.claude.com/docs/en/api/errors)
