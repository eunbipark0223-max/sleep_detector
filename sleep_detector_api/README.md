> **`sleep_detector_api` — 졸음 가드 서버 (FastAPI)**
>
> - 앱이 보낸 졸음 의심 사진 2차 확인 · 경고 단계 결정 · AI 관리자 보고서 생성
> - 관리자 웹 · 규정 도우미 챗봇 · 음성 퀴즈 채점 · 졸음쉼터 도로 거리 제공

# 실행 환경

## 1️⃣ 사전 요구사항

| 항목 | 내용 |
| --- | --- |
| Python | 3.11 (`.python-version`) |
| DB | MySQL 8.x |
| API 키 | Gemini (LLM · 임베딩) · 카카오 REST · Firebase |
| 모델 파일 (선택) | `ml_models/eye_cnn_548.pt` · `face_landmarker.task` (없으면 EAR만으로 판정) |

## 2️⃣ 설치 및 실행

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'fontFamily': 'Pretendard, -apple-system, BlinkMacSystemFont, sans-serif',
    'lineColor': '#868e96'
  },
  'flowchart': { 'wrappingWidth': 500 }
}}%%
flowchart LR
    A["<b>① 가상환경</b><br/><small>python -m venv venv</small>"]
    B["<b>② 패키지 설치</b><br/><small>requirements.txt<br/>(CNN: requirements-cnn.txt)</small>"]
    C["<b>③ 환경 변수</b><br/><small>.env.example ⇒ .env</small>"]
    D["<b>④ DB 생성</b><br/><small>빈 DB sleep_detector</small>"]
    E["<b>⑤ 서버 실행</b><br/><small>python main.py</small>"]
    A --> B --> C --> D --> E
    classDef gray fill:#f8f9fa,stroke:#adb5bd,stroke-width:1.5px,color:#212529
    class A,B,C,D,E gray
```

```bash
cd sleep_detector_api
python -m venv venv
venv\Scripts\activate                     # macOS · Linux: source venv/bin/activate
pip install -r requirements.txt           # 버전 고정 · 임의 변경 금지
pip install -r tools/requirements-cnn.txt # (선택) CNN 사용 시 torch CPU 버전
copy .env.example .env                    # 값 입력
python main.py
```

| 주소 | 내용 |
| --- | --- |
| `http://127.0.0.1:8000/docs` | Swagger API 문서 |
| `http://127.0.0.1:8000/admin` | 관리자 웹 |
| `http://127.0.0.1:8000/health` | 서버 · 눈 판정 모델 상태 (`eye.loaded` · `judged`) |

## 3️⃣ 환경 변수

| 변수 | 필수 | 설명 |
| --- | --- | --- |
| `DB_HOST` · `DB_PORT` · `DB_USER` · `DB_PASSWORD` · `DB_NAME` | ✅ | MySQL 접속 정보 (DB 이름 `sleep_detector`) |
| `SECRET_KEY` | ✅ | JWT 서명 키 (비어 있으면 로그인 오류) |
| `GEMINI_API_KEY` · `GEMINI_BASE_URL` | ✅ | Gemini 키 · OpenAI 호환 주소 |
| `GEMINI_MODEL` |  | LLM 모델 (기본 `gemini-3.5-flash-lite`) |
| `GEMINI_EMBEDDING_MODEL` |  | 임베딩 모델 (기본 `gemini-embedding-2`, 바꾸면 `chroma_db` 재생성) |
| `KAKAO_API_KEY` · `KAKAO_JS_KEY` |  | 주소 변환 · 졸음쉼터 도로 거리 · 관리자 웹 지도 |
| `FIREBASE_VERIFY` |  | `true` = 기사 앱 구글 로그인 id_token 검증 |
| `FIREBASE_PROJECT_ID` · `FIREBASE_API_KEY` · `FIREBASE_APP_ID` |  | 관리자 웹 구글 로그인 |
| `DEMO_MODE` |  | `true` = 시연용 시간 단축 (10분 ⇒ 3분 · 15분 ⇒ 1분 · 2시간 ⇒ 2분) |
| `PRE_WARN_ON` · `REST_WAIT_SEC` |  | 예비 경고 사용 · 휴식 대기 시간 개별 조정 |
- SECRET_KEY 생성: `python -c "import secrets; print(secrets.token_urlsafe(48))"`
- `.env` = GitHub 업로드 금지 · `.env.example`에는 변수 이름만

