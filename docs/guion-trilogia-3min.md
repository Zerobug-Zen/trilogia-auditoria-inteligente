# Guion — La trilogía de auditoría inteligente (3 min)

**Formato:** video corto / presentación
**Duración:** ~3 minutos
**Tono:** técnico y cercano, en primera persona
**Idea central:** tres repositorios que evalúan un sistema informático desde tres ángulos —técnica, ética y riesgo— con la IA como apoyo.

| Escena | Tema | Tiempo |
|---|---|---|
| 0 | Gancho de apertura | 0:00–0:20 |
| 1 | El problema | 0:20–0:40 |
| 2 | Proyecto 1 · Auditor Técnico (Skill + agentes) | 0:40–1:30 |
| 3 | Proyecto 2 · EthicalCheck Web | 1:30–2:00 |
| 4 | Proyecto 3 · AI Decision Lab | 2:00–2:30 |
| 5 | Relación y cierre | 2:30–3:00 |

---

## Escena 0 · Gancho (0:00–0:20)
**Visual:** diagrama de Venn (Técnica · Ética · Riesgo). Texto: "Tres proyectos, una misión".

> Un sistema informático no falla solo por su código: falla por su arquitectura, por decisiones que excluyen a las personas y por riesgos que nadie midió a tiempo. Te presento tres proyectos que cubren esas tres capas y que, juntos, forman una sola idea.

## Escena 1 · El problema (0:20–0:40)
**Visual:** muchos repos, checklists dispersas. Texto: "El criterio varía entre ejecuciones".

> Auditar depende del criterio de quien revisa; y sin evidencia, ese criterio cambia de una vez a otra. La meta es convertir el criterio experto en un procedimiento reproducible que un agente de IA pueda ejecutar y un ingeniero pueda revisar.

## Escena 2 · Auditor Técnico con Gemini (0:40–1:30)
**Repo:** `skill-asistente-profesional`. **Visual:** estructura de la Skill, JSON del escáner e informe de hallazgos.

> El primero es una Skill de Gemini llamada **auditor-tecnico-proyectos**. Una Skill no la ejecuta el modelo: es conocimiento procedimental que el agente lee y sigue cuando la tarea encaja. Incluye un **SKILL.md** con tres pasos, un **escáner determinista en Python** que inventaría archivos y señales de riesgo, una **rúbrica de ocho dimensiones** —estructura, seguridad, escalabilidad, calidad y más— y una **plantilla de informe**.
>
> En el desarrollo participaron los agentes **Gemini** y **Antigravity** para ejecutarla y autodescubrirla, y **OpenCode** para construir la landing; se validó con **skill-creator** y con evals. Su función: inventariar con evidencia, evaluar cada dimensión y emitir un informe priorizado por impacto × esfuerzo.

## Escena 3 · EthicalCheck Web (1:30–2:00)
**Repo:** `EthicalCheck_Web`. **Visual:** interfaz con puntuaciones, filtros y exportación.

> El segundo cambia de ángulo: de lo técnico a lo **ético**. EthicalCheck Web evalúa accesibilidad, privacidad y lenguaje inclusivo de una página pública. No usa un modelo generativo: es un **auditor por reglas**, con backend en **Flask** y BeautifulSoup, y frontend en **React** y TypeScript. Su función: detectar barreras que excluyen a las personas, con puntuaciones auditables y límites declarados: no es una certificación WCAG.

## Escena 4 · AI Decision Lab (2:00–2:30)
**Repo:** `IA-para-la-detección…`. **Visual:** formulario, medidor circular y barras por factor.

> El tercero es el **riesgo operativo**. AI Decision Lab simula cómo la IA apoya la detección y prevención de riesgos. En HTML, CSS y JavaScript, aplica una **puntuación ponderada** sobre usuarios, errores, recursos, mantenimiento y criticidad, y devuelve un nivel de riesgo con recomendación. Tampoco es un modelo entrenado: es transparente por diseño.

## Escena 5 · Relación y cierre (2:30–3:00)
**Visual:** Venn con núcleo "Evaluación integral con IA" y flujo de 4 pasos.

> En conjunto son tres ejes de un mismo flujo: **inventariar, auditar lo técnico y lo ético, medir el riesgo y decidir**. Comparten ADN: evidencia auditable, IA como apoyo y no como reemplazo, límites declarados y licencia MIT. Todo está público en GitHub. Explora los repositorios y ejecuta la Skill sobre tu propio proyecto.

---

## Anexo · Skills y agentes

| Repositorio | Skill / componente | Agente(s) | Función |
|---|---|---|---|
| skill-asistente-profesional | Skill `auditor-tecnico-proyectos`: SKILL.md + escáner Python + rúbrica 8 dimensiones + plantilla | Gemini, Antigravity (ejecución), OpenCode (landing/docs) | Auditoría técnica reproducible con informe priorizado |
| EthicalCheck_Web | Auditor por reglas (Flask + BeautifulSoup + React/TS) | Apoyo de IA en desarrollo; auditable por la Skill | Evaluación ética: accesibilidad, privacidad, lenguaje inclusivo |
| AI Decision Lab | Simulación por reglas y puntuación ponderada (HTML/CSS/JS) | Apoyo de IA en desarrollo; auditable por la Skill | Clasificación de riesgo y recomendación de decisión |

**Nota honesta:** solo el primer repositorio usa un LLM/Skill real; los otros dos son auditores por reglas (no modelos entrenados) y son candidatos naturales a ser auditados por la Skill. Ese bucle —la IA que audita a la IA— es el hilo que los une.
