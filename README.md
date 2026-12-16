<div align="center">

<img src="docs/images/banner.jpg" width="100%" alt="졸음 가드 배너" />

# AI 기반 상용차 운전자 졸음 감지 및 능동형 안전 대응 서비스

> 스마트폰 카메라 1차 분석 + 서버 AI 2차 판정으로 **운전자의 졸음 감지**<br/>
단계별 경고 · 음성 퀴즈 · 휴게 안내 · 관리자 긴급 대응으로 **졸음운전 사고 예방**<br/>

![Flutter](https://img.shields.io/badge/Flutter-3.44-555555?style=flat-square&logo=flutter&logoColor=white&labelColor=02569B)
![Python](https://img.shields.io/badge/Python-3.11-555555?style=flat-square&logo=python&logoColor=white&labelColor=3776AB)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-555555?style=flat-square&logo=fastapi&logoColor=white&labelColor=009688)
![MySQL](https://img.shields.io/badge/MySQL-8-555555?style=flat-square&logo=mysql&logoColor=white&labelColor=4479A1)
<br>
![PyTorch](https://img.shields.io/badge/PyTorch-ResNet18-555555?style=flat-square&logo=pytorch&logoColor=white&labelColor=EE4C2C)
![Gemini](https://img.shields.io/badge/Gemini-RAG%20·%20Agent-555555?style=flat-square&logo=googlegemini&logoColor=white&labelColor=4264D2)
![Firebase](https://img.shields.io/badge/Firebase-Auth-555555?style=flat-square&logo=firebase&logoColor=black&labelColor=FFCA28)
![Railway](https://img.shields.io/badge/Railway-Deploy-555555?style=flat-square&logo=railway&logoColor=white&labelColor=222222)

[배포 사이트](https://sleepdetector-production-aecd7971.up.railway.app) · [API 문서](https://sleepdetector-production-aecd7971.up.railway.app/docs) · [서버 README](sleep_detector_api/README.md) · [앱 README](sleep_detector_app/README.md) · [노트북 README](notebooks/README.md)

</div>

| 항목 | 내용                                          |
| --- |---------------------------------------------|
| 개발 기간 | 2026.10.12 \~ 2026.11.26 (6주)               |
| 과정 | 메가스터디 교육 그룹 · 빅데이터 기반 AI 활용 앱 & 웹 개발자 (풀스택) |

## ℹ️ 프로젝트 소개

### 1️⃣ 기획 배경

| 문제 | 근거 |
| --- | --- |
| 졸음운전은 가장 치명적인 사고 원인 | 사고 100건당 사망자 13.4명 ⇒ 과속의 **1.9배** |
| 사업용 화물차의 높은 위험 | 1만 대당 사망자 3.64명 ⇒ 자가용의 **2.8배** |
| 휴게 규정 확인 수단 부재 | 2시간 운전 후 15분 휴식 규정 존재 · 15분 미만 휴게 응답 **52.3%** · DTG 제출률 50% 미만 |

<details>
<summary><b>📁 화물차 사고 치사율 및 DTG 제출률 추이</b></summary>

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'fontFamily': 'Pretendard, -apple-system, BlinkMacSystemFont, sans-serif',
    'xyChart': { 'backgroundColor': 'transparent', 'plotColorPalette': '#5b76b8, #d5def2', 'width': 420 }
  }
}}%%
xychart-beta horizontal
    title "사고 100건당 사망자 (명)"
    x-axis ["졸음운전", "주시태만", "과속", "안전거리"]
    y-axis "명" 0 --> 15
    bar [13.4, 0, 0, 0]
    bar [0, 11.4, 7.1, 6.3]
```

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'fontFamily': 'Pretendard, -apple-system, BlinkMacSystemFont, sans-serif',
    'xyChart': { 'backgroundColor': 'transparent', 'plotColorPalette': '#d5def2, #5b76b8', 'width': 330 }
  }
}}%%
xychart-beta
    title "화물차 1만 대당 사망자 (명)"
    x-axis ["자가용", "사업용"]
    y-axis "명" 0 --> 4
    bar [1.3, 0]
    bar [0, 3.64]
```

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'fontFamily': 'Pretendard, -apple-system, BlinkMacSystemFont, sans-serif',
    'xyChart': { 'backgroundColor': 'transparent', 'plotColorPalette': '#5b76b8', 'width': 330 }
  }
}}%%
xychart-beta
    title "화물차 DTG 제출률 (%)"
    x-axis ["2023", "2024", "2025", "2026.8"]
    y-axis "%" 0 --> 60
    bar [43.1, 46.8, 49.1, 47.9]
```

</details>

### 2️⃣ 기존 서비스와의 차이

| 구분 | 졸음 발생 전 | 졸음 발생 시 | 졸음 발생 후 |
| --- | --- | --- | --- |
| 현재 국내 화물차 | 운행기록장치 (DTG) | 차로이탈 경고 | 대응 없음 |
| **졸음 가드** | 개인 눈 기준 측정 · 2시간 휴게 알림 · 휴게 현황 관리자 공유 | 폰 ML Kit 1차 · 서버 CNN + EAR 2차 · 규칙 단계 즉시 경고 | 음성 퀴즈 · 졸음쉼터 안내 · 15분 휴식 · Agent 보고서 · 관리자 조치완료 |

## ℹ️ 주요 기능

| 대상 | 기능 | 설명 |
| --- | --- | --- |
| 기사 앱 | 1차 졸음 감지 | 폰 ML Kit 실시간 눈 감김 · 고개 숙임 판정 · 의심 순간만 사진 1장 전송 |
| | 단계별 경고 | 10분 안 졸음 횟수 ⇒ 1 \~ 3단계 화면 · 경고음 · 음성 안내 |
| | 음성 퀴즈 | 2단계 진입 시 따라 말하기로 각성 확인 · 2번 실패 시 단계 상승 |
| | 휴게 관리 | 2시간 연속 운전 휴게 알림 · 졸음쉼터 지도 · 15분 휴식 타이머 |
| | 기록 · 도우미 | 운행 리포트 · 운행 기록 달력 · RAG 규정 도우미 챗봇 |
| 서버 | 2차 판정 | MediaPipe EAR + CNN 재확인 · 확실히 뜬 눈만 경고 취소 |
| | AI 보고서 | LLM 상황 요약 · RAG 근거 규정 · Agent 관리자 보고서 |
| 관리자 웹 | 긴급 관제 | 3단계 알림 띠 · 알림음 · 경고 상세 · [조치완료]로 앱 단계 해제 |
| | 기사 관리 · 통계 | 운행 중 기사 · 누적 경고 · 시간대별 · 주간 추이 |

## ℹ️ 대표 화면

### 1️⃣ 기사 앱

![기사 앱](docs/images/app_main.png)

### 2️⃣ 관리자 웹

<div align="center">
<img src="docs/images/web_main.png" width="90%" alt="관리자 웹" /><br/>
<sub>실시간 관제 대시보드 · 3단계 긴급 알림 · 기사별 운행 및 경고 이력 관리</sub>
</div>

## ℹ️ 시스템 구성

### 1️⃣ 아키텍처

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'fontFamily': 'Pretendard, -apple-system, BlinkMacSystemFont, sans-serif',
    'lineColor': '#94a3b8',
    'edgeLabelBackground': '#ffffff',
    'clusterBkg': '#f8fafc',
    'clusterBorder': '#cbd5e1'
  },
  'flowchart': { 'wrappingWidth': 500 }
}}%%
flowchart LR
    subgraph APP["운전자 앱 (Flutter)"]
        A1["<b>① 졸음 감지</b><br/><small>카메라 · ML Kit 1차 판정 · 개인 기준</small>"]
        A2["<b>② 운행 관리</b><br/><small>운행 시작 · 종료 · 연속 운전 시간</small>"]
        A3["<b>③ 음성 응답</b><br/><small>STT 퀴즈 정답 · 기사 음성 보고</small>"]
        A4["<b>④ 단계별 경고</b><br/><small>경고 단계별 화면 · TTS 안내</small>"]
        A5["<b>⑤ 부가 기능</b><br/><small>졸음쉼터 지도 · 규정 도우미 채팅</small>"]
    end
    subgraph API["API 서버 (FastAPI · Railway)"]
        R["<b>라우터</b><br/><small>/detect · /drive · /quiz · /chat · /admin<br/>/events · /users · /rest-areas</small>"]
        S1["<b>① 판정</b><br/><small>face_service<br/>EAR + CNN · 눈 자르기</small>"]
        S2["<b>② 단계 관리</b><br/><small>sleep_state<br/>단계 · 운전 시간</small>"]
        S3["<b>③ AI 판단</b><br/><small>llm · rag · agent<br/>요약 · 규정 · 결정</small>"]
        S4["<b>④ 부가 기능</b><br/><small>voice_quiz · chat<br/>퀴즈 채점 · 규정 안내</small>"]
        R --> S1 & S2 & S3 & S4
    end
    A1 -->|의심 사진| R
    A2 -->|30초 ping| R
    A3 -->|퀴즈 답| R
    R -->|경고 · 퀴즈| A4
    A5 -->|규정 질문| R
    S3 -->|요약 · 검색| GM["<b>Gemini</b><br/><small>LLM · 임베딩</small>"]
    S4 -->|쉼터 순위| KK["<b>카카오모빌리티</b><br/><small>도로 거리 · 시간</small>"]
    R -->|저장 · 복원| DB[("<b>MySQL</b><br/><small>계정 · 졸음 경고 · 인증 사번</small>")]
    DB -->|조회 · 조치| ADM["<b>관리자 웹</b><br/><small>admin.html</small>"]
    FB["<b>Firebase</b><br/><small>Authentication · 구글 로그인</small>"]
    APP -->|구글 로그인| FB
    ADM -->|구글 로그인| FB
    R -->|id_token 검증| FB
    classDef gray fill:#f5f7fb,stroke:#cbd5e1,stroke-width:1.5px,color:#1e293b
    classDef blue fill:#e8eefb,stroke:#5b76b8,stroke-width:1.5px,color:#1e293b
    classDef yellow fill:#faf3dc,stroke:#d9b85c,stroke-width:1.5px,color:#1e293b
    class A1,A2,A3,A4,A5,GM,KK,DB,FB gray
    class R,S1,S2,S3,S4 blue
    class ADM yellow
```

### 2️⃣ 졸음 감지 및 경고 흐름

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'fontFamily': 'Pretendard, -apple-system, BlinkMacSystemFont, sans-serif',
    'lineColor': '#94a3b8',
    'edgeLabelBackground': '#ffffff'
  },
  'flowchart': { 'wrappingWidth': 500 }
}}%%
flowchart LR
    A["<b>① 앱 1차 판정</b><br/><small>ML Kit 실시간<br/>감김 1.5초 · PERCLOS 15% · 숙임 3초</small>"]
    B["<b>② 서버 2차 판정</b><br/><small>EAR + CNN<br/>둘 다 확실히 뜸 ⇒ 취소</small>"]
    C["<b>③ 규칙 단계 결정</b><br/><small>10분 안 졸음 횟수<br/>⇒ 1 ~ 3단계 (0.1초 미만 응답)</small>"]
    D["<b>④ 앱 경고</b><br/><small>화면 · 음성<br/>2단계 퀴즈 · 3단계 잠금</small>"]
    E["<b>⑤ AI 보고서</b><br/><small>2단계부터 백그라운드<br/>LLM · RAG · Agent</small>"]
    F["<b>⑥ 관리자 웹</b><br/><small>긴급 알림 · 보고서<br/>[조치완료] ⇒ 0단계</small>"]
    A -->|의심 사진 1장| B -->|졸음 확정| C --> D
    C --> E --> F
    classDef gray fill:#f5f7fb,stroke:#cbd5e1,stroke-width:1.5px,color:#1e293b
    classDef blue fill:#e8eefb,stroke:#5b76b8,stroke-width:1.5px,color:#1e293b
    class A,D,F gray
    class B,C,E blue
