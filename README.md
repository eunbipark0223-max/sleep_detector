![졸음 가드](docs/banner.png)

# **AI 기반 상용차 운전자 졸음 감지 및 능동형 안전 대응 앱(App) 서비스**

- 스마트폰 전면 카메라 한 대로 화물 · 버스 기사 졸음 감지
- 앱 1차 판정 (ML Kit) ⇒ 서버 2차 확인 (CNN + EAR) ⇒ 단계별 경고 · 음성 퀴즈 · 졸음쉼터 안내 · 관리자 보고

# 프로젝트 개요

## 1️⃣ 기획

### 주제 선정 배경

- 장시간 운전하는 화물 · 버스 기사의 졸음운전 위험
- 법정 휴게시간 (2시간 운전 ⇒ 15분 휴식) 준수의 어려움
- 기존 졸음 경고 장치의 한계: 고가 전용 장비 · 단순 경고음 위주

⇒ **스마트폰 한 대로** 졸음 감지부터 회복 · 관리자 보고까지 이어지는 서비스 필요

### 팀 목표

> 정확한 졸음 감지와 능동적 대응을 통한 상용차 운전자 안전 확보
> 

### 차별점

기존 DMS (Driver Monitoring System) = 졸음 **순간의 경고** 중심 ⇒ 졸음 가드 = 졸음의 **전 · 중 · 후** 관리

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
    B["<b>졸기 전 (예방)</b><br/><small>연속 운전 휴게 알림<br/>출발 전 5초 개인 기준 측정</small>"]
    D["<b>졸 때 (감지)</b><br/><small>앱 ML Kit 1차 판정<br/>서버 CNN · EAR 2차 확인<br/>단계별 경고 및 음성 안내</small>"]
    A["<b>졸고 난 뒤 (회복 및 확인)</b><br/><small>음성 퀴즈로 쉼터까지 깨워 두기<br/>휴식 15분 확인 ⇒ 다시 출발<br/>관리자 보고 및 AI 운행 리포트</small>"]
    B --> D --> A
    classDef gray fill:#f8f9fa,stroke:#adb5bd,stroke-width:1.5px,color:#212529
    class B,D,A gray
