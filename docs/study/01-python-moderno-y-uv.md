# 01 · Python moderno y `uv`

## Objetivos de aprendizaje

- Entender por qué el proyecto usa **Python 3.12+** y qué aporta.
- Comprender la diferencia entre intérprete, entorno virtual y gestor de paquetes.
- Usar [`uv`](https://docs.astral.sh/uv/) para crear el proyecto, gestionar dependencias y ejecutar comandos.
- Entender `pyproject.toml`, el lockfile y los entry points de la CLI.

---

## 1. ¿Por qué Python 3.12+?

El proyecto exige **Python 3.12 o superior**. Razones prácticas:

- **Type hints modernos**: puedes escribir `list[str]`, `dict[str, int]`, `str | None` sin importar de `typing`.
- **Mejores mensajes de error**: 3.11+ señala la columna exacta del error.
- **`match`/`case`** (structural pattern matching, desde 3.10): útil para despachar por tipo de bloque de respuesta o por resultado de batch.
- Rendimiento mejorado respecto a versiones anteriores.

Ejemplo de sintaxis moderna que verás en el proyecto:

```python
def latest_snapshot_age(snapshots: list[dict]) -> int | None:
    """Devuelve la edad en días del snapshot más reciente, o None si no hay."""
    if not snapshots:
        return None
    ...
```

---

## 2. Tres conceptos que se confunden

| Concepto | Qué es | Analogía |
|---|---|---|
| **Intérprete** | El binario `python3.12` que ejecuta tu código | El motor del coche |
| **Entorno virtual** | Una carpeta aislada con su propio conjunto de paquetes (`.venv/`) | El garaje donde guardas ese coche y sus herramientas |
| **Gestor de paquetes** | La herramienta que instala/resuelve dependencias (`uv`, `pip`) | El mecánico que trae las piezas |

El problema clásico: si instalas paquetes "globalmente", dos proyectos que necesitan versiones distintas de la misma librería chocan. Los **entornos virtuales** resuelven esto dándole a cada proyecto su propio conjunto aislado.

---

## 3. ¿Qué es `uv` y por qué lo usa el proyecto?

[`uv`](https://docs.astral.sh/uv/) es un gestor de paquetes y proyectos de Python escrito en Rust, extremadamente rápido. Reemplaza a `pip`, `pip-tools`, `virtualenv` y parte de `poetry` con una sola herramienta.

Ventajas para este proyecto:

- **Velocidad**: instala dependencias en segundos.
- **Reproducibilidad**: genera un `uv.lock` (lockfile) que fija versiones exactas, así CI y tu máquina instalan lo mismo.
- **Simplicidad**: `uv sync` crea el entorno y lo llena; `uv run` ejecuta comandos dentro de él sin activarlo manualmente.

---

## 4. Comandos clave de `uv`

```bash
# Crear un proyecto nuevo (genera pyproject.toml y estructura básica)
uv init aws-ops-assistant

# Añadir dependencias (las escribe en pyproject.toml y actualiza el lockfile)
uv add anthropic boto3 "typer[all]" rich

# Añadir dependencias solo de desarrollo (tests, linters)
uv add --dev pytest ruff

# Sincronizar: crear el entorno virtual e instalar todo lo del lockfile
uv sync

# Ejecutar un comando dentro del entorno (sin activarlo a mano)
uv run aws-ops-assistant
uv run pytest
uv run ruff check .
```

El patrón mental: **casi todo lo ejecutas con `uv run <comando>`**. `uv` se asegura de que el entorno esté sincronizado antes.

---

## 5. Anatomía de `pyproject.toml`

`pyproject.toml` es el archivo de configuración estándar de un proyecto Python moderno (PEP 621). Un ejemplo alineado con este proyecto:

```toml
[project]
name = "aws-ops-assistant"
version = "0.1.0"
description = "CLI conversacional que responde preguntas sobre tu infraestructura AWS con tool use de Claude."
requires-python = ">=3.12"
dependencies = [
    "anthropic>=0.40",
    "boto3>=1.35",
    "typer>=0.12",
    "rich>=13.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=8.0",
    "ruff>=0.6",
]

# Entry point: define el comando de terminal `aws-ops-assistant`
[project.scripts]
aws-ops-assistant = "aws_ops_assistant.cli:app"

[tool.ruff]
line-length = 100

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"
```

### El entry point (`[project.scripts]`)

Esta sección es lo que hace que, tras `uv sync`, puedas ejecutar:

```bash
uv run aws-ops-assistant
```

La cadena `"aws_ops_assistant.cli:app"` significa: *"importa el objeto `app` del módulo `aws_ops_assistant/cli.py`"*. Ese `app` es la aplicación de Typer (ver [tema 03](03-cli-typer-y-rich.md)).

---

## 6. El lockfile (`uv.lock`)

Cuando ejecutas `uv add` o `uv sync`, `uv` resuelve **todas** las dependencias (incluidas las transitivas) y escribe sus versiones exactas y hashes en `uv.lock`.

- **Debes** commitear `uv.lock` al repositorio.
- Garantiza que tu máquina, la de un colaborador y CI instalen **exactamente** las mismas versiones.
- Evita el clásico "en mi máquina funciona".

---

## 7. Variables de entorno y `.env`

El proyecto necesita dos secretos/configs:

- `ANTHROPIC_API_KEY`: la clave de la API de Anthropic.
- `AWS_PROFILE` (o la cadena de credenciales por defecto): para `boto3`.

Se gestionan con un archivo `.env` (que **nunca** se commitea) y un `.env.example` (que sí):

```bash
cp .env.example .env   # luego rellenas tus valores
```

```bash
# .env.example
ANTHROPIC_API_KEY=
AWS_PROFILE=            # o confía en la cadena de credenciales por defecto
```

> ⚠️ **Nunca** hardcodees claves en el código ni las commitees. Añade `.env` al `.gitignore`.

---

## Errores comunes

- ❌ **Commitear `.env`** con secretos. Verifica tu `.gitignore`.
- ❌ **Olvidar commitear `uv.lock`**, rompiendo la reproducibilidad.
- ❌ **Instalar con `pip` global** en vez de usar el entorno de `uv`, mezclando dependencias.
- ❌ **Activar el `.venv` a mano y confundirse**: con `uv run` no hace falta activarlo.

---

## Ejercicios de autoevaluación

1. ¿Qué diferencia hay entre `uv add` y `uv sync`?
2. ¿Por qué se commitea `uv.lock` pero no `.env`?
3. Explica qué hace la línea `aws-ops-assistant = "aws_ops_assistant.cli:app"`.
4. ¿Qué pasa si dos proyectos necesitan versiones distintas de `boto3` y no usas entornos virtuales?
5. Escribe el comando para añadir `pytest` como dependencia de desarrollo.

---

## Fuentes

- [Documentación oficial de `uv`](https://docs.astral.sh/uv/)
- [PEP 621 — Metadata en `pyproject.toml`](https://peps.python.org/pep-0621/)
- [Novedades de Python 3.12](https://docs.python.org/3/whatsnew/3.12.html)
- [The Twelve-Factor App — Config (env vars)](https://12factor.net/config)