```

> 경고 단계는 AI가 아닌 **규칙**으로 즉시 결정 · AI는 응답 뒤 보고서만 작성 ⇒ 경고 지연 방지

### 3️⃣ 경고 단계

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'fontFamily': 'Pretendard, -apple-system, BlinkMacSystemFont, sans-serif',
    'lineColor': '#94a3b8',
    'edgeLabelBackground': '#ffffff'
  },
  'flowchart': { 'wrappingWidth': 500 }
}}%%
flowchart LR
    S0["<b>0단계</b><br/><small>정상</small>"]
    S1["<b>1단계 주의</b><br/><small>알림 + 음성</small>"]
    S2["<b>2단계 휴식 권고</b><br/><small>음성 퀴즈 · 쉼터 안내</small>"]
    S3["<b>3단계 긴급</b><br/><small>잠금 경고 화면 · 관리자 알림</small>"]
    S0 -->|10분 내 1회| S1 -->|10분 내 2회| S2 -->|3회 · 퀴즈 2번 실패| S3
    S1 -.->|10분 졸음 없음| S0
    S2 -.->|휴식 15분| S1
    S3 -.->|관리자 조치완료| S0
    classDef green fill:#e7f4ec,stroke:#529e6c,stroke-width:1.5px,color:#1e293b
    classDef yellow fill:#faf3dc,stroke:#d9b85c,stroke-width:1.5px,color:#1e293b
    classDef orange fill:#faece0,stroke:#d98a4e,stroke-width:1.5px,color:#1e293b
    classDef red fill:#f9e6e6,stroke:#c95b5b,stroke-width:1.5px,color:#1e293b
    class S0 green
    class S1 yellow
    class S2 orange
    class S3 red
```

