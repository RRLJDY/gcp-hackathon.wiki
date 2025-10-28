## TripleA: Ambiguous AI Agent – 최종 기술 보고서 (MD)

### 1) 팀 소개
- **팀명**: TripleA (Ambiguous AI Agent)
- **미션**: 일상의 모호한(ambiguous) 상황을 AI 에이전트와 툴을 통해 명확하고 가치 있는 액션으로 전환
- **역량**: 클라우드 아키텍처, AI/멀티모달 모델링, 에이전트 오케스트레이션, UX
- **핵심 가치**: 실사용자의 의사결정 부담을 줄이고, “상황 이해→행동 제안→감성적 표현(이미지)”까지 연결하는 완결형 경험 제공

---

### 2) 문제 정의
스마트홈·CCTV·도어벨 등 다양한 IoT 기기가 방대한 데이터를 생성하지만, 다음의 한계로 인해 사용자가 원하는 “의미 있는 인사이트”로 연결되지 못합니다.
- **정보 과부하**: 중요도에 상관없이 다량의 알림이 발생해, 진짜 중요한 순간을 놓치기 쉬움
- **맥락의 부재**: “움직임 감지” 수준의 이벤트는 반려동물의 이상행동인지, 외부인 침입인지 구분 어려움
- **비능동적 대응**: 사용자가 직접 영상을 확인·판단해야만 다음 행동이 결정됨

TripleA는 멀티 에이전트와 커스텀 “툴”을 결합해, 영상 이해 → 도메인 추론 → 시각적 결과물 생성 → 알림(행동 제안)까지 자동화합니다.

---

### 3) 아이디어 설명
- **핵심 컨셉**: 단순 텍스트 알림을 넘어, IoT 영상 상황을 이해하고, 도메인 특화 추론을 통해 즉시 실행 가능한 제안을 생성하며, 감성적 이미지로 전달력을 강화
- **접근 방식**:
  - 멀티모달 분석(VLM)로 영상을 요약
  - 도메인 에이전트(Pet 등)가 행동학/상황학적으로 재해석, 정형 JSON 권고 생성
  - 요약을 바탕으로 이미지 생성 툴을 호출해 PNG 산출 → 알림/대시보드 연동
- **차별점**: “에이전트만”이 아니라 실제 산출물을 만드는 **독립 실행형 이미지 생성 툴(generate_image)**을 구현해 운영 실효성을 확보

---

### 4) 아키텍처

#### 4.1 전체 아키텍처 개요
IoT Devices → Vision(VLM) Agent → Context Queue/Router → Domain Agents(Pet/Parcel/Security) → Image Generation Tool → Notification Service → User
<img width="1534" height="912" alt="image" src="https://github.com/user-attachments/assets/42eea856-fb41-43a0-b49e-2c1b24d123b7" />


현재 구현은 해커톤 속도 최적화를 위해 순차 오케스트레이션으로 축약해 실행 가능한 E2E 파이프라인을 제공하며, 향후 큐/라우팅/다중 도메인 확장을 전제합니다.

#### 4.2 모듈 뷰 아키텍처
- **Vision Agent**: 영상에서 태그·캡션·핵심 서사 추출(현재 코드는 텍스트 입력을 가정한 프롬프트 기반 분석)
- **Pet Agent**: 행동학/수의학 관점으로 Vision 결과를 구조화된 권고 JSON과 이미지 프롬프트로 변환
- **Summary Agent**: 커스텀 이미지 생성 툴을 호출하여 최종 PNG 생성, 알림 페이로드 구성
- **Orchestrator**: `SequentialAgent`로 세 모듈을 순차 실행하여 의존관계 보장

코드 매핑(요지): `agents/agent.py`에서 `VideoProcessorAgent → PetAgent → SummaryAgent` 순서로 구성하며, `SummaryAgent.tools=[generate_image]`로 툴을 바인딩.