```

### 프로젝트 정보

| 항목 | 내용 |
| --- | --- |
| 팀명 | 인공지능 (5인) |
| 과정 | 메가스터디 교육 그룹 · 빅데이터 기반 AI 활용 & 웹 개발 풀스택 (2025.12.29 ~ 2026.12.07) |
| 개발 기간 | 2026.10 ~ 2026.11 |
| 발표 | 2026.11.30 |

## 2️⃣ 주요 기능

### 운전자 앱

> **운행 전**
> 
- 로그인 · 사번 회원가입 · 구글 로그인
- 출발 전 5초 개인 기준 측정 (사람마다 다른 '뜬 눈' 기준)
- 카메라 · 마이크 · 위치 권한 안내

> **운행 중**
> 
- 실시간 졸음 감지: 연속 눈 감김 1.5초 · PERCLOS (30초 중 감은 비율 15%) · 고개 숙임 3초
- 단계별 경고 화면 · 경고음 · TTS 음성 안내
- 2단계 진입 시 운전 중 음성 퀴즈 (손 안 쓰는 방식)
- 연속 운전 시간 계산 · 휴게 알림

> **휴식 · 운행 후**
> 
- 가까운 졸음쉼터 · 휴게소 지도, 도로 거리순 정렬, 카카오맵 길찾기 연결
- [정차했어요] ⇒ 휴식 15분 확인 ⇒ 운행 재개
- 운행 기록 · 경고 상세 · AI 운행 리포트
- 규정 도우미 챗봇 (RAG, 근거 번호 [n] 포함 답변)

### 관리자 웹

- 실시간 긴급(3단계) 현황 · 알림음 · 목록에서 바로 조치완료
- 경고 상세: 졸음 사진 · 위치 · AI 보고서 (상황 · 단계 근거 · 관련 규정 · 권장 조치)
- 단계별 · 시간대별 경고 통계
- 기사 목록 · 사번 기반 가입 · 관리자 구글 로그인

## 3️⃣ 팀원 및 역할

| 이름 | 역할 | 담당 업무 | GitHub |
| --- | --- | --- | --- |
| **박은비** | 팀장 | 서버 전체 흐름 (/detect ⇒ AI ⇒ Agent), 운행 · 퀴즈 API, TTS · STT, AI 운행 리포트, KPI ③ · ⑤ | [eunbipark0223-max](https://github.com/eunbipark0223-max) |
| **김세호** | A | 앱 ML Kit 판정, 서버 EAR · CNN 확인 및 정확도 측정, 졸음 단계 규칙, KPI ① | [ccanna95168-hash](https://github.com/ccanna95168-hash) |
| **장수연** | B | CNN 학습 · 실험, LLM · RAG, 규정 도우미 챗봇, 음성 퀴즈 출제 · 채점, 졸음쉼터 지도, KPI ④ | [syeonris72](https://github.com/syeonris72) |
| **전지혜** | C | 앱 운행 · 경고 · 스플래시 · 로그인 화면, 서버 통신, KPI ⑥ | [jihye-jeon2](https://github.com/jihye-jeon2) |
| **권덕윤** | D | DB API, 관리자 웹, 측정 · 휴식 · 운행 기록 화면, 앱 개발용 모의 서버 | [dukyoon13](https://github.com/dukyoon13) |

## 4️⃣ 기술 스택

| 구분 | 기술 | 용도 |
| --- | --- | --- |
| 앱 | Flutter · Dart | 안드로이드 운전자 앱 |
|  | Google ML Kit Face Detection | 폰 안 눈 뜸 확률 · 웃음 확률 · 고개 각도 |
|  | flutter_tts · speech_to_text | 음성 경고 · 음성 퀴즈 |
|  | camera · geolocator · webview (카카오맵) | 카메라 영상 · 위치 · 지도 |
| 서버 | Python 3.11 · FastAPI · Uvicorn | REST API |
|  | SQLAlchemy · PyMySQL · MySQL 8 | ORM · DB |
|  | PyJWT · pwdlib (argon2) · Firebase | 인증 · 구글 로그인 검증 |
| 눈 판정 AI | MediaPipe Face Landmarker | 눈 랜드마크 · EAR 계산 |
|  | PyTorch · ResNet18 | CNN 눈 감음 판정 |
| 생성형 AI | Gemini (gemini-3.5-flash-lite) | 상황 요약 · 관리자 보고서 · 운행 정리 |
|  | gemini-embedding-2 · LangChain · Chroma | RAG 규정 검색 |
| 외부 API | 카카오맵 · 카카오모빌리티 길찾기 | 졸음쉼터 지도 · 도로 거리 |
| 실험 · 협업 | Google Colab · Weights & Biases | 학습 · 실험 기록 |
|  | GitHub · Notion · Slack · Google Drive | 협업 · 문서 · 데이터 공유 |

---

# 시스템 설계

## 1️⃣ 시스템 아키텍처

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
    subgraph APP["운전자 앱 (Flutter)"]
        CAM["<b>전면 카메라</b>"] --> MLK["<b>ML Kit</b><br/><small>눈 뜸 확률 · 고개 각도</small>"]
        MLK --> MON["<b>eye_monitor</b><br/><small>연속 감김 · PERCLOS · 숙임</small>"]
    end
    subgraph API["서버 (FastAPI)"]
        DET["<b>POST /detect</b>"] --> FACE["<b>face_service</b><br/><small>EAR + CNN 2차 확인</small>"]
        FACE --> STATE["<b>sleep_state</b><br/><small>규칙 단계 결정</small>"]
        STATE --> AI["<b>LLM · RAG · Agent</b><br/><small>백그라운드 보고서</small>"]
    end
    MON -->|"졸음 의심 + 사진 1장"| DET
    MON -->|"30초마다 /drive/ping"| STATE
    STATE -->|"단계 · 음성 · 퀴즈"| MON
    AI --> DB[("<b>MySQL</b>")]
    STATE --> DB
    DB --> ADM["<b>관리자 웹</b>"]
    classDef gray fill:#f8f9fa,stroke:#adb5bd,stroke-width:1.5px,color:#212529
    classDef blue fill:#e7f5ff,stroke:#4dabf7,stroke-width:1.5px,color:#212529
    class CAM,MLK,MON,DET,STATE,AI,DB,ADM gray
    class FACE blue
```