## ℹ️ 기술 스택

| 구분 | 기술 |
| --- | --- |
| 기사 앱 | ![Flutter](https://img.shields.io/badge/Flutter-3.44-555555?style=flat-square&logo=flutter&logoColor=white&labelColor=02569B) ![Dart](https://img.shields.io/badge/Dart-SDK-555555?style=flat-square&logo=dart&logoColor=white&labelColor=0175C2) ![ML Kit](https://img.shields.io/badge/ML%20Kit-Face%20Detection-555555?style=flat-square&logo=google&logoColor=white&labelColor=4285F4) ![flutter_tts](https://img.shields.io/badge/flutter__tts-TTS-555555?style=flat-square&logo=flutter&logoColor=white&labelColor=0277BD) ![speech_to_text](https://img.shields.io/badge/speech__to__text-STT-555555?style=flat-square&logo=dart&logoColor=white&labelColor=1565C0) ![Kakao Map](https://img.shields.io/badge/Kakao%20Map-WebView-555555?style=flat-square&logo=kakao&logoColor=black&labelColor=FFCD00) |
| API 서버 | ![Python](https://img.shields.io/badge/Python-3.11-555555?style=flat-square&logo=python&logoColor=white&labelColor=3776AB) ![FastAPI](https://img.shields.io/badge/FastAPI-0.115-555555?style=flat-square&logo=fastapi&logoColor=white&labelColor=009688) ![OpenCV](https://img.shields.io/badge/OpenCV-Vision-555555?style=flat-square&logo=opencv&logoColor=white&labelColor=5C3EE8) ![MediaPipe](https://img.shields.io/badge/MediaPipe-Face%20Landmarker-555555?style=flat-square&logo=google&logoColor=white&labelColor=0097A7) ![JWT](https://img.shields.io/badge/JWT-Auth-555555?style=flat-square&logo=jsonwebtokens&logoColor=white&labelColor=222222) |
| 인증 | ![Firebase](https://img.shields.io/badge/Firebase-Auth-555555?style=flat-square&logo=firebase&logoColor=black&labelColor=FFCA28) ![Google](https://img.shields.io/badge/Google-OAuth%20%2F%20id__token-555555?style=flat-square&logo=google&logoColor=white&labelColor=4285F4) ![Argon2](https://img.shields.io/badge/Argon2-Password%20Hash-555555?style=flat-square&logo=jsonwebtokens&logoColor=white&labelColor=2B2D42) ![Gmail SMTP](https://img.shields.io/badge/Gmail-SMTP-555555?style=flat-square&logo=gmail&logoColor=white&labelColor=EA4335) |
| 데이터베이스 | ![MySQL](https://img.shields.io/badge/MySQL-8-555555?style=flat-square&logo=mysql&logoColor=white&labelColor=4479A1) ![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector%20DB-555555?style=flat-square&logo=googlegemini&logoColor=white&labelColor=4264D2) |
| AI 모델 | ![PyTorch](https://img.shields.io/badge/PyTorch-ResNet18-555555?style=flat-square&logo=pytorch&logoColor=white&labelColor=EE4C2C) ![Gemini](https://img.shields.io/badge/Gemini-RAG%20·%20Agent-555555?style=flat-square&logo=googlegemini&logoColor=white&labelColor=4264D2) ![Colab](https://img.shields.io/badge/Colab-T4-555555?style=flat-square&logo=googlecolab&logoColor=black&labelColor=F9AB00) ![Gemini 3.5 flash-lite](https://img.shields.io/badge/Gemini%203.5-flash--lite-555555?style=flat-square&logo=googlegemini&logoColor=white&labelColor=0288D1) ![gemini-embedding-2](https://img.shields.io/badge/gemini--embedding--2-Embedding-555555?style=flat-square&logo=googlegemini&logoColor=white&labelColor=00897B) |
| 관리자 웹 | ![HTML5](https://img.shields.io/badge/HTML5-Web-555555?style=flat-square&logo=html5&logoColor=white&labelColor=E34F26) ![JavaScript](https://img.shields.io/badge/JavaScript-ES6-555555?style=flat-square&logo=javascript&logoColor=black&labelColor=F7DF1E) (`admin.html` · `api.js`) |
| 외부 API · 데이터 | ![Kakao Mobility](https://img.shields.io/badge/Kakao%20Mobility-길찾기%20API-555555?style=flat-square&logo=kakao&logoColor=black&labelColor=FFCD00) ![공공데이터포털](https://img.shields.io/badge/공공데이터-졸음쉼터-555555?style=flat-square&logo=google&logoColor=white&labelColor=0052A4) ![AI-Hub](https://img.shields.io/badge/AI--Hub-Dataset-555555?style=flat-square&logo=google&logoColor=white&labelColor=1E40AF) ![MRL](https://img.shields.io/badge/MRL-Eye%20Dataset-555555?style=flat-square&logo=google&logoColor=white&labelColor=334155) ![국가법령정보센터](https://img.shields.io/badge/국가법령정보센터-법령%20데이터-555555?style=flat-square&logo=google&logoColor=white&labelColor=0F766E) |
| 협업 · 배포 | ![GitHub](https://img.shields.io/badge/GitHub-Repo-555555?style=flat-square&logo=github&logoColor=white&labelColor=181717) ![Railway](https://img.shields.io/badge/Railway-Deploy-555555?style=flat-square&logo=railway&logoColor=white&labelColor=222222) ![Weights & Biases](https://img.shields.io/badge/W%26B-Experiment-555555?style=flat-square&logo=weightsandbiases&logoColor=black&labelColor=FFBE00) ![Notion](https://img.shields.io/badge/Notion-Docs-555555?style=flat-square&logo=notion&logoColor=white&labelColor=111111) ![Slack](https://img.shields.io/badge/Slack-Chat-555555?style=flat-square&logo=slack&logoColor=white&labelColor=4264D2) |

## ℹ️ 성능 평가 (KPI)

| KPI | 목표 | 결과 | 판정 |
| --- | --- | --- | --- |
| 1️⃣ 눈 판정 정확도 | 판정 방식 비교 후 채택 · 진짜 졸음 오취소 0건 | CNN (AI-Hub 안구 움직임 영상 데이터) 반쯤 감은 눈 포함 **94.2%** · 오취소 0/159 | ✅ 달성 |
| 2️⃣ 경고 지연 시간 | 졸음 의심 ⇒ 경고 0.5초 이내 | 평균 **0.21초** · 최대 0.26초 (20/20) | ✅ 달성 |
| 3️⃣ 단계 전환 정확도 | 필수 시나리오 12개 전부 통과 | **12/12** (+ 추가 16개 통과) | ✅ 달성 |
| 4️⃣ RAG 도입 효과 | 지어낸 조문 0건 · 정답률 향상 | 정답률 16% ⇒ **94%** · 지어낸 조항 26 ⇒ **0** | ✅ 달성 |
| 5️⃣ 음성 인식 | 주행 소음 속 90% 이상 | 조용한 곳 **95%** · 주행 소음 **67%** | ⚠️ 일부 미달 |
| 6️⃣ 서버 전송량 | 1초마다 전송 대비 90% 감소 | 1,800장 ⇒ 180장 · 81.4MB ⇒ 8.1MB (**90% ↓**) | ✅ 달성 |

<details>
<summary><b>1️⃣ 눈 판정 정확도</b></summary>

| 판정 방식 | 완전히 감음 | 반쯤 감은 눈 포함 |
| --- | --- | --- |
| 앱 EAR (0.2 미만) | 71.1% | 64.9% |
| 앱 ML Kit (0.4 미만) | 100% | 88.8% |
| 서버 EAR (0.23 미만) | 100% | 89.6% |
| CNN (MRL Eye Dataset) | 100% | 90.1% |
| **CNN (AI-Hub 안구 움직임 영상 데이터) · 채택** | **100%** | **94.2%** |

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'fontFamily': 'Pretendard, -apple-system, BlinkMacSystemFont, sans-serif',
    'xyChart': { 'backgroundColor': 'transparent', 'plotColorPalette': '#d5def2, #5b76b8', 'width': 420 }
  }
}}%%
xychart-beta horizontal
    title "졸음 놓친 비율 (%)"
    x-axis ["앱 EAR", "앱 ML Kit", "CNN(미세조정)", "서버 EAR", "CNN(MRL Eye)", "CNN(AI-Hub 안구 움직임)"]
    y-axis "%" 0 --> 80
    bar [70.1, 22.4, 22, 20.9, 19.8, 0]
    bar [0, 0, 0, 0, 0, 11.6]
```

- 측정 데이터: 팀 사진 · 영상 428장 (학습 미사용)
- 지표: 균형 정확도 = (감음 재현율 + 뜸 재현율) ÷ 2
- 결과 반영: 앱 = ML Kit 확률 · 서버 = EAR + CNN (AI-Hub 안구 움직임 영상 데이터) 이중 확인
- 서버 취소 규칙 안정성: 감은 눈 잘못 취소 **0/159** · AI-Hub 안구 움직임 영상 데이터 감은 눈 잘못 취소 0/900

| 조건 | 결과 | 대응 |
| --- | --- | --- |
| 고개 숙임 | 뜬 눈 10장 감음 오판 | 앱 고개 숙임 규칙 (평소보다 6° · 3초) |
| 고개 돌림 | 20장 중 1장 오판 | 서버 2차 판정에서 취소 |
| 선글라스 + 감은 눈 | 10장 중 2장만 의심 | 남은 한계 |
| 마스크 | 40장 중 8장 판정 불가 | 3초 카메라 안내 · 6초 재전송 |

</details>

<details>
<summary><b>2️⃣ 경고 지연 시간</b></summary>

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'fontFamily': 'Pretendard, -apple-system, BlinkMacSystemFont, sans-serif',
    'xyChart': { 'backgroundColor': 'transparent', 'plotColorPalette': '#5b76b8, #d5def2', 'width': 420 }
  }
}}%%
xychart-beta horizontal
    title "경고 지연 시간 (초)"
    x-axis ["목표", "실제 평균", "사진 변환", "서버 왕복", "화면"]
    y-axis "초" 0 --> 0.5
    bar [0.5, 0.21, 0, 0, 0]
    bar [0, 0, 0.1, 0.07, 0.05]
```

- 측정: 실제 서버 · 갤럭시 S10 · 20회 · 폰 밀리초 자동 기록 (1차 판정 제외)
- 결과: 평균 0.21초 · 최대 0.26초 · 20/20 통과
- 가장 긴 구간: 사진 변환 (카메라 프레임 ⇒ jpg)

</details>

<details>
<summary><b>3️⃣ 단계 전환 정확도</b></summary>

| 구분 | 필수 시나리오 (12개) |
| --- | --- |
| 단계 올라가기 | 졸음 1번 ⇒ 1단계 · 10분 내 2번 ⇒ 2단계 · 10분 안 3번 ⇒ 3단계 |
| 단계 내려가기 | 10분 졸음 없음 1단계 ⇒ 0단계 · 15분 휴식 2단계 ⇒ 1단계 · 15분 전 출발 ⇒ 거절 · 관리자 조치 3단계 ⇒ 0단계 |
| 운전 시간 · 퀴즈 | 2시간 운전 ⇒ 휴식 알림 · 퀴즈 통과 ⇒ 단계 유지 · 퀴즈 2번 실패 ⇒ 한 단계 상승 |
| 잘못된 경고 막기 | 짧은 깜빡임 ⇒ 취소 · 얼굴 없는 사진 ⇒ 취소 |

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'fontFamily': 'Pretendard, -apple-system, BlinkMacSystemFont, sans-serif',
    'lineColor': '#94a3b8'
  },
  'flowchart': { 'wrappingWidth': 500 }
}}%%
flowchart LR
    A["<b>① 채점 기준 정의</b><br/><small>시나리오별 정답 단계</small>"] --> B["<b>② 가상 기사 생성</b><br/><small>독립 테스트 계정</small>"] --> C["<b>③ 시나리오 전송</b><br/><small>졸음 · 정차 · 퀴즈 요청</small>"] --> D["<b>④ 응답 수신</b><br/><small>단계 · 출발 거절 · 로그 건수</small>"] --> E["<b>⑤ 자동 대조</b><br/><small>정답과 100% 일치 시 통과</small>"]
    classDef gray fill:#f5f7fb,stroke:#cbd5e1,stroke-width:1.5px,color:#1e293b
    class A,B,C,D,E gray
```

- 시험 도구: `tools/kpi3_scenarios.py` (임시 SQLite · 가짜 AI) · 결과 12/12 통과

</details>

<details>
<summary><b>4️⃣ RAG 도입 효과</b></summary>

| 비교 | LLM만 | LLM + RAG |
| --- | --- | --- |
| 지어낸 조항 (답 159개 중) | 26개 | **0개** |
| 자료로 답할 질문 정답률 | 16% | **94%** |
| 범위 외 질문 [모름] 응답 | 38% | 74% |
| 자료 밖 질문 오답 | 12개 | 2개 |
| 근거 표시 | 출처 없음 | 근거 번호 [n] · 규정 카드 · 출처 배지 |

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'fontFamily': 'Pretendard, -apple-system, BlinkMacSystemFont, sans-serif',
    'xyChart': { 'backgroundColor': 'transparent', 'plotColorPalette': '#d5def2, #5b76b8', 'width': 400 }
  }
}}%%
xychart-beta
    title "자료로 답할 질문 정답률 (%)"
    x-axis ["LLM만", "LLM + RAG"]
    y-axis "%" 0 --> 100
    bar [16, 0]
    bar [0, 94]
```

- 시험: 53문항 (자료 안 21 · 밖 32) × 2조건 × 3번 · 조건 가린 채 채점 후 직접 검토
- LLM만 사용 시 예: 삭제된 「시행규칙 제21조의3」 인용 · 택시 [4시간마다 30분] 같은 없는 규정 생성

</details>

<details>
<summary><b>5️⃣ 음성 인식</b></summary>

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'fontFamily': 'Pretendard, -apple-system, BlinkMacSystemFont, sans-serif',
    'xyChart': { 'backgroundColor': 'transparent', 'plotColorPalette': '#5b76b8', 'width': 420 }
  }
}}%%
xychart-beta
    title "주행 소음 속 통과율 (%)"
    x-axis ["첫 시험", "대책 적용", "덧셈 제외"]
    y-axis "%" 0 --> 100
    bar [64, 66, 67]
