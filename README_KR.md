[![English](https://img.shields.io/badge/English-README-2088FF?style=flat-square&logo=GitHub&logoColor=white)](./README.md) [![한국어](https://img.shields.io/badge/한국어-README-03C75A?style=flat-square&logo=GitHub&logoColor=white)](./README_KR.md)

### 🙌 소개

> 안녕하세요, 숭실대학교 컴퓨터학부 4학년 이호근입니다. \
> 기술 선택의 이유와 트레이드 오프를 중요하게 생각하며, AWS 기반 인프라와 Spring Boot 기반 서버 설계를 다룹니다.
---

### 🎓 학력

- 숭실대학교 — 컴퓨터학부 | 2021 봄학기 - 재학 중
- Illinois Institute of Technology — Computer Science Major 방문학생 | 2026 봄학기

---

### 🛠️ 기술 스택

**프로그래밍 언어 & 백엔드 프레임워크**

![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=Java&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=Spring-Boot&logoColor=white) ![Spring Data JPA](https://img.shields.io/badge/Spring%20Data%20JPA-6DB33F?style=flat-square&logo=spring&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=Python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=FastAPI&logoColor=white) ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=Go&logoColor=white)

**데이터베이스, 메시지 브로커 & 검색엔진**

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=MySQL&logoColor=white) ![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=MariaDB&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=Redis&logoColor=white) ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=RabbitMQ&logoColor=white) ![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=Elasticsearch&logoColor=white) ![MeiliSearch](https://img.shields.io/badge/MeiliSearch-FF5CAA?style=flat-square&logo=MeiliSearch&logoColor=white) ![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=flat-square&logo=Pinecone&logoColor=white)

**클라우드 & DevOps**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=Amazon-AWS&logoColor=white) ![Oracle Cloud](https://img.shields.io/badge/Oracle_Cloud-808080?style=flat-square&logo=Oracle&logoColor=white) ![Naver Cloud](https://img.shields.io/badge/Naver_Cloud-03C75A?style=flat-square&logo=Naver&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=Docker&logoColor=white) ![K3s](https://img.shields.io/badge/K3s-FF6C37?style=flat-square&logo=Rancher&logoColor=white) ![ArgoCD](https://img.shields.io/badge/ArgoCD-FF224A?style=flat-square&logo=Argo&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=GitHub-Actions&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=Terraform&logoColor=white)

**모니터링 & Observability**

![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=Grafana&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=Prometheus&logoColor=white) ![Loki](https://img.shields.io/badge/Loki-F5A800?style=flat-square&logo=Grafana&logoColor=white) ![Tempo](https://img.shields.io/badge/Tempo-E25822?style=flat-square&logo=Grafana&logoColor=white)

---

### 📝 학습 기록

<!-- TIL: 주제가 바뀌면 이 줄(문구와 링크)만 교체 -->
- **TIL (최근 공부)**: 클라우드 네트워크·보안, CCNA 자격 취득 준비 중
- **학습 아카이브**: [CSE Major Courses & Gen Ed](https://believed-poinsettia-f0f.notion.site/SSU-CSE-Major-Courses-Gen-Ed-c285ae611d74483e899dfe95bb254d6b) — 알고리즘, 컴퓨터 네트워크, 운영체제, 고급 데이터베이스, 백엔드 개발, LLM·머신러닝 개론 등 전공·교양 과목 정리

---

### 💼 활동 경험 및 경력

<details open>
<summary><strong>CJ올리브네트웍스, 클라우드 서비스 엔지니어 인턴</strong> | 2026.12 - 진행 중</summary>

- 클라우드 서비스 엔지니어 인턴으로 과제 수행 중

</details>

<details open>
<summary><strong>숭실대학교 IT 지원위원회, 인프라/백엔드 개발자</strong> | 2026.08 - 진행 중</summary>

- 총학생회 홈페이지 백엔드 기능 유지보수
- 디지털 수령증 서비스 **PASSU V3**의 학생 기능을 담당하여 신기능 개발 및 배포
- **주요 업무**: 유세인트 OCR 인증 개편 및 기존 모놀리식 애플리케이션을 Go 기반 서버리스 구조로 전환
  - **OCR 판독 실패율 32.8% → 0%**: 인식 엔진 4종을 같은 조건으로 비교해 PP-OCRv5와 구조 기반 파서로 교체
  - **동시 접속 1,000명 부하에서 5xx 6.67% → 0.29%, 처리량 73% 향상**: 병목이 DB 성능이 아닌 DB 연결 수임을 찾아내 예약 동시성(Reserved Concurrency)으로 해결
  - **상시 서버 대비 연간 비용 약 97% 절감 (추정)**: 서버리스 구조로 설계하고 OCR 모델은 자체 호스팅, 15,000명 판독 비용 약 $1.6

</details>

<details>
<summary><strong>(주)하마랩, 백엔드 개발자 인턴</strong> | 2026.09 - 2026.12</summary>

- 백엔드 팀에서 4개월 인턴십 수료
- **개요**: 글로벌 서비스 2개(교육/데이팅)의 백엔드 API를 설계·구현해 **운영 사용자 62K+** 를 지원했고, 이후 B2B AI 관제 PoC의 이벤트 파이프라인을 맡고 실시간 엣지 AI 추론 시스템을 구축

<dl><dd>

<details>
<summary><strong>글로벌 서비스 (교육/데이팅)</strong> | 2026.09 - 2026.10</summary>

- **핵심 API·데이터 정합성**
  - **동시성 환경 중복 처리 0건**: CAS 기반 멱등 처리와 트랜잭션 분리(`REQUIRES_NEW`)로 동시 요청 상황에서 데이터 정합성 확보
  - **싱가포르 읽기 p95 3.9s → 수십 ms (실측 지연 55–77ms)**: 싱가포르-서울 리전 간 Master-Slave DB 라우팅 구조를 설계하고 실측 지연 데이터 기반 read-after-write 정합성 확보
- **학습 알림 발송시각 개인화**
  - **전원 20:00 일괄 발송 → 회원별 최적 발송 시각**: 1st-party 신호(학습 활동·알림 클릭) 기반 가중 히스토그램(반감기 14일)으로 산출, 신뢰도 미달 시 기존 경로로 안전 폴백
  - **15만 건 부하테스트 ~881 TPS 검증**: 멱등 2-스케줄러 + ShedLock, 타임존 슬롯 순회로 부하를 24시간에 분산하고 JDBC 배치·N+1 제거·커버링 인덱스로 쿼리량을 활성 사용자에 비례
  - **효과를 추정이 아닌 수치로 측정**: 커스텀 메트릭 + Grafana 대시보드, 홀드아웃 A/B + 리프트 분석(z-검정, 리포트 자동 생성)
- **관측 체계·장애 분석**
  - **SLO 지표 9종, MTTR 10분 목표**: Prometheus·Loki 기반 관측 체계를 구축해 API·DB 지표를 가시화하고, 이를 근거로 성능 개선 의사결정 진행
  - **리전 간 메일 장애 원인 규명**: 비밀번호 재설정 간헐 실패를 Loki로 추적해 싱가포르→서울 SMTP 경로의 50초 구간 8건으로 특정하고, 싱가포르 리전 자체 SMTP로 전환
- **콘텐츠 파이프라인·QA**
  - **48개 과 × 6개 로케일, 영상 49편**: 서비스 데이터 검수 및 생성 파이프라인을 구축해 검수·생성 시간 단축
  - **QA**: 앱 테스트를 에뮬레이터 기반으로 일부 자동화하고 Android/iOS 스프린트 QA 수행

</details>

<details>
<summary><strong>B2B 실시간 AI 이벤트 관제 플랫폼 (PoC)</strong> | 2026.10 - 2026.11</summary>

- 백엔드 이벤트 인입·알림·관측·기기 및 접근 제어 담당
- **동시 요청 120건 중 중복 이벤트 0건**: MySQL named lock(`GET_LOCK`)을 트랜잭션 첫 문장에서 잡아 채널별 인입을 직렬화하고 REPEATABLE READ 스냅샷 누락 문제를 해결, Testcontainers 통합 테스트(스레드 6개 × 20회)로 검증
- **멱등 인입과 커밋 원자성**: 기기 재전송에 대비한 이벤트 ID 기반 중복 제거, 알림은 트랜잭셔널 아웃박스로 저장하고 Redis Pub/Sub → SSE 실시간 푸시는 커밋 이후에만 발송
- **기본 거부(Default-deny) 접근 제어**: 엣지 기기가 오프라인으로 검증하는 단기 Ed25519 서명 토큰과 네트워크 허용 목록 적용, 전송 구조 비교 ADR 작성
- **기획 변경에 안전하게 대응**: 이벤트 도메인 모델(상태 모델, 번호 체계, 다단계 재알림, 시험 모드)을 Flyway 마이그레이션·테스트·기획 ID 추적과 함께 재설계
- **지연·회복탄력성**: 알림 SLA용 Micrometer 지연 타이머(p95), 푸시 발송 Resilience4j 재시도, Redis cache-aside 대시보드와 MySQL 폴백
- **KC 전파인증 사전 준비**: 기기 지정시험기관 상담

</details>

<details>
<summary><strong>엣지 AI 실시간 스포츠 분석 시스템</strong> | 2026.11 - 2026.12</summary>

- 소비자용 미니PC + NPU(DeepX DX-M1) 기반 실시간 CV 추론 파이프라인 설계·구축
- **8채널 풀 FPS, 추론 지연 6~8ms**: 디코딩은 iGPU(VAAPI, 부하 13%), 추론은 NPU로 오프로드하고, 저해상 서브스트림에서 추론하면서 서브픽셀 검출 정확도 유지
- **밤샘 soak 201만 프레임, 재연결 0건·에러 0건**
- **듀얼스트림 타임라인 동기화**: 카메라의 공유 RTP base(고정 ~33ms 오프셋, 드리프트 0)를 이용해 서브스트림 검출 좌표를 메인 방송 타임라인에 매핑
- **실시간 궤적 필터**: 인과적 EMA 저역통과 필터 + 아웃라이어 게이트 적용, 비인과적인 RDP는 기각하고 근거 문서화
- **태블릿 ↔ 엣지 통신 프로토콜 (ADR)**: 연속 푸시(30Hz 프레임 데이터, 샷·리플레이 이벤트)는 WebSocket, 단발 멱등 명령은 REST로 분리
- **디스크 풀 장애 → 독립 가드 구축**: 녹화본 560GB 누적 원인(MediaMTX는 설정된 가동 중 경로만 정리)을 규명하고, systemd 타이머 기반 보관 기간 + 용량 2축 가드 추가

</details>

</dd></dl>

</details>

<details>
<summary><strong>CJ올리브네트웍스 AI CAMPUS — AI CLOUD WAVE (1기)</strong> | 2026.06 - 2026.08</summary>

- CJ올리브네트웍스의 엔터프라이즈 AI 클라우드 인프라에 집중하는 10주 400시간의 부트캠프 수료
- **학습 과목**: 네트워크 · 리눅스 서버 운영 · AWS 인프라 · 컨테이너 및 쿠버네티스 운영 · Observability · AIOps 기반 이상탐지 · 운영자동화를 위한 LLM/RAG/Agent 활용
- CJ올리브네트웍스 실무진 특강 및 취업 특강 참여
- **프로젝트**: 3주간 AI 기반 클라우드 운영 분석 및 의사결정 지원 프로젝트 수행

</details>

<details>
<summary><strong>Illinois Institute of Technology (IIT) 테크 커뮤니티</strong> | 2026.01 - 2026.05</summary>

- **Association for Computing Machinery (ACM)** : 정기 기술 세미나 및 Scarlet Hawks 해커톤 참여
- **Google Student Developers** : Google AI 워크숍 참여
- **Machine Learning Club** : LLM 워크숍 및 LeetCode 문제풀이 세션 참여

</details>

<details>
<summary><strong>UMC (University MakeUs Challenge) — 숭실대 지부</strong> | 2024.09 - 2026.02</summary>

- **9기 (Spring Boot 파트장)**: 스터디 진행, 백엔드 코드 리뷰 리드, 지부 기술 세미나 진행
- **8기 (Spring Boot 파트 시니어)**: 심화 백엔드 학습 및 스터디 참여, 프로젝트 서버 개발
- **7기 (Spring Boot 파트 챌린저)**: 기초 백엔드 학습 및 스터디 참여, 프로젝트 서버 개발

</details>

<details>
<summary><strong>큐시즘(KUSITMS, 한국대학생IT경영 학회) 32기, 백엔드 파트</strong> | 2025.08 - 2025.12</summary>

- LG전자 기업 연계 산학 프로젝트 진행
- 기획·디자인·개발 파트가 협업하여, 3개월간의 밋업 프로젝트 진행 
- 현업 전문가 강연 및 세미나 참여

</details>

<details>
<summary><strong>CES 2025 (Consumer Electronics Show), 미국 라스베가스</strong> | 2025.01</summary>

- 전시 참관 및 보고서 작성
- `'AI와 핀테크 혁신의 미래 트렌드 탐구' (전시 참관, 네트워킹 & 보고서 작성)`

</details>

<details>
<summary><strong>(주)오션소프트, 프로젝트 매니저</strong> | 2024.06 - 2024.09</summary>

- SI 아웃소싱 스타트업 근무
- 디자이너-개발자-클라이언트 간의 개발 라이프사이클 관리, 고객 요구사항 구조화, 소프트웨어 납품 일정 관리

</details>

<details>
<summary><strong>SSCC (숭실대 중앙 컴퓨터 동아리)</strong> | 2024.03 - 2026.08</summary>

- 기술 서적 스터디, AWS 클라우드 인프라 스터디, 팀 소프트웨어 해커톤/공모전 참여

</details>

<details>
<summary><strong>숭실대 IT대학 학생회, 기획국장</strong> | 2024.01 - 2024.12</summary>

- 학생회 활동 운영, 기술 세미나 운영, 대규모 커뮤니티 행사 기획

</details>

<details>
<summary><strong>SPLUG (숭실대 리눅스 유저 그룹)</strong> | 2021.03 - 2021.12</summary>

- C 기반 리눅스 학습 및 세미나 발표를 통한 학술 활동

</details>

---

### 📚 수상 & 프로젝트

<details open>
<summary><strong>Team ASSU, 풀스택 개발자 (Android + Spring Boot)</strong> | 2025.05 - 진행 중</summary>

- **수상**: 숭실대 IT 프로젝트 공모전 수상, 2025.11
- **개요**: 대학생과 지역 상권을 연결하는 올인원 제휴 관리 플랫폼 ([Play Store 링크](https://play.google.com/store/apps/details?id=com.ssu.assu))

    > 서비스 기획부터 개발, 1년 이상의 실서비스 운영까지 전 과정 주도
    > 
    > MVVM 아키텍처 기반 Android 앱 개발
    > 
    > Spring Security 기반 4가지 Role RBAC 설계 및 백오피스 환경 구축
    > 
    > k3s + ArgoCD 기반 운영환경 CI/CD 구축
    > 
    > Grafana Alloy, Grafana 기반 모니터링 구축 및 알림 규칙 연동으로 장애 발생 시 10분 내 롤백 조치 체계 마련
    > 
    > 요청당 SQL을 35개에서 2개로 줄여(fetch join, LAZY + batch fetching, 바이트코드 enhancement) 같은 부하에서 p95 931ms → 82ms, 처리량 24% 향상
    > 
    > cordon·drain 컷오버로 dev 노드를 Spot 인스턴스(월 약 $10.7)로 전환하고, prod·dev 외부 Synthetic 헬스체크와 Spot 회수 알림(EventBridge → Discord) 구성
    > 
    > GitHub Actions 기반 AIOps 봇 구축: prod 5xx 알림 시 약 2분 내 마스킹된 원인 분석 이슈 자동 생성, 같은 에러는 중복 판정하고 수정 PR은 라벨 승인 후에만 생성

</details>

<details>
<summary><strong>CJ AI Cloudwave 1기, PM & Full-Stack Developer</strong> | 2026.08</summary>

- **수상**: CJ 올리브네트웍스 AI Cloud Wave 1기 최우수상, 2026.08
- **개요**: 올리브영 글로벌 플래시세일 서비스를 재현한 MSA 위에 관측·이상탐지·AI 에이전트 진단까지 이어지는 AIOps 파이프라인을 설계·구축

    > 백엔드·프론트엔드 · 옵저빌리티 에이전트 · 부하테스트 설계 · ML 기반 인시던트 탐지 담당
    >
    > 8개 저장소를 아우르는 전체 아키텍처를 설계하고, 결정 63건을 로그로 체계화해 팀 간 완전 병렬 개발 실현
    >
    > 오발 알림 규칙을 재작성해 상시 알림을 32건→2건(94%↓)으로 감소
    >
    > 지역별 시간대 오프셋 기반 이중 봉우리 곡선으로 최대 4,250rps 규모의 36시간 부하테스트 설계
    >
    > ML 알고리즘 튜닝으로 이상탐지 재현율 3배 향상, 오탐 7배 감소
    >
    > 시그니처 기반 판정 캐시로 반복 인시던트 재진단 지연 최대 169배 단축

</details>

<details>
<summary><strong>Team Starlight, 백엔드 개발자</strong> | 2025.10 - 2026.09</summary>

- **수상**: 큐시즘 32기 최우수상, 2025.11
- **개요**: 초기 스타트업을 위한 사업계획서 플랫폼 ([웹 링크](https://www.starlight-official.co.kr/))

    > 헥사고날 아키텍처 도입
    > 
    > Spring AI 기반 슈퍼바이저-에이전트 및 RAG를 통한 AI 리포트 기능 개발
    > 
    > Spring AI 오픈소스 레포지토리 기여 ([Issue #4754](https://github.com/spring-projects/spring-ai/issues/4754))
    > 
    > Circuit Breaker 패턴을 통한 안정성 설계
    > 
    > Java Thread 기반 병렬 에이전트 실행으로 리포트 생성 시간 40% 단축
    > 
    > 쿼리 분석을 통해 쿼리 호출 횟수 90% 감소, 쿼리 평균 속도 15% 개선

</details>

<details>
<summary><strong>Team Clokey, 백엔드 개발자</strong> | 2025.01 - 2026.06</summary>

- **시기**: UMC 7기 데모데이 프로젝트
- **개요**: 스마트한 옷장 관리 서비스 ([App Store 링크](https://apps.apple.com/kr/app/codive/id6756431150))

    > 멀티모듈 기반 DDD 아키텍처 구축
    > 
    > Flyway 기반 DB 마이그레이션을 갖춘 Spring Boot API 설계
    > 
    > Terraform 기반 AWS 인프라 코드화로 서버 이전 간소화
    > 
    > Elasticsearch 및 MeiliSearch 검색엔진 도입·최적화, 검색 정확도 튜닝 (Nori + 동의어 튜닝으로 검색 결과 없는 쿼리 45% 감소)

</details>

<details>
<summary><strong>LG x 큐시즘 산학 협력 프로젝트</strong> | 2025.09</summary>

- **수상**: Best Practice Award, 2025.09
- **개요**: LifeZip 개선 프로젝트

    > Spring Boot 기반 API 설계
    > 
    > 서버리스 함수 기반 이미지 최적화 파이프라인 구축으로 S3 리소스 최대 90% 절감

</details>

<details>
<summary><strong>스파르탄 위닝 창업캠프 (유니톤), 숭실대학교</strong> | 2025.08</summary>

- **수상**: 우수상; 숭실대 2025 예비창업 인큐베이팅 프로그램 참여
- **개요**: `아이코지`; 애착인형 기반 아동 심리상담 및 케어 서비스

    > Next.js / Spring Boot / FastAPI 기반 풀스택 개발
    > 
    > STT/TTS 기반 실시간 통신 구축 (ElevenLabs)
    > 
    > 영상 처리 기반 감정 분석 구현 (DeepFace v0.0.83)

</details>

<details>
<summary><strong>Team HaRu, 백엔드 개발자</strong> | 2025.07</summary>

- **수상**: UMC 8기 데모데이 프로젝트 — 특별상
- **개요**: 소규모 팀을 위한 올인원 운영 관리 플랫폼 ([웹 링크](http://haru.it.kr))

    > Spring Boot API 서버 개발
    > 
    > 구글폼 형태의 응답폼 개발 (비인증 토큰 기반 접근)
    > 
    > 도커 컨테이너 기반 AI 서버 구성 및 CI/CD 구축

</details>

<details>
<summary><strong>숭실대학교 컴퓨터학부 소프트웨어 공모전</strong> | 2025.07</summary>

- **수상**: 금상
- **개요**: `손마음`; 손편지와 추억을 보존하는 OCR 기반 손글씨 아카이빙 웹 서비스

    > Next.js / Spring Boot 기반 풀스택 개발
    > 
    > RabbitMQ 기반 AI 서버-메인 서버 간 비동기 처리 구현

</details>

<details>
<summary><strong>ICT 영어 프로젝트 발표 대회</strong> | 2024.12</summary>

- **수상**: 은상
- **개요**: `'군사 인공지능의 어두운 면: 위험성과 윤리적 우려' (발표)`

</details>

<details>
<summary><strong>2021 SPLUG 세미나 수상, 숭실대 컴퓨터학부 소모임</strong> | 2021.11</summary>

- **수상**: 은상
- **개요**: `'Unity: 2D 게임 프로그래밍' (세미나 발표 및 코드 클로닝)`

</details>

---

### 📜 자격증
- **Oracle Database Administration 2019 Certified Professional** | 2026.12
- **AWS Certified CloudOps Engineer – Associate** (SOA-C03) | 2026.10
- **정보처리기사**, 한국산업인력공단 | 2026.09
- **AWS Certified Solutions Architect – Associate** (SAA-C03) | 2026.08
- **TOPCIT(소프트웨어 역량 검정 시험)** — 752점 • 수준 4 • 숙련자(문제해결형) | 2026.05
- **AWS Certified AI Practitioner** (AIF-C01) | 2026.09
- **AWS Certified Cloud Practitioner** (CLF-C02) | 2025.10
- **SQLD**, 한국데이터산업진흥원 | 2025.09
- **프로그래밍 기능사**, 한국산업인력공단 | 2023.06

---

### 🏅 활동 & 배지
<div style="text-align: left; margin-top: 15px; margin-left: 15px;"> 
    <img src="https://github-readme-stats-rickstaa.vercel.app/api?username=2ghrms&show_icons=true&hide_border=true&theme=nord" height="150"/>
    <img src="http://mazassumnida.wtf/api/v2/generate_badge?boj=2ghrms" style="display: inline-block; margin-right: 10px;" height="150"> </br>
    <a href="https://www.credly.com/badges/3f8fc32e-5975-4e8a-ac88-03585e41ed8f/public_url"><img src="https://images.credly.com/size/340x340/images/00634f82-b07f-4bbd-a6bb-53de397fc3a6/image.png" alt="AWS Certified Cloud Practitioner" style="display: inline-block;" height="130"/></a>
    <a href="https://www.credly.com/badges/c15144f8-cf55-472d-abd5-f5d253456ec1/public_url"><img src="https://images.credly.com/size/340x340/images/4d4693bb-530e-4bca-9327-de07f3aa2348/image.png" alt="AWS Certified AI Practitioner" style="display: inline-block; margin-right: 10px;" height="130"/></a>
    <a href="https://www.credly.com/badges/20c77526-14ca-4ba4-8a46-f88cc23b838f/public_url"><img src="https://images.credly.com/size/340x340/images/0e284c3f-5164-4b21-8660-0d84737941bc/image.png" alt="AWS Certified Solutions Architect – Associate" style="display: inline-block; margin-right: 10px;" height="130"/></a>
    <a href="https://www.credly.com/badges/180aae01-ba78-49d1-817b-248b23603397/public_url"><img src="https://images.credly.com/size/340x340/images/88a6405e-0f26-442a-95ed-f9b9db4c857e/blob" alt="AWS Certified CloudOps Engineer â Associate" style="display: inline-block; margin-right: 10px;" height="130"/></a>
    <a href="https://catalog-education.oracle.com/ords/certview/sharebadge?id=09B0EB53F35D23A44B515F8AD746E5D5A6458FB8DBF0276DB10B53910173DD27"><img src="https://brm-workforce.oracle.com/pdf/certview/images/DB19COCP.png" alt="Oracle Database Administration 2019 Certified Professional" style="display: inline-block; margin-right: 10px;" height="130"/></a>
</div>
