# 02 · Calidad de código: `ruff`, `pytest` y CI

## Objetivos de aprendizaje

- Configurar y usar **`ruff`** para linting y formateo.
- Escribir tests con **`pytest`**: estructura, fixtures, `assert`, parametrización.
- **Mockear** servicios externos (la API de Anthropic y `boto3`) para no gastar dinero ni tocar AWS real en los tests.
- Montar **CI con GitHub Actions** para correr lint + tests en cada push/PR.

---

## 1. Por qué la calidad importa desde el día 1

El proyecto adopta "hábitos de producción desde el día 1". La idea: los tests, el linting y la CI no son un lujo del final, son parte del ciclo. Cada milestone cierra con **tests en verde**.

Tres herramientas, tres roles:

| Herramienta | Rol | Pregunta que responde |
|---|---|---|
| `ruff` | Linter + formateador | ¿El código está limpio y consistente? |
| `pytest` | Framework de tests | ¿El código hace lo que debe? |
| GitHub Actions | CI | ¿Sigue funcionando en un entorno limpio, en cada cambio? |

---

## 2. `ruff`: linting y formateo

[`ruff`](https://docs.astral.sh/ruff/) es un linter y formateador de Python en Rust, muy rápido. Reemplaza a `flake8`, `isort`, `black` y muchos plugins.

```bash
uv run ruff check .        # linting: detecta problemas
uv run ruff check . --fix  # arregla automáticamente lo que puede
uv run ruff format .       # formatea el código (estilo consistente)
```

Configuración típica en `pyproject.toml`:

```toml
[tool.ruff]
line-length = 100
target-version = "py312"

[tool.ruff.lint]
# Selecciona familias de reglas: errores (E), pyflakes (F),
# imports (I), bugbear (B), upgrade de sintaxis (UP)
select = ["E", "F", "I", "B", "UP"]
```

**Linter vs formateador:**
- El **linter** detecta problemas *lógicos y de estilo* (variables sin usar, imports rotos, comparaciones sospechosas).
- El **formateador** reescribe el código para que tenga un estilo *visual* uniforme (comillas, sangría, saltos de línea), eliminando debates de estilo.

---

## 3. `pytest`: fundamentos

[`pytest`](https://docs.pytest.org/) descubre y ejecuta tests automáticamente. Convenciones:

- Archivos que empiezan por `test_` (p. ej. `test_tools.py`).
- Funciones que empiezan por `test_`.
- Se usa el `assert` de Python; `pytest` lo intercepta y muestra un diff útil al fallar.

```python
# tests/test_snapshots.py
from aws_ops_assistant.tools import latest_snapshot_age

def test_no_snapshots_returns_none():
    assert latest_snapshot_age([]) is None

def test_picks_most_recent():
    snaps = [{"StartTime": "2026-06-01"}, {"StartTime": "2026-07-01"}]
    assert latest_snapshot_age(snaps) is not None
```

```bash
uv run pytest              # corre todos los tests
uv run pytest -v           # verboso
uv run pytest tests/test_snapshots.py::test_picks_most_recent  # uno solo
```

### Parametrización

Evita repetir el mismo test con distintos datos:

```python
import pytest

@pytest.mark.parametrize("severity,expected", [
    (2.0, "low"),
    (5.0, "medium"),
    (8.0, "high"),
])
def test_severity_bucket(severity, expected):
    assert severity_bucket(severity) == expected
```

### Fixtures

Una **fixture** prepara datos o estado reutilizable para varios tests:

```python
import pytest

@pytest.fixture
def sample_instances():
    return [
        {"InstanceId": "i-1", "State": {"Name": "running"}, "InstanceType": "t3.micro"},
        {"InstanceId": "i-2", "State": {"Name": "stopped"}, "InstanceType": "t3.small"},
    ]

def test_counts_running(sample_instances):
    running = [i for i in sample_instances if i["State"]["Name"] == "running"]
    assert len(running) == 1
```

---

## 4. Mockear servicios externos (crítico)

**Problema**: los tests no deben llamar a la API real de Anthropic (cuesta dinero, es lento, no determinista) ni a AWS real (requiere credenciales, toca recursos). **Solución**: mockear.

### Mockear `boto3` con un stub manual o `botocore.stub`

Opción A — inyección de dependencias (recomendada por su simplicidad):

```python
# El handler recibe el cliente boto3 como argumento → en tests pasas uno falso.
def list_ec2_instances(ec2_client) -> list[dict]:
    resp = ec2_client.describe_instances()
    return [i for r in resp["Reservations"] for i in r["Instances"]]

# tests/test_ec2.py
from unittest.mock import MagicMock

def test_list_ec2_instances():
    fake = MagicMock()
    fake.describe_instances.return_value = {
        "Reservations": [{"Instances": [{"InstanceId": "i-1"}]}]
    }
    result = list_ec2_instances(fake)
    assert result == [{"InstanceId": "i-1"}]
    fake.describe_instances.assert_called_once()
```

Opción B — `botocore.stub.Stubber`, que valida que la respuesta falsa tenga la forma que `boto3` espera:

```python
import boto3
from botocore.stub import Stubber

def test_with_stubber():
    ec2 = boto3.client("ec2", region_name="us-east-1")
    with Stubber(ec2) as stub:
        stub.add_response("describe_instances",
                          {"Reservations": [{"Instances": [{"InstanceId": "i-1"}]}]})
        result = list_ec2_instances(ec2)
    assert result[0]["InstanceId"] == "i-1"
```

> Alternativa popular: la librería [`moto`](https://docs.getmoto.org/), que simula servicios AWS completos en memoria.

### Mockear el cliente de Anthropic

```python
from unittest.mock import MagicMock

def test_agent_loop_stops_on_end_turn():
    fake_client = MagicMock()
    fake_client.messages.create.return_value = MagicMock(
        stop_reason="end_turn",
        content=[MagicMock(type="text", text="Todo bien.")],
    )
    # ... invocas tu bucle con fake_client y verificas la salida
```

La lección de diseño: **si tus funciones reciben sus dependencias (clientes) como argumentos, testearlas es trivial.**

---

## 5. CI con GitHub Actions

CI (Integración Continua) ejecuta lint + tests automáticamente en cada push/PR, en un entorno limpio. El badge de CI del README apunta a esto.

`.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install uv
        uses: astral-sh/setup-uv@v3

      - name: Set up Python
        run: uv python install 3.12

      - name: Install dependencies
        run: uv sync --all-extras

      - name: Lint
        run: uv run ruff check .

      - name: Format check
        run: uv run ruff format --check .

      - name: Tests
        run: uv run pytest
```

Puntos clave:
- **Entorno limpio**: CI parte de cero, así detecta dependencias faltantes que en tu máquina "ya estaban".
- **En cada PR**: nada se mergea sin pasar lint + tests.
- **No necesita secretos** para tests unitarios porque todo está mockeado (ver sección 4).

---

## Errores comunes

- ❌ **Tests que llaman a servicios reales**: lentos, caros, no deterministas. Mockea siempre.
- ❌ **Acoplar la lógica a un cliente global**: dificulta el testeo. Pasa el cliente como argumento.
- ❌ **Ignorar los avisos de `ruff`** en vez de arreglarlos o suprimirlos justificadamente.
- ❌ **CI que pasa en tu máquina pero falla en Actions** por dependencias no declaradas en `pyproject.toml`.

---

## Ejercicios de autoevaluación

1. ¿Cuál es la diferencia entre lo que arregla `ruff check --fix` y lo que hace `ruff format`?
2. ¿Por qué mockeamos `boto3` y la API de Anthropic en los tests?
3. Escribe una fixture de `pytest` que devuelva una lista de dos snapshots.
4. ¿Por qué CI corre en un entorno limpio y qué clase de bug detecta que tu máquina no?
5. Diseña la firma de una función de herramienta para que sea fácil de testear. ¿Qué recibe como argumento?

---

## Fuentes

- [Documentación de `ruff`](https://docs.astral.sh/ruff/)
- [Documentación de `pytest`](https://docs.pytest.org/)
- [`botocore.stub.Stubber`](https://botocore.amazonaws.com/v1/documentation/api/latest/reference/stubber.html)
- [`moto` — mocking de AWS](https://docs.getmoto.org/)
- [GitHub Actions — quickstart](https://docs.github.com/en/actions/quickstart)
- [`setup-uv` action](https://github.com/astral-sh/setup-uv)