```

| 항목 | 내용 |
| --- | --- |
| 채점 | 폰이 들은 글자와 정답 문장 비교 · 70% 이상 같으면 통과 |
| 조용한 곳 | **95%** (달성) |
| 주행 소음 | **67%** (목표 90% 미달) |
| 적용한 대책 | 듣는 시간 7초 ⇒ 10초 · 오류 시 다시 듣기 · 기준 80% ⇒ 70% · 덧셈 문제 제외 |

- 미달 영향: 깨어 있어도 인식 실패 시 퀴즈 실패 ⇒ 단계 상승 가능 · 소음 환경 추가 시험 필요

</details>

<details>
<summary><b>6️⃣ 서버 전송량</b></summary>

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'fontFamily': 'Pretendard, -apple-system, BlinkMacSystemFont, sans-serif',
    'xyChart': { 'backgroundColor': 'transparent', 'plotColorPalette': '#d5def2, #5b76b8', 'width': 420 }
  }
}}%%
xychart-beta horizontal
    title "30분 운행 사진 수 (장)"
    x-axis ["1초마다 전송", "졸음 가드"]
    y-axis "장" 0 --> 2000
    bar [1800, 0]
    bar [0, 180]
```

- 측정: mock 서버 · 30분 운행
- 방식: 의심 순간 1장 + 반쯤 감은 눈 확인용 10초마다 1장
- 결과: 180장 · 8.1MB (비교 81.4MB) ⇒ **90% 감소**

