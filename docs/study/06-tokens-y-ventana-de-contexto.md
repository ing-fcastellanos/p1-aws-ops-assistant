# 06 · Tokens y ventana de contexto

## Objetivos de aprendizaje

- Entender qué es un **token** y por qué los modelos trabajan con ellos.
- Contar tokens con la **API de conteo** (no con estimadores de otros proveedores).
- Comprender la **ventana de contexto** y sus límites.
- Conocer los `stop_reason` relevantes cuando se agota espacio.

---

## 1. ¿Qué es un token?

Un **token** es la unidad mínima con la que trabaja el modelo: un fragmento de texto que puede ser una palabra, parte de una palabra, un signo o un espacio. Aproximadamente, en inglés, 1 token ≈ 4 caracteres ≈ ¾ de palabra; en español y en código la proporción varía.

- El modelo **lee** tokens de entrada (`input_tokens`) y **genera** tokens de salida (`output_tokens`).
- El **precio** se cobra por millón de tokens, distinto para entrada y salida (ver [tema 17](17-control-de-costos-y-seleccion-de-modelo.md)).
- Todo cuenta como tokens: el `system` prompt, las definiciones de herramientas, el historial y la pregunta.

---

## 2. Contar tokens correctamente

No uses `tiktoken` ni estimadores de otros proveedores: son de otros tokenizadores y subestiman el conteo de Claude (a veces mucho, sobre todo en código o texto no inglés).

Usa la **API de conteo** del propio SDK, pasando el mismo `model` que usarás en inferencia:

```python
from anthropic import Anthropic

client = Anthropic()

resp = client.messages.count_tokens(
    model="claude-opus-4-8",
    system="Eres un asistente de operaciones AWS...",
    messages=[{"role": "user", "content": "¿Qué instancias hay?"}],
)
print(resp.input_tokens)
```

Esto es útil para:
- **Estimar el costo** antes de enviar (`input_tokens * precio_por_token`).
- **Decidir si recortar** el historial en conversaciones largas ([tema 07](07-conversacion-multiturno-y-estado.md)).

---

## 3. La ventana de contexto

La **ventana de contexto** es el número máximo de tokens que caben en una sola llamada: **todo** lo que entra (`system` + `tools` + `messages`) **más** lo que se genera de salida.

- Los modelos actuales de Claude (Opus, Sonnet) ofrecen ventanas de hasta **1M de tokens**; Haiku, 200K.
- Si el prompt más la salida esperada superan la ventana, la petición falla o el modelo para antes.

Piensa en la ventana como el "escritorio" del modelo: todo lo que necesita ver para responder debe caber ahí al mismo tiempo. Como la API es sin estado, en cada turno reenvías el historial completo, que va creciendo — por eso importa el conteo de tokens y el recorte.

---

## 4. `stop_reason` relacionados con espacio

| `stop_reason` | Significado | Qué hacer |
|---|---|---|
| `max_tokens` | Se alcanzó el tope de **salida** que pusiste | Subir `max_tokens` o usar streaming |
| `model_context_window_exceeded` | Se agotó la **ventana de contexto** | Recortar/compactar el historial, o dividir |
| `end_turn` | El modelo terminó de forma natural | Nada, todo bien |

```python
if response.stop_reason == "model_context_window_exceeded":
    # La conversación es demasiado larga: recorta o resume el historial
    ...
elif response.stop_reason == "max_tokens":
    # La salida pedida no cupo: sube max_tokens o transmite por streaming
    ...
```

---

## 5. Implicación de costo y diseño

Cada elemento que dejas en el prompt se **paga en cada turno** de la conversación (porque se reenvía). Consecuencias de diseño para el proyecto:

- **`system` y `tools` estables** → candidatos ideales para **prompt caching** ([tema 16](16-prompt-caching.md)), que abarata los tokens repetidos.
- **Historial creciente** → estrategia de **recorte** para no dispararse en tokens (tema 07).
- **Salidas de herramientas grandes** (respuestas de `boto3` con mucho ruido) → conviene **filtrar/redactar** antes de devolverlas al modelo ([tema 13](13-seguridad-iam-y-redaccion.md)), que además reduce tokens.

---

## Errores comunes

- ❌ **Usar `tiktoken`** para estimar tokens de Claude: es de otro tokenizador y da cifras erróneas.
- ❌ **Contar con un `model` distinto** al de inferencia: los tokenizadores varían entre modelos.
- ❌ **Olvidar que las definiciones de herramientas cuentan** como tokens de entrada.
- ❌ **Confundir `max_tokens` (salida) con la ventana de contexto (entrada+salida)**.

---

## Ejercicios de autoevaluación

1. ¿Qué es un token y por qué no equivale a una palabra?
2. ¿Por qué no debes usar `tiktoken` para Claude?
3. Diferencia `max_tokens` de la ventana de contexto.
4. ¿Qué `stop_reason` obtienes si la conversación es demasiado larga y qué haces?
5. Nombra tres cosas que consumen tokens de entrada en cada request de este proyecto.

---

## Fuentes

- [Anthropic — Ventanas de contexto](https://platform.claude.com/docs/en/build-with-claude/context-windows)
- [Anthropic — Conteo de tokens](https://platform.claude.com/docs/en/build-with-claude/token-counting)
- [Anthropic — Precios](https://platform.claude.com/docs/en/pricing)