### 시스템 전체 흐름

> **감지 ⇒ 전송 ⇒ 확인 ⇒ 단계 결정 ⇒ 경고 ⇒ 보고 ⇒ 회복**
> 
1. **앱 1차 판정**: ML Kit 눈 뜸 확률로 연속 감김 · PERCLOS · 고개 숙임 감지
2. **사진 전송**: 졸음 의심 순간 사진 1장만 `POST /detect` (평소에는 사진 없이 30초마다 `/drive/ping`)
3. **서버 2차 확인**: MediaPipe EAR + CNN 둘 다 '확실히 뜸'일 때만 앱 의심 취소
4. **단계 결정**: 10분 안 졸음 횟수 규칙 (1회 ⇒ 1단계 · 2회 ⇒ 2단계 · 3회 이상 ⇒ 3단계)
5. **경고**: 경고 화면 · 경고음 · TTS 한 문장, 2단계 음성 퀴즈, 3단계 [깨어 있어요] 응답 확인
6. **AI 보고**: LLM 상황 요약 + RAG 규정 검색 + Agent 관리자 보고서 (경고 뒤 백그라운드)
7. **회복**: 졸음쉼터 안내 ⇒ [정차했어요] ⇒ 휴식 15분 ⇒ 1단계로 다시 출발 (카메라 감시 계속)

⇒ 경고는 **규칙이 즉시 결정**, AI는 **확인 및 설명 담당** (AI가 늦거나 틀려도 경고 자체 변경 X)

### 설계 이유

| 질문 | 답 |
| --- | --- |
| 왜 눈 판정을 폰에서? | 1초마다 사진 전송 시 2시간에 7,200장 ⇒ 폰에서 판정 후 **의심 순간 사진 1장만** 전송 |
| 왜 서버에서 한 번 더? | ML Kit = 내부를 볼 수 없는 블랙박스 ⇒ 직접 학습한 CNN과 EAR로 재확인 · 오경보 감소 |
| LLM이 틀리면? | 단계는 규칙이 결정 · 숫자는 코드가 세고 불일치 시 템플릿 문장으로 교체 |
| 개인정보는? | 평소 얼굴 사진은 폰 밖으로 안 나감 · 졸음 확정 사진만 저장 · 관리자만 열람 · 30일 후 삭제 |

## 2️⃣ 경고 단계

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
    S0["<b>0단계 정상</b>"]
    S1["<b>1단계 주의</b><br/><small>가벼운 알림 (화면 전환 X)<br/>AI 호출 X</small>"]
    S2["<b>2단계 휴식 권고</b><br/><small>경고 화면 · 음성 퀴즈 필수<br/>졸음쉼터 안내</small>"]
    S3["<b>3단계 긴급</b><br/><small>30초마다 반복 경고<br/>[깨어 있어요] 응답 · 관리자 긴급 알림</small>"]
    S0 -->|"10분 안 1회"| S1 -->|"10분 안 2회"| S2 -->|"3회 이상 · 2단계 중 또 졸음<br/>퀴즈 2번 실패"| S3
    S1 -.->|"10분간 졸음 없음"| S0
    S2 -.->|"휴식 15분"| S1
    S3 -.->|"관리자 조치완료 (2 · 3단계)"| S0
    classDef gray fill:#f8f9fa,stroke:#adb5bd,stroke-width:1.5px,color:#212529
    classDef yellow fill:#fff9db,stroke:#fcc419,stroke-width:1.5px,color:#212529
    classDef orange fill:#fff4e6,stroke:#ff922b,stroke-width:1.5px,color:#212529
    classDef red fill:#fff5f5,stroke:#fa5252,stroke-width:1.5px,color:#212529
    class S0 gray
    class S1 yellow
    class S2 orange
    class S3 red
