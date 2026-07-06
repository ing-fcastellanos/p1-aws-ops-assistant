# Temario de estudio — AWS Ops Assistant

> Currículo completo para dominar los temas del repositorio **AWS Ops Assistant**: un asistente de línea de comandos que responde preguntas en lenguaje natural sobre tu infraestructura AWS usando **tool use** de Claude, construido directamente sobre el SDK de Anthropic (sin frameworks).

Este directorio contiene una guía de estudio estructurada. Cada archivo es un tutorial autocontenido sobre un tema concreto, con explicación conceptual, ejemplos de código orientados al proyecto, errores comunes, ejercicios de autoevaluación y fuentes para profundizar.

## Cómo usar este temario

1. **Sigue el orden numérico.** Los temas están ordenados como una progresión: de los fundamentos de ingeniería, a los conceptos de LLM, al núcleo de tool use, a AWS, y finalmente a robustez y optimización. Este orden refleja los milestones **M1 → M5** descritos en [`SPEC.md`](../../SPEC.md).
2. **Aplica la técnica Feynman.** Al terminar cada tema, intenta explicarlo con tus propias palabras (por ejemplo, en la descripción del PR de la issue correspondiente). Si no puedes explicarlo, no lo has terminado.
3. **Cierra cada milestone** con: tests en verde, un auto-quiz de 5 preguntas, y un documento de aprendizajes (`docs/learnings/mX.md`).

## Mapa de módulos

| Módulo | Tema del proyecto | Milestone | Archivos |
|---|---|---|---|
| **0. Fundamentos** | Motivación, arquitectura, metodología | — | `00` |
| **1. Ingeniería de software** | Python moderno, `uv`, calidad, CLI | M1 | `01`, `02`, `03` |
| **2. Fundamentos de LLM** | API de Anthropic, mensajes, tokens | M1 | `04`, `05`, `06` |
| **3. Conversación y streaming** | Estado multi-turno, streaming | M2 | `07`, `08` |
| **4. Tool use (núcleo)** ⭐ | JSON Schema, agent loop, errores | M3 | `09`, `10`, `11` |
| **5. AWS y seguridad** | `boto3`, IAM read-only, redacción | M3 | `12`, `13` |
| **6. Robustez** | Salidas estructuradas, retries, paginación | M4 | `14`, `15` |
| **7. Optimización** | Prompt caching, costos, selección de modelo | M5 | `16`, `17` |
| **Apéndice** | Glosario y recursos | — | `18` |

## Índice de temas

### Módulo 0 — Fundamentos del proyecto
- [`00-introduccion-y-metodologia.md`](00-introduccion-y-metodologia.md) — Qué es AWS Ops Assistant, por qué existe, la arquitectura agéntica y la metodología de aprendizaje.

### Módulo 1 — Ingeniería de software base
- [`01-python-moderno-y-uv.md`](01-python-moderno-y-uv.md) — Python 3.12+, entornos, empaquetado y gestión de dependencias con `uv`.
- [`02-calidad-de-codigo-ruff-pytest-ci.md`](02-calidad-de-codigo-ruff-pytest-ci.md) — Linting con `ruff`, testing con `pytest`, mocking de servicios externos y CI con GitHub Actions.
- [`03-cli-typer-y-rich.md`](03-cli-typer-y-rich.md) — Construir la interfaz de línea de comandos con `typer` y salida enriquecida con `rich`.

### Módulo 2 — Fundamentos de LLM y la API de Anthropic
- [`04-fundamentos-llm-y-api-anthropic.md`](04-fundamentos-llm-y-api-anthropic.md) — Qué es un LLM, la Messages API, el SDK, autenticación y el primer request.
- [`05-mensajes-roles-y-system-prompts.md`](05-mensajes-roles-y-system-prompts.md) — Estructura de `messages`, roles, `system` prompts y `max_tokens`.
- [`06-tokens-y-ventana-de-contexto.md`](06-tokens-y-ventana-de-contexto.md) — Qué es un token, conteo de tokens, ventana de contexto y `stop_reason`.

### Módulo 3 — Conversación multi-turno y streaming
- [`07-conversacion-multiturno-y-estado.md`](07-conversacion-multiturno-y-estado.md) — La API es sin estado: gestionar historial, el REPL y el recorte de historia.
- [`08-streaming.md`](08-streaming.md) — Streaming de respuestas token a token a la terminal.

### Módulo 4 — Tool use (el núcleo) ⭐
- [`09-tool-use-definiciones-json-schema.md`](09-tool-use-definiciones-json-schema.md) — Definir herramientas con JSON Schema y buenas prácticas de diseño.
- [`10-agent-loop-tool-use.md`](10-agent-loop-tool-use.md) — El bucle agéntico: `stop_reason == "tool_use"` → ejecutar → devolver `tool_result` → repetir.
- [`11-tool-calls-paralelas-y-manejo-de-errores.md`](11-tool-calls-paralelas-y-manejo-de-errores.md) — Llamadas paralelas, recuperación de errores y `tool_choice`.

### Módulo 5 — AWS, boto3 y seguridad
- [`12-aws-boto3-servicios.md`](12-aws-boto3-servicios.md) — `boto3`, la cadena de credenciales, y los 5 servicios AWS del proyecto (EC2, EBS, RDS, GuardDuty, Cost Explorer).
- [`13-seguridad-iam-y-redaccion.md`](13-seguridad-iam-y-redaccion.md) — Política IAM de mínimo privilegio (solo lectura) y capa de redacción de datos sensibles.

### Módulo 6 — Salidas estructuradas y robustez
- [`14-structured-outputs.md`](14-structured-outputs.md) — Obtener JSON confiable con `output_config.format` y modo `--json`.
- [`15-robustez-retries-backoff-paginacion.md`](15-robustez-retries-backoff-paginacion.md) — Reintentos, backoff exponencial, paginación de AWS y degradación elegante.

### Módulo 7 — Caching, costos y selección de modelo
- [`16-prompt-caching.md`](16-prompt-caching.md) — Prompt caching del system prompt y las definiciones de herramientas; medir el ahorro.
- [`17-control-de-costos-y-seleccion-de-modelo.md`](17-control-de-costos-y-seleccion-de-modelo.md) — Rastreo de costos por sesión, precios y comparación de modelos.

### Apéndice
- [`18-glosario-y-recursos.md`](18-glosario-y-recursos.md) — Glosario de términos y recursos consolidados.

---

## Fuente de verdad

La fuente primaria de verdad para la capa de IA es la **documentación oficial de Anthropic**: [docs.claude.com](https://docs.claude.com) / [platform.claude.com/docs](https://platform.claude.com/docs). Para AWS, la referencia es [boto3 docs](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html).

> Nota sobre versiones: los ejemplos usan el identificador de modelo `claude-opus-4-8` y la superficie actual de la API (thinking adaptativo, `output_config`, etc.). Verifica siempre los IDs de modelo y precios vigentes en la documentación oficial, ya que evolucionan con frecuencia.
