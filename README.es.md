# BHIL AI-First Development Toolkit

[English](README.md) | [Français](README.fr.md) | [Español](README.es.md) | [中文](README.zh.md) | [Nederlands](README.nl.md) | [Русский](README.ru.md) | [한국어](README.ko.md)

**Dirigido por humanos. Habilitado por IA. Probado comercialmente.**

> *"El cuello de botella en el desarrollo asistido por IA no es la generación de código. Es la calidad de la especificación."*

Un repositorio de metodología de calidad de producción para construir aplicaciones IA-nativas usando sprints iterativos, donde los agentes de codificación IA son los implementadores principales y los humanos son arquitectos, revisores y tomadores de decisiones.

**Optimizado para:** Claude Code · RuFlo (Agentics Foundation) · RuVector · Practicantes individuales construyendo apps con LLM

---

## Qué es este toolkit

No es una colección de plantillas desconectadas. Es un **sistema metodológico cohesivo** donde cada artefacto está diseñado para alimentar al siguiente en una cadena trazable y procesable por máquina:

```
PRD (what) → SPEC (how) → ADR (why) → TASK (steps) → CODE → REVIEW → DEPLOY
     ↑                                                                      |
     └──────────────────── Sprint Retrospective ────────────────────────────┘
```

Cada sprint produce todos los artefactos. Cada artefacto lleva IDs de trazabilidad que lo vinculan con sus padres e hijos.

---

## Estructura del repositorio

```
/
├── README.md                          ← Estás aquí
├── CLAUDE.md                          ← Configuración del proyecto Claude Code
├── AGENTS.md                          ← Contexto de agente cross-tool (symlink)
│
├── guides/                            ← Cómo y por qué — documentación narrativa
│   ├── 00-getting-started.md          ← Configuración en 5 minutos
│   ├── 01-methodology-overview.md     ← Filosofía y principios fundamentales
│   ├── 02-artifact-chain.md           ← Cómo se conectan y fluyen los artefactos
│   ├── 03-sprint-workflow.md          ← Ejecución de sprint paso a paso
│   ├── 04-context-management.md       ← Prevención de fragmentación del contexto
│   ├── 05-ai-native-patterns.md       ← Patrones de documentación específicos para LLM
│   ├── 06-solo-practitioner.md        ← Cadencia de revisión y flujo de trabajo diario
│   └── 07-ruflo-ruvector-setup.md     ← Integración con Agentics Foundation
│
├── templates/                         ← Plantillas de producción para copiar y rellenar
│   ├── prd/PRD-TEMPLATE.md
│   ├── spec/SPEC-TEMPLATE.md
│   ├── adr/
│   │   ├── ADR-TEMPLATE.md
│   │   ├── ADR-MODEL-SELECTION.md
│   │   ├── ADR-PROMPT-STRATEGY.md
│   │   └── ADR-AGENT-ORCHESTRATION.md
│   ├── task/TASK-TEMPLATE.md
│   ├── sprint/SPRINT-PLAN-TEMPLATE.md
│   ├── eval/EVAL-SUITE-TEMPLATE.yaml
│   └── guardrails/GUARDRAILS-SPEC-TEMPLATE.md
│
├── examples/                          ← Plantillas completadas con contenido real
├── .claude/                           ← Configuración de Claude Code
├── tools/                             ← Scripts de automatización
└── .github/                           ← CI/CD y plantillas de PR
```

---

## Inicio rápido (5 minutos)

**Paso 1 — Usar como plantilla de GitHub**

```bash
git clone https://github.com/barryhurd/ai-first-toolkit.git my-project
cd my-project
```

**Paso 2 — Inicializar para tu proyecto**

```bash
chmod +x tools/scripts/*.sh
./tools/scripts/init.sh "My Project Name" "TypeScript" "RAG chatbot for enterprise knowledge management"
```

**Paso 3 — Cargar en Claude Code**

```bash
claude
```

**Paso 4 — Iniciar tu primer sprint**

En Claude Code, escribe: `Use the new-sprint skill to start Sprint 1`

---

## Sistema de trazabilidad de artefactos

| Artefacto | Formato de ID | Ejemplo |
|-----------|---------------|---------|
| Requisito de producto | `PRD-NNN` | `PRD-001` |
| Especificación | `SPEC-NNN` | `SPEC-001` |
| Decisión de arquitectura | `ADR-NNN` | `ADR-003` |
| Tarea | `TASK-NNN` | `TASK-007` |
| Sprint | `S-NN` | `S-01` |
| Versión de prompt | `PV-NNN` | `PV-002` |

Los enlaces son **asimétricos** — los hijos referencian a los padres, los padres listan a los hijos.

---

## Categorías ADR IA-nativas

**ADR de selección de modelo** — Documente la elección del LLM con puntuaciones de benchmark, proyecciones de coste, objetivos de latencia y disparadores de reevaluación.

**ADR de estrategia de prompt** — Capture el enfoque de prompting (zero-shot, few-shot, CoT, RAG), esquema de versionado, dataset de evaluación y umbrales de calidad.

**ADR de orquestación de agentes** — Registre el patrón de orquestación elegido (orquestador-worker, pipeline, enjambre, malla, jerárquico) con justificación.

---

## Relación con el módulo ADR

Este toolkit extiende el [BHIL ADR Blueprint](../adr-ai-toolkit/) con cuatro módulos de proceso adicionales.

---

## Acerca de

**Autor:** Barry Hurd
**Organización:** Barry Hurd Intelligence Lab (BHIL)
**Lema:** Dirigido por humanos. Habilitado por IA. Probado comercialmente.

---

## Licencia

MIT License

Copyright (c) [2026] [BarryHurd.com]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

Atribución: *BHIL AI-First Development Toolkit por Barry Hurd (barryhurd.com)*
