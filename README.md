# Trilogía de Auditoría Inteligente

Landing page y documentación que explican la relación entre **tres proyectos de [snflx](https://github.com/snflx)** que evalúan un sistema informático desde tres ángulos complementarios: **técnica, ética y riesgo**, con la inteligencia artificial como apoyo a la decisión del ingeniero.

> Un sistema no falla solo por su código: falla por su arquitectura, por decisiones que excluyen a las personas y por riesgos que nadie midió a tiempo. Estos tres repositorios cubren cada una de esas capas.

---

## Los tres proyectos

| Proyecto | Eje | Pregunta que responde | Repositorio |
|---|---|---|---|
| **Auditor Técnico con Gemini** | Técnica | ¿Está bien construido? | [skill-asistente-profesional](https://github.com/snflx/skill-asistente-profesional) |
| **EthicalCheck Web** | Ética | ¿Es justo y accesible? | [EthicalCheck_Web](https://github.com/snflx/EthicalCheck_Web) |
| **AI Decision Lab** | Riesgo | ¿Qué tan probable es que falle? | [IA-para-la-detección…](https://github.com/snflx/IA-para-la-detecci-n-y-prevenci-n-de-riesgos-en-sistemas-inform-ticos) |

### 1. Auditor Técnico con Gemini — eje técnico
Skill de Gemini (`auditor-tecnico-proyectos`) que automatiza la auditoría técnica de proyectos de software: **inventaría con evidencia**, **evalúa con una rúbrica de 8 dimensiones** y **emite un informe priorizado** por impacto × esfuerzo. Participaron los agentes Gemini, Antigravity y OpenCode; se validó con `skill-creator` y con evals.

### 2. EthicalCheck Web — eje ético
MVP de evaluación preliminar de **accesibilidad, privacidad/transparencia y lenguaje inclusivo** de una página pública. Auditor **por reglas** (no un modelo generativo) con backend Flask + BeautifulSoup y frontend React + TypeScript. Entrega puntuaciones auditables, cobertura, evidencia y recomendaciones.

### 3. AI Decision Lab — eje de riesgo
Landing que **simula** cómo la IA apoya la detección y prevención de riesgos en sistemas informáticos. Con HTML, CSS y JavaScript, aplica una **puntuación ponderada** sobre datos operativos y devuelve un nivel de riesgo con recomendación. Transparente por diseño: no es un modelo entrenado.

---

## Cómo se relacionan

Los tres proyectos son **tres ejes de un mismo flujo de evaluación**:

```
Inventariar  →  Auditar (técnico + ético)  →  Medir el riesgo  →  Decidir
   Skill          Auditor + EthicalCheck        AI Decision Lab     Ingeniero
```

Comparten el mismo ADN:

- **Evidencia auditable:** resultados con cobertura, puntuación y justificación.
- **IA como copiloto:** informa y sugiere; no decide por el ingeniero.
- **Límites declarados:** ninguno se presenta como certificación ni como modelo entrenado.
- **Código abierto:** licencia MIT.

> **Nota honesta:** solo el primer repositorio usa un LLM/Skill real; los otros dos son auditores por reglas y son candidatos naturales a ser auditados por la Skill. Ese bucle —la IA que audita a la IA— es el hilo que los une.

---

## Contenido del repositorio

```
.
├── index.html                     # Landing page (una sola página, responsive)
├── docs/
│   ├── proyectos-relacionados.md  # Documentación detallada de los 3 repos y su relación
│   ├── guion-trilogia-3min.md     # Guion de video (~3 minutos)
│   └── guion-trilogia-3min.pdf    # Guion en PDF
├── README.md
├── LICENSE
└── .gitignore
```

## Ver la landing page

No requiere instalación ni dependencias. Abre `index.html` en cualquier navegador moderno:

```powershell
Start-Process "index.html"
```

La página incluye hero animado, diagrama de relación (Venn), tarjetas de los tres proyectos con enlaces a GitHub, ejes de evaluación, principios compartidos y flujo de trabajo.

## Guion de video

El guion de ~3 minutos está disponible en [`docs/guion-trilogia-3min.md`](docs/guion-trilogia-3min.md) y en PDF: [`docs/guion-trilogia-3min.pdf`](docs/guion-trilogia-3min.pdf).

## Documentación

- [`docs/proyectos-relacionados.md`](docs/proyectos-relacionados.md) — qué es cada repositorio, qué skills y agentes usa, qué función cumple y cómo se relacionan.

## Créditos

- **Autor:** Juan Pablo Sánchez Florez ([snflx](https://github.com/snflx)) — Ingeniería de Sistemas / TI
- **Proyectos fuente:** los tres repositorios enlazados arriba.

## Licencia

[MIT](LICENSE) © 2026 Juan Pablo Sánchez Florez