```

| 단계 | 조건 | 대응 | 해제 |
| --- | --- | --- | --- |
| 1단계 주의 | 10분 안 졸음 1회 | 가벼운 알림 · 고정 문장 (AI 없음) | 10분간 졸음 없음 |
| 2단계 휴식 권고 | 10분 안 졸음 2회 | 경고 화면 · 음성 퀴즈 · 졸음쉼터 안내 | 휴식 15분 ⇒ 1단계 · 관리자 조치완료 ⇒ 0단계 |
| 3단계 긴급 | 3회 이상 · 2단계 중 또 졸음 · 퀴즈 2번 실패 | 반복 경고 · [깨어 있어요] 응답 확인 · 관리자 긴급 알림 | 관리자 조치완료만 |
- 단계는 **올라가기만** (운행 다시 시작으로 경고 끄기 불가)
- 서버 재시작 시 DB 경고 기록으로 단계 · 10분 졸음 기록 복원

## 3️⃣ ERD

```mermaid
erDiagram
    users ||--o{ sleep_events : "경고 기록"
    employees ||..o| users : "사번 확인"
    users {
        int id PK
        string email
        string name
        string role "user / admin"
        string provider "email / google"
        string phone
        string vehicle_no
        string emp_no
    }
    sleep_events {
        int id PK
        int user_id FK
        int stage "1~3"
        string reason "microsleep / perclos / rest_overdue / no_response"
        string method "ear / cnn / mlkit"
        float ear
        float eye_closed_prob
        float perclos
        text summary "LLM 요약"
        text report "Agent 보고서 JSON"
        string photo_path
        float latitude
        float longitude
        string status "미확인 / 확인 / 조치완료 / 휴식완료"
    }
    employees {
        string emp_no PK
        string name
    }
```

| 테이블 | 설명 | 주요 컬럼 |
| --- | --- | --- |
| `users` | 기사 · 관리자 계정 | `role` · `provider` · `vehicle_no` · `emp_no` |
| `sleep_events` | 졸음 경고 기록 | `stage` · `reason` · `report` · `photo_path` · `status` |
| `employees` | 가입 가능한 사번 목록 | `emp_no` · `name` |
- `users` **1 : N** `sleep_events` (한 기사가 여러 경고 보유)
- 운행 중 상태 (단계 · 10분 졸음 횟수 · 개인 기준 EAR) = 서버 메모리 저장

## 4️⃣ API 요약

> 전체 명세 = README (api) · 서버 실행 후 `/docs`
> 

| 구분 | 주요 엔드포인트 |
| --- | --- |
| 회원 | `POST /users/signup` · `POST /users/login` · `POST /users/google` · `GET /users/me` |
| 운행 | `POST /drive/start` · `POST /drive/calibrate` · `POST /drive/ping` · `POST /drive/rest` · `POST /drive/end` |
| 감지 | `POST /detect` (졸음 의심 사진 확인 ⇒ 단계 결정) |
| 음성 퀴즈 | `POST /quiz/answer` |
| 경고 기록 | `GET /events/my` · `PATCH /events/{event_id}/status` |
| 규정 · 지도 | `POST /chat` · `POST /rest-areas/road-distance` |
| 관리자 | `GET /admin/events` · `GET /admin/users` · `GET /admin/stats/stage` · `GET /admin/stats/hourly` |

---

# AI 및 데이터

## 1️⃣ AI 파이프라인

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
    S1["<b>① 모바일 1차 판정</b><br/><small>Google ML Kit 눈 뜸 확률<br/>⇒ 미세수면 · PERCLOS 의심</small>"]
    S2["<b>② 서버 2차 검증</b><br/><small>MediaPipe ⇒ 눈 크롭 ⇒ CNN (감음 0.4)<br/>+ EAR (0.23) ⇒ 둘 다 뜸일 때만 취소</small>"]
    S3["<b>③ 경고 확정 · 단계 분류</b><br/><small>사전 정의 규칙 기반<br/>1 · 2 · 3단계</small>"]
    S4["<b>④ LLM 요약</b><br/><small>gemini-3.5-flash-lite<br/>관리자 보고서 · 운행 정리</small>"]
    S5["<b>⑤ RAG 규정 검색</b><br/><small>gemini-embedding-2 + Chroma<br/>법령 8조 + 공식 자료 3건</small>"]
    CHAT["<b>규정 안내 챗봇</b><br/><small>근거 번호 [n] 포함 답변</small>"]
    S1 --> S2 --> S3 --> S4
    S5 -->|근거 규정| S4
    S5 --> CHAT
    classDef gray fill:#f8f9fa,stroke:#adb5bd,stroke-width:1.5px,color:#212529
    class S1,S2,S3,S4,S5,CHAT gray
```

## 2️⃣ 데이터셋

| 데이터 | 대상 | 촬영 방식 | 역할 |
| --- | --- | --- | --- |
| [MRL Eye Dataset](https://www.kaggle.com/datasets/akashshingha850/mrl-eye-dataset) | 외국인 37명 | 적외선 · 눈만 흑백 | 학습 1단계 (기본) |
| [AI-Hub 173 졸음운전 예방을 위한 운전자 상태 정보 영상](https://www.aihub.or.kr/aihubdata/data/view.do?dataSetSn=173) | 한국인 실제 운전자 | 적외선 | 학습 2단계 (미세조정) |
| [AI-Hub 548 안구 움직임 영상 데이터](https://aihub.or.kr/aihubdata/data/view.do?dataSetSn=548) | 한국인 845명 | 웹캠 컬러 | 학습 3단계 (서버 모델) |
| [AI-Hub 71421 디스플레이 중심 안구 움직임](https://www.aihub.or.kr/aihubdata/data/view.do?dataSetSn=71421) | 한국인 | 컬러 | 처음 보는 데이터 시험만 |
| CEW (Closed Eyes in the Wild) | 외국인 인터넷 얼굴 | — | 원인 확인만 (학습 X) |
| 팀 사진 518장 | 팀원 5명 (동의) | 갤럭시 S10 5G 컬러 | 시연 조건 확인 (학습 X) |
- 인물 (운전자) 단위 분할 ⇒ 동일 인물 중복 배제
- 실제 데이터 내 감음 비율 2 ~ 17% ⇒ 학습 시 감음 · 뜸 1:1 균등 추출
- AI-Hub 데이터 재배포 금지 ⇒ 원본 · 눈 사진은 개인 드라이브만, 숫자 · 모델만 공유

## 3️⃣ CNN 학습 결과

같은 ResNet18 모델 · 데이터만 단계적으로 추가

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'fontFamily': 'Pretendard, -apple-system, BlinkMacSystemFont, sans-serif',
    'xyChart': { 'backgroundColor': 'transparent', 'plotColorPalette': '#adb5bd, #4dabf7', 'width': 420 }
  }
}}%%
xychart-beta
    title "적외선 실제 도로 운전자 118명"
    x-axis ["MRL 단독", "AI-Hub 173 미세조정"]
    y-axis "균형 정확도 (%)" 50 --> 100
    bar [82.5, 0]
    bar [0, 93.8]
```

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'fontFamily': 'Pretendard, -apple-system, BlinkMacSystemFont, sans-serif',
    'xyChart': { 'backgroundColor': 'transparent', 'plotColorPalette': '#adb5bd, #4dabf7', 'width': 420 }
  }
}}%%
xychart-beta
    title "웹캠 컬러 (AI-Hub 548 Validation 151명)"
    x-axis ["AI-Hub 173 미세조정", "AI-Hub 548 추가 학습"]
    y-axis "균형 정확도 (%)" 50 --> 100
    bar [83.1, 0]
    bar [0, 99.4]
```

| 모델 | 파일 | 학습 데이터 | 균형 정확도 | 상태 |
| --- | --- | --- | --- | --- |
| MRL 단독 | `eye_cnn.pt` | MRL | 82.5% | 초기 모델 |
| AI-Hub 173 미세조정 | `eye_cnn_aihub.pt` | MRL ⇒ AI-Hub 173 | 93.8% (트럭 96.5%) | 적외선 카메라용 보관 |
| **AI-Hub 548 추가 학습** | `eye_cnn_548.pt` | MRL ⇒ AI-Hub 173 ⇒ AI-Hub 548 | **99.4%** | **서버 사용 모델** |

⇒ 정확도에 영향을 준 것은 모델 종류가 아닌 **데이터** (EfficientNet-B0 · MobileNetV3도 같은 수준)

## 4️⃣ LLM · RAG

| 항목 | 내용 |
| --- | --- |
| LLM | `gemini-3.5-flash-lite` · temperature 0.2 · 실패 시 `gemini-3.1-flash-lite`로 자동 전환 |
| 호출 최적화 | 1단계는 LLM 호출 X (템플릿) ⇒ 무료 한도 절약 |
| 임베딩 | `gemini-embedding-001` ⇒ `gemini-embedding-2` 교체 · Top-1 14/16 ⇒ 15/16 · MRR 0.891 ⇒ 0.948 |
| RAG 문서 | 도로교통법 · 화물 · 여객 시행규칙 · 교통사고처리 특례법 등 법령 8조 + 공식 자료 3건 |
| 검증 | 근거 없는 숫자 · 조문 0건 · 자료 외 질문 거부 4/4 · 법령 1위 4/6 ⇒ 6/6 |

---

# 성능 평가 (KPI)

## 1️⃣ KPI 목록

| KPI | 측정 내용 | 목표 | 결과 |
| --- | --- | --- | --- |
| ① 눈 판정 정확도 | 팀 사진 518장 · ML Kit · EAR · CNN 비교 | 방법 비교 후 채택 | CNN 548 균형 정확도 **94.2%** · 진짜 졸음 잘못 취소 **0/159** |
| ② 경고까지 걸리는 시간 | 눈 감은 순간 ⇒ 경고 화면까지 20번 평균 | 측정 후 확정 | 측정 예정 |
| ③ 단계 전환 정확도 | 시나리오 12개 자동 시험 | 12개 모두 통과 | **12/12** 통과 · 추가 시나리오 16개 모두 통과 |
| ④ RAG 효과 | 규정 질문 · LLM만 vs LLM + RAG | 근거 붙은 비율 비교 | 근거 없는 숫자 · 조문 **0건** · 자료 외 거부 **4/4** |
| ⑤ 음성 퀴즈 인식률 | 깨어 있는 사람 통과율 (실기기) | 90% 이상 | 조용한 곳 **95%** · 채점 테스트 54개 통과 |
| ⑥ 음성 보고 정확도 | 음성 보고 숫자 = 실제 기록 | 숫자 틀림 0건 | 측정 예정 |
| ⑦ 서버 전송량 | 30분 운행 중 서버로 간 사진 수 | 1초마다 전송 (1,800장) 대비 감소 | 측정 예정 |

## 2️⃣ KPI ① 눈 판정 정확도

- 평가 데이터: 팀원 5명 518장 (뜬 눈 160 · 반쯤 감음 109 · 완전히 감음 159 + 마스크 · 선글라스 · 고개 숙임 · 고개 돌림 90)
- 핵심 지표: **놓친 비율** (졸았는데 못 잡은 비율 · 가장 위험한 오류)
- 기록: W&B `eye-kpi1` (숫자 · 표 · 그래프만, 사진 없음)

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'fontFamily': 'Pretendard, -apple-system, BlinkMacSystemFont, sans-serif',
    'xyChart': { 'backgroundColor': 'transparent', 'plotColorPalette': '#adb5bd, #4dabf7', 'width': 700 }
  }
}}%%
xychart-beta
    title "반쯤 감은 눈 포함 놓친 비율 (낮을수록 좋음)"
    x-axis ["폰 EAR", "ML Kit", "서버 EAR", "CNN MRL", "CNN 미세조정", "CNN 548"]
    y-axis "놓친 비율 (%)" 0 --> 80
    bar [70.1, 22.4, 20.9, 19.8, 22.0, 0]
    bar [0, 0, 0, 0, 0, 11.6]