---

# 데이터베이스

## 1️⃣ 준비

```sql
CREATE DATABASE sleep_detector CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

- 빈 DB만 생성 ⇒ 테이블은 서버 시작 시 자동 생성 (SQLAlchemy)
- 시연 데이터: `python tools/seed_demo.py`

## 2️⃣ ERD

```mermaid
erDiagram
    users ||--o{ sleep_events : "경고 기록"
    employees ||..o| users : "사번 확인"
    users {
        int id PK
        string email
        string hashed_password
        string name
        string role "user / admin"
        string provider "email / google"
        string firebase_uid
        string photo_url
        string phone
        string vehicle_no
        string emp_no
        datetime created_at
    }
    sleep_events {
        int id PK
        int user_id FK
        int stage "1~3"
        float ear
        float eye_closed_prob
        string method "ear / cnn / mlkit"
        string reason
        float perclos
        text summary "LLM 요약"
        text guidance
        text report "Agent 보고서 JSON"
        string photo_path
        float latitude
        float longitude
        string status
        datetime created_at
    }
    employees {
        string emp_no PK
        string name
        datetime created_at
    }
```

## 3️⃣ 테이블 상세

> **`users` — 기사 · 관리자 계정**
> 

| 컬럼 | 설명 |
| --- | --- |
| `role` | `user` (기사) / `admin` (관리자) |
| `provider` | `email` / `google` 가입 방식 |
| `vehicle_no` · `emp_no` | 차량 번호 · 사번 |
| `hashed_password` | argon2 해시 (구글 가입은 비어 있음) |

> **`sleep_events` — 졸음 경고 기록**
> 

| 컬럼 | 설명 |
| --- | --- |
| `stage` | 경고 단계 1 ~ 3 |
| `reason` | `microsleep` (연속 감김) · `perclos` (감은 비율) · `rest_overdue` (휴게 미준수) · `no_response` (퀴즈 · 응답 없음) |
| `method` | 판정 방법 `ear` / `cnn` / `mlkit` |
| `ear` · `eye_closed_prob` · `perclos` | 서버 EAR · CNN 감음 확률 · 앱 PERCLOS |
| `summary` · `report` | LLM 상황 요약 · Agent 관리자 보고서 (JSON) |
| `photo_path` · `latitude` · `longitude` | 졸음 확정 사진 · 위치 |
| `status` | `미확인` · `확인` · `조치완료` · `휴식완료` |

> **`employees` — 가입 가능한 사번 목록**
> 

| 컬럼 | 설명 |
| --- | --- |
| `emp_no` | 사번 (PK) |
| `name` | 비워 두면 이름 확인 생략 |
- `users` **1 : N** `sleep_events`
- 운행 중 상태 (단계 · 10분 졸음 기록 · 개인 기준 EAR · 휴식 시각) = 서버 메모리
- 서버 재시작 시 DB 경고 기록으로 단계 · 10분 졸음 기록 복원 (조치완료 · 휴식완료 이전 기록 제외)

---

# API 명세

> 🔒 = JWT 토큰 필요 · 전체 요청 · 응답 형식은 `/docs`
> 

## 1️⃣ 핵심 API: `POST /detect`

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'fontFamily': 'Pretendard, -apple-system, BlinkMacSystemFont, sans-serif',
    'lineColor': '#868e96',
    'edgeLabelBackground': '#ffffff'
  },
  'flowchart': { 'wrappingWidth': 500 }
}}%%
flowchart LR
    IN["<b>앱 요청</b><br/><small>사진 1장 + reason · closed_sec<br/>perclos · eye_open_prob · 위치</small>"]
    REST{"<b>휴식 중?</b>"}
    FACE["<b>① 2차 확인</b><br/><small>face_service<br/>EAR + CNN</small>"]
    CANCEL["<b>취소</b><br/><small>둘 다 확실히 뜸</small>"]
    STAGE["<b>② 단계 결정</b><br/><small>sleep_state<br/>10분 안 졸음 횟수</small>"]
    SAVE["<b>③ DB 저장</b><br/><small>sleep_events<br/>사진 · 위치</small>"]
    RES["<b>④ 응답</b><br/><small>stage · 음성 문장<br/>퀴즈 · 쉼터 안내</small>"]
    BG["<b>⑤ 백그라운드</b><br/><small>LLM 요약 · RAG 검색<br/>Agent 보고서 (2단계부터)</small>"]
    IN --> REST
    REST -->|예| SKIP["<b>기록 안 함</b>"]
    REST -->|아니오| FACE
    FACE -->|확실히 뜸| CANCEL
    FACE -->|졸음 확정| STAGE --> SAVE --> RES
    SAVE --> BG
    classDef gray fill:#f8f9fa,stroke:#adb5bd,stroke-width:1.5px,color:#212529
    classDef blue fill:#e7f5ff,stroke:#4dabf7,stroke-width:1.5px,color:#212529
    class IN,REST,CANCEL,STAGE,SAVE,RES,BG,SKIP gray
    class FACE blue
```

| 요청 항목 (multipart/form-data) | 설명 |
| --- | --- |
| `file` | 졸음 의심 순간 사진 (감긴 프레임을 메모리에 들고 있다가 전송) |
| `reason` | `microsleep` / `perclos` 등 감지 이유 |
| `closed_sec` | 연속 감김 시간 (초) |
| `perclos` | 최근 30초 눈 감은 비율 (0 ~ 1) |
| `eye_open_prob` | ML Kit 눈 뜸 확률 |
| `latitude` · `longitude` | 위치 |

## 2️⃣ 전체 엔드포인트

> **기본 (`main.py`)**
> 

| 메서드 | 경로 | 설명 |
| --- | --- | --- |
| GET | `/` | 서버 안내 |
| GET | `/health` | 서버 · 눈 판정 모델 상태 |
| GET | `/admin` | 관리자 웹 페이지 |

> **회원 (`routers/user.py`)**
> 

| 메서드 | 경로 | 설명 |
| --- | --- | --- |
| POST | `/users/signup` | 회원가입 (개인정보 동의 포함) |
| POST | `/users/employee/check` | 사번 확인 |
| POST | `/users/phone/send` · `/users/phone/verify` | 전화번호 인증 (시연용) |
| POST | `/users/email/send` · `/users/email/verify` | 이메일 인증 (시연용) |
| POST | `/users/login` | 로그인 ⇒ JWT 발급 |
| POST | `/users/google` | 구글 로그인 (관리자는 id_token 검증 필수) |
| GET | `/users/google/config` | 관리자 웹용 Firebase 설정 |
| GET · PATCH | `/users/me` 🔒 | 내 정보 조회 · 수정 |
| PUT | `/users/me/password` 🔒 | 비밀번호 변경 |
| POST · GET · DELETE | `/users/me/photo` 🔒 | 프로필 사진 |

> **운행 · 감지 (`routers/detect.py`)**
> 

| 메서드 | 경로 | 설명 |
| --- | --- | --- |
| POST | `/drive/start` 🔒 | 운행 시작 (0 · 1단계만 초기화) |
| POST | `/drive/calibrate` 🔒 | 출발 전 개인 기준 측정 (사진 5장 ⇒ 평소 EAR) |
| POST | `/drive/ping` 🔒 | 30초마다 상태 전송 ⇒ stage · drive_min · rest_due · rest_message |
| GET | `/drive/state` 🔒 | 현재 운행 상태 |
| POST | `/detect` 🔒 | 졸음 의심 사진 확인 ⇒ 경고 단계 결정 |
| POST | `/drive/wake` 🔒 | 3단계 [깨어 있어요] 응답 기록 |
| POST | `/drive/rest` · `/drive/resume` 🔒 | 휴식 시작 · 운행 재개 (15분 전 재개 거절) |
| POST | `/drive/end` 🔒 | 운행 종료 ⇒ AI 운행 리포트 (백그라운드) |
| GET | `/drive/report/{report_id}` 🔒 | 운행 리포트 조회 |

> **음성 퀴즈 · 경고 기록 · 기타**
> 

| 메서드 | 경로 | 설명 |
| --- | --- | --- |
| POST | `/quiz/answer` 🔒 | 음성 퀴즈 답 채점 |
| GET | `/events/my` 🔒 | 내 경고 기록 |
| GET | `/events/{event_id}/photo` 🔒 | 경고 사진 (본인 · 관리자만) |
| PATCH | `/events/{event_id}/status` 🔒 | 처리 상태 변경 (조치완료 시 같은 기사 미처리 긴급 경고 일괄 처리) |
| POST | `/chat` 🔒 | 규정 도우미 챗봇 (RAG) |
| POST | `/rest-areas/road-distance` 🔒 | 졸음쉼터까지 도로 거리 (카카오 길찾기) |

> **관리자 (`routers/admin.py`, `role = admin`)**
> 

| 메서드 | 경로 | 설명 |
| --- | --- | --- |
| GET | `/admin/events` | 전체 경고 목록 |
| GET | `/admin/users` | 기사 목록 |
| GET | `/admin/stats/stage` | 단계별 통계 |
| GET | `/admin/stats/hourly` | 시간대별 통계 |

---

# 졸음 판정 및 경고

## 1️⃣ 서버 2차 확인 규칙

| 조건 | 처리 |
| --- | --- |
| CNN 감음 확률 0.3 미만 **그리고** EAR 0.26 이상 (기준 0.23 + 0.03) | 앱 의심 취소 |
| 사진 없음 · 서버 오류 · PERCLOS 의심 | 바로 졸음 확정 |
| 그 밖의 경우 | 졸음 확정 |
- 두 방법 **모두** '확실히 뜸'일 때만 취소 ⇒ 진짜 졸음을 놓치지 않는 쪽 우선
- 반쯤 감은 눈: 평소 뜬 눈 EAR × 0.85 미만이 최근 4번 중 3번 ⇒ 확정
- 평가 결과: 진짜 졸음 잘못 취소 **0/159** · 뜬 눈 걸러 냄 159/160

## 2️⃣ 눈 사진 전처리

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'fontFamily': 'Pretendard, -apple-system, BlinkMacSystemFont, sans-serif',
    'lineColor': '#868e96'
  },
  'flowchart': { 'wrappingWidth': 500 }
}}%%
flowchart LR
    S0["<b>원본 사진</b><br/><small>앱 컬러 프레임</small>"]
    S1["<b>① 눈꼬리 좌표</b><br/><small>MediaPipe<br/>Face Landmarker</small>"]
    S2["<b>② 눈 영역 크롭</b><br/><small>눈 폭 × 1.5<br/>중심 0.03 위</small>"]
    S3["<b>③ 흑백 · 64×64</b><br/><small>1채널 ⇒ 3채널 복사</small>"]
    S4["<b>④ 이미지별 정규화</b><br/><small>평균 0 · 표준편차 1</small>"]
    S5["<b>⑤ CNN</b><br/><small>ResNet18<br/>감음 확률</small>"]
    S0 --> S1 --> S2 --> S3 --> S4 --> S5
    classDef gray fill:#f8f9fa,stroke:#adb5bd,stroke-width:1.5px,color:#212529
    class S0,S1,S2,S3,S4,S5 gray
