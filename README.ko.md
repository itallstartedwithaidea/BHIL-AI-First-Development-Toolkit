# BHIL AI-First Development Toolkit

[English](README.md) | [Français](README.fr.md) | [Español](README.es.md) | [中文](README.zh.md) | [Nederlands](README.nl.md) | [Русский](README.ru.md) | [한국어](README.ko.md)

**인간이 주도하고. AI가 지원하고. 상업적으로 검증된.**

> *"AI 지원 개발의 병목은 코드 생성이 아닙니다. 사양의 품질입니다."*

반복 스프린트를 통해 AI 네이티브 애플리케이션을 구축하기 위한 프로덕션 수준의 방법론 저장소로, AI 코딩 에이전트가 주요 구현자이고 인간은 아키텍트, 리뷰어, 의사결정자입니다.

**최적화 대상:** Claude Code · RuFlo (Agentics Foundation) · RuVector · LLM 기반 앱을 구축하는 개인 개발자

---

## 이 툴킷의 정체

연결되지 않은 템플릿 모음이 아닙니다. 추적 가능하고 기계가 처리할 수 있는 체인에서 각 산출물이 다음 산출물을 공급하도록 설계된 **일관된 방법론 시스템**입니다:

```
PRD (what) → SPEC (how) → ADR (why) → TASK (steps) → CODE → REVIEW → DEPLOY
     ↑                                                                      |
     └──────────────────── Sprint Retrospective ────────────────────────────┘
```

각 스프린트는 모든 산출물을 생성합니다. 각 산출물은 부모와 자식에 연결되는 추적 ID를 갖습니다. Claude Code가 체인을 읽습니다. RuFlo가 에이전트를 오케스트레이션합니다. RuVector가 세션 간 영구 메모리를 유지합니다.

---

## 저장소 구조

```
/
├── README.md                          ← 여기입니다
├── CLAUDE.md                          ← Claude Code 프로젝트 설정
├── AGENTS.md                          ← 크로스 도구 에이전트 컨텍스트 (심볼릭 링크)
│
├── guides/                            ← 방법과 이유 — 서술적 문서
│   ├── 00-getting-started.md          ← 5분 설정
│   ├── 01-methodology-overview.md     ← 핵심 철학과 원칙
│   ├── 02-artifact-chain.md           ← 산출물이 어떻게 연결되고 흐르는지
│   ├── 03-sprint-workflow.md          ← 단계별 스프린트 실행
│   ├── 04-context-management.md       ← 컨텍스트 단편화 방지
│   ├── 05-ai-native-patterns.md       ← LLM 전용 문서 패턴
│   ├── 06-solo-practitioner.md        ← 리뷰 주기와 일일 워크플로
│   └── 07-ruflo-ruvector-setup.md     ← Agentics Foundation 통합
│
├── templates/                         ← 복사하여 작성하는 프로덕션 템플릿
│   ├── prd/PRD-TEMPLATE.md            ← 제품 요구사항 (기능별)
│   ├── spec/SPEC-TEMPLATE.md          ← 기술 사양
│   ├── adr/
│   │   ├── ADR-TEMPLATE.md            ← 핵심 ADR 템플릿 (MADR 스타일)
│   │   ├── ADR-MODEL-SELECTION.md     ← LLM 모델 선택 템플릿
│   │   ├── ADR-PROMPT-STRATEGY.md     ← 프롬프트 엔지니어링 결정 템플릿
│   │   └── ADR-AGENT-ORCHESTRATION.md ← 에이전트 아키텍처 결정 템플릿
│   ├── task/TASK-TEMPLATE.md          ← 구현 가능한 작업 단위
│   ├── sprint/SPRINT-PLAN-TEMPLATE.md ← 스프린트 계획 문서
│   ├── eval/EVAL-SUITE-TEMPLATE.yaml  ← LLM 평가 설정
│   └── guardrails/GUARDRAILS-SPEC-TEMPLATE.md ← 안전 사양
│
├── examples/                          ← 실제 콘텐츠가 포함된 완성된 템플릿
├── .claude/                           ← Claude Code 설정
├── tools/                             ← 자동화 스크립트
└── .github/                           ← CI/CD 및 PR 템플릿
```

---

## 빠른 시작 (5분)

**1단계 — GitHub 템플릿으로 사용**

```bash
git clone https://github.com/barryhurd/ai-first-toolkit.git my-project
cd my-project
```

**2단계 — 프로젝트에 맞게 초기화**

```bash
chmod +x tools/scripts/*.sh
./tools/scripts/init.sh "My Project Name" "TypeScript" "RAG chatbot for enterprise knowledge management"
```

**3단계 — Claude Code에 로드**

```bash
claude
```

**4단계 — 첫 번째 스프린트 시작**

Claude Code에서 입력: `Use the new-sprint skill to start Sprint 1`

---

## 산출물 추적 시스템

각 산출물은 YAML 프론트매터에 **추적 ID**를 포함합니다:

| 산출물 | ID 형식 | 예시 |
|--------|---------|------|
| 제품 요구사항 | `PRD-NNN` | `PRD-001` |
| 사양 | `SPEC-NNN` | `SPEC-001` |
| 아키텍처 결정 | `ADR-NNN` | `ADR-003` |
| 작업 | `TASK-NNN` | `TASK-007` |
| 스프린트 | `S-NN` | `S-01` |
| 프롬프트 버전 | `PV-NNN` | `PV-002` |

링크는 **비대칭**입니다 — 자식이 부모를 참조하고, 부모가 자식을 나열합니다.

---

## AI 네이티브 ADR 카테고리

**모델 선택 ADR** — 벤치마크 점수, 비용 예측, 지연 시간 목표, 재평가 트리거와 함께 LLM 선택을 문서화합니다.

**프롬프트 전략 ADR** — 프롬프팅 접근법(zero-shot, few-shot, CoT, RAG), 버전 관리 체계, 평가 데이터셋, 품질 임계값을 기록합니다.

**에이전트 오케스트레이션 ADR** — 선택한 오케스트레이션 패턴(오케스트레이터-워커, 파이프라인, 스웜, 메시, 계층적)을 근거와 함께 기록합니다.

---

## ADR 모듈과의 관계

이 툴킷은 [BHIL ADR Blueprint](../adr-ai-toolkit/)를 4개의 추가 프로세스 모듈로 확장합니다.

---

## 소개

**저자:** Barry Hurd
**조직:** Barry Hurd Intelligence Lab (BHIL)
**태그라인:** 인간이 주도하고. AI가 지원하고. 상업적으로 검증된.

---

## 라이선스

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

저작자 표시: *BHIL AI-First Development Toolkit by Barry Hurd (barryhurd.com)*
