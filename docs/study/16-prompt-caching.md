# 16 · Prompt caching

## Objetivos de aprendizaje

- Entender qué es el **prompt caching** y por qué ahorra dinero y latencia.
- Comprender la invariante fundamental: el caché es un **match de prefijo**.
- Cachear el `system` prompt y las definiciones de herramientas del proyecto.
- Verificar los aciertos de caché con `usage`.

Este tema abre el milestone M5 (issue #14).

---

## 1. ¿Qué es y por qué importa?

En cada turno reenvías `tools` + `system` + `messages` ([tema 07](07-conversacion-multiturno-y-estado.md)). Gran parte de eso (el `system` prompt, las 5 definiciones de herramientas) **no cambia** entre turnos, pero lo pagas una y otra vez.

El **prompt caching** guarda el resultado de procesar un prefijo estable del prompt. En requests siguientes, ese prefijo se lee del caché a ~0.1× del precio de entrada, en vez del precio completo.

- **Ahorro**: hasta ~90% en la parte cacheada.
- **Latencia**: menos trabajo de prefill → respuestas más rápidas.

---

## 2. La invariante: match de prefijo

> El prompt caching es un **match de prefijo**. Cualquier cambio de un solo byte en el prefijo invalida el caché de todo lo que viene después.

El orden de render es: `tools` → `system` → `messages`. Por eso:

- Contenido **estable** debe ir **primero** (tools + system).
- Contenido **volátil** (la pregunta del usuario, timestamps) va al final.
- Si metes algo que cambia cada request (fecha, UUID) al principio del `system`, **nunca** habrá acierto de caché.

---

## 3. Cachear en este proyecto

El candidato ideal: poner un breakpoint de caché sobre las definiciones de herramientas + el `system` prompt (que son estables). Como `tools` se renderiza antes que `system`, marcar el último bloque de `system` cachea ambos juntos.

### Caché automático (lo más simple)

```python
response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=16000,
    cache_control={"type": "ephemeral"},   # cachea el último bloque cacheable
    system=SYSTEM_PROMPT,
    tools=TOOLS,
    messages=messages,
)
```

### Control manual (fino)

```python
response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=16000,
    system=[
        {
            "type": "text",
            "text": SYSTEM_PROMPT,
            "cache_control": {"type": "ephemeral"},   # marca el final del prefijo estable
        }
    ],
    tools=TOOLS,
    messages=messages,
)
```

- TTL por defecto: 5 minutos. Para 1 hora: `{"type": "ephemeral", "ttl": "1h"}`.
- Máximo 4 breakpoints por request.
- El prefijo mínimo cacheable ronda los 1024–4096 tokens según modelo; prefijos más cortos no se cachean (silenciosamente).

---

## 4. Verificar los aciertos

El objeto `usage` reporta la actividad de caché:

```python
print(response.usage.cache_creation_input_tokens)  # tokens escritos al caché (~1.25×)
print(response.usage.cache_read_input_tokens)      # tokens leídos del caché (~0.1×)
print(response.usage.input_tokens)                 # tokens sin cachear (precio completo)
```

Si `cache_read_input_tokens` es **cero** en requests repetidos con el mismo prefijo, hay un **invalidador silencioso**. Sospechosos habituales:

- `datetime.now()` / UUID en el `system` prompt.
- `json.dumps()` sin `sort_keys=True` (orden no determinista).
- El conjunto de `tools` cambiando entre requests.

**Regla del proyecto**: mide el ahorro. La validación de M5 pide *medir* cuánto ahorras con caching, no solo activarlo.

---

## 5. Reglas de diseño para no romper el caché

1. **`system` prompt congelado**: no interpoles fecha/usuario/modo dentro de él. Inyecta lo dinámico más adelante en `messages`.
2. **`tools` deterministas**: mismo orden siempre (ordénalas por nombre). Añadir/quitar/reordenar una herramienta invalida todo el caché.
3. **No cambies de modelo a mitad de conversación**: los cachés son por modelo.
4. **Serializa de forma determinista**: `json.dumps(..., sort_keys=True)`.

---

## 6. Economía

- Lectura de caché: ~0.1× del precio de entrada.
- Escritura de caché: ~1.25× (TTL 5 min) o ~2× (TTL 1 hora).
- **Punto de equilibrio** (TTL 5 min): con 2 requests que compartan prefijo ya sale a cuenta.

Para una sesión de REPL, donde el `system` + `tools` se reenvía en cada turno, el caching es una victoria clara.

---

## Errores comunes

- ❌ **Timestamp/UUID en el `system`** → caché nunca acierta.
- ❌ **`tools` en orden no determinista** → invalidación en cada request.
- ❌ **No verificar `cache_read_input_tokens`** y creer que estás cacheando cuando no.
- ❌ **Cachear un prefijo demasiado corto** (por debajo del mínimo): no se cachea.
- ❌ **Activar caching sin medir el ahorro** (M5 pide medirlo).

---

## Ejercicios de autoevaluación

1. Explica la invariante de "match de prefijo" con tus palabras.
2. ¿Qué parte del prompt de este proyecto es la mejor candidata a cachear y por qué?
3. ¿Cómo verificas que el caché está funcionando?
4. Da dos ejemplos de "invalidadores silenciosos".
5. ¿Por qué el orden de `tools` debe ser determinista?

---

## Fuentes

- [Anthropic — Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- [Anthropic — SDK de Python (prompt caching)](https://github.com/anthropics/anthropic-sdk-python)