```

- 서버 CPU 눈 1개 약 5 ~ 13ms · 모델 파일 44.8MB
- 같은 MediaPipe 결과로 EAR (눈 세로 ÷ 가로 비율) 함께 계산

## 3️⃣ 경고 단계 규칙

| 단계 | 조건 | 서버 처리 |
| --- | --- | --- |
| 1단계 주의 | 10분 안 졸음 1회 | 기록만 · AI 호출 X · 고정 문장 |
| 2단계 휴식 권고 | 10분 안 졸음 2회 | 음성 퀴즈 출제 · Agent 보고서 |
| 3단계 긴급 | 3회 이상 · 2단계 중 또 졸음 · 퀴즈 2번 실패 | 관리자 긴급 알림 · [깨어 있어요] 확인 |
- 단계는 올라가기만 (`set_stage` = 지금 단계와 새 단계 중 큰 값)
- AI 처리 중 관리자가 조치완료 ⇒ 단계 다시 올리지 않음 (`reset_count` 비교)
- 휴식 중 들어온 `/detect` = 기록 안 함

## 4️⃣ 운전 중 음성 퀴즈 (`services/voice_quiz_service.py`)

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'fontFamily': 'Pretendard, -apple-system, BlinkMacSystemFont, sans-serif',
    'lineColor': '#868e96',
    'edgeLabelBackground': '#ffffff'
  },
  'flowchart': { 'wrappingWidth': 500 }
}}%%
flowchart LR
    A["<b>2단계 진입</b>"] --> B["<b>문제 읽기</b><br/><small>TTS</small>"]
    B --> C["<b>답 듣기</b><br/><small>STT 10초</small>"]
    C --> D["<b>서버 채점</b><br/><small>/quiz/answer</small>"]
    D -->|통과| E["<b>쉼터 안내</b><br/><small>[정차했어요] 표시</small>"]
    D -->|실패| F["<b>다시 한번</b><br/><small>기회 2번</small>"]
    F --> C
    F -->|2번 실패| G["<b>단계 +1</b><br/><small>관리자 알림</small>"]
    classDef gray fill:#f8f9fa,stroke:#adb5bd,stroke-width:1.5px,color:#212529
    class A,B,C,D,E,F,G gray
```

