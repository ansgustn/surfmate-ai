# 🏄 SurfMate AI: 초보 서퍼를 위한 안전 스팟 추천 · 혼잡도 예측 에이전트

> 파고·풍향 같은 원시 수치만으로는 판단이 어려운 초보 서퍼에게, **실시간 해양 기상 + 해저 지형 + 혼잡도**를 종합해 "지금 어디서 타면 안전한지" 알려주는 서비스입니다.

> 🏫 2025년도 「스마트 해운물류 × ICT멘토링」 프로젝트 (주제: 인공지능 및 데이터 분석)

<!-- 홈 / 지도 / 챗봇 화면 스크린샷 3장을 여기에 -->

---

## 📌 한눈에 보기

| 항목 | 내용 |
|---|---|
| 문제 | 기존 서비스(Windy, 기상청)는 수치만 보여줘서 초보자가 자기 수준에 맞는지 판단하기 어렵고, 인기 해변 라인업 혼잡으로 충돌 사고 위험 |
| 해결 | 스팟별 안전 등급(🟢 입수 최적 · 🟡 주의 요망 · 🔴 입수 자제) + 근처 대체 스팟 추천 + 자연어 챗봇 |
| 데이터 | 기상청 해양기상종합관측, Open-Meteo, 한국관광공사 방문자 API, 해변 219곳 자동 수집 |
| 담당 | 개인 프로젝트 (기획 · 백엔드 · LLM 챗봇 · 프론트엔드) |

---

## ✨ 구현된 기능

### 1. 실시간 기상 기반 안전 등급
- 스팟에서 15km 안의 가장 가까운 **기상청 파고·바람 관측소** 값을 사용 (10분 캐시)
- 관측소가 없거나 값이 빠지면 **Open-Meteo 예보**로 보충 (15분 캐시), 그래도 실패하면 mock 데이터
- 파고·파주기·풍향·조위·해저 지형으로 초보자 기준 안전 등급과 **그렇게 판단한 이유**를 함께 반환

### 2. 초보자 추천 스팟
- `GET /recommend`: 사용자 위치 기준으로 **안전 등급 → 거리 → 적정 파고** 순서로 TOP N 추천

### 3. 혼잡도 추정
- 한국관광공사 방문자 예측 API로 해변별 혼잡도 추정
- API에 접속할 수 없으면 요일·계절 규칙으로 자동 대체 (10분간 재시도 안 함)

### 4. AI 챗봇 (로컬 LLM)
- Ollama `qwen2.5:7b`로 "지금 해운대 어때?" 같은 질문에 답하고 대체 스팟 카드 제공
- **LLM이 수치를 지어내지 않도록** 모든 스팟의 현재 기상·등급을 시스템 프롬프트에 넣고, 질문한 해변과 대안 스팟은 코드가 먼저 정해서 넘김 (`backend/app/chat.py`)

### 5. React 화면
- 홈(추천 TOP 3) · 지도(스팟별 등급, 상세 패널) · 챗봇

---

## 🔥 고민한 점

- **LLM 환각 방지**: 숫자는 전부 코드가 계산하고, LLM은 설명만 하도록 역할을 나눴습니다.
- **외부 API 장애 대비**: 기상청 → Open-Meteo → mock 순서의 3단계 대체 경로와 캐시로, API 하나가 죽어도 서비스가 멈추지 않게 했습니다.
- **지형을 모르는 해변 처리**: 자동 수집한 해변은 `bottom_type: unknown`으로 두고 안전 등급을 최소 '주의 요망'으로 제한해, 확인되지 않은 곳을 안전하다고 추천하지 않게 했습니다.

---

## 🏗 시스템 구성

```
 [기상청 관측 · Open-Meteo 예보 · 관광공사 방문자 API]
                     │ 수집 · 캐시
                     ▼
 ┌────────────────────────────┐     ┌──────────────────────────┐
 │ FastAPI 백엔드               │◀──▶│ PostgreSQL + PostGIS (선택) │
 │ 안전 등급 · 추천 · 혼잡도      │     │ 스팟 · 해저 지형             │
 └──────────────┬─────────────┘     └──────────────────────────┘
                │
                ▼
 ┌────────────────────────────┐
 │ Ollama 로컬 LLM 챗봇         │
 └──────────────┬─────────────┘
                ▼
 ┌────────────────────────────┐
 │ React (Vite) 모바일 웹        │
 └────────────────────────────┘
```

## 🛠 기술 스택
| 영역 | 기술 |
|---|---|
| Backend | Python, FastAPI, pytest |
| AI | Ollama (qwen2.5:7b), 프롬프트 엔지니어링 |
| Data | 기상청 API허브, Open-Meteo, 공공데이터포털(한국관광공사) |
| DB | PostgreSQL + PostGIS (선택, 없으면 JSON 시드로 동작) |
| Frontend | React, Vite |
| Infra | Docker Compose |

---

## ▶️ 실행 방법

### 백엔드
```bash
cd backend
python -m venv .venv
.venv/Scripts/activate          # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env            # KMA_AUTH_KEY, DATA_GO_KR_KEY 입력 (없어도 실행됨)
uvicorn app.main:app --reload --port 8010
```
- API 문서: http://localhost:8010/docs · 테스트: `pytest`

| 엔드포인트 | 설명 |
|---|---|
| `GET /spots` | 스팟 목록 |
| `GET /spots/{id}` | 현재 기상 + 안전 등급과 이유 |
| `GET /recommend?lat=&lon=&max_km=50&limit=3` | 초보자 추천 스팟 |
| `POST /chat` | `{message, history, lat, lon}` → `{reply, spot, alternatives}` |

### LLM
```bash
ollama pull qwen2.5:7b
```

### 프론트엔드
```bash
cd frontend
npm install
npm run dev        # http://localhost:5173 (/api → localhost:8010 프록시)
```

### PostGIS (선택)
```bash
docker compose up -d
cd backend
python scripts/load_spots.py
```

> ⚠️ 동서대 교내 네트워크에서는 data.go.kr 접속이 차단되어 있습니다. 핫스팟 등 다른 네트워크를 쓰세요.

---

## 🗺 로드맵
<!-- 실제 진행 상황에 맞게 체크하세요 -->
- [x] 대상 해변 15곳 선정 (`db/seed/spots.json`), 서핑 해변 219곳 자동 수집
- [x] 기상청 · Open-Meteo 연동 및 안전 등급 규칙
- [x] 추천 API · 챗봇 API · React 화면
- [ ] 스팟 좌표 · 해저 지형 현장 검증
- [ ] 방문자 이력 기반 혼잡도 예측 모델 학습
- [ ] 서핑 로컬 룰 · 안전 수칙 RAG 지식 베이스
