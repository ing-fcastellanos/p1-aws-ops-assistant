# 00 · Introducción y metodología

## Objetivos de aprendizaje

Al terminar este tema serás capaz de:

- Explicar **qué hace** AWS Ops Assistant y **por qué** existe.
- Describir la **arquitectura agéntica** (el bucle de tool use) a alto nivel.
- Entender la **metodología de aprendizaje** spec-driven y por qué se construye sin frameworks.
- Ubicar cada concepto técnico dentro de los 5 milestones del proyecto.

---

## 1. ¿Qué es AWS Ops Assistant?

Es un **asistente conversacional de línea de comandos** (CLI) que responde preguntas en lenguaje natural sobre tu infraestructura de AWS. En lugar de recordar comandos de la CLI de AWS o escribir scripts de `boto3`, preguntas cosas como:

- *"¿Qué instancias EC2 no tienen un snapshot de EBS de los últimos 7 días?"*
- *"¿Cuál es el estado de la instancia RDS de producción?"*
- *"¿Hay hallazgos de GuardDuty de severidad alta esta semana?"*
- *"¿Cuál es mi gasto del mes hasta hoy, por servicio?"*

Y obtienes respuestas respaldadas por llamadas **reales y de solo lectura** a tu cuenta de AWS. La magia está en que Claude (el LLM) decide **qué herramientas llamar** para responder, y tu código las ejecuta contra AWS.

### La idea central en una frase

> Claude no tiene acceso a tu cuenta de AWS. Lo que tiene es una lista de **herramientas** que tú le describes. Cuando le preguntas algo, Claude responde *"llama a esta herramienta con estos argumentos"*, tu programa la ejecuta con `boto3`, le devuelve el resultado, y Claude formula la respuesta final en lenguaje natural.

---

## 2. ¿Por qué este proyecto? (el "por qué" importa)

Este es la **Fase 1 de un recorrido deliberado hacia la ingeniería de IA (AI Engineering)**. La decisión de diseño más importante es:

> Se construye sobre un dominio que el autor ya domina (**AWS + `boto3`**), para que ~100% del esfuerzo de aprendizaje vaya a la **capa de IA** y no al dominio.

Y se construye **directamente sobre el SDK de Anthropic — sin frameworks** (nada de LangChain, LlamaIndex, etc.). El objetivo es entender a fondo las primitivas con las que trabaja un ingeniero de IA todos los días:

`messages` · `system` prompts · tokens y ventana de contexto · streaming · **el bucle de tool use** · salidas estructuradas · manejo de errores y reintentos · prompt caching · control de costos · selección de modelo.

### ¿Por qué sin frameworks?

Los frameworks ocultan las primitivas. Aprender la mecánica cruda del bucle agéntico te da:

- **Modelo mental correcto**: entiendes qué pasa "por debajo" cuando luego uses un framework.
- **Capacidad de depurar**: cuando algo falla, sabes en qué capa mirar.
- **Control fino**: aprobación humana, logging, ejecución condicional de herramientas.

---

## 3. Arquitectura

```
┌──────────┐     ┌──────────────────┐     ┌───────────────┐
│ CLI      │────▶│ Agent loop       │────▶│ Anthropic API │
│ (Typer)  │◀────│ (conversation +  │◀────│ (Claude)      │
└──────────┘     │  tool dispatch)  │     └───────────────┘
                 │        │         │
                 │        ▼         │
                 │  ┌─────────────┐ │
                 │  │ AWS tools   │─┼──▶ boto3 (read-only)
                 │  └─────────────┘ │
                 └──────────────────┘
```

Tres piezas:

1. **CLI (`typer` + `rich`)**: recibe la pregunta del usuario y muestra la respuesta con formato.
2. **Agent loop (bucle agéntico)**: el corazón del sistema. Mantiene la conversación, envía mensajes a Claude, y cuando Claude pide una herramienta, la despacha.
3. **AWS tools (`boto3`)**: funciones de solo lectura que envuelven llamadas a la API de AWS.

El flujo del **bucle de tool use** (que estudiarás en detalle en el Módulo 4):

1. El usuario hace una pregunta.
2. Se envía a Claude junto con la lista de herramientas disponibles.
3. Claude responde con `stop_reason == "tool_use"` y uno o más bloques `tool_use`.
4. El bucle ejecuta los handlers de `boto3` que correspondan.
5. Los resultados se devuelven como bloques `tool_result`.
6. Se repite desde el paso 2 hasta que Claude produce una respuesta final (`stop_reason == "end_turn"`).

---

## 4. El stack tecnológico

