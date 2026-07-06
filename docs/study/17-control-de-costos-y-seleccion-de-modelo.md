# 17 · Control de costos y selección de modelo

## Objetivos de aprendizaje

- Calcular el **costo de una sesión** a partir del uso de tokens.
- Implementar un rastreador de costos por sesión que se imprime al salir.
- Comparar **modelos** (Haiku vs Sonnet vs Opus) por calidad y costo.
- Elegir el modelo adecuado para cada tarea.

Este tema cierra el milestone M5 (issues #15 y #16).

---

## 1. De tokens a dólares

El precio se cobra por millón de tokens, con tarifas distintas para **entrada** y **salida**. Ejemplo de referencia (verifica los vigentes):

| Modelo | Model ID | Entrada $/1M | Salida $/1M |
|---|---|---|---|
| Claude Opus 4.8 | `claude-opus-4-8` | $5.00 | $25.00 |
| Claude Sonnet 5 | `claude-sonnet-5` | $3.00 | $15.00 |
| Claude Haiku 4.5 | `claude-haiku-4-5` | $1.00 | $5.00 |

> ⚠️ Los precios y IDs cambian. Consulta siempre la [página de precios oficial](https://platform.claude.com/docs/en/pricing).

El costo de un request:

```
costo = (input_tokens / 1e6) * precio_entrada
      + (output_tokens / 1e6) * precio_salida
```

Con caching, hay que contemplar también `cache_creation_input_tokens` (~1.25×) y `cache_read_input_tokens` (~0.1×) ([tema 16](16-prompt-caching.md)).

---

## 2. Rastreador de costos por sesión

Acumulas el `usage` de cada respuesta y lo imprimes al salir del REPL:

```python
PRICING = {
    "claude-opus-4-8": {"input": 5.00, "output": 25.00},
    "claude-sonnet-5": {"input": 3.00, "output": 15.00},
    "claude-haiku-4-5": {"input": 1.00, "output": 5.00},
}

class CostTracker:
    def __init__(self, model: str):
        self.model = model
        self.input_tokens = 0
        self.output_tokens = 0
        self.cache_read = 0
        self.cache_write = 0

    def add(self, usage) -> None:
        self.input_tokens += usage.input_tokens
        self.output_tokens += usage.output_tokens
        self.cache_read += getattr(usage, "cache_read_input_tokens", 0) or 0
        self.cache_write += getattr(usage, "cache_creation_input_tokens", 0) or 0

    def total_usd(self) -> float:
        p = PRICING[self.model]
        return (
            self.input_tokens / 1e6 * p["input"]
            + self.output_tokens / 1e6 * p["output"]
            + self.cache_write / 1e6 * p["input"] * 1.25
            + self.cache_read / 1e6 * p["input"] * 0.10
        )
```

En el bucle:

```python
response = client.messages.create(...)
tracker.add(response.usage)
```

Y al salir:

```python
console.print(f"[dim]Sesión: {tracker.input_tokens} in / {tracker.output_tokens} out "
              f"→ ${tracker.total_usd():.4f}[/]")
```

**Validación de M5**: escribir un análisis de costos — *cuánto cuesta una sesión típica y por qué*. El rastreador te da los datos.

---

## 3. Comparación de modelos

La familia de Claude tiene tres tamaños con distinto balance calidad/velocidad/costo:

| Modelo | Fortaleza | Cuándo usarlo |
|---|---|---|
| **Haiku** | Rápido y barato | Tareas simples, clasificación, alto volumen, latencia crítica |
| **Sonnet** | Equilibrado | La mayoría de cargas de producción |
| **Opus** | Máxima capacidad | Razonamiento difícil, tareas agénticas de largo alcance |

**Validación de M5** (issue #16): correr las **mismas tareas** con Haiku vs Sonnet (vs Opus) y documentar el trade-off de calidad/costo. Metodología sugerida:

1. Prepara un conjunto fijo de preguntas (las del README: snapshots, RDS, GuardDuty, costos).
2. Ejecútalas con cada modelo, registrando: ¿respondió bien?, ¿usó las herramientas correctas?, tokens y costo (con el rastreador).
3. Tabula: modelo × pregunta → correcto/incorrecto + costo.
4. Concluye: ¿qué modelo da la mejor relación calidad/costo para *este* asistente?

Cambiar de modelo es trivial (un parámetro), lo que facilita el experimento:

```python
for model in ["claude-haiku-4-5", "claude-sonnet-5", "claude-opus-4-8"]:
    run_benchmark(model, questions)
```

> Para un asistente de tool use como este, importa mucho que el modelo **elija bien las herramientas y sus argumentos**. A veces un modelo más pequeño falla en eso aunque el texto suene bien. Ese es exactamente el tipo de hallazgo que documentas.

---

## 4. Palancas de control de costo (resumen)

1. **Prompt caching** del `system` + `tools` ([tema 16](16-prompt-caching.md)).
2. **Elegir el modelo adecuado** por tarea (no siempre el más caro).
3. **Contar tokens antes** de enviar para estimar costo ([tema 06](06-tokens-y-ventana-de-contexto.md)).
4. **Redactar/filtrar** salidas de herramientas para reducir tokens ([tema 13](13-seguridad-iam-y-redaccion.md)).
5. **Recortar el historial** en conversaciones largas ([tema 07](07-conversacion-multiturno-y-estado.md)).

---

## Errores comunes

- ❌ **Ignorar el costo de salida**, que suele ser 5× el de entrada.
- ❌ **No contar los tokens de caché** en el cálculo.
- ❌ **Comparar modelos solo por el texto** sin verificar la elección de herramientas.
- ❌ **Elegir siempre el modelo más caro** por defecto sin medir si uno más barato basta.
- ❌ **Hardcodear precios** sin fecha: quedan obsoletos. Documenta cuándo se tomaron.

---

## Ejercicios de autoevaluación

1. Calcula el costo de un request con 10.000 tokens de entrada y 500 de salida en Sonnet 5.
2. ¿Por qué el costo de salida pesa más que el de entrada en una respuesta larga?
3. Diseña la metodología para comparar Haiku vs Sonnet en este asistente.
4. ¿Qué métrica, además del texto, debes evaluar en un asistente de tool use?
5. Enumera 3 palancas para reducir el costo por sesión.

---

## Fuentes

- [Anthropic — Precios](https://platform.claude.com/docs/en/pricing)
- [Anthropic — Modelos (overview)](https://platform.claude.com/docs/en/about-claude/models/overview)
- [Anthropic — Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- [Anthropic — Reducir costos](https://platform.claude.com/docs/en/build-with-claude/reducing-costs)
