# BHIL AI-First Development Toolkit

[English](README.md) | [Français](README.fr.md) | [Español](README.es.md) | [中文](README.zh.md) | [Nederlands](README.nl.md) | [Русский](README.ru.md) | [한국어](README.ko.md)

**Mensgestuurd. AI-ondersteund. Commercieel beproefd.**

> *"Het knelpunt in AI-ondersteunde ontwikkeling is niet codegeneratie. Het is de kwaliteit van de specificatie."*

Een productieklaar methodologierepo voor het bouwen van AI-native applicaties met iteratieve sprints, waarbij AI-codeeragents de primaire implementeerders zijn en mensen de architecten, reviewers en besluitvormers.

**Geoptimaliseerd voor:** Claude Code · RuFlo (Agentics Foundation) · RuVector · Solopractitioners die LLM-aangedreven apps bouwen

---

## Wat dit toolkit is

Dit is geen verzameling losse templates. Het is een **samenhangend methodologiesysteem** waarbij elk artefact is ontworpen om het volgende te voeden in een traceerbare, machineleesbare keten:

```
PRD (what) → SPEC (how) → ADR (why) → TASK (steps) → CODE → REVIEW → DEPLOY
     ↑                                                                      |
     └──────────────────── Sprint Retrospective ────────────────────────────┘
```

Elke sprint produceert alle artefacten. Elk artefact draagt traceer-ID's die het koppelen aan zijn ouders en kinderen.

---

## Repostructuur

```
/
├── README.md                          ← Je bent hier
├── CLAUDE.md                          ← Claude Code-projectconfiguratie
├── AGENTS.md                          ← Cross-tool agentcontext (symlink)
│
├── guides/                            ← Hoe en waarom — narratieve documentatie
│   ├── 00-getting-started.md          ← 5 minuten setup
│   ├── 01-methodology-overview.md     ← Kernfilosofie en principes
│   ├── 02-artifact-chain.md           ← Hoe artefacten verbinden en stromen
│   ├── 03-sprint-workflow.md          ← Sprint-uitvoering stap voor stap
│   ├── 04-context-management.md       ← Contextfragmentatie voorkomen
│   ├── 05-ai-native-patterns.md       ← LLM-specifieke documentatiepatronen
│   ├── 06-solo-practitioner.md        ← Reviewcadans en dagelijkse workflow
│   └── 07-ruflo-ruvector-setup.md     ← Agentics Foundation-integratie
│
├── templates/                         ← Productietemplates om te kopiëren en in te vullen
├── examples/                          ← Ingevulde templates met echte inhoud
├── .claude/                           ← Claude Code-configuratie
├── tools/                             ← Automatiseringsscripts
└── .github/                           ← CI/CD en PR-templates
```

---

## Snelstart (5 minuten)

**Stap 1 — Gebruik als GitHub-template**

```bash
git clone https://github.com/barryhurd/ai-first-toolkit.git my-project
cd my-project
```

**Stap 2 — Initialiseer voor je project**

```bash
chmod +x tools/scripts/*.sh
./tools/scripts/init.sh "My Project Name" "TypeScript" "RAG chatbot for enterprise knowledge management"
```

**Stap 3 — Laad in Claude Code**

```bash
claude
```

**Stap 4 — Start je eerste sprint**

In Claude Code, typ: `Use the new-sprint skill to start Sprint 1`

---

## Artefact-traceerbaarheidssysteem

| Artefact | ID-formaat | Voorbeeld |
|----------|-----------|-----------|
| Productvereiste | `PRD-NNN` | `PRD-001` |
| Specificatie | `SPEC-NNN` | `SPEC-001` |
| Architectuurbeslissing | `ADR-NNN` | `ADR-003` |
| Taak | `TASK-NNN` | `TASK-007` |
| Sprint | `S-NN` | `S-01` |
| Promptversie | `PV-NNN` | `PV-002` |

---

## AI-native ADR-categorieën

**Modelselectie-ADR's** — Documenteer LLM-keuze met benchmarkscores, kostenprojecties, latentiedoelen en herevaluatietriggers.

**Promptstrategie-ADR's** — Leg prompting-aanpak vast (zero-shot, few-shot, CoT, RAG), versioneringsschema, evaluatiedataset en kwaliteitsdrempels.

**Agentorkestratie-ADR's** — Registreer het gekozen orkestratiepatroon (orkestrator-worker, pipeline, zwerm, mesh, hiërarchisch) met motivatie.

---

## Over

**Auteur:** Barry Hurd
**Organisatie:** Barry Hurd Intelligence Lab (BHIL)
**Tagline:** Mensgestuurd. AI-ondersteund. Commercieel beproefd.

---

## Licentie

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

Attributie: *BHIL AI-First Development Toolkit door Barry Hurd (barryhurd.com)*
