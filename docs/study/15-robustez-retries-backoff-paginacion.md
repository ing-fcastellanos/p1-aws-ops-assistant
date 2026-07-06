# 15 · Robustez: reintentos, backoff, paginación y degradación

## Objetivos de aprendizaje

- Entender los **reintentos con backoff exponencial** ante errores transitorios.
- Distinguir errores reintentables de los que no lo son.
- **Paginar** respuestas grandes de AWS con paginators de `boto3`.
- Diseñar una **degradación elegante** (la CLI nunca peta feo).

Este tema es el núcleo del milestone M4 (issues #12 y #13).

---

## 1. Errores transitorios y backoff exponencial

Algunos errores son **transitorios**: reintentar suele resolverlos. Otros no.

| Código | Tipo | ¿Reintentable? |
|---|---|---|
| 429 | rate_limit | ✅ Sí |
| 500 | api_error | ✅ Sí |
| 529 | overloaded | ✅ Sí |
| red / timeout | conexión | ✅ Sí |
| 400 | invalid_request | ❌ No (arregla la petición) |
| 401 | authentication | ❌ No (arregla la clave) |
| 403 | permission | ❌ No (arregla permisos) |
| 404 | not_found | ❌ No |

**Backoff exponencial**: al reintentar, esperas cada vez más (1s, 2s, 4s, 8s...) con un poco de aleatoriedad (*jitter*) para no sincronizar reintentos.

### El SDK ya reintenta

Buena noticia: el SDK de Anthropic **reintenta automáticamente** 429 y 5xx con backoff exponencial (por defecto `max_retries=2`). Solo implementa lógica propia si necesitas más:

```python
client = anthropic.Anthropic(max_retries=5)
# o por request:
client.with_options(max_retries=5, timeout=30.0).messages.create(...)
```

Implementación manual (para entender el patrón):

```python
import time, random, anthropic

def call_with_retry(client, max_retries=5, base=1.0, cap=60.0, **kwargs):
    last = None
    for attempt in range(max_retries):
        try:
            return client.messages.create(**kwargs)
        except anthropic.RateLimitError as e:
            last = e
        except anthropic.APIStatusError as e:
            if e.status_code >= 500:
                last = e
            else:
                raise   # 4xx (salvo 429) no se reintenta
        delay = min(base * (2 ** attempt) + random.uniform(0, 1), cap)
        time.sleep(delay)
    raise last
```

`boto3` también reintenta throttling de AWS por defecto; puedes ajustar el modo (`standard`/`adaptive`) en su configuración.

---

## 2. Paginación de AWS

Las APIs de AWS limitan cuántos resultados devuelven por llamada y usan `NextToken` para pedir la siguiente página. En cuentas grandes, **si no paginas, obtienes resultados incompletos**.

`boto3` ofrece **paginators** que automatizan esto:

```python
def list_all_snapshots(ec2) -> list[dict]:
    paginator = ec2.get_paginator("describe_snapshots")
    snapshots = []
    for page in paginator.paginate(OwnerIds=["self"]):
        snapshots.extend(page["Snapshots"])
    return snapshots
```

Aplícalo también a `describe_instances`, `describe_db_instances`, etc. cuando los volúmenes de datos puedan ser grandes.

---

## 3. Casos borde (edge cases)

El milestone M4 pide manejar respuestas vacías, paginación y throttling. Ejemplos:

- **Respuesta vacía**: no hay instancias / no hay hallazgos. No es error: devuélvelo claramente (`[]` o un mensaje *"no se encontraron..."*), y deja que el modelo lo comunique.
- **Sin detector de GuardDuty**: `list_detectors` vacío → devuelve `[]` con una nota.
- **Throttling de AWS** (`ThrottlingException`): confía en el reintento de `boto3` o añade el tuyo.
- **Región sin recursos**: resultado vacío, no error.

```python
findings = list_guardduty_findings(gd)
if not findings:
    return "No se encontraron hallazgos de GuardDuty en el periodo consultado."
```

---

## 4. Degradación elegante

**Validación de M4**: *cortar la red a mitad de una llamada; la CLI debe fallar con elegancia.* Es decir, nunca una traza cruda en la cara del usuario.

Patrón: captura errores en el borde (la CLI) y muestra un mensaje claro:

```python
import anthropic

def safe_run(fn):
    try:
        return fn()
    except anthropic.APIConnectionError:
        console.print("[red]Sin conexión con la API. Revisa tu red e inténtalo de nuevo.[/]")
    except anthropic.RateLimitError:
        console.print("[yellow]Límite de peticiones alcanzado. Espera unos segundos.[/]")
    except anthropic.AuthenticationError:
        console.print("[red]Clave de API inválida. Revisa ANTHROPIC_API_KEY.[/]")
    except Exception as e:
        console.print(f"[red]Ocurrió un error inesperado:[/] {e}")
    return None
```

Recuerda la separación de capas:
- **Errores de herramienta** (`boto3` falla) → se devuelven como `tool_result` con `is_error` y el bucle sigue ([tema 11](11-tool-calls-paralelas-y-manejo-de-errores.md)).
- **Errores de la API/red** → reintentos + degradación elegante en el borde.

---

## Errores comunes

- ❌ **Reintentar errores 4xx** (400/401/403): no son transitorios; reintentar no ayuda.
- ❌ **Reintentar sin backoff**: martilleas el servicio y empeoras el rate limit.
- ❌ **No paginar** en cuentas grandes → datos incompletos que parecen correctos.
- ❌ **Dejar que una traza cruda llegue al usuario**.
- ❌ **Reimplementar reintentos** que el SDK ya hace, sin necesidad.

---

## Ejercicios de autoevaluación

1. Clasifica estos códigos como reintentables o no: 429, 400, 529, 403.
2. ¿Qué es el backoff exponencial y por qué se añade jitter?
3. ¿Qué hace el SDK de Anthropic por defecto ante un 429?
4. Escribe el código para paginar `describe_instances`.
5. ¿En qué se diferencia manejar un error de herramienta de un error de la API?

---

## Fuentes

- [Anthropic — Errores y reintentos](https://platform.claude.com/docs/en/api/errors)
- [Anthropic — Rate limits](https://platform.claude.com/docs/en/api/rate-limits)
- [`boto3` — paginators](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/paginators.html)
- [`boto3` — retries](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/retries.html)
- [AWS — Exponential backoff and jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)
