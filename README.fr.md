# BHIL AI-First Development Toolkit

[English](README.md) | [Français](README.fr.md) | [Español](README.es.md) | [中文](README.zh.md) | [Nederlands](README.nl.md) | [Русский](README.ru.md) | [한국어](README.ko.md)

**Dirigé par l'humain. Assisté par l'IA. Éprouvé en production.**

> *« Le goulot d'étranglement dans le développement assisté par IA n'est pas la génération de code. C'est la qualité de la spécification. »*

Un dépôt de méthodologie de qualité production pour construire des applications IA-natives à travers des sprints itératifs, où les agents de codage IA sont les implémenteurs principaux et les humains sont les architectes, les réviseurs et les décideurs.

**Optimisé pour :** Claude Code · RuFlo (Agentics Foundation) · RuVector · Praticiens solo construisant des applications alimentées par LLM

---

## Ce qu'est ce toolkit

Ce n'est pas une collection de modèles déconnectés. C'est un **système méthodologique cohérent** où chaque artefact est conçu pour alimenter le suivant dans une chaîne traçable et exploitable par machine :

```
PRD (what) → SPEC (how) → ADR (why) → TASK (steps) → CODE → REVIEW → DEPLOY
     ↑                                                                      |
     └──────────────────── Sprint Retrospective ────────────────────────────┘
```

Chaque sprint produit tous les artefacts. Chaque artefact porte des IDs de traçabilité le reliant à ses parents et enfants. Claude Code lit la chaîne. RuFlo orchestre les agents à travers elle. RuVector maintient une mémoire persistante entre les sessions.

---

## Structure du dépôt

```
/
├── README.md                          ← Vous êtes ici
├── CLAUDE.md                          ← Configuration du projet Claude Code
├── AGENTS.md                          ← Contexte d'agent cross-tool (symlink)
│
├── guides/                            ← Comment et pourquoi — documentation narrative
│   ├── 00-getting-started.md          ← Configuration en 5 minutes
│   ├── 01-methodology-overview.md     ← Philosophie et principes fondamentaux
│   ├── 02-artifact-chain.md           ← Comment les artefacts se connectent et circulent
│   ├── 03-sprint-workflow.md          ← Exécution de sprint pas à pas
│   ├── 04-context-management.md       ← Prévention de la fragmentation du contexte
│   ├── 05-ai-native-patterns.md       ← Patterns de documentation spécifiques aux LLM
│   ├── 06-solo-practitioner.md        ← Cadence de révision et workflow quotidien
│   └── 07-ruflo-ruvector-setup.md     ← Intégration Agentics Foundation
│
├── templates/                         ← Modèles de production à copier et remplir
│   ├── prd/PRD-TEMPLATE.md            ← Exigences produit (par fonctionnalité)
│   ├── spec/SPEC-TEMPLATE.md          ← Spécification technique
│   ├── adr/
│   │   ├── ADR-TEMPLATE.md            ← Modèle ADR principal (style MADR)
│   │   ├── ADR-MODEL-SELECTION.md     ← Modèle de choix de modèle LLM
│   │   ├── ADR-PROMPT-STRATEGY.md     ← Modèle de décision d'ingénierie de prompt
│   │   └── ADR-AGENT-ORCHESTRATION.md ← Modèle de décision d'architecture d'agents
│   ├── task/TASK-TEMPLATE.md          ← Unité de tâche implémentable
│   ├── sprint/SPRINT-PLAN-TEMPLATE.md ← Document de planification de sprint
│   ├── eval/EVAL-SUITE-TEMPLATE.yaml  ← Configuration d'évaluation LLM
│   └── guardrails/GUARDRAILS-SPEC-TEMPLATE.md ← Spécification de sécurité
│
├── examples/                          ← Modèles complétés avec du contenu réel
│   ├── full-chain/                    ← Walkthrough de bout en bout PRD→ADR→Task
│   └── ai-specific/
│
├── .claude/                           ← Configuration Claude Code
│
├── tools/                             ← Scripts d'automatisation
│
└── .github/                           ← CI/CD et modèles de PR
```

---

## Démarrage rapide (5 minutes)

**Étape 1 — Utiliser comme modèle GitHub**

```bash
git clone https://github.com/barryhurd/ai-first-toolkit.git my-project
cd my-project
```

**Étape 2 — Initialiser pour votre projet**

```bash
chmod +x tools/scripts/*.sh
./tools/scripts/init.sh "My Project Name" "TypeScript" "RAG chatbot for enterprise knowledge management"
```

**Étape 3 — Charger dans Claude Code**

```bash
claude  # Opens Claude Code in project root
# Claude automatically reads CLAUDE.md and all skills
```

**Étape 4 — Démarrer votre premier sprint**

Dans Claude Code, tapez : `Use the new-sprint skill to start Sprint 1`

---

## Système de traçabilité des artefacts

Chaque artefact porte un **ID de traçabilité** dans son frontmatter YAML :

| Artefact | Format d'ID | Exemple |
|----------|-------------|---------|
| Exigence produit | `PRD-NNN` | `PRD-001` |
| Spécification | `SPEC-NNN` | `SPEC-001` |
| Décision d'architecture | `ADR-NNN` | `ADR-003` |
| Tâche | `TASK-NNN` | `TASK-007` |
| Sprint | `S-NN` | `S-01` |
| Version de prompt | `PV-NNN` | `PV-002` |

Les liens sont **asymétriques** — les enfants référencent les parents, les parents listent les enfants :
- Les PRD ne référencent rien en amont
- Les SPEC référencent `parent: PRD-NNN`
- Les ADR référencent `related_prds: [PRD-NNN]` et `related_specs: [SPEC-NNN]`
- Les TASK référencent `spec: SPEC-NNN` et `adrs: [ADR-NNN]`

---

## Catégories ADR IA-natives

Au-delà des décisions d'architecture standard, les applications IA-natives nécessitent trois types d'ADR supplémentaires inclus dans ce toolkit :

**ADR de sélection de modèle** — Documentez le choix du LLM avec les scores de benchmark, les projections de coûts, les objectifs de latence et les déclencheurs de réévaluation. Voir `templates/adr/ADR-MODEL-SELECTION.md`.

**ADR de stratégie de prompt** — Capturez l'approche de prompting (zero-shot, few-shot, CoT, RAG), le schéma de versionnement, le dataset d'évaluation et les seuils de qualité. Voir `templates/adr/ADR-PROMPT-STRATEGY.md`.

**ADR d'orchestration d'agents** — Enregistrez le pattern d'orchestration choisi (orchestrateur-worker, pipeline, essaim, maillage, hiérarchique) avec justification. Voir `templates/adr/ADR-AGENT-ORCHESTRATION.md`.

---

## Relation avec le module ADR

Ce toolkit étend le [BHIL ADR Blueprint](../adr-ai-toolkit/) avec quatre modules de processus supplémentaires. Les modèles ADR ici sont conçus pour fonctionner aux côtés de la méthodologie ADR complète de ce module.

---

## À propos

**Auteur :** Barry Hurd
**Organisation :** Barry Hurd Intelligence Lab (BHIL)
**Devise :** Dirigé par l'humain. Assisté par l'IA. Éprouvé en production.

---

## Licence

Licence MIT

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

Attribution : *BHIL AI-First Development Toolkit par Barry Hurd (barryhurd.com)*