#### 4.3 인프라 아키텍처(GCP)
- **Vertex AI**: Gemini 2.5 계열 모델(텍스트/이미지) 호출, 프로젝트/리전 관리(`us-central1`)
- **GCS/파일시스템**: 생성 이미지 PNG 저장(데모는 로컬 디렉토리 `generated_images/`)
- **향후 확장 요소**:
  - Pub/Sub 기반 비동기 이벤트 처리(스케일 아웃)
  - Cloud Run/Functions로 에이전트/툴 서비스화
  - Firebase/FCM 또는 Webhook으로 알림 채널 연결
  - Cloud Logging/Trace/Monitoring으로 관측성 강화

---

### 5) 모듈 상세: 입력/출력, 사용 기술

#### 5.1 Vision Agent (영상 인식/서술)
- **역할**: IoT 카메라 영상을 분석해 맥락 있는 5-라인 리포트 생성(장소·조도·주체·행동 서사 포함)
- **사용 기술(설계)**: Gemini/멀티모달 VLM, Prompt 설계(5-라인 구조)
- **입력(Input)**: 비디오 클립(현 구현은 텍스트 기반 설명을 입력으로 대체)
- **출력(Output) 예시(JSON 스니펫)**:
  ```json
  {
    "event_id": "evt-12345",
    "device_id": "cam-livingroom-01",
    "timestamp": "2025-10-27T11:30:00Z",
    "analysis_output": {
      "tags": ["dog", "pacing", "whining", "anxious"],
      "caption": "A golden retriever is anxiously pacing by the front door and whining."
    },
    "report_5_lines": [
      "저조도 저녁, 현관 카메라로 촬영된 장면.",
      "골든 리트리버가 문 앞을 서성이며 낮게 짖음.",
      "약 2분 동안 반복 동작, 불안한 표정.",
      "분리불안 또는 외부 자극에 대한 반응으로 추정.",
      "안전성 영향: 긴급 아님, 보호자 확인 권장."
    ]
  }
  ```

#### 5.2 Pet Agent (반려동물 특화 추론)
- **역할**: Vision 결과와 사용자 컨텍스트를 행동학적으로 해석하여, 정형 권고 JSON과 이미지 프롬프트를 생성
- **사용 기술**: Gemini LLM, 도메인 프롬프트 엔지니어링(지브리 스타일 가드레일 포함)
- **입력(Input)**: Vision Agent 산출물(JSON), 사용자/반려동물 프로필(선택)
- **출력(Output) – 단일 JSON(스키마 보장)**:
  ```json
  {
    "recommendation": {
      "title": "맥스가 당신을 기다려요 🐾",
      "message": "현관 앞에서 2시간 넘게 서성입니다. 분리불안 징후가 의심됩니다.",
      "suggestion": "실시간 카메라 확인 또는 양방향 오디오로 안심시켜 주세요.",
      "priority": "medium",
      "action": "health_check",
      "urgency": "high"
    },
    "image_context": "따뜻하고 감성적인 지브리 스튜디오 스타일로, 창밖을 내다보며 주인을 기다리는 약간 슬픈 표정의 골든 리트리버. 부드러운 조명, 목재 현관문, 포근한 분위기."
  }
  ```

#### 5.3 Summary Agent + Tool (이미지 생성/알림 페이로드)
- **역할**: Pet Agent의 `image_context`를 사용해 실제 PNG 이미지를 생성하고, 알림에 결합 가능한 페이로드를 구성
- **사용 기술**: Vertex AI Gemini 2.5 Image, Google GenAI SDK, `google-adk` 에이전트 프레임워크
- **입력(Input)**: Pet Agent JSON(`image_context` 및 요약 텍스트)
- **출력(Output)**: 생성 이미지 파일 경로, 상태/오류 메시지, 알림용 텍스트
- **핵심 포인트 – 커스텀 툴 `generate_image(prompt)` 구현(강조)**:
  - 프롬프트를 Vertex AI에 전달 → 멀티모달 응답에서 이미지 바이트 추출 → `generated_images/`에 `PNG` 저장
  - 성공 시 `{ status: "success", image_path: "..." }` 반환, 실패 시 `{ status: "failed", error: "..." }`
  - 에이전트와 분리된 독립 실행형이므로 테스트/교체/캐싱에 유리

---

