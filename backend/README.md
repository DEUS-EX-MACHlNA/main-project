<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/FastAPI-0.100+-009688?logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Unity-6-000000?logo=unity&logoColor=white" alt="Unity"/>
  <img src="https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/Redis-7-DC382D?logo=redis&logoColor=white" alt="Redis"/>
  <img src="https://img.shields.io/badge/vLLM-Qwen2.5--7B-FF6F00?logo=lightning&logoColor=white" alt="vLLM"/>
  <img src="https://img.shields.io/badge/LoRA-Fine--tuning-blueviolet" alt="LoRA"/>
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white" alt="Docker"/>
</p>

<p align="center">
  <video src="https://github.com/user-attachments/assets/da02091e-cb57-443b-a2bd-648a28683a77" style="max-width:100; height:auto;">
</p>

# N.O.A.H — Narrative-driven Observation and Autonomous Horror

> **LLM 기반 자율 NPC가 구동하는 3D 심리 스릴러 방탈출 게임**

**N.O.A.H**는 수면 이상 증상을 모티브로 한 심리 호러 게임입니다. 플레이어는 위험한 깊은 수면 상태에 빠져, 뇌파가 비정상적으로 활성화된 채 가장 강렬한 트라우마가 왜곡·반복 재생되는 악몽 속에 갇히게 됩니다. 이 꿈은 단순한 악몽이 아니라, 동일한 상황이 배제적 구조를 가지며 끝없이 되풀이되는 세계이며, 플레이어는 그 안에서 벗어나야 합니다.

