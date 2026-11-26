# Documentación — Proyectos relacionados y su relación

Este documento describe los tres repositorios que componen la **trilogía de auditoría inteligente**, las skills y agentes involucrados, la función que cumple cada uno y cómo se conectan entre sí.

---

## 1. Auditor Técnico con Gemini

**Repositorio:** [snflx/skill-asistente-profesional](https://github.com/snflx/skill-asistente-profesional)
**Eje:** Técnico
**Pregunta que responde:** ¿Está bien construido el sistema?

### Qué es
Una **Skill de Gemini** (`auditor-tecnico-proyectos`) para el ejercicio profesional de Ingeniería de Sistemas/TI. Una Skill no la ejecuta el modelo: es un paquete de conocimiento procedimental que el agente lee y sigue cuando la tarea encaja.

### Skill y componentes
| Componente | Función |
|---|---|
| `SKILL.md` | Flujo de 3 pasos con criterios de término verificables |
| `scripts/escanear_proyecto.py` | Escáner determinista (Python stdlib) que inventaría archivos, líneas por lenguaje, manifiestos y señales de riesgo (`.env` versionado, posibles secretos, TODOs, archivos pesados) |
| `references/checklist-arquitectura.md` | Rúbrica de 8 dimensiones: estructura, dependencias, seguridad, escalabilidad, calidad, observabilidad, documentación y mantenibilidad |
| `assets/plantilla-reporte.md` | Formato de salida: resumen ejecutivo, hallazgos por severidad y plan priorizado |

### Agentes utilizados
- **Gemini / Antigravity:** ejecución y autodescubrimiento de la Skill en el workspace.
- **OpenCode:** construcción de la landing page y la documentación.
- Validación con **`skill-creator`** (`quick_validate.py`) y con **evals** (6 casos: 4 que deben disparar la Skill y 2 que no).

### Función
Invertir el orden clásico de una auditoría: **inventariar con evidencia → evaluar cada dimensión → emitir un informe priorizado** por impacto × esfuerzo. Principio rector: *evidencia sobre opinión*.

### Flujo
1. **Inventaría con evidencia** — ejecuta el escáner y obtiene hechos (`reporte_scan.json`).
2. **Evalúa cada dimensión** — recorre la checklist y puntúa contra el inventario.
3. **Emite el informe** — aplica la plantilla y prioriza por impacto × esfuerzo.

---

## 2. EthicalCheck Web

**Repositorio:** [snflx/EthicalCheck_Web](https://github.com/snflx/EthicalCheck_Web)
**Eje:** Ético
**Pregunta que responde:** ¿Es justo y accesible el sistema?

### Qué es
MVP de **evaluación preliminar de accesibilidad, privacidad/transparencia y lenguaje inclusivo** en una página pública. Presenta puntuaciones auditables, cobertura, evidencia y recomendaciones.

### Componentes técnicos
| Capa | Tecnología | Función |
|---|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS 4 | Interfaz responsive, filtros por categoría/severidad, exportación JSON/CSV |
| Backend | Python 3.12, Flask, Flask-CORS, Pydantic | API versionada para salud, reglas y análisis síncrono |
| Análisis | BeautifulSoup | Auditoría HTML estática: alt, formularios, idioma, jerarquía de encabezados, privacidad |
| Servidor | Waitress | Servidor WSGI multiplataforma |

### Agentes
El agente de IA **no sustituye la auditoría**: es un auditor **por reglas**, no un modelo generativo. Sus decisiones de diseño —cobertura visible, puntuación limitada a 95, reglas no evaluadas declaradas— coinciden con las que exige el Auditor Técnico, y el repositorio es un candidato natural a ser auditado por la Skill.

### Función
Detectar barreras que excluyen a las personas y dejarlas como evidencia accionable. Declara sus límites con honestidad: **no es una certificación WCAG ni una evaluación legal**.

---

## 3. AI Decision Lab

**Repositorio:** [snflx/IA-para-la-detección…](https://github.com/snflx/IA-para-la-detecci-n-y-prevenci-n-de-riesgos-en-sistemas-inform-ticos)
**Eje:** Riesgo
**Pregunta que responde:** ¿Qué tan probable es que falle el sistema?

### Qué es
Landing que **simula** cómo la IA puede apoyar la detección y prevención de riesgos en sistemas informáticos, facilitando la toma de decisiones del ingeniero.

### Componentes técnicos
- **HTML5 + CSS3 + JavaScript vanilla**, sin frameworks, sin backend y sin APIs externas.
- Modelo de análisis por **reglas y puntuación ponderada** sobre 7 variables: errores, utilización de CPU, utilización de memoria, tiempo desde mantenimiento, horas de funcionamiento, usuarios y criticidad.
- Cada variable se normaliza a 0–1; el resultado es un porcentaje de riesgo (0–100) con nivel: bajo, medio, alto o crítico.
- Visualización con medidor circular y barras de contribución por factor.

### Agentes
No es un modelo entrenado con datos reales: es una **simulación académica** y lo declara explícitamente. Su valor está en el flujo de decisión, no en una caja negra. Como los otros dos, es un candidato natural a ser auditado por la Skill.

### Función
Convertir datos operativos dispersos en una **decisión informada**: qué tan probable es que un sistema falle y qué hacer al respecto, dejando claro que **la IA no decide por el ingeniero**.

---

## Cómo se relacionan

Los tres repositorios son **tres ejes de un mismo flujo de evaluación**:

```
Inventariar  →  Auditar (técnico + ético)  →  Medir el riesgo  →  Decidir
   Skill          Auditor + EthicalCheck        AI Decision Lab     Ingeniero
```

| Proyecto | Eje | Pregunta | Aporte |
|---|---|---|---|
| Auditor Técnico (Skill) | Técnica | ¿Está bien construido? | Inventario + rúbrica + informe |
| EthicalCheck Web | Ética | ¿Es justo y accesible? | Accesibilidad, privacidad, lenguaje |
| AI Decision Lab | Riesgo | ¿Qué tan probable es que falle? | Clasificación de riesgo + recomendación |

### Principios compartidos
- **Evidencia auditable:** resultados con cobertura, puntuación y justificación.
- **IA como copiloto:** informa y sugiere; la decisión final es humana.
- **Límites declarados:** ninguno se presenta como certificación ni como modelo entrenado.
- **Código abierto:** licencia MIT.

> **El bucle:** la Skill (IA) puede auditar a los otros dos proyectos (que simulan o implementan IA). Ese bucle —la IA que audita a la IA— es el hilo que une la trilogía.