### 6) 기술 스택 및 구현 요약
- **모델**: Gemini 2.5 (텍스트/이미지)
- **프레임워크**: `google-adk` Agents (`LlmAgent`, `SequentialAgent`, `Agent` + Tools)
- **SDK**: `google.genai`
- **런타임**: Vertex AI(프로젝트: `GOOGLE_CLOUD_PROJECT`, 리전: `us-central1`)
- **리포지토리 구조(핵심)**:
  - `gcp-hackathon/agents/agent.py`: 에이전트 정의, 커스텀 툴 구현/바인딩
  - `gcp-hackathon/agents/prompts/*.py`: Vision/Pet/Summary 프롬프트
  - 생성 산출물: `generated_images/*.png`

---

### 7) 성과
- **무엇을 만들었는가**
  - IoT 영상 맥락 이해 → 도메인 권고(JSON) → 실제 PNG 생성까지 이어지는 **E2E 파이프라인** 구현
  - **독립 실행형 이미지 생성 툴 구축**: 에이전트가 직접 호출해 운영 가능한 시각 결과물 산출
  - 반려동물 시나리오(분리불안, 배고픔 등)에 대한 **상황 설명 + 행동 제안** 자동화
- **어디에 활용 가능한가**
  - 스마트홈: 반려동물 케어, 영유아 모니터링, 독거노인 돌봄 알림
  - 보안: 외부인 침입/화재 등의 이상상황 인지와 신속 대응
  - 물류/리테일: 택배 도착, 고객 동선 분석 기반 제안
- **결과 이미지**
  - 저장 경로: `generated_images/` 디렉터리
  - 보고서/슬라이드에 첨부 이미지로 활용
<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/bf5b3c0b-4cfd-418c-acef-49129c97d04a" />
<img width="1024" height="1024" alt="image (1)" src="https://github.com/user-attachments/assets/4aca1d7c-035a-49b2-819d-44cd21248c41" />

---


### 8) 운영 및 보안 고려사항
- **인증/권한**: GCP 서비스 계정 최소 권한, 비밀 정보는 Secret Manager 관리
- **스키마 안정성**: Pet Agent 출력(JSON) 스키마 검증(pydantic 등) 권장
- **관측성**: 단계별 입·출력 로깅, 실패 재시도/백오프, 이미지 생성 실패 사유 수집
- **비용/성능**: 이미지 캐싱, 중복 방지 키, 배치 처리, 온도/토큰 상한 정책화

---

### 9) 구축/실행 가이드(요약)
- **요구사항**: Python 3.11+, `google-adk`, `google-genai`(또는 동등), `python-dotenv`
- **환경 변수**: `GOOGLE_CLOUD_PROJECT`(필수), ADC 또는 서비스 계정 인증 필요
- **실행**: `root_agent`를 호출하는 간단한 `main.py` 구성(입력 텍스트 → 권고 JSON + PNG 경로 출력)
- **테스트**: 프롬프트 단위(JSON 유효성) + 통합(파일 생성 확인)

---

### 10) 로드맵
- 입력 어댑터: 비디오 직접 연동(Gemini Video/Vision) 및 프레임 샘플링
- Context Queue/Router: Pub/Sub + Cloud Run으로 비동기 멀티 에이전트 확장
- Notification 채널: Firebase/Slack/Webhook 통합, 템플릿/AB 테스트
- Observability: Cloud Logging/Trace + 대시보드, 품질/비용 지표 추적
- 멀티 도메인: Parcel/Security/Automation 에이전트 추가 및 라우팅 정책
<img width="1356" height="916" alt="image" src="https://github.com/user-attachments/assets/1645b25b-e811-4575-9441-03c63f630f4f" />

---

### 11) 결론: 에이전트와 툴의 결합이 만든 “실물 가치”
TripleA는 멀티 에이전트의 추론 능력을 기반으로 하되, **커스텀 이미지 생성 툴(generate_image)**을 결합해 “텍스트 응답”을 넘어서는 **실제 아티팩트(PNG)**를 산출합니다. 이는 알림/콘텐츠/브랜딩 경험을 실질적으로 강화하며, 서비스화·운영 관점에서도 확장성과 신뢰성을 제공하는 결정적 차별점입니다.


