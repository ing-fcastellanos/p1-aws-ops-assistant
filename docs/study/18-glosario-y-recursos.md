# 18 · Glosario y recursos

## Glosario

### Ingeniería / Python
- **`uv`**: gestor de paquetes y proyectos de Python (rápido, en Rust). Reemplaza a `pip`/`virtualenv`.
- **`pyproject.toml`**: archivo estándar de configuración de un proyecto Python (PEP 621).
- **Lockfile (`uv.lock`)**: fija versiones exactas de dependencias para reproducibilidad.
- **Entry point**: la función que se ejecuta cuando invocas el comando de terminal (`[project.scripts]`).
- **Entorno virtual (`.venv`)**: carpeta aislada con las dependencias de un proyecto.
- **`ruff`**: linter + formateador de Python.
- **`pytest`**: framework de tests.
- **Fixture**: dato/estado reutilizable preparado para varios tests.
- **Mock / stub**: objeto falso que sustituye a una dependencia externa en tests.
- **CI (Integración Continua)**: ejecución automática de lint + tests en cada push/PR (GitHub Actions).
- **REPL**: bucle interactivo *Read-Eval-Print*.
- **`typer`**: librería para construir CLIs desde type hints.
- **`rich`**: librería de salida enriquecida en terminal (color, tablas, Markdown).

### LLM / API de Anthropic
- **LLM**: *Large Language Model*, modelo de lenguaje grande. Claude es el de Anthropic.
- **Messages API**: el endpoint `POST /v1/messages` por el que pasa todo.
- **`system` prompt**: instrucción global que define el comportamiento del asistente.
- **`messages`**: lista de turnos (`role` + `content`) de la conversación.
- **Role**: `user` o `assistant`. No hay rol "tool".
- **Bloque de contenido**: unidad de `content` (`text`, `tool_use`, `tool_result`, `thinking`, ...).
- **Token**: unidad mínima de texto con la que trabaja el modelo.
- **Ventana de contexto**: máximo de tokens (entrada + salida) por llamada.
- **`max_tokens`**: tope de tokens de salida (obligatorio).
- **`stop_reason`**: por qué paró el modelo (`end_turn`, `tool_use`, `max_tokens`, `refusal`, ...).
- **`usage`**: tokens de entrada/salida (y de caché) de una respuesta.
- **Streaming**: recibir la respuesta token a token (SSE).
- **Sin estado (stateless)**: la API no recuerda entre llamadas; reenvías el historial.

### Tool use / agentes
- **Herramienta (tool)**: función que describes al modelo (nombre, descripción, `input_schema`).
- **JSON Schema**: formato para describir la forma de los argumentos de una herramienta.
- **Bucle agéntico (agent loop)**: ciclo pedir herramienta → ejecutar → devolver resultado → repetir.
- **`tool_use`**: bloque en el que Claude pide una herramienta.
- **`tool_result`**: bloque (rol `user`) con el resultado de una herramienta.
- **`tool_use_id`**: id que enlaza un `tool_result` con su `tool_use`.
- **Llamadas paralelas**: varias herramientas pedidas en una sola respuesta.
- **`tool_choice`**: control de si/cuál herramienta usar (`auto`, `any`, `tool`, `none`).
- **`is_error`**: marca un `tool_result` como error para que el modelo se recupere.
- **Salidas estructuradas**: forzar JSON válido con `output_config.format`.
- **Prompt caching**: cachear un prefijo estable del prompt para ahorrar costo/latencia.

### AWS
- **`boto3`**: SDK oficial de AWS para Python.
- **Cliente (`boto3.client`)**: objeto para llamar a un servicio AWS concreto.
- **Cadena de credenciales**: orden en que `boto3` busca credenciales (env → perfil → rol).
- **IAM**: gestión de identidades y permisos de AWS.
- **Mínimo privilegio**: conceder solo los permisos necesarios (aquí, solo lectura).
- **Paginación / paginator**: mecanismo para recorrer respuestas grandes por páginas.
- **Redacción**: enmascarar datos sensibles antes de devolverlos al modelo/terminal.
- **EC2 / EBS / RDS / GuardDuty / Cost Explorer**: los servicios AWS consultados por las herramientas.

---

## Recursos consolidados

### Documentación oficial (fuente de verdad)
- **Anthropic Docs**: https://platform.claude.com/docs — la referencia principal para la capa de IA.
- **SDK de Python de Anthropic**: https://github.com/anthropics/anthropic-sdk-python
- **`boto3`**: https://boto3.amazonaws.com/v1/documentation/api/latest/index.html

### Por tema
- Messages API: https://platform.claude.com/docs/en/api/messages
- Tool use: https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview
- Streaming: https://platform.claude.com/docs/en/build-with-claude/streaming
- Prompt caching: https://platform.claude.com/docs/en/build-with-claude/prompt-caching
- Structured outputs: https://platform.claude.com/docs/en/build-with-claude/structured-outputs
- Token counting: https://platform.claude.com/docs/en/build-with-claude/token-counting
- Modelos y precios: https://platform.claude.com/docs/en/about-claude/models/overview · https://platform.claude.com/docs/en/pricing
- Errores y rate limits: https://platform.claude.com/docs/en/api/errors

### Herramientas del stack
- `uv`: https://docs.astral.sh/uv/
- `ruff`: https://docs.astral.sh/ruff/
- `pytest`: https://docs.pytest.org/
- `typer`: https://typer.tiangolo.com/
- `rich`: https://rich.readthedocs.io/
- Pydantic: https://docs.pydantic.dev/

### Lectura conceptual
- Building effective agents (Anthropic): https://www.anthropic.com/research/building-effective-agents
- Prompt engineering (Anthropic): https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview
- AWS — Best practices IAM: https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html

---

## Ruta de repaso rápido (checklist Feynman)

Marca cada punto cuando puedas explicarlo sin notas:

- [ ] El flujo completo pregunta → respuesta (bucle agéntico).
- [ ] `system` vs mensaje de usuario.
- [ ] Qué es un token y por qué importa la ventana de contexto.
- [ ] Por qué la API es sin estado y su implicación de costo.
- [ ] Cómo se definen las herramientas (JSON Schema) y por qué las descripciones importan.
- [ ] El bucle de tool use paso a paso, incluyendo `tool_use_id` y `is_error`.
- [ ] Por qué el sistema es seguro (IAM solo lectura + redacción).
- [ ] Reintentos con backoff y paginación de AWS.
- [ ] Cómo funciona el prompt caching (match de prefijo) y cómo verificarlo.
- [ ] Cómo calcular el costo de una sesión y comparar modelos.

Si puedes explicar los 10, dominas el proyecto.
