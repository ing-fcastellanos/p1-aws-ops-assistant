# 12 · AWS, `boto3` y los servicios del proyecto

## Objetivos de aprendizaje

- Entender `boto3`, los clientes de servicio y la **cadena de credenciales**.
- Implementar los handlers de los 5 servicios: EC2, EBS (snapshots), RDS, GuardDuty, Cost Explorer.
- Transformar respuestas crudas de AWS en datos limpios para el modelo.
- Entender regiones y paginación (introducción; ver [tema 15](15-robustez-retries-backoff-paginacion.md)).

---

## 1. `boto3` en 2 minutos

[`boto3`](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html) es el SDK oficial de AWS para Python. Creas un **cliente** por servicio y llamas a métodos que envuelven la API de AWS:

```python
import boto3

ec2 = boto3.client("ec2", region_name="us-east-1")
resp = ec2.describe_instances()
```

Cada respuesta es un `dict` anidado que refleja el JSON de la API de AWS.

### La cadena de credenciales

`boto3` busca credenciales en este orden (simplificado):

1. Variables de entorno (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`).
2. Perfil de `~/.aws/credentials` (seleccionado por `AWS_PROFILE`).
3. Rol de IAM (si corres en EC2/ECS/Lambda con un rol asociado).

El proyecto usa `AWS_PROFILE` o la cadena por defecto — **nunca** credenciales hardcodeadas. Con solo lectura basta ([tema 13](13-seguridad-iam-y-redaccion.md)).

```python
# Un cliente por servicio, todos en la misma región configurada
import boto3, os

session = boto3.Session(profile_name=os.getenv("AWS_PROFILE"))
region = os.getenv("AWS_REGION", "us-east-1")

clients = {
    "ec2": session.client("ec2", region_name=region),
    "rds": session.client("rds", region_name=region),
    "guardduty": session.client("guardduty", region_name=region),
    "ce": session.client("ce", region_name="us-east-1"),  # Cost Explorer es global (us-east-1)
}
```

---

## 2. Diseño de un handler

Cada handler:
1. Recibe el **cliente `boto3` como argumento** (para poder mockearlo en tests, [tema 02](02-calidad-de-codigo-ruff-pytest-ci.md)).
2. Llama a la API de AWS.
3. **Transforma** la respuesta cruda en algo limpio y compacto (menos tokens, menos ruido para el modelo).
4. Devuelve datos serializables (no imprime nada).

---

## 3. `list_ec2_instances` → `ec2.describe_instances`

```python
def list_ec2_instances(ec2, state: str = "all") -> list[dict]:
    resp = ec2.describe_instances()
    instances = []
    for reservation in resp["Reservations"]:
        for inst in reservation["Instances"]:
            name = _tag(inst.get("Tags", []), "Name")
            instances.append({
                "id": inst["InstanceId"],
                "state": inst["State"]["Name"],
                "type": inst["InstanceType"],
                "name": name,
            })
    if state != "all":
        instances = [i for i in instances if i["state"] == state]
    return instances

def _tag(tags: list[dict], key: str) -> str | None:
    return next((t["Value"] for t in tags if t["Key"] == key), None)
```

Nota cómo se **aplana** la estructura anidada (`Reservations` → `Instances`) y se queda solo con lo relevante.

---

## 4. `check_snapshot_coverage` → `ec2.describe_snapshots`

La pregunta estrella del proyecto: *"¿qué instancias no tienen snapshot de los últimos 7 días?"* Requiere cruzar volúmenes con snapshots:

```python
from datetime import datetime, timezone

def check_snapshot_coverage(ec2, max_age_days: int = 7) -> list[dict]:
    # Snapshots propiedad de esta cuenta
    snaps = ec2.describe_snapshots(OwnerIds=["self"])["Snapshots"]

    # Snapshot más reciente por volumen
    latest_by_volume: dict[str, datetime] = {}
    for s in snaps:
        vol = s["VolumeId"]
        start = s["StartTime"]
        if vol not in latest_by_volume or start > latest_by_volume[vol]:
            latest_by_volume[vol] = start

    now = datetime.now(timezone.utc)
    report = []
    for inst in ec2.describe_instances()["Reservations"]:
        for i in inst["Instances"]:
            for bdm in i.get("BlockDeviceMappings", []):
                vol = bdm.get("Ebs", {}).get("VolumeId")
                if not vol:
                    continue
                latest = latest_by_volume.get(vol)
                age_days = (now - latest).days if latest else None
                report.append({
                    "instance_id": i["InstanceId"],
                    "volume_id": vol,
                    "latest_snapshot_age_days": age_days,
                    "covered": age_days is not None and age_days <= max_age_days,
                })
    return report
```

---

## 5. `get_rds_status` → `rds.describe_db_instances`

```python
def get_rds_status(rds, db_instance_identifier: str | None = None) -> list[dict]:
    kwargs = {}
    if db_instance_identifier:
        kwargs["DBInstanceIdentifier"] = db_instance_identifier
    resp = rds.describe_db_instances(**kwargs)
    return [
        {
            "id": db["DBInstanceIdentifier"],
            "engine": db["Engine"],
            "status": db["DBInstanceStatus"],
            "iam_auth_enabled": db.get("IAMDatabaseAuthenticationEnabled", False),
            "publicly_accessible": db.get("PubliclyAccessible", False),
        }
        for db in resp["DBInstances"]
    ]
```

---

## 6. `list_guardduty_findings` → `guardduty.list_findings`

GuardDuty es un servicio de detección de amenazas. Requiere primero el `DetectorId`:

```python
SEVERITY_FLOOR = {"low": 1.0, "medium": 4.0, "high": 7.0}

def list_guardduty_findings(gd, min_severity: str = "low", days: int = 7) -> list[dict]:
    detectors = gd.list_detectors()["DetectorIds"]
    if not detectors:
        return []
    detector_id = detectors[0]

    floor = SEVERITY_FLOOR[min_severity]
    finding_ids = gd.list_findings(
        DetectorId=detector_id,
        FindingCriteria={"Criterion": {"severity": {"Gte": floor}}},
    )["FindingIds"]

    if not finding_ids:
        return []

    findings = gd.get_findings(DetectorId=detector_id, FindingIds=finding_ids)["Findings"]
    return [
        {
            "id": f["Id"],
            "type": f["Type"],
            "severity": f["Severity"],
            "title": f.get("Title"),
        }
        for f in findings
    ]
```

> `list_findings` devuelve solo IDs; hay que llamar a `get_findings` para el detalle.

---

## 7. `get_cost_summary` → `ce.get_cost_and_usage`

Cost Explorer da el gasto por servicio. El cliente `ce` vive en `us-east-1`:

```python
from datetime import date

def get_cost_summary(ce) -> list[dict]:
    today = date.today()
    start = today.replace(day=1).isoformat()   # primer día del mes
    end = today.isoformat()                      # hoy

    resp = ce.get_cost_and_usage(
        TimePeriod={"Start": start, "End": end},
        Granularity="MONTHLY",
        Metrics=["UnblendedCost"],
        GroupBy=[{"Type": "DIMENSION", "Key": "SERVICE"}],
    )
    groups = resp["ResultsByTime"][0]["Groups"]
    return [
        {
            "service": g["Keys"][0],
            "amount": float(g["Metrics"]["UnblendedCost"]["Amount"]),
            "unit": g["Metrics"]["UnblendedCost"]["Unit"],
        }
        for g in groups
    ]
```

---

## 8. Regiones y paginación (adelanto)

- **Regiones**: la mayoría de servicios son regionales; Cost Explorer es global (`us-east-1`). Configura la región desde `AWS_REGION`.
- **Paginación**: algunas APIs devuelven resultados en páginas (`NextToken`). Para cuentas grandes hay que paginar. `boto3` ofrece **paginators**. Se cubre en el [tema 15](15-robustez-retries-backoff-paginacion.md).

---

## Errores comunes

- ❌ **Devolver la respuesta cruda de AWS al modelo**: mucho ruido, muchos tokens, y posible fuga de datos sensibles. Transforma y redacta ([tema 13](13-seguridad-iam-y-redaccion.md)).
- ❌ **Hardcodear credenciales** en vez de usar la cadena de credenciales.
- ❌ **Cliente `boto3` global no inyectable**: dificulta los tests.
- ❌ **Olvidar que `list_findings` solo da IDs** (falta `get_findings`).
- ❌ **No paginar** en cuentas grandes: resultados incompletos.

---

## Ejercicios de autoevaluación

1. ¿En qué orden busca `boto3` las credenciales?
2. ¿Por qué los handlers reciben el cliente `boto3` como argumento?
3. ¿Por qué transformas la respuesta cruda antes de devolverla al modelo?
4. ¿Qué dos llamadas necesita GuardDuty para obtener el detalle de los hallazgos?
5. ¿En qué región vive el cliente de Cost Explorer y por qué?

---

## Fuentes

- [`boto3` — documentación](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html)
- [`boto3` — credenciales](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/credentials.html)
- [EC2 `describe_instances`](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/ec2/client/describe_instances.html)
- [Cost Explorer `get_cost_and_usage`](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/ce/client/get_cost_and_usage.html)
- [GuardDuty — documentación](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/guardduty.html)