```

| 방법 | 기준 | 완전히 감음 균형 정확도 | 반쯤 포함 균형 정확도 | 반쯤 포함 놓친 비율 |
| --- | --- | --- | --- | --- |
| 폰 EAR (ML Kit 윤곽 점) | 0.20 | 71.1% | 64.9% | 70.1% |
| 앱 ML Kit 눈 뜸 확률 | 0.4 미만 | 100% | 88.8% | 22.4% |
| 서버 EAR (MediaPipe) | 0.23 미만 | 100% | 89.6% | 20.9% |
| CNN (MRL만) | 0.4 이상 | 100% | 90.1% | 19.8% |
| CNN (AI-Hub 173 미세조정) | 0.4 이상 | 100% | 89.0% | 22.0% |
| **CNN 548 (채택)** | 0.4 이상 | **100%** | **94.2%** | **11.6%** |

### 서버 2차 확인 결과

| 조합 | 진짜 졸음 잘못 취소 | 반쯤 감음 취소 | 뜬 눈 걸러 냄 |
| --- | --- | --- | --- |
| 서버 EAR만 | 0/159 | 34.9% | 100% |
| CNN 미세조정만 | 0/159 | 48.6% | 100% |
| CNN 미세조정 + EAR | 0/159 | 26.6% | 100% |
| **CNN 548 + EAR (채택)** | **0/159** | **22.9%** | 159/160 |

### 시연 폰 실시간 확인

| 항목 | 결과 |
| --- | --- |
| 눈 감고 고개 떨구기 | 6/6 감지 |
| 실눈 40초 × 3번 | 3/3 경고 |
| 평소 운전 2명 × 10분 | 반쯤 확정 0번 |
| 평소 자세 5분 | 서버로 간 오경보 0번 |

---

# 프로젝트 정리

## 1️⃣ 트러블슈팅

| 문제 | 원인 | 해결 | 결과 |
| --- | --- | --- | --- |
| 웃는 얼굴 졸음 오판 | 볼이 올라가 눈이 가늘어짐 | 웃음 확률 0.8 이상 프레임 제외 | 앱 오판 24/96 ⇒ **0/96** |
| 고개 숙인 뜬 눈 오판 | 눈이 아닌 각도 문제 (ML Kit 10/10 오판) | 평소보다 6° · 3초 숙임 = 별도 규칙 | 고개 떨구기 6/6 감지 |
| 반쯤 감은 눈 놓침 | ML Kit 확률이 양 끝으로 몰림 (49/109) | 서버 EAR로 '평소 뜬 눈 × 0.85' 미만 확인 | 실눈 3/3 경고 |
| 폰 EAR 부정확 | 화면 속 눈 폭 약 17px | ML Kit 확률 + 서버 EAR 조합 | 완전히 감은 눈 놓침 57.9% ⇒ 0% |
| 외국인 데이터 모델 오판 | 해상도 · 촬영 환경 차이 (CEW 뜬 눈 68% 오판) | 국내 AI-Hub 548 컬러 추가 학습 | 놓친 비율 **11.6%** (최저) |
| 마스크 얼굴 인식 실패 | 얼굴 아래 가려짐 (서버 47.6% 실패) | '모름' 처리 ⇒ 3초 카메라 확인 안내 · 6초 재전송 | 판정 불가 상황 안내 |
| AI 대기로 경고 지연 | 경고 단계를 LLM · Agent가 결정 | 경고 = 규칙 즉시 · AI = 백그라운드 보고서 | 경고 지연 제거 |
| 퀴즈 오답도 통과 | 문장 틀이 같은 짝 (유사도 0.92) | 100문장 × 99 = 9,900짝 전수 채점 · 22문장 재작성 | 헷갈리는 짝 36 ⇒ **0** |
| RAG 법령 순위 밀림 | 법령 · 보도자료 혼재 | 문서 종류 구분 · 핵심 경로는 법령만 검색 | 법령 1위 4/6 ⇒ **6/6** |
| 처벌 질문 거절 | 근거에 '과로'만 존재 | 처벌 질문 안내 규칙 추가 | 제154조 · 특례법 근거 제시 |

## 2️⃣ 한계

- 팀원 5명 사진으로만 평가 ⇒ 처음 보는 사람 · 차 안 · 야간 성능 미측정
- 일부러 꽉 감은 눈으로 촬영 ⇒ 실제로 조는 눈은 더 애매할 가능성
- 실눈 판정의 큰 개인차 (0.4 미만 비율 100% vs 2.4%)
- 선글라스 · 계기판 내려다보기 = 눈 사진만으로 구분 불가
- 정차 여부 GPS 미확인 ([정차했어요] 응답 + 서버 시각으로 확인)
- 주행 소음 속 STT 인식률 미측정

## 3️⃣ 개선 계획

- 실제 차량 · 야간 환경 데이터 수집 및 재평가
- 적외선 카메라 연동 (적외선 모델 `eye_cnn_aihub.pt` 보관 중)
- 실제 SMS · 이메일 인증 연동 (현재 시연용)
- GPS 기반 정차 확인
- 운행 중 상태의 외부 저장소 (Redis 등) 보관

---

# 설치 및 실행

```bash
# 저장소 복제
git clone https://github.com/eunbipark0223-max/sleep_detector.git

