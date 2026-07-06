# 07 · Conversación multi-turno y estado

## Objetivos de aprendizaje

- Entender que la API es **sin estado** y qué implica para una conversación.
- Gestionar el **historial** (`messages`) a lo largo de varios turnos.
- Implementar el patrón de gestión de conversación en el REPL.
- Diseñar una estrategia de **recorte de historia** para conversaciones largas.

---

## 1. La API es sin estado

Esta es la idea central del milestone M2:

> La API de Anthropic **no recuerda** nada entre llamadas. Cada request es independiente. Para que Claude "recuerde" lo que dijiste antes, **tú reenvías el historial completo** en cada turno.

Ejemplo:

```python
messages = [
    {"role": "user", "content": "Me llamo Alicia."},
    {"role": "assistant", "content": "¡Hola Alicia!"},
    {"role": "user", "content": "¿Cómo me llamo?"},   # Claude "recuerda" porque le reenvías todo
]
response = client.messages.create(model="claude-opus-4-8", max_tokens=1024, messages=messages)
```

Si en la tercera llamada solo enviaras `"¿Cómo me llamo?"`, Claude no tendría forma de saberlo: no hay memoria del lado del servidor.

**Validación de M2**: *explicar por qué se reenvía todo el historial en cada turno y su implicación de costo.* Respuesta: porque la API es sin estado; la memoria es del lado del cliente. La implicación es que cada turno paga por reprocesar todo el historial acumulado (mitigable con prompt caching, [tema 16](16-prompt-caching.md)).

---

## 2. Gestionar el historial

Un gestor de conversación acumula turnos y llama a la API con el historial completo:

```python
import anthropic

class Conversation:
    def __init__(self, client: anthropic.Anthropic, model: str, system: str):
        self.client = client
        self.model = model
        self.system = system
        self.messages: list[dict] = []

    def send(self, user_text: str) -> str:
        self.messages.append({"role": "user", "content": user_text})

        response = self.client.messages.create(
            model=self.model,
            max_tokens=16000,
            system=self.system,
            messages=self.messages,
        )

        # Extrae el texto de la respuesta y guárdalo en el historial
        assistant_text = next(
            (b.text for b in response.content if b.type == "text"), ""
        )
        self.messages.append({"role": "assistant", "content": assistant_text})
        return assistant_text
```

> ⚠️ Importante: hay que **guardar en el historial lo que respondió el asistente** (incluidos, en el caso de tool use, sus bloques `tool_use` completos — ver [tema 10](10-agent-loop-tool-use.md)). Si no, la conversación pierde coherencia.

En el bucle agéntico con herramientas, en lugar de guardar solo el texto, se guarda **`response.content` completo** (la lista de bloques), para preservar los `tool_use`.

---

## 3. Integración con el REPL

El REPL ([tema 03](03-cli-typer-y-rich.md)) usa este gestor:

```python
conv = Conversation(client, "claude-opus-4-8", system=SYSTEM_PROMPT)

while True:
    question = console.input("[bold cyan]tú> [/]")
    if question.lower() in {"salir", "exit"}:
        break
    answer = conv.send(question)   # (o run_agent_loop, con herramientas)
    console.print(Markdown(answer))
```

---

## 4. Estrategia de recorte de historia

Conforme la conversación crece, el historial consume más tokens (y más dinero, y eventualmente choca con la ventana de contexto). Estrategias:

### A. Ventana deslizante (sliding window)

Conservar solo los últimos N turnos:

```python
MAX_TURNS = 20

def trim(messages: list[dict]) -> list[dict]:
    # Conserva los últimos MAX_TURNS mensajes (cuida no romper pares tool_use/tool_result)
    return messages[-MAX_TURNS:]
```

⚠️ Cuidado: no separes un bloque `tool_use` de su `tool_result` correspondiente al recortar, o la API dará error.

### B. Recorte por presupuesto de tokens

Contar tokens ([tema 06](06-tokens-y-ventana-de-contexto.md)) y recortar los turnos más antiguos hasta bajar de un umbral.

### C. Resumen / compactación

Cuando el historial es muy largo, pedir al modelo (o a un modelo más barato) que resuma los turnos antiguos y reemplazarlos por el resumen. Modelos recientes ofrecen **compactación** del lado del servidor, pero para la v1 basta una estrategia sencilla del lado del cliente.

Para este proyecto, una ventana deslizante o un recorte por tokens es suficiente. Lo importante para M2 es **entender el trade-off**: más historial = más contexto pero más costo y riesgo de exceder la ventana.

---

## 5. Detalle: preservar la estructura con herramientas

Cuando el asistente pide herramientas, el turno del asistente contiene bloques `tool_use`, y el siguiente turno de usuario contiene los `tool_result`. Al gestionar el historial **debes conservar estos pares intactos**. Por eso, en el bucle agéntico se hace `messages.append({"role": "assistant", "content": response.content})` (la lista completa de bloques), no solo el texto. Lo verás en detalle en el [tema 10](10-agent-loop-tool-use.md).

---

## Errores comunes

- ❌ **No reenviar el historial** y esperar que Claude "recuerde".
- ❌ **Guardar solo el texto del asistente** cuando había bloques `tool_use`, rompiendo la coherencia del bucle.
- ❌ **Recortar el historial partiendo un par `tool_use`/`tool_result`**: error 400.
- ❌ **Dejar crecer el historial sin límite**: costo creciente y riesgo de exceder la ventana.

---

## Ejercicios de autoevaluación

1. ¿Por qué Claude "recuerda" tu nombre si la API es sin estado?
2. ¿Cuál es la implicación de costo de reenviar el historial completo?
3. ¿Qué debes tener en cuenta al recortar el historial en una conversación con tool use?
4. Describe dos estrategias de recorte de historia y su trade-off.
5. ¿Por qué en el bucle agéntico guardas `response.content` completo y no solo el texto?

---

## Fuentes

- [Anthropic — Messages API (conversaciones multi-turno)](https://platform.claude.com/docs/en/api/messages)
- [Anthropic — Ventanas de contexto](https://platform.claude.com/docs/en/build-with-claude/context-windows)
- [Anthropic — Compaction (avanzado)](https://platform.claude.com/docs/en/build-with-claude/compaction)
