# BHIL AI-First Development Toolkit

[English](README.md) | [Français](README.fr.md) | [Español](README.es.md) | [中文](README.zh.md) | [Nederlands](README.nl.md) | [Русский](README.ru.md) | [한국어](README.ko.md)

**Управляемый человеком. С поддержкой ИИ. Проверен на практике.**

> *«Узкое место в разработке с помощью ИИ — не генерация кода. Это качество спецификации.»*

Продакшн-репозиторий методологии для создания ИИ-нативных приложений с использованием итеративных спринтов, где ИИ-агенты кодирования являются основными исполнителями, а люди — архитекторами, ревьюерами и лицами, принимающими решения.

**Оптимизирован для:** Claude Code · RuFlo (Agentics Foundation) · RuVector · Индивидуальные разработчики, создающие LLM-приложения

---

## Что представляет собой этот инструментарий

Это не набор разрозненных шаблонов. Это **целостная методологическая система**, где каждый артефакт спроектирован для передачи следующему в отслеживаемой, машинообрабатываемой цепочке:

```
PRD (what) → SPEC (how) → ADR (why) → TASK (steps) → CODE → REVIEW → DEPLOY
     ↑                                                                      |
     └──────────────────── Sprint Retrospective ────────────────────────────┘
```

Каждый спринт производит все артефакты. Каждый артефакт несёт идентификаторы отслеживания, связывающие его с родителями и потомками.

---

## Структура репозитория

```
/
├── README.md                          ← Вы здесь
├── CLAUDE.md                          ← Конфигурация проекта Claude Code
├── AGENTS.md                          ← Кросс-инструментальный контекст агента (симлинк)
│
├── guides/                            ← Как и почему — описательная документация
│   ├── 00-getting-started.md          ← Настройка за 5 минут
│   ├── 01-methodology-overview.md     ← Основная философия и принципы
│   ├── 02-artifact-chain.md           ← Как артефакты соединяются и передаются
│   ├── 03-sprint-workflow.md          ← Пошаговое выполнение спринта
│   ├── 04-context-management.md       ← Предотвращение фрагментации контекста
│   ├── 05-ai-native-patterns.md       ← LLM-специфичные паттерны документации
│   ├── 06-solo-practitioner.md        ← Ритм ревью и ежедневный рабочий процесс
│   └── 07-ruflo-ruvector-setup.md     ← Интеграция с Agentics Foundation
│
├── templates/                         ← Продакшн-шаблоны для копирования и заполнения
├── examples/                          ← Заполненные шаблоны с реальным содержимым
├── .claude/                           ← Конфигурация Claude Code
├── tools/                             ← Скрипты автоматизации
└── .github/                           ← CI/CD и шаблоны PR
```

---

## Быстрый старт (5 минут)

**Шаг 1 — Использовать как шаблон GitHub**

```bash
git clone https://github.com/barryhurd/ai-first-toolkit.git my-project
cd my-project
```

**Шаг 2 — Инициализировать для вашего проекта**

```bash
chmod +x tools/scripts/*.sh
./tools/scripts/init.sh "My Project Name" "TypeScript" "RAG chatbot for enterprise knowledge management"
```

**Шаг 3 — Загрузить в Claude Code**

```bash
claude
```

**Шаг 4 — Начать первый спринт**

В Claude Code введите: `Use the new-sprint skill to start Sprint 1`

---

## Система отслеживания артефактов

| Артефакт | Формат ID | Пример |
|----------|-----------|--------|
| Требование к продукту | `PRD-NNN` | `PRD-001` |
| Спецификация | `SPEC-NNN` | `SPEC-001` |
| Архитектурное решение | `ADR-NNN` | `ADR-003` |
| Задача | `TASK-NNN` | `TASK-007` |
| Спринт | `S-NN` | `S-01` |
| Версия промпта | `PV-NNN` | `PV-002` |

---

## ИИ-нативные категории ADR

**ADR выбора модели** — Документируйте выбор LLM с оценками бенчмарков, прогнозами затрат, целями по задержке и триггерами переоценки.

**ADR стратегии промптов** — Фиксируйте подход к промптингу (zero-shot, few-shot, CoT, RAG), схему версионирования, датасет оценки и пороги качества.

**ADR оркестрации агентов** — Записывайте выбранный паттерн оркестрации (оркестратор-воркер, конвейер, рой, сетка, иерархический) с обоснованием.

---

## О проекте

**Автор:** Barry Hurd
**Организация:** Barry Hurd Intelligence Lab (BHIL)
**Девиз:** Управляемый человеком. С поддержкой ИИ. Проверен на практике.

---

## Лицензия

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

Атрибуция: *BHIL AI-First Development Toolkit от Barry Hurd (barryhurd.com)*