# 서버
cd sleep_detector/sleep_detector_api
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env      # DB · SECRET_KEY · GEMINI_API_KEY 등 입력
python main.py              # http://127.0.0.1:8000/docs

# 앱
cd ../sleep_detector_app
flutter pub get
flutter run
```

- MySQL 빈 DB `sleep_detector` (utf8mb4) 필요 · 테이블 자동 생성
- 모델 파일 (`.pt` · `.task`) · `google-services.json` = GitHub 미포함, 팀 드라이브 공유

# 프로젝트 구조

```
sleep_detector/
├── sleep_detector_api/      서버 (FastAPI + MySQL)
│   ├── main.py · config.py  서버 시작점 · 기준값
│   ├── routers/             API (user · detect · quiz · event · chat · rest_area · admin)
│   ├── services/            눈 판정 · 단계 · 타이머 · LLM · RAG · Agent · 퀴즈
│   ├── database/ models/    MySQL 연결 · 테이블 정의
│   ├── knowledge/           RAG 규정 문서
│   ├── ml_models/           눈 판정 모델 (GitHub 미포함)
│   ├── static/              관리자 웹
│   └── tools/               KPI · 시연 스크립트
├── sleep_detector_app/      운전자 앱 (Flutter)
│   └── lib/                 screens · services · models · widgets · tools
└── notebooks/               CNN 학습 · KPI 노트북 (Colab)
```

> `.env` · `uploads/` (얼굴 사진) · 모델 파일 · 학습 데이터 = 보안 · 용량 · 데이터 이용 약관 문제로 GitHub 미업로드
>