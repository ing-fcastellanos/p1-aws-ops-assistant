# 09 · Tool use: definiciones con JSON Schema

## Objetivos de aprendizaje

- Entender qué es una **herramienta** (tool) en el contexto de la API de Anthropic.
- Definir herramientas con **JSON Schema** correctamente.
- Aplicar buenas prácticas de diseño de herramientas (nombres, descripciones, cuándo promover a herramienta dedicada).
- Definir las 5 herramientas AWS del proyecto.

---

## 1. ¿Qué es una herramienta?

Una **herramienta** es una función que tú describes al modelo mediante un nombre, una descripción y un esquema de entradas. Claude no ejecuta la herramienta: decide **cuándo** llamarla y **con qué argumentos**, y tu código la ejecuta.

El flujo (que detallas en el [tema 10](10-agent-loop-tool-use.md)):

1. Envías la lista de herramientas junto con la pregunta.
2. Claude responde con un bloque `tool_use` (nombre + argumentos).
3. Tu código ejecuta el handler correspondiente (aquí, una llamada `boto3`).
4. Devuelves el resultado como `tool_result`.
5. Claude formula la respuesta final.

Este es el corazón del milestone M3 y del proyecto entero.

---

## 2. Estructura de una definición de herramienta

Cada herramienta tiene tres campos: `name`, `description` e `input_schema` (un JSON Schema):

```python
{
    "name": "check_snapshot_coverage",
    "description": (
        "Devuelve, para cada instancia EC2 con volúmenes EBS, la edad en días "
        "del snapshot más reciente de cada volumen. Úsala cuando el usuario "
        "pregunte por cobertura de backups o snapshots recientes/faltantes."
    ),
    "input_schema": {
        "type": "object",
        "properties": {
            "max_age_days": {
                "type": "integer",
                "description": "Umbral de antigüedad en días para considerar un snapshot 'reciente'.",
            }
        },
        "required": [],
    },
}
```

El `input_schema` es un **JSON Schema** que describe los parámetros que Claude debe rellenar:
- `type: "object"` en la raíz.
- `properties`: cada parámetro con su `type` y `description`.
- `required`: lista de parámetros obligatorios.
- `enum`: para valores de un conjunto fijo.

---

## 3. JSON Schema: lo esencial

```python
"input_schema": {
    "type": "object",
    "properties": {
        "severity": {
            "type": "string",
            "enum": ["low", "medium", "high"],
            "description": "Severidad mínima de los hallazgos a devolver.",
        },
        "days": {
            "type": "integer",
            "description": "Cuántos días hacia atrás mirar.",
        },
    },
    "required": ["severity"],
}
```

Tipos soportados: `object`, `array`, `string`, `integer`, `number`, `boolean`, `null`. Puedes usar `enum`, `anyOf`, `$ref`, etc.

> **Consejo**: usa `enum` siempre que un parámetro tenga un conjunto fijo de valores válidos (severidades, unidades). Reduce errores de formato.

---

## 4. Buenas prácticas de diseño de herramientas

La calidad de las **descripciones** es lo que más influye en que Claude use bien las herramientas:

1. **Nombres claros y específicos**: `list_ec2_instances`, no `list`. `get_cost_summary`, no `cost`.
2. **Descripciones prescriptivas sobre *cuándo* llamar**, no solo qué hace. Ej: *"Úsala cuando el usuario pregunte por el gasto del mes o costos por servicio."* En modelos recientes, que son más conservadores al llamar herramientas, la condición de disparo en la descripción da un empujón medible.
3. **Describe cada propiedad**: Claude rellena mejor los argumentos si sabe qué significan.
4. **Marca como `required` solo lo verdaderamente obligatorio**; el resto, opcional con valores por defecto en tu handler.
5. **Mantén el conjunto de herramientas enfocado**: demasiadas herramientas confunden al modelo. Las 5 del proyecto son un buen tamaño.

### Herramienta dedicada vs bash genérico

Una decisión de diseño recurrente: ¿das una herramienta genérica (que ejecute cualquier consulta) o herramientas dedicadas? Herramientas **dedicadas** con argumentos tipados permiten a tu harness:

- **Aplicar seguridad**: solo lectura, sin posibilidad de mutar.
- **Validar y redactar** la salida ([tema 13](13-seguridad-iam-y-redaccion.md)).
- **Ejecutar en paralelo** las que son seguras ([tema 11](11-tool-calls-paralelas-y-manejo-de-errores.md)).