</details>

## ℹ️ 시작하기

```bash
git clone [https://github.com/eunbipark0223-max/sleep_detector.git](https://github.com/eunbipark0223-max/sleep_detector.git)

# 서버
cd sleep_detector/sleep_detector_api
py -3.11 -m venv venv
venv\Scripts\activate
pip install -r requirements.txt      # torch CPU 포함
copy .env.example .env               # DB · SECRET_KEY · GEMINI_API_KEY · SMTP 등 입력
python main.py                       # [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

# 앱
cd ../sleep_detector_app
flutter pub get
flutter run
```

| 준비물 | 내용 |
| --- | --- |
| MySQL | 빈 DB `sleep_detector` (utf8mb4) · 테이블은 서버 시작 시 자동 생성 |
| 눈 판정 모델 | `eye_cnn_548.pt` · `face_landmarker.task` = 저장소 포함 |
| `google-services.json` | GitHub 미포함 · 팀 드라이브 공유 |
| 실기기 실행 | `flutter run --dart-define=API_BASE_URL=http://(PC IP):8000` (에뮬레이터 기본 `10.0.2.2:8000`) |
| 구글 로그인 | Firebase에 내 PC SHA-1 등록 (Gradle `signingReport`) |

> ML Kit · STT는 에뮬레이터에서 부정확 ⇒ 안드로이드 실기기 시험 필수 · 환경 변수 · 오류 해결은 [서버 README](sleep_detector_api/README.md) · [앱 README](sleep_detector_app/README.md)

