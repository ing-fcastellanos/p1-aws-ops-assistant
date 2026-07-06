# 05 · Mensajes, roles y `system` prompts

## Objetivos de aprendizaje

- Dominar la estructura de `messages`: roles y bloques de contenido.
- Entender qué es y para qué sirve el **`system` prompt**, y en qué se diferencia de un mensaje de usuario.
- Conocer las reglas de alternancia de roles.
- Entender el papel de `max_tokens` y `stop_reason == "max_tokens"`.

---

## 1. La estructura de `messages`

`messages` es una lista ordenada de turnos. Cada turno tiene:

- `role`: `"user"` o `"assistant"`.
- `content`: un string, o una lista de bloques de contenido.

```python
messages = [
    {"role": "user", "content": "Hola, me llamo Alicia."},
    {"role": "assistant", "content": "¡Hola Alicia! ¿En qué te ayudo?"},
    {"role": "user", "content": "¿Cómo me llamo?"},
]
```

`content` puede ser texto simple o una lista de bloques tipados (texto, imagen, `tool_result`, etc.):

```python
{"role": "user", "content": [
    {"type": "text", "text": "¿Qué instancias hay?"},
]}
```

En este proyecto, los bloques `tool_use` (del asistente) y `tool_result` (del usuario) son centrales — los verás en el Módulo 4.

---

## 2. Reglas de los roles

- El **primer** mensaje debe ser de rol `user`.
- Se permite alternar `user` / `assistant`, pero **también** mensajes consecutivos del mismo rol (la API los combina en un solo turno).
- El rol `assistant` representa lo que dijo Claude en turnos previos; se lo reenvías para dar contexto.

> No existe un rol "tool" propio: los resultados de herramienta se envían como bloques `tool_result` **dentro de un mensaje de rol `user`** (ver [tema 10](10-agent-loop-tool-use.md)).

---

## 3. El `system` prompt

El `system` prompt es una instrucción de alto nivel que define **quién es** el asistente y **cómo debe comportarse**. No es un turno de la conversación; es un parámetro aparte.

```python
response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=1024,
    system=(
        "Eres un asistente de operaciones de AWS. Respondes preguntas sobre "
        "infraestructura consultando herramientas de solo lectura. Sé conciso, "
        "cita los IDs de recursos, y nunca inventes datos: si una herramienta no "
        "devuelve información, dilo claramente."
    ),
    messages=[{"role": "user", "content": "¿Qué instancias están detenidas?"}],
)
```

### `system` vs mensaje de usuario

| | `system` prompt | Mensaje `user` |
|---|---|---|
| **Propósito** | Define comportamiento, rol, reglas globales | Contenido concreto de la conversación / la petición |
| **Persistencia** | Aplica a **toda** la conversación | Es un turno puntual |
| **Autoridad** | Instrucciones "de fábrica" del asistente | Lo que pide el usuario en el momento |
| **Cuándo cambia** | Rara vez (es estable) | En cada turno |

**Regla de oro de la Fase 1** (validación de M1): *saber explicar qué cambia un `system` prompt frente a un mensaje de usuario*. En resumen: el `system` moldea el estilo, las reglas y la "personalidad"; el `user` aporta la petición concreta.

### Buenas prácticas del `system` prompt para este proyecto

- Deja claro que las herramientas son de **solo lectura**.
- Pide que **no invente** datos y que sea explícito cuando no haya información.
- Pide que **cite IDs** de recursos (instancias, snapshots, findings).
- Manténlo **estable**: cambiarlo en cada request rompe el prompt caching ([tema 16](16-prompt-caching.md)).

---

## 4. `max_tokens` y truncamiento

`max_tokens` es **obligatorio**: es el número máximo de tokens de **salida** que permites generar.

- Si el modelo alcanza el límite, para con `stop_reason == "max_tokens"` y la respuesta queda **truncada** a mitad de frase.
- Solución: subir `max_tokens`, o usar streaming para salidas largas ([tema 08](08-streaming.md)).

```python
response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=16000,   # buen valor por defecto para requests no-streaming
    messages=[...],
)

if response.stop_reason == "max_tokens":
    print("⚠️ Respuesta truncada: aumenta max_tokens o usa streaming.")
```

**Valores por defecto sensatos** (regla del proyecto):
- No-streaming: ~`16000` (evita timeouts HTTP del SDK).
- Streaming: ~`64000` (los timeouts no aplican, da margen al modelo).
- Clasificación / salidas cortas: `256` o menos.

> Validación de M1: *saber explicar qué pasa cuando superas `max_tokens`*. Respuesta: la salida se corta con `stop_reason == "max_tokens"`; no es un error, es un tope alcanzado.

---

## 5. Mensajes de sistema a mitad de conversación (avanzado)

Además del `system` de nivel superior, en modelos recientes puedes inyectar instrucciones de operador a mitad de conversación añadiendo un turno `{"role": "system", ...}` dentro de `messages`. Esto es útil para cambios de modo sin invalidar el prompt caching. Es un tema avanzado; para la v1 basta con el `system` de nivel superior.

---

## Errores comunes

- ❌ **Meter datos volátiles en el `system`** (fecha actual, IDs de sesión): rompe el caching y ensucia el prefijo.
- ❌ **Empezar `messages` con rol `assistant`**: da error 400. El primer turno debe ser `user`.
- ❌ **Confundir `system` con el primer mensaje de usuario**: son cosas distintas.
- ❌ **`max_tokens` demasiado bajo**: trunca la respuesta.

---

## Ejercicios de autoevaluación

1. Explica con tus palabras la diferencia entre `system` y un mensaje `user`.
2. ¿Cómo se envían los resultados de una herramienta? ¿Con qué rol?
3. ¿Qué `stop_reason` indica que la salida se truncó y cómo lo resuelves?
4. Escribe un `system` prompt de 3 frases apropiado para AWS Ops Assistant.
5. ¿Por qué conviene mantener el `system` prompt estable?

---

## Fuentes

- [Anthropic — Messages API](https://platform.claude.com/docs/en/api/messages)
- [Anthropic — System prompts](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/system-prompts)
- [Anthropic — Manejo de stop reasons](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons)
