# 10 · El bucle agéntico de tool use

## Objetivos de aprendizaje

- Entender el **bucle de tool use** paso a paso, la mecánica central del proyecto.
- Distinguir los `stop_reason` relevantes (`tool_use`, `end_turn`, `pause_turn`).
- Implementar un **bucle manual** que despacha herramientas y devuelve `tool_result`.
- Preservar correctamente el historial (bloques `tool_use` y `tool_result`).

Este es **el tema más importante del proyecto**. La definición de "terminado" incluye *"poder explicar todo el bucle de tool use en una pizarra, sin notas"*.

---

## 1. El bucle en palabras

```
1. Envías: system + tools + messages (con la pregunta del usuario).
2. Claude responde. Miras stop_reason:
     - "end_turn"  → terminó. Muestras el texto. FIN.
     - "tool_use"  → pidió una o más herramientas. Sigue en el paso 3.
3. Añades la respuesta del asistente (content completo) al historial.
4. Por cada bloque tool_use: ejecutas el handler boto3 con los argumentos.
5. Envías los resultados como bloques tool_result, en UN mensaje de rol user.
6. Vuelves al paso 1 (con el historial ampliado). Repites hasta "end_turn".
```

La idea clave: **es un bucle**. Claude puede pedir herramientas, ver los resultados, y pedir más herramientas, tantas veces como necesite, antes de dar la respuesta final.

---

## 2. Diagrama del flujo

```
Usuario: "¿Qué instancias no tienen snapshot de los últimos 7 días?"
   │
   ▼
[messages.create con tools]
   │
   ▼
Claude → stop_reason="tool_use"
         tool_use: check_snapshot_coverage(max_age_days=7)
   │
   ▼
Tu código ejecuta el handler boto3 → resultado (lista de instancias + edades)
   │
   ▼
[messages.create con tool_result añadido]
   │
   ▼
Claude → stop_reason="end_turn"
         text: "Las instancias i-abc y i-def no tienen snapshot reciente..."
   │
   ▼
Muestras la respuesta. FIN.
```

---

## 3. Los `stop_reason` del bucle

| `stop_reason` | Significado | Acción |
|---|---|---|
| `tool_use` | Claude quiere llamar herramientas | Ejecútalas, devuelve `tool_result`, continúa el bucle |
| `end_turn` | Claude terminó su respuesta | Sal del bucle, muestra el texto |
| `max_tokens` | Se agotó el tope de salida | Sube `max_tokens` o transmite por streaming |
| `pause_turn` | Pausa en flujos con herramientas de servidor | Reenvía para continuar (poco frecuente aquí) |
| `refusal` | El modelo rehusó por seguridad | Muestra el rechazo, no reintentes igual |

---

## 4. Implementación: el bucle manual

Este es el patrón central. Cada herramienta recibe sus argumentos y devuelve un resultado (string o estructura serializable):

```python
import json
import anthropic

def run_agent_loop(client, messages, tools, tool_dispatch, system, model="claude-opus-4-8"):
    """Ejecuta el bucle agéntico hasta que Claude produce una respuesta final."""
    while True:
        response = client.messages.create(
            model=model,
            max_tokens=16000,
            system=system,
            tools=tools,
            messages=messages,
        )

        # 1) ¿Terminó? Devuelve el texto final.
        if response.stop_reason == "end_turn":
            return next((b.text for b in response.content if b.type == "text"), "")

        # 2) ¿Pidió herramientas? Guarda su turno COMPLETO en el historial.
        if response.stop_reason == "tool_use":
            messages.append({"role": "assistant", "content": response.content})

            # 3) Ejecuta cada herramienta pedida y recopila los resultados.
            tool_results = []
            for block in response.content:
                if block.type == "tool_use":
                    try:
                        result = tool_dispatch(block.name, block.input)
                        tool_results.append({
                            "type": "tool_result",
                            "tool_use_id": block.id,          # debe coincidir con el tool_use
                            "content": json.dumps(result, default=str),
                        })
                    except Exception as e:
                        # Los errores se devuelven como tool_result con is_error=True
                        tool_results.append({
                            "type": "tool_result",
                            "tool_use_id": block.id,
                            "content": f"Error ejecutando {block.name}: {e}",
                            "is_error": True,
                        })

            # 4) Todos los resultados van en UN solo mensaje de rol user.
            messages.append({"role": "user", "content": tool_results})
            continue

        # Otros stop_reason (max_tokens, refusal, ...): maneja según corresponda.
        return handle_other_stop_reason(response)
```