## ℹ️ 프로젝트 구조

```txt
sleep_detector/
├── sleep_detector_api/      서버 (FastAPI + MySQL)
│   ├── main.py · config.py  서버 시작점 · 기준값
│   ├── routers/             API (user · detect · quiz · event · chat · rest_area · admin)
│   ├── services/            눈 판정 · 단계 · 타이머 · LLM · RAG · Agent · 퀴즈 · 메일
│   ├── database/ models/    MySQL 연결 · 테이블 정의
│   ├── knowledge/           RAG 규정 문서 · 퀴즈 문장
│   ├── ml_models/           눈 판정 모델 (CNN 548 · Face Landmarker)
│   ├── static/              관리자 웹
│   └── tools/               KPI · 시연 스크립트
├── sleep_detector_app/      운전자 앱 (Flutter)
│   └── lib/                 screens · services · models · widgets · tools
└── notebooks/               CNN 학습 · KPI 노트북 (Colab) · 데이터 준비 스크립트 (PC)
```

| 문서 | 내용 |
| --- | --- |
| [`sleep_detector_api/README.md`](sleep_detector_api/README.md) | 실행 환경 · DB · API 명세 · 관리자 웹 · 졸음 판정 · CNN · AI · 보안 · 모듈 상세 |
| [`sleep_detector_app/README.md`](sleep_detector_app/README.md) | 실행 환경 · 화면 · 단계별 경고 · 눈 판정 · 서버 통신 · 음성 · 코드 구성 |
| [`notebooks/README.md`](notebooks/README.md) | CNN 학습 · 실험 · KPI 노트북 · AI-Hub 데이터 준비 · 졸음쉼터 데이터 |
| `sleep_detector_api/ml_models/README.md` | 서버 모델 파일 · 담당 · 사용 여부 |
| `sleep_detector_api/knowledge/README.md` | RAG 문서 11개 · 형식 규칙 · 이용 조건 |