[Generative Agents (Park et al., 2023)](https://arxiv.org/abs/2304.03442) 아키텍처를 기반으로, NPC가 **기억하고, 성찰하고, 계획하고, 대화하는** 자율 에이전트로 동작합니다. 플레이어의 자유 서술 입력을 LLM이 실시간으로 분석해 게임 상태에 반영하며, NPC별 LoRA 파인튜닝과 장기 메모리 구조를 통해 각 캐릭터가 고유한 성격과 기억을 유지합니다.

---

## Table of Contents

- [What Makes N.O.A.H Different](#what-makes-noah-different)
- [Game Overview](#game-overview)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Tech Stack](#tech-stack)
- [Game Mechanics](#game-mechanics)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [API Endpoints](#api-endpoints)
- [Pipeline Deep Dive](#pipeline-deep-dive)
- [LoRA Fine-tuning](#lora-fine-tuning)
- [Troubleshooting & Solutions](#troubleshooting--solutions)
- [Scenario System](#scenario-system)
- [Testing](#testing)
- [Deployment](#deployment)
- [Documentation](#documentation)
- [Team](#team)

---

## What Makes N.O.A.H Different

정적 퍼즐 게임과 LLM 소설 플랫폼의 한계를 동시에 극복했습니다.

| | Rusty Lake (정적 퍼즐) | **N.O.A.H** | GPTRPG (LLM 소설) |
|:--|:--|:--|:--|
| 입력 방식 | 고정 퍼즐 기반 | **자유 입력 기반 상호작용** | 공간감 결여 |
| 시각 표현 | 2D 변출 중심 | **Unity 3D 기반 입체적 시각 연출** | 연출의 단조로움 |
| NPC 행동 | 스크립트 고정 | **밤의 대화 (NPC 자율 시뮬레이션)** | 서사적 통제 불능 |
| 상태 관리 | 없음 | **데이터 기반 상태 관리 (State Control)** | 없음 |
| 서사 생성 | 사전 정의 | **실시간 개인화 서사 생성** | 무제한 (통제 불가) |

---

## Game Overview

### Day/Night 사이클

**낮 (Player's Turn)** — 플레이어가 행동력을 소모해 공간을 탐색하고, 아이템을 수집하며, NPC와 대화하는 주도적 활동 시간입니다. 탈출을 위한 정보와 아이템을 확보하는 핵심 단계입니다.

- Explore — 공간 탐색
- Object Collect — 아이템 수집
- Talk With NPC — NPC 대화
- Try to Exit — 탈출 시도

**밤 (Enemy's Turn)** — 플레이어가 잠든 틈을 타 NPC들이 낮 동안의 상호작용을 반영하고 회의를 진행합니다. 호감도가 재계산되며, 대화 로그가 노출되어 긴장감을 제공합니다.

- Think themselves — 자기 성찰
- Share information — 정보 공유
- State difference — 상태 변화 계산
- Blocks to Exit — 탈출 방해 행동

---

## Key Features

### Generative Agents NPC System
NPC는 단순 스크립트가 아닌, 매 턴 **기억(Memory) → 회고(Reflection) → 계획(Planning) → 대화(Dialogue)** 사이클을 수행하는 자율 에이전트입니다. 가중치 기반 기억 검색(recency × α + importance × β + relevance × γ)으로 맥락에 맞는 행동을 생성합니다.

### Unity 3D 기반 입체적 시각 연출
텍스트 기반 게임의 한계를 넘어 Unity 6 엔진으로 구현된 3D 공간에서 심리 호러 분위기를 시각적으로 전달합니다. 플레이어의 행동에 따라 환경이 실시간으로 변화합니다.

### 자유 입력 기반 상호작용
고정된 선택지가 아닌 플레이어의 자유 서술 입력을 LLM이 해석하여 Tool Calling → State Delta → Narrative Rendering 파이프라인을 통해 몰입감 높은 게임 경험을 제공합니다.

### NPC 특화 LoRA 파인튜닝
Qwen2.5-7B-Instruct 모델을 기반으로 5종의 NPC별 고유 페르소나와 대화 스타일을 학습시켜 독립적인 자아를 구축했습니다. LoRA Adapter 기반 성격 학습, Prompt Engineering 기반 정체성 고정, Post-Processing 기반 말투 강화(광기 적용)를 결합합니다.

### Day/Night Pipeline
**낮(Day)** — 플레이어가 NPC와 대화하고, 공간을 탐색하고, 아이템을 사용합니다. LLM이 Tool Calling으로 행동을 분류하고 실행합니다.
**밤(Night)** — NPC들이 자율적으로 성찰 → 계획 수립 → 그룹 대화 → 상호 영향 분석 4단계를 거칩니다. 플레이어의 낮 행동이 밤의 NPC 행동에 직접 영향을 미칩니다.

### Condition DSL Engine
잠금 해제, 엔딩 판정, 아이템 획득, 효과 적용을 모두 **통합 조건 DSL**로 처리합니다:
```
npc.stepmother.affection <= 10 and flags.caught == true
has_item(secret_key) and npc.stepmother.status == 'sleeping'
system.turn == turn_limit
```

### Redis-First Architecture
게임 상태는 Redis에서 O(1)으로 읽기/쓰기하고, 백그라운드 워커가 비동기로 PostgreSQL에 영속화합니다. 동시 접속 환경에서도 턴 진행의 체감 지연을 최소화합니다.

### Dynamic Stat System
NPC 스탯(affection, fear, humanity 등)이 YAML에서 시나리오별로 정의되며, LLM 프롬프트와 파서가 동적으로 대응합니다. 새 시나리오에서 스탯 체계를 변경해도 코드 수정이 필요 없습니다.

### Postprocess Novel Generation
게임 종료 후 축적된 행동 로그를 시간순으로 종합하여 **한 편의 소설(사건록)** 형태로 변환합니다. NPC의 humanity 수치에 따라 대사에 글리치/에코 효과가 적용됩니다.

---

## System Architecture

> 상세 다이어그램은 [`docs/01_system_architecture.drawio`](docs/01_system_architecture.drawio)에서 확인할 수 있습니다.

6-Layer 아키텍처로 구성되어 있습니다:

| Layer | 역할 |
|:------|:-----|
| **Client / API Layer** | REST 기반 사용자 입력 수신, 요청/응답 포맷 표준화, 낮/밤 액션 엔드포인트 분리 |
| **Service Layer** | 게임 턴 오케스트레이션, Day/Night 분기 제어, 시나리오 시작/전환 관리 |
| **Game Engine Layer** | Unlock/조건 평가, 상태효과 Tick, 엔딩 체크, 규칙 기반 State 계산 — 생성과 규칙을 명확히 분리 |
| **LLM / Agents Layer** | Tool Selection (interact/action/use), NPC 대화 생성, Reflection/Planning, vLLM 기반 서빙 |
| **Generative Agents** | Memory Stream, Retrieval, Reflection, Planning, Dialogue |
| **Data Layer** | YAML 시나리오 정의, PostgreSQL(JSONB) WorldState 저장, Redis 캐시 및 성능 보완 |

```
┌─────────────────────────────────────────────────────────────┐
│                      Client (Frontend)                       │
└──────────────────────────┬──────────────────────────────────┘
                           │ HTTP (JSON)
┌──────────────────────────▼──────────────────────────────────┐
│  API Layer (FastAPI)                                         │
│  POST /v1/game/{id}/step  │  POST /v1/game/{id}/night       │
│  POST /v1/game/start      │  GET  /v1/scenario/list         │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│  Service Layer                                               │
│  GameService: process_turn, process_night, start_game        │
│  ScenarioService: create_game, extract metadata              │
└───────┬──────────────────────────────────┬──────────────────┘
        │                                  │
┌───────▼──────────┐              ┌────────▼─────────────────┐
│  Day Pipeline     │              │  Night Pipeline           │
│  ┌─────────────┐  │              │  ┌──────────────────┐    │
│  │ Tool Calling │  │              │  │ 1. Reflection    │    │
│  │ (LLM)       │  │              │  │ 2. Planning      │    │
│  ├─────────────┤  │              │  │ 3. Dialogue (×6) │    │
│  │ Tool Exec   │  │              │  │ 4. Impact Eval   │    │
│  │ interact    │  │              │  └──────────────────┘    │
│  │ action      │  │              │                           │
│  │ use         │  │              │  Generative Agents        │
│  ├─────────────┤  │              │  Memory / Retrieval       │
│  │ Rule Engine │  │              │  Reflection / Planning    │
│  └─────────────┘  │              │  Dialogue                 │
└───────┬──────────┘              └────────┬─────────────────┘
        │                                  │
┌───────▼──────────────────────────────────▼──────────────────┐
│  Engine Components                                           │
│  LockManager │ EndingChecker │ ConditionEvaluator            │
│  ItemAcquirer│ ItemUseResolver│ StatusEffectManager           │
│  NarrativeLayer │ RuleEngine │ EffectApplicator              │
└───────┬─────────────────────────────────┬───────────────────┘
        │                                 │
┌───────▼─────────┐              ┌────────▼──────────────────┐
│  LLM Layer       │              │  Data Layer                │
│  UnifiedLLMEngine│              │  PostgreSQL (JSONB)        │
│  PromptBuilder   │              │  Redis (TTL=3600s)         │
│  ResponseParser  │              │  YAML (Scenario Assets)    │
└───────┬─────────┘              └────────────────────────────┘
        │
┌───────▼────────────────────────────────────────────────────┐
│  External: vLLM Server (OpenAI-compatible API)              │
│  Base Model (Qwen2.5-7B) │ LoRA Endpoints (NPC-specific)   │
└─────────────────────────────────────────────────────────────┘
```

### Data Flow Overview

> 상세 흐름도는 [`docs/04_day_pipeline.drawio`](docs/04_day_pipeline.drawio), [`docs/05_night_pipeline.drawio`](docs/05_night_pipeline.drawio) 참조

**Day Turn:**
```
User Input → Tool Calling (LLM) → Tool Execution (LLM)
  → StateDelta → RuleEngine → Delta Merge
  → Apply Delta (Redis) → ItemAcquirer.scan → EndingChecker
  → NarrativeLayer (LLM) → JSON Response
```

**Night Phase:**
```
Trigger → Reflection (per NPC) → Planning (per NPC)
  → Group Dialogue (6 utterances) → Impact Analysis (per NPC pair)
  → NightDelta → Apply Delta (Redis) → EndingChecker
  → NarrativeLayer (LLM) → JSON Response
```

---

## Tech Stack

### Backend

| Category | Technology | Purpose |
|:---------|:-----------|:--------|
| **Framework** | FastAPI (Python 3.11) | 비동기 REST API 서버 |
| **RDBMS** | PostgreSQL 16 + SQLAlchemy + Alembic | 게임/로그 영속 저장 (JSONB) |
| **Cache** | Redis 7 | 인메모리 게임 상태 관리 |
| **AI Inference** | vLLM (Qwen2.5-7B-Instruct) | GPU 기반 텍스트 생성 서빙 |
| **Fine-tuning** | LoRA (QLoRA) | NPC별 화풍 특화 어댑터 |
| **Validation** | Pydantic v2 | Request/Response 타입 검증 |
| **Scheduler** | APScheduler | Redis → DB 비동기 동기화 |
| **Container** | Docker Compose | 서비스 오케스트레이션 |
| **Reverse Proxy** | Nginx | 프로덕션 트래픽 라우팅 |
| **CI/CD** | GitHub Actions | 자동 배포 (AWS EC2) |

### Frontend / 콘텐츠

| Category | Technology | Purpose |
|:---------|:-----------|:--------|
| **Game Engine** | Unity 6 | 3D 심리 호러 공간 연출 |
| **Illustration** | Google AI Studio, NanoBanana | 일러스트 및 이미지 에셋 생성 |
| **Sound** | ElevenLabs | AI 기반 사운드/음성 생성 |
| **UI/UX** | Figma, TextMesh Pro | 인터페이스 디자인 및 구현 |
| **Landing** | Framer | 프로젝트 소개 페이지 |

---

## Game Mechanics

> 상세 유저 시나리오는 [`docs/07_user_scenarios.drawio`](docs/07_user_scenarios.drawio), 상태 전이도는 [`docs/08_state_diagram.drawio`](docs/08_state_diagram.drawio) 참조

### Demo Scenario: 인형의 집 (Puppet Home)

심리 스릴러 장르의 텍스트 어드벤처. 플레이어는 인형 가족의 집에 갇힌 소녀로서, **50턴** 안에 탈출해야 합니다.

**NPC 인형 가족:**

| NPC | 초기 스탯 | Phase 전이 |
|:----|:----------|:-----------|
| 새엄마 (Stepmother) | fear=80, humanity=0 | Pleasant → Testing → Punishment |
| 새아빠 (Stepfather) | fear=60, humanity=20 | Silent → Conflicted → Aggressive |
| 오빠 (Brother) | fear=40, humanity=50 | Awkward → Curious → Ally/Broken |
| 할머니 (Grandmother) | fear=50 | Watchful → Warning → Intervening |
| 바론 (Dog) | fear=30 | Neutral → Alert → Guardian |

### Endings (5종)

| Type | Ending | 핵심 조건 |
|:-----|:-------|:----------|
| Victory | **완벽한 기만** (Stealth Exit) | 수면제로 가족 수면 + 비밀 열쇠 탈출 |
| Victory | **혼돈 속 탈출** (Chaotic Breakout) | 방화 + 문 해제 |
| Victory | **형제의 희생** (Sibling Sacrifice) | 오빠 humanity ≥ 80 + 동맹 |
| Defeat | **미완성 인형** (Captured) | 새엄마에게 포획 |
| Defeat | **영원한 저녁식사** (Turn Limit) | 50턴 경과 |

### Core Systems

- **Lock System**: 조건 충족 시 정보 해금 → NPC 기억에 주입 → 대화에서 자연스럽게 힌트 노출
- **Item System**: 자동 획득(조건 기반) + 수동 획득(LLM 기반) + 사용 효과(스탯 변경, 플래그, 상태이상)
- **Status Effects**: 시간 제한 상태 (수면 3턴 등), StatusEffectManager가 매 턴 tick 처리
- **Phase Transitions**: NPC 스탯 임계값에 따라 행동 패턴/페르소나 동적 전환

---

## Project Structure

```
demo-repository/
├── app/                          # FastAPI 메인 애플리케이션
│   ├── main.py                   #   진입점 (lifespan, router mount)
│   ├── config.py                 #   환경 설정 (Redis URL, 시나리오 경로)
│   │
│   ├── api/routes/               #   API 엔드포인트
│   │   └── v1/
│   │       ├── game.py           #     게임 진행 (step, night, start)
│   │       └── scenario.py       #     시나리오 관리 (list, view)
│   │
│   ├── services/                 #   비즈니스 로직
│   │   ├── game.py               #     GameService (턴 처리, 상태 적용)
│   │   └── scenario.py           #     ScenarioService (게임 생성)
│   │
│   ├── agents/                   #   Generative Agents (Park et al.)
│   │   ├── memory.py             #     기억 스트림 관리
│   │   ├── retrieval.py          #     가중치 기반 기억 검색
│   │   ├── reflection.py         #     Phase 전이 성찰
│   │   ├── planning.py           #     단기/장기 계획 수립
│   │   ├── dialogue.py           #     NPC 간 대화 생성 & 영향 분석
│   │   └── utils.py              #     감정 포맷팅, 스탯 파싱
│   │
│   ├── llm/                      #   LLM 통신 인터페이스
│   │   ├── engine.py             #     UnifiedLLMEngine (vLLM API)
│   │   ├── prompt.py             #     PromptBuilder (동적 프롬프트 조립)
│   │   └── response.py           #     ResponseParser (JSON 추출)
│   │
│   ├── postprocess/              #   소설 생성 후처리
│   │   ├── stepmother.py         #     새엄마 문체 (광기 글리치)
│   │   ├── sibling.py            #     오빠 문체 (에코 글리치)
│   │   ├── grandmother.py        #     할머니 문체
│   │   ├── stepfather.py         #     새아빠 문체
│   │   └── dog_baron.py          #     바론 문체
│   │
│   ├── schemas/                  #   Pydantic 데이터 모델
│   │   ├── game_state.py         #     WorldStatePipeline, NPCState, StateDelta
│   │   ├── memory.py             #     MemoryEntrySchema
│   │   ├── request_response.py   #     API Request/Response
│   │   └── ...                   #     (condition, ending, lock, tool 등)
│   │
│   ├── crud/                     #   DB CRUD 로직
│   ├── db_models/                #   SQLAlchemy 테이블 정의
│   ├── workers/                  #   백그라운드 스케줄러 (Redis → DB)
│   │
│   ├── day_controller.py         #   낮 파이프라인 컨트롤러
│   ├── night_controller.py       #   밤 파이프라인 컨트롤러
│   ├── tools.py                  #   Tool Calling (interact/action/use)
│   ├── rule_engine.py            #   메모리 룰 적용 엔진
│   ├── condition_eval.py         #   통합 조건 DSL 평가기
│   ├── lock_manager.py           #   정보 잠금/해제 관리
│   ├── ending_checker.py         #   엔딩 조건 판정
│   ├── item_acquirer.py          #   아이템 자동/수동 획득
│   ├── item_use_resolver.py      #   아이템 사용 효과 처리
│   ├── effect_applicator.py      #   효과 적용기
│   ├── status_effect_manager.py  #   시간 제한 상태이상 관리
│   ├── narrative.py              #   NarrativeLayer (서술 생성)
│   ├── loader.py                 #   ScenarioAssets 로더
│   ├── redis_client.py           #   Redis 통신 (상태 저장/로딩)
│   ├── state.py                  #   InMemoryStateStore
│   └── database.py               #   SQLAlchemy 세션 관리
│
├── scenarios/                    # 게임 시나리오 데이터 (YAML)
│   ├── coraline_v3/              #   인형의 집 v3 (메인 시나리오)
│   │   ├── scenario.yaml         #     메타데이터, 엔딩, 글로벌 룰
│   │   ├── story_graph.yaml      #     노드(방) 맵 & 전이
│   │   ├── npcs.yaml             #     NPC 정의 (스탯, 페르소나, Phase)
│   │   ├── items.yaml            #     아이템 정의 (획득/사용 조건)
│   │   ├── locks.yaml            #     정보 잠금 조건
│   │   └── memory_rules.yaml     #     의도 기반 메모리 룰
│   └── ...                       #   기타 시나리오 버전들
│
├── lora/                         # LoRA 파인튜닝
│   ├── data/                     #   학습 데이터 (JSONL)
│   └── train/                    #   학습 노트북 & 설정
│
├── test/                         # 테스트 코드
│   ├── pipeline/                 #   파이프라인 통합 테스트 (Jupyter)
│   ├── safety/                   #   프롬프트 보안 테스트
│   ├── test_condition_eval.py    #   조건 DSL 단위 테스트
│   ├── test_ending_checker.py    #   엔딩 판정 테스트
│   ├── test_lock_manager.py      #   잠금 시스템 테스트
│   ├── test_postprocess.py       #   후처리 테스트
│   └── ...
│
├── docs/                         # 설계 문서 & 다이어그램
├── alembic/                      # DB 마이그레이션
├── docker-compose.yml            # 로컬 개발 (PostgreSQL + Redis)
├── docker-compose.prod.yml       # 프로덕션 (Nginx + App + DB + Redis)
├── Dockerfile                    # 백엔드 서버 빌드
├── nginx.conf                    # 리버스 프록시 설정
├── requirements.txt              # Python 의존성
├── start.sh                      # 로컬 시작 스크립트
└── start_prod.sh                 # 프로덕션 배포 스크립트
```

---

## Getting Started

### Prerequisites
- **Docker Desktop** (PostgreSQL + Redis 컨테이너)
- **Python 3.11** + Conda (또는 가상환경)
- **vLLM Server** (GPU 노드, 별도 구동 필요)

### Local Development

```bash
# 1. 리포지토리 클론
git clone https://github.com/DEUS-EX-MACHlNA/demo-repository.git
cd demo-repository

# 2. 가상환경 세팅
conda activate deus
pip install -r requirements.txt

# 3. DB + Redis 컨테이너 실행
docker-compose up -d

# 4. 초기화 (DB 마이그레이션 + 시나리오 로딩)
python init_db.py
alembic upgrade head
python -m app.loader

# 5. 서버 실행
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

> 또는 `sh start.sh`로 한 번에 실행 (conda 환경 경로가 `/opt/anaconda3` 기준)

### Environment Variables

`.env` 파일을 프로젝트 루트에 생성:

```ini
# Database
POSTGRES_USER=maratang_admin
POSTGRES_PASSWORD=your_password
POSTGRES_DB=maratang_db
TZ=Asia/Seoul

# LLM (vLLM Server)
VLLM_BASE_URL="https://your-vllm-endpoint/"
LORA_VLLM_BASE_URL="https://your-lora-vllm-endpoint/"

# Redis
REDIS_URL="redis://localhost:6379/0"
```

---

## API Endpoints

> 상세 응답 형식은 [`docs/BackendResponseSpec.md`](docs/BackendResponseSpec.md) 참조

### Game

| Method | Endpoint | Description |
|:-------|:---------|:------------|
| `POST` | `/v1/game/start` | 새 게임 시작 (WorldState 초기화) |
| `POST` | `/v1/game/{game_id}/step` | 낮 턴 진행 (플레이어 행동) |
| `POST` | `/v1/game/{game_id}/night` | 밤 페이즈 트리거 (NPC 자율 행동) |

### Scenario

| Method | Endpoint | Description |
|:-------|:---------|:------------|
| `GET` | `/v1/scenario/list` | 사용 가능한 시나리오 목록 |
| `GET` | `/v1/scenario/view/{scenario_id}` | 시나리오 상세 정보 |

### Response Format

```json
{
  "narrative": "새엄마가 부드럽게 미소 지으며 말합니다...",
  "ending_info": null,
  "state_result": {
    "npc_stats": { "stepmother": { "affection": 45, "fear": 82 } },
    "inventory_add": ["old_key"],
    "flags": { "door_unlocked": false }
  },
  "debug": {
    "game_id": 24,
    "reasoning": "interact(stepmother) → EMPATHIC intent",
    "turn_after": 7
  }
}
```

---

## Pipeline Deep Dive

### Day Pipeline (낮 턴)

> 상세 시퀀스는 [`docs/06_sequence_diagram.drawio`](docs/06_sequence_diagram.drawio) 참조

```
POST /v1/game/{id}/step { "chat_input": "새엄마에게 어제 밤 무슨 일이 있었는지 물어본다" }

1. Load WorldState ──────── Redis (→ DB fallback) → WorldStatePipeline
2. Load ScenarioAssets ──── Redis → DB → YAML (3-tier cache)
3. LockManager.check ────── 조건 충족 lock 해제 → NPC 기억 주입
4. StatusEffect.tick ────── SLEEPING/MISSING NPC 회복 체크
5. DayController.process
   ├─ Tool Calling (LLM #1) ── 사용자 입력 → {tool: interact, target: stepmother}
   ├─ Tool Execution (LLM #2) ── retrieve_memories → 프롬프트 → NPC 응답 생성
   ├─ Postprocess ──────────── NPC 문체 후처리 (humanity 기반 글리치)
   ├─ RuleEngine ───────────── memory_rules.yaml 의도 기반 규칙 적용
   └─ Delta Merge ──────────── tool_delta + rule_delta = final_delta
6. Apply Delta ──────────── stats clamp(0-100), flags, inventory, vars, turn++
7. ItemAcquirer.scan ────── 조건 충족 아이템 자동 획득
8. EndingChecker.check ──── 엔딩 조건 평가
9. NarrativeLayer.render ── LLM으로 턴 서술 생성
10. Persist ─────────────── Redis 저장 + 비동기 DB 동기화
```

### Night Pipeline (밤 페이즈)

> NPC 에이전트 흐름은 [`docs/generative_agents_flow.drawio`](docs/generative_agents_flow.drawio) 참조

```
POST /v1/game/{id}/night

Phase 1: Reflection ── NPC별 현재 Phase 판정, 전이 시 성찰 기억 생성
Phase 2: Planning ──── 낮 행동 로그 분석 + 기억 검색 → 단기 계획 수립
Phase 3: Dialogue ──── 6회 무작위 발화, 대화 내용을 모든 NPC 기억에 저장
Phase 4: Impact ────── NPC 쌍별 대화 영향 분석 → 스탯 변화 계산

→ NightDelta 적용 → EndingChecker → NarrativeLayer → Response
```

---

## LoRA Fine-tuning

캐릭터성 극대화를 위해 NPC별 특화 LoRA 파인튜닝을 수행했습니다.

### 개요

- **Base Model**: Qwen2.5-7B-Instruct
- **목적**: 5종의 NPC별 고유 페르소나와 대화 스타일 학습
- **npc_id 기반 LoRA 어댑터 자동 스위칭** 로직으로 NPC마다 다른 모델 가중치 적용

### 3단계 캐릭터 파이프라인

```
user_input → [Base Model] → base 응답
          → [LoRA Adapter] → lora 응답 (성격 학습 반영)
          → [Postprocess] → 최종 응답 (광기/글리치 효과 적용)
```

**예시 (새엄마 NPC):**
- **base**: "왜 저택 밖으로 나가려고 하니? 그런 곳은 위험해. 어머니가 당신을 언제나 지켜줄 거야."
- **lora**: "그럴 수 없어, 엄마는 여기 있어, 나한테 의지해야 해. 내가 널 지켜줄께."
- **postprocess**: "그럴 수는 없어! 엄마, 엄마는 여기 있어! 나한테 의지해야해...나가, 내가! 널 지켜줄게!!"

### 학습 구성

| 항목 | 내용 |
|:-----|:-----|
| LoRA Adapter | NPC별 성격 특성 학습 |
| Prompt Engineering | 정체성 고정을 위한 시스템 프롬프트 |
| Post-Processing | humanity 수치 기반 말투 강화 (광기 적용) |

---

## Troubleshooting & Solutions

개발 과정에서 직면한 핵심 기술적 난제들과 해결책입니다.

### 1. 추론 지연 과다 (턴 진행 40초~2분)

**Problem**: 낮 40~60초, 밤 최대 2분까지 걸려 플레이어 템포/UX가 붕괴

**Solution**:
- NPC/엔딩 역할 기준으로 LLM을 2개(Qwen/Kanana)로 통합해 호출 횟수 축소, 컨텍스트 감소
- FlashAttention + KV cache로 재계산량 줄여 낮 4~8초, 밤 10~15초(평균 v6)로 단축
- vLLM 별도 서버 → localhost 통합으로 네트워크 왕복/직렬 오버헤드 감소
- PostgreSQL 단독 → Redis 캐시 추가로 반복 I/O 병목 완화

### 2. 파인튜닝 모델의 중국어 토큰 혼입

Qwen 모델 특성상 한국어 생성 시 중국어 토큰이 간헐적으로 혼입되는 문제를 해결

### 3. 파이프라인 전반 인터페이스 스키마 불일치 (56개 스키마)

파이프라인 단계별로 56개의 Pydantic 스키마를 정의하여 입출력 인터페이스를 엄격히 관리

### 4. Base/LoRA 모델 간 라우팅 오류

npc_id 기반 자동 스위칭 로직을 구현하여 올바른 LoRA 어댑터로 라우팅

### 5. 후처리 효과의 서술 파트 누출

후처리 파이프라인을 대사 영역에만 한정 적용하도록 분리

### 6. 상태 효과의 세션 간 소실

Redis 기반 상태 관리로 세션 간 상태 일관성 보장

---

## Scenario System

> 조건 시스템 상세는 [`docs/09_condition_system.drawio`](docs/09_condition_system.drawio) 참조

### YAML 기반 시나리오 정의

시나리오는 코드 수정 없이 YAML 파일만으로 정의됩니다:

```
scenarios/{scenario_id}/
├── scenario.yaml      # 메타데이터, 엔딩 조건, 글로벌 룰
├── story_graph.yaml   # 방(노드) 구성 & 이동 조건
├── npcs.yaml          # NPC 정의 (스탯, 페르소나, Phase 조건)
├── items.yaml         # 아이템 (획득/사용 조건 & 효과)
├── locks.yaml         # 정보 잠금 (해제 조건 & 대상 NPC)
└── memory_rules.yaml  # 의도(Intent) 기반 메모리 규칙
```

### Condition DSL Syntax

| Expression | Example | Description |
|:-----------|:--------|:------------|
| `npc.{id}.{stat}` | `npc.brother.humanity >= 80` | NPC 스탯 조건 |
| `npc.{id}.status` | `npc.stepmother.status == 'sleeping'` | NPC 상태 조건 |
| `flags.{key}` | `flags.door_unlocked == true` | 플래그 조건 |
| `has_item({id})` | `has_item(secret_key)` | 아이템 보유 확인 |
| `vars.{key}` | `vars.suspicion_level >= 3` | 월드 변수 조건 |
| `system.turn` | `system.turn == turn_limit` | 턴 카운터 조건 |
| `locks.{id}` | `locks.quest_escape_route == true` | 잠금 해제 조건 |
| `and` / `or` | 복합 조건 조합 | 논리 연산자 |

---

## Testing

```bash
# 단위 테스트
pytest test/test_condition_eval.py
pytest test/test_ending_checker.py
pytest test/test_lock_manager.py
pytest test/test_postprocess.py

# Redis 벤치마크
sh test/do_bench.sh

# 파이프라인 통합 테스트 (Jupyter)
# test/pipeline/pipeline_unit_test.ipynb
# test/pipeline/day_test.ipynb
# test/pipeline/night_test.ipynb

# 프롬프트 보안 테스트
# test/safety/prompt_test.ipynb
```

---

## Deployment

> 배포 상세 가이드는 [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md) 참조

### Infrastructure

```
       [ Client ]
           │ HTTP:80
           ▼
┌─────────────────────────────────────────────┐
│  AWS EC2 (Docker Host)                       │
│                                              │
│  Nginx (:80) → FastAPI App (:8000)           │
│                  │           │                │
│              Redis (:6379)  PostgreSQL (:5432)│
│                                              │
│  Init DB Worker (1회성 마이그레이션)          │
└──────────────────┬──────────────────────────┘
                   │ REST API
                   ▼
┌──────────────────────────────────────────────┐
│  External GPU Server                          │
│  vLLM (Base Model) │ vLLM (LoRA Endpoints)   │
└──────────────────────────────────────────────┘
```

### Production Deploy

```bash
# 서버 접속 후
cd ~/demo-repository
git pull origin main
sudo sh ./start_prod.sh
```

또는 수동:
```bash
docker-compose -f docker-compose.prod.yml up -d --build
```

---

## Documentation

프로젝트의 설계 문서와 다이어그램은 [`docs/`](docs/) 디렉토리에 정리되어 있습니다:

### Architecture & Design (draw.io)

| File | Description |
|:-----|:------------|
| [`01_system_architecture`](docs/01_system_architecture.drawio) | 6-Layer 시스템 아키텍처 |
| [`02_class_diagram`](docs/02_class_diagram.drawio) | 전체 클래스 다이어그램 (DB Model, Schema, Service, Engine) |
| [`03_erd`](docs/03_erd.drawio) | ERD (Scenarios → Games → ChatLogs) |
| [`04_day_pipeline`](docs/04_day_pipeline.drawio) | 낮 파이프라인 상세 흐름도 |
| [`05_night_pipeline`](docs/05_night_pipeline.drawio) | 밤 파이프라인 상세 흐름도 (Generative Agents 4 Phase) |
| [`06_sequence_diagram`](docs/06_sequence_diagram.drawio) | Day/Night 시퀀스 다이어그램 |
| [`07_user_scenarios`](docs/07_user_scenarios.drawio) | 유저 시나리오 & 5종 엔딩 퀘스트 루트 |
| [`08_state_diagram`](docs/08_state_diagram.drawio) | 게임/NPC/턴 상태 전이도 |
| [`09_condition_system`](docs/09_condition_system.drawio) | Condition DSL & Lock/Ending/Item 시스템 |
| [`10_module_dependency`](docs/10_module_dependency.drawio) | 모듈 의존성 계층도 (6 Layers) |
| [`generative_agents_flow`](docs/generative_agents_flow.drawio) | NPC 에이전트 Memory-Reflection-Planning 순환 |
| [`input_pipeline`](docs/input_pipeline.drawio) | 사용자 입력 처리 파이프라인 |

### Specification Documents

| File | Description |
|:-----|:------------|
| [`ARCHITECTURE.md`](docs/ARCHITECTURE.md) | 레이어별 클래스/인터페이스 상세 명세 |
| [`DEPLOYMENT.md`](docs/DEPLOYMENT.md) | 프로덕션 배포 가이드 (AWS EC2 + Docker) |
| [`BackendResponseSpec.md`](docs/BackendResponseSpec.md) | 백엔드 API 응답 형식 명세 |
| [`schema_description.md`](docs/schema_description.md) | 파이프라인 단계별 입출력 스키마 |
| [`TEST_SPEC.md`](docs/TEST_SPEC.md) | 테스트 명세 |

---

## Design Philosophy

### 1. Memory-First High-Speed Processing
게임 턴 진행의 모든 상태 읽기/쓰기는 Redis에서 O(1)으로 처리합니다. 디스크(DB) 접근은 백그라운드 워커를 통한 비동기 영속화에 한정하여, 사용자 체감 응답 속도와 데이터 안정성을 동시에 확보합니다.

### 2. Decoupled LLM Inference
무거운 GPU 추론(vLLM)을 메인 웹 서버와 물리적/논리적으로 분리하여 독립적인 장애 격리와 스케일링을 가능하게 합니다. LoRA 엔드포인트 라우팅으로 NPC별 특화된 화풍을 제공합니다.

### 3. Controllable Autonomous Agents
Generative AI의 환각(Hallucination)이 게임 상태를 오염시키지 않도록, 프롬프트 엔지니어링과 백엔드 상태 검증 로직이 결합된 에이전트 아키텍처를 채택했습니다. LLM 출력은 항상 StateDelta로 파싱되어 ConditionEvaluator와 RuleEngine의 검증을 거칩니다.

### 4. Data-Driven Scenario Design
시나리오는 코드 변경 없이 YAML 파일만으로 정의됩니다. Condition DSL이 잠금, 엔딩, 아이템, 효과를 통합 평가하므로, 기획자가 코드 없이도 게임 로직을 설계할 수 있습니다.

### 5. Atomic State Transitions
모든 상태 변경은 StateDelta 객체로 표현되어 원자적으로 적용됩니다. NPC 스탯은 0-100으로 클램핑되며, 예측 불가능한 입력으로부터 게임의 논리적 무결성을 보호합니다.

---

## Team

| 이름 | 역할 |
|:-----|:-----|
| 전진혁 | 전체 파이프라인/백엔드 |
| 이준비 | Unity 개발 |
| 감성혁 | 데이터 확인/튜닝 |
| 박주호 | 모델링 |
| 류건유 | Unity 개발 |