Por eso el proyecto expone **5 herramientas dedicadas de solo lectura**, no una herramienta genérica de "ejecuta este `boto3`".

---

## 5. Las 5 herramientas del proyecto

```python
TOOLS = [
    {
        "name": "list_ec2_instances",
        "description": (
            "Lista las instancias EC2 con su estado (running/stopped), tipo y etiquetas. "
            "Úsala cuando el usuario pregunte qué instancias existen, cuáles están "
            "encendidas/detenidas, o por sus tipos/etiquetas."
        ),
        "input_schema": {
            "type": "object",
            "properties": {
                "state": {
                    "type": "string",
                    "enum": ["running", "stopped", "all"],
                    "description": "Filtrar por estado. 'all' para no filtrar.",
                }
            },
            "required": [],
        },
    },
    {
        "name": "check_snapshot_coverage",
        "description": (
            "Para cada instancia, calcula la edad del snapshot EBS más reciente. "
            "Úsala para preguntas sobre backups, cobertura de snapshots o instancias "
            "sin snapshots recientes."
        ),
        "input_schema": {
            "type": "object",
            "properties": {
                "max_age_days": {
                    "type": "integer",
                    "description": "Umbral (días) para considerar un snapshot reciente.",
                }
            },
            "required": [],
        },
    },
    {
        "name": "get_rds_status",
        "description": (
            "Devuelve las instancias RDS con su motor, estado y configuración de "
            "autenticación. Úsala para preguntas sobre bases de datos RDS."
        ),
        "input_schema": {
            "type": "object",
            "properties": {
                "db_instance_identifier": {
                    "type": "string",
                    "description": "Identificador de una instancia RDS concreta (opcional).",
                }
            },
            "required": [],
        },
    },
    {
        "name": "list_guardduty_findings",
        "description": (
            "Lista hallazgos recientes de GuardDuty filtrados por severidad. "
            "Úsala para preguntas de seguridad, amenazas o hallazgos recientes."
        ),
        "input_schema": {
            "type": "object",
            "properties": {
                "min_severity": {
                    "type": "string",
                    "enum": ["low", "medium", "high"],
                    "description": "Severidad mínima a incluir.",
                },
                "days": {
                    "type": "integer",
                    "description": "Ventana temporal en días.",
                },
            },
            "required": [],
        },
    },
    {
        "name": "get_cost_summary",
        "description": (
            "Devuelve el gasto del mes hasta la fecha, desglosado por servicio AWS. "
            "Úsala para preguntas sobre costos o facturación del mes en curso."
        ),
        "input_schema": {
            "type": "object",
            "properties": {},
            "required": [],
        },
    },
]
```

Cada `name` se corresponde con un handler `boto3` ([tema 12](12-aws-boto3-servicios.md)).

---

## 6. Strict tool use (opcional, avanzado)

Puedes garantizar que los argumentos cumplan exactamente tu esquema con `strict: true` en la definición de la herramienta (requiere `additionalProperties: false` y `required`). Útil cuando necesitas validez estricta de los argumentos:

```python
{
    "name": "get_rds_status",
    "strict": True,
    "input_schema": {
        "type": "object",
        "properties": {"db_instance_identifier": {"type": "string"}},
        "required": ["db_instance_identifier"],
        "additionalProperties": False,
    },
}
```

Para la v1 no es imprescindible, pero conviene conocerlo.

---

## Errores comunes

- ❌ **Descripciones vagas** ("obtiene datos"): Claude no sabrá cuándo usar la herramienta.
- ❌ **No describir las propiedades**: argumentos mal rellenados.
- ❌ **Marcar todo como `required`**: reduce flexibilidad; deja opcionales con defaults en el handler.
- ❌ **Demasiadas herramientas**: confunde al modelo; mantén el set enfocado.
- ❌ **Una herramienta genérica de "ejecuta cualquier `boto3`"**: rompe el modelo de seguridad de solo lectura.

---

## Ejercicios de autoevaluación

1. ¿Quién ejecuta la herramienta: Claude o tu código?
2. ¿Por qué las descripciones deben decir *cuándo* llamar y no solo *qué* hace la herramienta?
3. Escribe el `input_schema` de una herramienta con un parámetro `region` obligatorio de tipo string.
4. ¿Por qué el proyecto usa herramientas dedicadas en lugar de una genérica?
5. ¿Para qué sirve `enum` en un parámetro?

---

## Fuentes

- [Anthropic — Tool use overview](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- [Anthropic — Implementar tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/implement-tool-use)
- [JSON Schema — sitio oficial](https://json-schema.org/)