> `.env` · `kaggle.json` · `google-services.json` · `uploads/` (얼굴 사진) · 팀 촬영 사진 · 학습 데이터 · 자른 눈 묶음 (`*.npz`) = 보안 · 데이터 이용 약관 (AI-Hub 데이터 재배포 금지) 문제로 GitHub 미업로드

## ℹ️ 개발 과정

### 1️⃣ 요구사항

| ID | 영역 | 기능 요구사항 | 우선 |
| --- | --- | --- | --- |
| FR-01 | 인증 | 사번 회원가입 · 로그인 | P0 |
| FR-02 | 개인화 | 출발 전 개인 눈 기준 측정 (5초) | P1 |
| FR-03 | 1차 판정 | 연속 감김 1.5초 · PERCLOS 15% · 고개 숙임 3초 | P0 |
| FR-04 | 2차 판정 | CNN + EAR 재판정 · 확실히 뜬 눈은 취소 | P0 |
| FR-05 | 단계 경고 | 10분 내 졸음 횟수 ⇒ 0 \~ 3단계 화면 · 음성 | P0 |
| FR-06 | 각성 확인 | 2단계 음성 퀴즈 · 2회 실패 시 단계 상승 | P1 |
| FR-07 | 해제 | 정차 ⇒ 15분 휴식 ⇒ 1단계 / 조치완료 ⇒ 0단계 | P0 |
| FR-08 | 예방 | 2시간 연속 운전 휴게 알림 · 미준수 기록 | P1 |
| FR-09 | 관제 | 실시간 경고 · 긴급 알림 · AI 보고서 | P0 |
| FR-10 | 부가 | 졸음쉼터 안내 · 규정 도우미 · 운행 기록 · 통계 | P2 |

- P0 필수 · P1 차별점 · P2 부가 ⇒ **전부 구현**
- 비기능 요구사항: 정확성 · 성능 · 신뢰성 · 사용성 · 효율성 ⇒ KPI 1️⃣ \~ 6️⃣으로 검증 · 보안 (사진 즉시 삭제 · JWT · 해시) · 가용성 (AI 장애 시 템플릿 대체) ⇒ 설계 반영

### 2️⃣ 주요 결정

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'fontFamily': 'Pretendard, -apple-system, BlinkMacSystemFont, sans-serif',
    'lineColor': '#94a3b8'
  },
  'flowchart': { 'wrappingWidth': 500 }
}}%%
flowchart LR
    T1["<b>10/13</b><br/><small>폰 ML Kit 사용 확정</small>"] --> T2["<b>10/28</b><br/><small>CNN 서버 채택</small>"] --> T3["<b>10/29</b><br/><small>운전 중 음성 퀴즈</small>"] --> T4["<b>11/03</b><br/><small>컬러 사진 CNN 교체</small>"] --> T5["<b>11/04</b><br/><small>RAG 임베딩 교체</small>"] --> T6["<b>11/16</b><br/><small>규칙 경고 · AI 보고 분리</small>"] --> T7["<b>11/19</b><br/><small>따라 말하기 퀴즈 한정</small>"]
    classDef gray fill:#f5f7fb,stroke:#cbd5e1,stroke-width:1.5px,color:#1e293b
    class T1,T2,T3,T4,T5,T6,T7 gray