Y el despachador que conecta nombre → handler `boto3`:

```python
def make_tool_dispatch(clients):
    def dispatch(name: str, args: dict):
        if name == "list_ec2_instances":
            return list_ec2_instances(clients["ec2"], **args)
        if name == "check_snapshot_coverage":
            return check_snapshot_coverage(clients["ec2"], **args)
        if name == "get_rds_status":
            return get_rds_status(clients["rds"], **args)
        if name == "list_guardduty_findings":
            return list_guardduty_findings(clients["guardduty"], **args)
        if name == "get_cost_summary":
            return get_cost_summary(clients["ce"], **args)
        raise ValueError(f"Herramienta desconocida: {name}")
    return dispatch
```

---

## 5. Reglas de oro (no las rompas)

1. **Guarda `response.content` completo** en el historial cuando el asistente pide herramientas. No solo el texto: los bloques `tool_use` deben quedar en el historial para que la conversación sea válida.
2. **Cada `tool_result` lleva el `tool_use_id`** exacto del `tool_use` que responde. Si no coinciden, la API da error.
3. **Todos los `tool_result` de un turno van en UN solo mensaje `user`.** Dividirlos en varios mensajes "enseña" al modelo a dejar de hacer llamadas paralelas.
4. **Devuelve un `tool_result` por cada `tool_use`**, incluso si falló (con `is_error: true`). No omitas ninguno.
5. **El bucle termina en `end_turn`.** Pon un tope de iteraciones por seguridad para evitar bucles infinitos.

```python
MAX_ITERATIONS = 10
for _ in range(MAX_ITERATIONS):
    ...  # cuerpo del bucle
else:
    return "Se alcanzó el máximo de iteraciones de herramientas."
```

---

## 6. El tool runner del SDK (alternativa)

El SDK ofrece un **tool runner** (beta) que gestiona el bucle por ti. Es cómodo, pero para la Fase 1 se implementa el bucle manual **a propósito**, para entender la mecánica. Referencia del tool runner:

```python
from anthropic import beta_tool

@beta_tool
def get_cost_summary() -> str:
    """Devuelve el gasto del mes hasta hoy por servicio."""
    ...

runner = client.beta.messages.tool_runner(
    model="claude-opus-4-8", max_tokens=16000,
    tools=[get_cost_summary],
    messages=[{"role": "user", "content": "¿Cuánto llevo gastado este mes?"}],
)
for message in runner:
    print(message)
```

> Para el proyecto: **implementa el bucle manual**. Conoce el tool runner, pero el aprendizaje está en escribir el bucle tú mismo.

---

## Errores comunes

- ❌ **Guardar solo el texto** del turno del asistente cuando pidió herramientas → historial inválido.
- ❌ **`tool_use_id` que no coincide** entre `tool_use` y `tool_result` → error 400.
- ❌ **Omitir el `tool_result` de una herramienta que falló** en vez de devolverlo con `is_error`.
- ❌ **Dividir los `tool_result` en varios mensajes `user`**.
- ❌ **Bucle sin tope de iteraciones** → riesgo de bucle infinito.

---

## Ejercicios de autoevaluación (auto-quiz de M3)

1. Dibuja el bucle de tool use de memoria. ¿Cuándo termina?
2. ¿Qué `stop_reason` indica que Claude quiere una herramienta?
3. ¿Por qué guardas `response.content` completo y no solo el texto?
4. ¿Qué relaciona un `tool_result` con su `tool_use`?
5. ¿Por qué todos los `tool_result` de un turno deben ir en un solo mensaje `user`?
6. ¿Qué haces si un handler `boto3` lanza una excepción?

---

## Fuentes

- [Anthropic — Tool use overview](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- [Anthropic — Implementar tool use (el bucle)](https://platform.claude.com/docs/en/agents-and-tools/tool-use/implement-tool-use)
- [Anthropic — Manejo de stop reasons](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons)
- [Building effective agents (Anthropic)](https://www.anthropic.com/research/building-effective-agents)