| Preocupación | Elección | Por qué |
|---|---|---|
| Lenguaje | Python 3.12+ | Ecosistema de IA y AWS maduro |
| Empaquetado / entorno | [`uv`](https://docs.astral.sh/uv/) | Gestor de paquetes y entornos rápido |
| LLM | [`anthropic`](https://docs.claude.com) SDK (Claude) | La primitiva que se quiere aprender |
| AWS | `boto3` (solo lectura) | SDK oficial de AWS para Python |
| CLI / salida | `typer` + `rich` | CLI declarativa + salida bonita |
| Tests / lint / CI | `pytest` · `ruff` · GitHub Actions | Hábitos de producción desde el día 1 |

Cada elemento del stack tiene su propio tema en este currículo.

---

## 5. Las 5 herramientas de AWS (v1, solo lectura)

| Herramienta | Qué hace | Llamada `boto3` |
|---|---|---|
| `list_ec2_instances` | Lista instancias con estado, tipo, etiquetas | `ec2.describe_instances` |
| `check_snapshot_coverage` | Cobertura de snapshots EBS por instancia (edad del último snapshot) | `ec2.describe_snapshots` |
| `get_rds_status` | Instancias RDS: motor, estado, configuración de auth | `rds.describe_db_instances` |
| `list_guardduty_findings` | Hallazgos recientes de GuardDuty, filtrados por severidad | `guardduty.list_findings` |
| `get_cost_summary` | Costo del mes hasta hoy por servicio | `ce.get_cost_and_usage` |

**Solo lectura por diseño.** La v1 no realiza ninguna escritura/mutación contra AWS, así que es seguro apuntarla a cuentas reales. El acceso se limita mediante una política IAM de mínimo privilegio, y las salidas se redactan para que ningún valor secreto llegue al modelo ni a la terminal.

---

## 6. Metodología: aprendizaje spec-driven, primero el aprendizaje

El repositorio sigue un flujo de trabajo disciplinado:

1. **La especificación primero.** El alcance se define en [`SPEC.md`](../../SPEC.md) antes de escribir código.
2. **Una rama + PR por issue.** Cada descripción de PR explica el concepto con tus propias palabras (**técnica Feynman**). Si no puedes explicarlo, la issue no está terminada.
3. **Claude como tutor, no como autor.** En la Fase 1 tú escribes el código; Claude se usa para explicar, revisar, hacer quizzes y depurar *contigo*, no *por ti*.
4. **Validación en cada milestone**: tests automatizados + un auto-quiz + un documento de aprendizajes.
5. **Fuente de verdad primaria**: la documentación oficial de Anthropic ([docs.claude.com](https://docs.claude.com)).

### La técnica Feynman en 4 pasos

1. Elige el concepto.
2. Explícalo como si se lo enseñaras a alguien sin conocimientos.
3. Identifica dónde te trabas o usas jerga que no puedes justificar.
4. Vuelve a la fuente, refina y simplifica.

---

## 7. Los 5 milestones

| Milestone | Foco | Conceptos clave |
|---|---|---|
| **M1** | Setup + primera llamada a la API | scaffolding, CI, `messages`, system prompts, tokens, ventana de contexto |
| **M2** | Conversación multi-turno + streaming | estado de conversación, streaming, recorte de historia |
| **M3** ⭐ | Tool use con `boto3` (núcleo) | definiciones JSON Schema, el bucle de tool use, llamadas paralelas, recuperación de errores, IAM + redacción |
| **M4** | Salidas estructuradas + robustez | JSON confiable, reintentos/backoff, paginación, degradación elegante |
| **M5** | Caching, control de costos y pulido | prompt caching, rastreo de costos por sesión, comparación de modelos, docs finales |

Este temario está ordenado para acompañar esa progresión.

---

## 8. Definición de "terminado" (del proyecto)

- [ ] Las 5 herramientas funcionando contra una cuenta real de AWS con una política IAM de solo lectura.
- [ ] Suite de tests en verde en CI.
- [ ] README con arquitectura y una demo.
- [ ] 5 documentos de aprendizaje (`docs/learnings/m1..m5.md`).
- [ ] Poder explicar todo el bucle de tool use en una pizarra, sin notas.

El último punto es el más revelador: el objetivo real no es "que funcione", sino **entenderlo lo suficiente para enseñarlo**.

---

## Errores comunes / mentalidad

- ❌ **Pensar que Claude "ejecuta" tus herramientas.** No lo hace. Claude solo *pide* que se ejecuten; tu código las ejecuta. Esta distinción es la base de la seguridad del sistema.
- ❌ **Saltarse el "por qué".** El proyecto premia entender, no solo hacer funcionar. Si copias código sin poder explicarlo, no cumpliste el objetivo.
- ❌ **Añadir un framework "para ir más rápido".** Va en contra del propósito de la Fase 1.

---

## Ejercicios de autoevaluación

1. Explica, en 3 frases, qué pasa entre que escribes una pregunta y ves la respuesta.
2. ¿Por qué el sistema es seguro para apuntar a cuentas AWS reales?
3. ¿Qué significa "sin estado" en el contexto del bucle agéntico? (adelanto del Módulo 3).
4. ¿Por qué construir sobre un dominio que ya dominas acelera el aprendizaje de IA?
5. Enumera las 5 herramientas y su llamada `boto3` correspondiente.

---

## Fuentes

- [`README.md`](../../README.md) y [`SPEC.md`](../../SPEC.md) del proyecto.
- [Documentación de Anthropic — Overview](https://platform.claude.com/docs/en/overview)
- [Building effective agents (Anthropic)](https://www.anthropic.com/research/building-effective-agents) — marco mental de cuándo un agente aporta valor.
- [The Feynman Technique](https://fs.blog/feynman-technique/)