```

### 3️⃣ 브랜치 전략 · 배포

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'fontFamily': 'Pretendard, -apple-system, BlinkMacSystemFont, sans-serif',
    'lineColor': '#94a3b8'
  },
  'flowchart': { 'wrappingWidth': 500 }
}}%%
flowchart LR
    A["<b>a-face</b><br/><small>김세호</small>"]
    B["<b>b-llm</b><br/><small>장수연</small>"]
    C["<b>c-app</b><br/><small>전지혜</small>"]
    D["<b>d-admin</b><br/><small>권덕윤</small>"]
    M["<b>main</b><br/><small>박은비 병합</small>"]
    RW["<b>Railway</b><br/><small>자동 빌드 · 배포</small>"]
    A & B & C & D --> M --> RW
    classDef mint fill:#e7f4ec,stroke:#529e6c,stroke-width:1.5px,color:#1e293b
    classDef sky fill:#e6f0fa,stroke:#5786b8,stroke-width:1.5px,color:#1e293b
    classDef lavender fill:#efeaf7,stroke:#7f66a8,stroke-width:1.5px,color:#1e293b
    classDef sand fill:#faf3dc,stroke:#d9b85c,stroke-width:1.5px,color:#1e293b
    classDef pink fill:#f9e8ef,stroke:#c4668c,stroke-width:1.5px,color:#1e293b
    classDef blue fill:#e8eefb,stroke:#5b76b8,stroke-width:1.5px,color:#1e293b
    class A mint
    class B sky
    class C lavender
    class D sand
    class M pink
    class RW blue
```

<details>
<summary><b>📁 협업 규칙</b></summary>

| 항목 | 규칙 |
| --- | --- |
| 파일 머리 주석 | 모든 파일 맨 위 = 담당 · 우선순위 (P0 필수 · P1 차별점 · P2 부가) · 하는 일 · 이름 약속 |
| 이름 약속 | 다른 파일이 부르는 함수 이름 · JSON 칸 이름 변경 금지 (서버 schema ⇔ 앱 models ⇔ 모의 서버) |
| 담당 표기 | 주석의 A = 김세호 · B = 장수연 · C = 전지혜 · D = 권덕윤 · 팀장 = 박은비 |
| 패키지 버전 | 서버 `requirements.txt` = 실제 설치 · 실행 버전 `==` 고정 · 새 패키지는 팀장과 정한 뒤 추가 |
| 모의 서버 | `mock_server.py` = 진짜 서버와 같은 주소 · 응답 모양 ⇒ 앱은 주소만 바꿔 전환 |
| 실험 | 합격선 · 판정 규칙을 결과 보기 전 커밋 ⇒ 결과 보고 기준 변경 X |
| 기록 | 일정 · 회의 · 결정 = Notion · 실험 숫자 = W&B (사진 X) · 소통 = Slack |

</details>

## ℹ️ 팀원

| 프로필 | 이름 | 브랜치 | 담당 업무 |
| --- | --- | --- | --- |
| <a href="https://github.com/eunbipark0223-max"><img src="https://github.com/eunbipark0223-max.png" width="50" /></a> | [**박은비**](https://github.com/eunbipark0223-max) (PM) | `main` | 서버 전체 흐름 (/detect ⇒ AI ⇒ Agent) · 운행 · 퀴즈 API · TTS · STT · 배포 · 병합 |
| <a href="https://github.com/ccanna95168-hash"><img src="https://github.com/ccanna95168-hash.png" width="50" /></a> | [**김세호**](https://github.com/ccanna95168-hash) | `a-face` | 앱 ML Kit 판정 · 서버 EAR · CNN 확인 및 정확도 측정 · 졸음 단계 규칙 |
| <a href="https://github.com/syeonris72"><img src="https://github.com/syeonris72.png" width="50" /></a> | [**장수연**](https://github.com/syeonris72) | `b-llm` | EDA · CNN 학습 및 실험 · LLM · RAG · 규정 안내 챗봇 · 음성 퀴즈 출제 및 채점 · 졸음쉼터 지도 |
| <a href="https://github.com/jihye-jeon2"><img src="https://github.com/jihye-jeon2.png" width="50" /></a> | [**전지혜**](https://github.com/jihye-jeon2) | `c-app` | 앱 UI/UX · 디자인 시스템 · 운행 · 경고 · 로그인 화면 · 서버 통신 |
| <a href="https://github.com/dukyoon13"><img src="https://github.com/dukyoon13.png" width="50" /></a> | [**권덕윤**](https://github.com/dukyoon13) | `d-admin` | DB API · 관리자 웹 · 메일 인증 · 개인정보 보호 · 앱 개발용 모의 서버 |

## ℹ️ 한계 및 향후 개선

| 영역 | 한계 | 현재 대응 | 향후 개선 |
| --- | --- | --- | --- |
| 감지 | 시선만 아래 · 선글라스 | 고개 숙임 규칙 일부 보완 · 선글라스 미해결 | 외장 IR 카메라 선택 사양 연동 |
| | 야간 · 역광 (적외선 없음) | 야간 미검증 | 야간 · 저조도 컬러 영상 수집 후 재학습 |
| | 정면 위주 감지 | 카메라 확인 음성 안내 | 실제 차량 거치 각도 반영 |
| | 반쯤 감은 눈 | 10초마다 1장 서버 판정 | 뜸 · 반쯤 · 감음 3분류 학습 |
| 검증 | 실제 차량 촬영 · 시험 불가 | 팀원 실제 사진 · 영상 활용 | 실차 촬영 ⇒ 학습 ⇒ 시연 |
| 운영 | 정차 GPS 미확인 | 기사 확인 + 서버 시각 검사 | GPS 속도 0 확인 뒤 휴식 인정 |
| 음성 | 주행 소음 인식 67% | 기준 70% · 다시 듣기 · 따라 말하기만 | 소음 환경 추가 시험 · 기준 재설계 |