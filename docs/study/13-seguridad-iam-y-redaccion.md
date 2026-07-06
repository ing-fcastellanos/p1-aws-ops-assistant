# 13 · Seguridad: IAM de mínimo privilegio y redacción

## Objetivos de aprendizaje

- Diseñar una **política IAM de solo lectura** con mínimo privilegio para las 5 herramientas.
- Entender por qué "solo lectura por diseño" hace seguro apuntar a cuentas reales.
- Implementar una **capa de redacción** para que ningún valor secreto llegue al modelo ni a la terminal.
- Adoptar buenas prácticas de manejo de credenciales.

Este tema completa el milestone M3 (issue #10) y es transversal a todo el proyecto.

---

## 1. Principio de mínimo privilegio

> Da a la aplicación **solo** los permisos que necesita, nada más.

El proyecto es de **solo lectura**: no crea, modifica ni borra nada en AWS. Por tanto, la política IAM debe conceder únicamente las acciones `Describe*`/`List*`/`Get*` de los servicios usados. Con eso:

- Aunque el modelo "alucine" una acción destructiva, **no tiene permiso** para ejecutarla.
- Es seguro apuntar la herramienta a cuentas reales de producción.

La seguridad no depende de que el modelo "se porte bien": depende de que **el permiso no exista**.

---

## 2. La política IAM de solo lectura

Una política ajustada a las 5 herramientas:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EC2ReadOnly",
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances",
        "ec2:DescribeSnapshots",
        "ec2:DescribeVolumes"
      ],
      "Resource": "*"
    },
    {
      "Sid": "RDSReadOnly",
      "Effect": "Allow",
      "Action": ["rds:DescribeDBInstances"],
      "Resource": "*"
    },
    {
      "Sid": "GuardDutyReadOnly",
      "Effect": "Allow",
      "Action": [
        "guardduty:ListDetectors",
        "guardduty:ListFindings",
        "guardduty:GetFindings"
      ],
      "Resource": "*"
    },
    {
      "Sid": "CostExplorerReadOnly",
      "Effect": "Allow",
      "Action": ["ce:GetCostAndUsage"],
      "Resource": "*"
    }
  ]
}
```

Notas:
- Solo acciones de lectura. **Ninguna** `Create*`, `Delete*`, `Modify*`, `Run*`, `Terminate*`.
- `Resource: "*"` es aceptable aquí porque las acciones `Describe*` suelen requerirlo; se puede restringir más con condiciones (por etiqueta, por región) si se desea endurecer.
- Puedes apoyarte en políticas gestionadas de AWS como `ReadOnlyAccess` o las `*ReadOnly` por servicio, pero una política a medida es más ajustada.

### Cómo se usa

Creas un **usuario o rol IAM** con esta política, generas credenciales (o asumes el rol), y configuras `AWS_PROFILE` para que `boto3` las use ([tema 12](12-aws-boto3-servicios.md)).

---

## 3. La capa de redacción

Aunque seas de solo lectura, las respuestas de AWS pueden contener **datos sensibles** que no deberían llegar al modelo ni mostrarse en la terminal:

- IPs públicas/privadas, nombres DNS.
- ARNs completos con IDs de cuenta.
- Etiquetas con información interna.
- En general: cualquier valor que sea un secreto o PII.

**Regla del proyecto**: *las salidas de las herramientas nunca deben incluir valores secretos.* Para Secrets Manager, por ejemplo, solo nombres/metadatos, jamás el valor del secreto.

La **capa de redacción** se aplica a la salida de cada handler *antes* de devolverla como `tool_result`:

```python
import re

ACCOUNT_ID_RE = re.compile(r"\b\d{12}\b")

def redact(obj):
    """Recorre recursivamente la estructura y enmascara datos sensibles."""
    if isinstance(obj, dict):
        return {k: _redact_field(k, v) for k, v in obj.items()}
    if isinstance(obj, list):
        return [redact(x) for x in obj]
    if isinstance(obj, str):
        return ACCOUNT_ID_RE.sub("<ACCOUNT_ID>", obj)
    return obj

SENSITIVE_KEYS = {"PublicIpAddress", "PrivateIpAddress", "PublicDnsName"}

def _redact_field(key, value):
    if key in SENSITIVE_KEYS:
        return "<REDACTED>"
    return redact(value)
```

Y en el bucle, redactas antes de serializar:

```python
result = tool_dispatch(block.name, block.input)
safe_result = redact(result)
tool_results.append({
    "type": "tool_result",
    "tool_use_id": block.id,
    "content": json.dumps(safe_result, default=str),
})
```

### Doble beneficio

La redacción también **reduce tokens** (menos ruido en el prompt → más barato, ver [tema 06](06-tokens-y-ventana-de-contexto.md)). Y al **transformar** las respuestas crudas a estructuras compactas ([tema 12](12-aws-boto3-servicios.md)), ya estás filtrando gran parte de lo innecesario.

---

## 4. Manejo de secretos y credenciales

- **Nunca** hardcodees claves de API ni credenciales de AWS en el código.
- `ANTHROPIC_API_KEY` y `AWS_PROFILE` van en `.env` (no commiteado) ([tema 01](01-python-moderno-y-uv.md)).
- Añade `.env` al `.gitignore`.
- Si usas un rol IAM (en EC2/ECS/Lambda), no necesitas ni claves de larga duración.
- No registres (`log`) argumentos ni respuestas sin redactar.

---

## 5. Superficie de ataque y confianza

Reflexión de diseño: el modelo procesa texto que, en parte, proviene de datos externos (respuestas de AWS, etiquetas puestas por otras personas). Trátalo con la misma prudencia que cualquier entrada no confiable:

- No dejes que el contenido de una etiqueta "reprograme" el comportamiento del asistente (inyección de prompt). El `system` prompt firme y el alcance de solo lectura mitigan el riesgo.
- Como no hay acciones de escritura, el peor caso de una inyección es una respuesta incorrecta, no un daño en la infraestructura.

---

## Errores comunes

- ❌ **Política IAM con permisos de escritura "por si acaso"**: rompe la garantía de seguridad.
- ❌ **Devolver la respuesta cruda de AWS** sin redactar: fuga de IPs, ARNs, cuenta.
- ❌ **Loguear respuestas sin redactar**.
- ❌ **Credenciales hardcodeadas o commiteadas**.
- ❌ **Confiar en que "el modelo no hará nada malo"** en vez de limitar permisos.

---

## Ejercicios de autoevaluación

1. ¿Por qué es seguro apuntar la herramienta a una cuenta AWS de producción?
2. Escribe el `Statement` IAM que permite listar snapshots de EBS.
3. ¿Dónde y cuándo se aplica la capa de redacción en el flujo?
4. Menciona dos beneficios de redactar las salidas, además de la seguridad.
5. ¿Cómo evitas hardcodear las credenciales de AWS y la API key?

---

## Fuentes

- [AWS — Mínimo privilegio (best practices IAM)](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [AWS — Políticas gestionadas `ReadOnlyAccess`](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/ReadOnlyAccess.html)
- [AWS — Estructura de políticas IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html)
- [OWASP — Data redaction / logging](https://owasp.org/www-project-logging/)
