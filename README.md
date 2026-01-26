# main-project
Out Main Project Repository

# 📂 Project Tree

```
repo/
├── README.md
├── .gitignore
├── .editorconfig
├── .env.example
│
├── apps/
│   ├── api/
│   │   ├── src/
│   │   │   ├── main.py
│   │   │   ├── core/        # 설정, 로깅, 공통
│   │   │   ├── routers/     # API 엔드포인트
│   │   │   ├── services/    # 비즈니스 로직
│   │   │   ├── models/      # ORM 모델
│   │   │   ├── schemas/     # Pydantic 스키마
│   │   │   ├── db/          # 세션/리포지토리/마이그레이션 연결부
│   │   │   └── clients/     # 외부(S3/LLM 등) 클라이언트
│   │   ├── tests/
│   │   ├── alembic/
│   │   └── pyproject.toml
│   │
│   └── web/
│       └── ...              # 프론트 프로젝트
│
├── infra/
│   └── terraform/
│       ├── modules/
│       └── envs/
│           ├── dev/
│           └── prod/
│
├── deploy/
│   ├── docker/
│   │   └── api.Dockerfile
│   ├── compose.yaml
│   └── nginx/
│
├── scripts/
├── data/
├── docs/
└── .github/
    ├── workflows/
    └── pull_request_template.md
```
