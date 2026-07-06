# 14 · Salidas estructuradas (structured outputs)

## Objetivos de aprendizaje

- Entender por qué a veces necesitas **JSON confiable** en vez de texto libre.
- Usar `output_config.format` con JSON Schema para forzar la forma de la salida.
- Implementar el modo `--json` de la CLI (milestone M4, issue #11).
- Conocer `strict` en herramientas y `messages.parse()`.

---

## 1. El problema: texto libre vs datos estructurados

Para una conversación, el texto libre de Claude está bien. Pero para el **modo `--json`** del proyecto (un reporte de cobertura de snapshots que otro programa consumirá), necesitas JSON con una forma **garantizada**, no "casi JSON" que a veces trae texto extra o una coma de más.

Las **salidas estructuradas** restringen la respuesta del modelo para que cumpla exactamente un JSON Schema que tú defines.

---

## 2. `output_config.format`

Pasas un JSON Schema y la API garantiza que la respuesta sea un JSON válido que lo cumple:

```python
response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=16000,
    messages=[{"role": "user", "content": "Genera el reporte de cobertura de snapshots."}],
    output_config={
        "format": {
            "type": "json_schema",
            "schema": {
                "type": "object",
                "properties": {
                    "generated_at": {"type": "string"},
                    "instances": {
                        "type": "array",
                        "items": {
                            "type": "object",
                            "properties": {
                                "instance_id": {"type": "string"},
                                "covered": {"type": "boolean"},
                                "latest_snapshot_age_days": {"type": "integer"},
                            },
                            "required": ["instance_id", "covered"],
                            "additionalProperties": False,
                        },
                    },
                },
                "required": ["generated_at", "instances"],
                "additionalProperties": False,
            },
        }
    },
)

import json
text = next(b.text for b in response.content if b.type == "text")
report = json.loads(text)   # JSON válido garantizado
```

> Nota: la API deprecó el parámetro antiguo `output_format`; usa `output_config: {format: {...}}`.

### Con Pydantic (recomendado)

El SDK de Python ofrece `messages.parse()`, que valida contra un modelo Pydantic y te devuelve un objeto tipado:

```python
from pydantic import BaseModel

class InstanceCoverage(BaseModel):
    instance_id: str
    covered: bool
    latest_snapshot_age_days: int | None = None

class CoverageReport(BaseModel):
    generated_at: str
    instances: list[InstanceCoverage]

response = client.messages.parse(
    model="claude-opus-4-8",
    max_tokens=16000,
    messages=[{"role": "user", "content": "Genera el reporte de cobertura."}],
    output_format=CoverageReport,
)

report = response.parsed_output   # instancia validada de CoverageReport
print(report.instances[0].instance_id)
```

---

## 3. El modo `--json` de la CLI

Conecta con `typer` ([tema 03](03-cli-typer-y-rich.md)):

```python
@app.command()
def snapshot_report(json_output: bool = typer.Option(False, "--json")):
    report = build_snapshot_report(clients)   # usa output_config.format por debajo
    if json_output:
        print(json.dumps(report, indent=2, default=str))   # salida para máquinas
    else:
        print_report_table(report)   # tabla rich para humanos
```

Así el mismo comando sirve a humanos (tabla `rich`) y a máquinas (`--json`).

> Para reportes deterministas, muchas veces ni siquiera necesitas al modelo: puedes construir el JSON directamente desde los datos de `boto3`. Usa el LLM para estructurar cuando la entrada es lenguaje natural o requiere interpretación.

---

## 4. Strict tool use

Relacionado: `strict: true` en una herramienta ([tema 09](09-tool-use-definiciones-json-schema.md)) garantiza que los **argumentos** que Claude envía cumplan exactamente el esquema. Requiere `additionalProperties: false` y `required`. Es "salida estructurada" pero aplicada a las entradas de las herramientas.

---

## 5. Limitaciones a conocer

El JSON Schema para salidas estructuradas soporta lo común (tipos básicos, `enum`, `anyOf`, `$ref`) pero **no** todo:

- No soporta esquemas recursivos.
- No soporta restricciones numéricas (`minimum`, `maximum`) ni de longitud de string (`minLength`).
- Requiere `additionalProperties: false` en los objetos.

Además:
- Es **incompatible con citations**.
- Si `stop_reason == "refusal"` o `"max_tokens"`, la salida puede no cumplir el esquema — comprueba siempre.

---

## Errores comunes

- ❌ **Usar el parámetro deprecado `output_format`** en `messages.create()` en vez de `output_config.format`.
- ❌ **No comprobar `stop_reason`**: un refusal o truncamiento rompe la garantía del esquema.
- ❌ **Pedir al modelo que "responda en JSON" solo con el prompt** y confiar en que siempre lo hará: usa el esquema.
- ❌ **Meter restricciones no soportadas** (`minimum`, recursión) en el esquema.

---

## Ejercicios de autoevaluación

1. ¿Por qué el modo `--json` necesita salidas estructuradas y no solo un buen prompt?
2. ¿Qué ventaja da `messages.parse()` con Pydantic frente a parsear el string a mano?
3. ¿Qué diferencia hay entre `output_config.format` y `strict: true` en una herramienta?
4. Menciona dos limitaciones del JSON Schema para salidas estructuradas.
5. ¿Cuándo NO necesitas al modelo para producir el JSON de un reporte?

---

## Fuentes

- [Anthropic — Structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)
- [Anthropic — Tool use (strict)](https://platform.claude.com/docs/en/agents-and-tools/tool-use/implement-tool-use)
- [Pydantic — documentación](https://docs.pydantic.dev/)