| 유형 | 예시 | 채점 |
| --- | --- | --- |
| 따라 말하기 | 10 ~ 15글자 안전 다짐 문장 100개 | 공백 · 문장부호 제거 후 1 − 편집 거리 ÷ 글자 수 ≥ **0.7** |
| 덧셈 | 받아올림 없는 두 자리 덧셈 | "68" · "육십팔" · "예순여덟" · "60팔" ⇒ 모두 68 |
- 근거: 도로교통법 제49조 + 시행령 제29조 (손 안 쓰는 장치 예외) ⇒ 음성 방식
- 들은 말 중 제시 문장과 **가장 비슷한 부분**으로 채점 (앞뒤 군말 무시)
- 정답은 서버에만 · 채점한 문제 삭제 (재전송 방지) · 같은 문장 연달아 출제 X
- 100문장 × 99 = 9,900짝 전수 채점 ⇒ 다른 문장으로 통과되는 짝 36 ⇒ 0
- 퀴즈 통과해도 단계 유지 (회복은 휴식으로만) · 채점 테스트 54개 통과

---

# AI 구성

## 1️⃣ 서비스 파일

| 구성 | 파일 | 역할 |
| --- | --- | --- |
| 눈 판정 | `services/face_service.py` | MediaPipe EAR · CNN 2차 확인 |
| 단계 상태 | `services/sleep_state.py` | 기사별 단계 · 10분 졸음 기록 · 개인 기준 |
| 운행 타이머 | `services/drive_timer.py` | 연속 운전 시간 · 휴게 알림 |
| LLM | `services/llm_service.py` | 상황 요약 (1 ~ 2문장 · 120자 이내) |
| RAG | `services/rag_service.py` | `knowledge/` 규정 문서 임베딩 · 검색 (Chroma) |
| Agent | `services/agent_service.py` | 관리자 보고서 · 운행 정리 (Function Calling) |
| 규정 챗봇 | `services/chat_service.py` | 질문 ⇒ 근거 번호 [n] 포함 2 ~ 5문장 답변 |
| 음성 퀴즈 | `services/voice_quiz_service.py` | 출제 · 채점 |
| 쉼터 거리 | `services/route_distance_service.py` | 카카오 길찾기 도로 거리 |
| 사진 정리 | `services/photo_cleanup.py` | 오래된 경고 사진 삭제 |

