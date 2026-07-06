# 03 · CLI con `typer` y salida con `rich`

## Objetivos de aprendizaje

- Construir una interfaz de línea de comandos declarativa con **`typer`**.
- Implementar un **REPL** (bucle interactivo de preguntas y respuestas).
- Mostrar salida enriquecida (colores, tablas, spinners, Markdown) con **`rich`**.
- Entender cómo la CLI se conecta con el entry point de `pyproject.toml`.

---

## 1. ¿Qué es `typer`?

[`typer`](https://typer.tiangolo.com/) es una librería para construir CLIs a partir de **type hints** de Python. Tú declaras funciones con argumentos tipados y `typer` genera automáticamente el parseo de argumentos, la ayuda (`--help`) y la validación.

Ejemplo mínimo:

```python
import typer

app = typer.Typer(help="Asistente conversacional de operaciones AWS.")

@app.command()
def ask(question: str):
    """Hace una única pregunta y muestra la respuesta."""
    print(f"Pregunta recibida: {question}")

if __name__ == "__main__":
    app()
```

El objeto `app` es el que referencia el entry point de `pyproject.toml`:

```toml
[project.scripts]
aws-ops-assistant = "aws_ops_assistant.cli:app"
```

Así, `uv run aws-ops-assistant` invoca `app()`.

---

## 2. Comandos, argumentos y opciones

- **Argumento** (posicional, obligatorio por defecto): `question: str`.
- **Opción** (con `--flag`): se declara con `typer.Option(...)`.

```python
import typer

app = typer.Typer()

@app.command()
def ask(
    question: str = typer.Argument(..., help="Tu pregunta en lenguaje natural."),
    model: str = typer.Option("claude-opus-4-8", help="Modelo de Claude a usar."),
    json_output: bool = typer.Option(False, "--json", help="Salida en JSON estructurado."),
):
    """Hace una pregunta al asistente."""
    ...
```

Esto genera automáticamente:

```bash
uv run aws-ops-assistant ask "¿Qué instancias están detenidas?" --model claude-opus-4-8 --json
uv run aws-ops-assistant ask --help
```

El flag `--json` conecta con el modo de salida estructurada del [tema 14](14-structured-outputs.md) (milestone M4).

---

## 3. El REPL interactivo

El proyecto arranca un **REPL** (Read-Eval-Print Loop): un bucle que lee preguntas, las procesa y muestra la respuesta, manteniendo el historial de conversación (ver [tema 07](07-conversacion-multiturno-y-estado.md)).

```python
import typer
from rich.console import Console

app = typer.Typer()
console = Console()

@app.command()
def repl():
    """Inicia el REPL interactivo."""
    console.print("[bold green]AWS Ops Assistant[/] — escribe 'salir' para terminar.\n")
    history: list[dict] = []

    while True:
        try:
            question = console.input("[bold cyan]tú> [/]")
        except (EOFError, KeyboardInterrupt):
            console.print("\n¡Hasta luego!")
            break

        if question.strip().lower() in {"salir", "exit", "quit"}:
            break

        history.append({"role": "user", "content": question})
        answer = run_agent_loop(history)   # el bucle agéntico del Módulo 4
        history.append({"role": "assistant", "content": answer})
        console.print(f"[bold magenta]asistente>[/] {answer}\n")
```

Detalles importantes:
- Manejar `EOFError`/`KeyboardInterrupt` (Ctrl-D / Ctrl-C) para salir con elegancia.
- Mantener `history` acumulando turnos: la API es sin estado, así que el historial se reenvía cada turno (ver tema 07).

---

## 4. `rich`: salida enriquecida

[`rich`](https://rich.readthedocs.io/) da color, tablas, Markdown, spinners y más a la terminal.

### Consola y color

```python
from rich.console import Console
console = Console()
console.print("[bold red]Error:[/] no se encontraron instancias.")
```

### Tablas (perfectas para listar recursos AWS)

```python
from rich.table import Table
from rich.console import Console

console = Console()

def print_instances(instances: list[dict]) -> None:
    table = Table(title="Instancias EC2")
    table.add_column("ID", style="cyan")
    table.add_column("Estado")
    table.add_column("Tipo")
    for i in instances:
        state = i["State"]["Name"]
        color = "green" if state == "running" else "yellow"
        table.add_row(i["InstanceId"], f"[{color}]{state}[/]", i["InstanceType"])
    console.print(table)
```

### Spinner mientras Claude "piensa" o AWS responde

```python
from rich.console import Console
console = Console()

with console.status("[bold]Consultando AWS...[/]"):
    result = list_ec2_instances(ec2_client)
```

### Renderizar Markdown (las respuestas de Claude suelen venir en Markdown)

```python
from rich.markdown import Markdown
console.print(Markdown(answer))
```

Como el harness/terminal muestra las respuestas del modelo en Markdown, renderizarlas con `rich.markdown.Markdown` hace que listas, tablas y código se vean bien.

---

## 5. Separar presentación de lógica

Regla de diseño clave para que todo sea testeable (ver [tema 02](02-calidad-de-codigo-ruff-pytest-ci.md)):

> La capa de CLic/`rich` **solo presenta**. La lógica (bucle agéntico, herramientas AWS) vive en módulos separados que no importan `typer` ni `rich`.

```
aws_ops_assistant/
├── cli.py          # typer + rich (presentación)
├── agent.py        # bucle agéntico (lógica)
├── tools/          # handlers boto3 (lógica)
│   ├── ec2.py
│   ├── rds.py
│   └── ...
├── redaction.py    # capa de redacción (tema 13)
└── config.py       # carga de env vars / clientes
```

Así puedes testear `agent.py` y `tools/` sin arrancar la CLI.

---

## Errores comunes

- ❌ **Mezclar lógica en `cli.py`**: dificulta los tests y reutilizar la lógica.
- ❌ **No manejar Ctrl-C/Ctrl-D** en el REPL: el programa peta feo al salir.
- ❌ **`print()` crudo en vez de `console.print()`** cuando quieres formato: pierdes color/Markdown.
- ❌ **Imprimir dentro de las funciones de herramienta**: devuelve datos, deja que la capa CLI presente.

---

## Ejercicios de autoevaluación

1. ¿Qué genera `typer` automáticamente a partir de tus type hints?
2. Explica qué es un REPL y por qué necesita mantener `history`.
3. Escribe el código para imprimir una tabla `rich` con dos hallazgos de GuardDuty (id y severidad).
4. ¿Por qué la lógica del bucle agéntico no debería importar `typer`?
5. ¿Cómo conectas la función `app` de Typer con el comando `aws-ops-assistant` de terminal?

---

## Fuentes

- [Documentación de Typer](https://typer.tiangolo.com/)
- [Documentación de Rich](https://rich.readthedocs.io/)
- [Rich — Tables](https://rich.readthedocs.io/en/stable/tables.html)
- [Rich — Markdown](https://rich.readthedocs.io/en/stable/markdown.html)