## 2️⃣ 관리자 보고서 (Agent)

- 도구: 최근 졸음 기록 조회 · 규정 검색 (Function Calling)
- 출력: JSON (`situation` · `stage_reason` · `regulation` · `recommended_action`) + 위치
- 규칙: 결정된 단계 변경 금지 · 조치는 3가지 안에서만 (기사에게 전화 · 정차 · 휴식 확인 · 조치완료)
- 근거 규정: 연속 운전 기준 미만 ⇒ 도로교통법 제45조 / 이상 ⇒ 휴게시간 규정 + 제45조

## 3️⃣ 안정성 장치

- `USE_REAL_AI` · `FALLBACK_ON_ERROR`: 호출 실패 시 템플릿 문장 · 대표 규정 원문 3건 반환
- 주 모델 실패 시 `gemini-3.1-flash-lite`로 자동 전환
- 답변 속 숫자를 근거 · `facts`와 대조 ⇒ 불일치 시 템플릿 교체 (`is_real = false`)

---

# 설정값 (`config.py`)

| 설정 | 값 | 설명 |
| --- | --- | --- |
| `EAR_THRESHOLD` | 0.23 | 기본 EAR 기준 (10/28 KPI ① 0.20 ⇒ 0.23) |
| `CONFIRM_OPEN_MARGIN` | 0.03 | EAR ≥ 기준 + 이 값 ⇒ 확실히 뜸 |
| CNN 기준 | 0.4 | 감음 확률 기준 (`eye_cnn_548.pt`) |
| `WINDOW_MIN` | 10분 (시연 3분) | 졸음 횟수 구간 · 1단계 자동 해제 |
| `REST_MIN` | 15분 (시연 1분) | 휴식 인정 시간 |
| `STAGE3_REPEAT_SEC` | 30초 | 3단계 경고 반복 간격 |
| `PING_SEC` | 30초 | 앱 상태 전송 간격 (앱 `pingSec`과 동일) |
| `REPEAT_MIN_SCORE` | 0.7 | 따라 말하기 통과 기준 (KPI ⑤ 0.8 ⇒ 0.7) |

---

# 도구 · 배포 · 문제 해결

## 1️⃣ 시연 · 테스트 도구

| 파일 | 용도 |
| --- | --- |
| `mock_server.py` | DB · AI 없이 앱 화면 개발용 모의 서버 |
| `tools/seed_demo.py` | 시연 데이터 입력 |
| `tools/kpi3_scenarios.py` | KPI ③ 단계 전환 시나리오 자동 시험 |
| `tools/kpi4_rag.py` | KPI ④ RAG 효과 비교 |
| `tools/kpi6_voice.py` · `stt_score.py` | KPI ⑥ 음성 보고 숫자 · STT 채점 |
| `tools/check_cnn.py` · `webcam_eye_cnn.py` | CNN 모델 확인 · 웹캠 실시간 확인 |
| `tools/eye_replay.py` · `kpi_frames.py` · `phone_drive_wandb.py` | 영상 재생 · 프레임 정리 · W&B 기록 |

## 2️⃣ 배포

- `Procfile`: `uvicorn main:app --host 0.0.0.0 --port $PORT`
- `railpack.json`: OpenCV · MediaPipe 실행용 시스템 패키지
- 배포 환경에도 `.env`와 같은 환경 변수 등록

## 3️⃣ 자주 나는 오류

| 오류 | 원인 · 해결 |
| --- | --- |
| `HMAC key must not be empty` | `SECRET_KEY` 비어 있음 ⇒ 키 생성 후 입력 |
| `Unknown database 'sleep_detector'` | DB 미생성 ⇒ `CREATE DATABASE` |
| `cryptography package is required` | MySQL 8 로그인 방식 ⇒ `cryptography` 설치 확인 |
| `MySQL server has gone away` | 오래 쉰 연결 ⇒ `pool_pre_ping` 적용됨 · 서버 재시작 |
| `/health`의 `eye.loaded: false` | 모델 파일 없음 ⇒ `ml_models/README.md` 참고 |
| 졸음쉼터 거리가 직선 거리 | 카카오 '자동차 길찾기' 권한 없음 |

## 4️⃣ 폴더 구조

```
sleep_detector_api/
├── main.py              서버 시작점 (라우터 등록 · 관리자 웹 · /health)
├── config.py            기준값 · 스위치
├── auth/                JWT · 비밀번호 해시
├── database/            MySQL 연결 · ORM
├── models/              테이블 정의
├── schema/              요청 · 응답 형식 (Pydantic)
├── routers/             API
├── services/            판정 · 단계 · 타이머 · AI · 퀴즈
├── knowledge/           RAG 규정 문서 · 퀴즈 문장
├── ml_models/           눈 판정 모델 (GitHub 미포함)
├── static/              관리자 웹
├── uploads/             경고 · 프로필 사진 (GitHub 미포함)
└── tools/               KPI · 시연 스크립트
```