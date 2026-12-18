[![English](https://img.shields.io/badge/English-README-2088FF?style=flat-square&logo=GitHub&logoColor=white)](./README.md) [![한국어](https://img.shields.io/badge/한국어-README-03C75A?style=flat-square&logo=GitHub&logoColor=white)](./README_KR.md)

### 🙌 About Me

Hi, I'm Hogeun Lee, — a 4th-year Computer Science student passionate about architectural trade-offs, robust server-side technologies, and cloud infrastructure.

---

### 🎓 Education

- Soongsil University — B.S. in Computer Science Engineering | Spring 2021 - Present
- Illinois Institute of Technology — Visiting Student in Computer Science | Spring 2026

---

### 🛠️ Tech Stacks

**Languages & Backend Frameworks**

![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=Java&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=Spring-Boot&logoColor=white) ![Spring Data JPA](https://img.shields.io/badge/Spring%20Data%20JPA-6DB33F?style=flat-square&logo=spring&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=Python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=FastAPI&logoColor=white) ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=Go&logoColor=white)

**Databases, Brokers & Search Engines**

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=MySQL&logoColor=white) ![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=MariaDB&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=Redis&logoColor=white) ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=RabbitMQ&logoColor=white) ![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=Elasticsearch&logoColor=white) ![MeiliSearch](https://img.shields.io/badge/MeiliSearch-FF5CAA?style=flat-square&logo=MeiliSearch&logoColor=white) ![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=flat-square&logo=Pinecone&logoColor=white)

**Cloud & DevOps**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=Amazon-AWS&logoColor=white) ![Oracle Cloud](https://img.shields.io/badge/Oracle_Cloud-808080?style=flat-square&logo=Oracle&logoColor=white) ![Naver Cloud](https://img.shields.io/badge/Naver_Cloud-03C75A?style=flat-square&logo=Naver&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=Docker&logoColor=white) ![K3s](https://img.shields.io/badge/K3s-FF6C37?style=flat-square&logo=Rancher&logoColor=white) ![ArgoCD](https://img.shields.io/badge/ArgoCD-FF224A?style=flat-square&logo=Argo&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=GitHub-Actions&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=Terraform&logoColor=white)

**Monitoring & Observability**

![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=Grafana&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=Prometheus&logoColor=white) ![Loki](https://img.shields.io/badge/Loki-F5A800?style=flat-square&logo=Grafana&logoColor=white) ![Tempo](https://img.shields.io/badge/Tempo-E25822?style=flat-square&logo=Grafana&logoColor=white)

---

### 📝 Study Notes

<!-- TIL: when the topic changes, replace only this line (text and link) -->
- **TIL (Currently Learning)**: Cloud Networking & Security, preparing for Cisco CCNA
- **Study Archive**: [CSE Major Courses & Gen Ed](https://believed-poinsettia-f0f.notion.site/SSU-CSE-Major-Courses-Gen-Ed-c285ae611d74483e899dfe95bb254d6b) — Algorithms, Computer Networks, Operating Systems, Advanced Database Organization, Backend Development, Intro to LLM & ML, and more

---

### 💼 Experiences

<details open>
<summary><strong>CJ OliveNetworks, Cloud Service Engineer Intern</strong> | DEC 2026 - Present</summary>

- Working on the intern assignment as a cloud service engineer intern

</details>

<details open>
<summary><strong>Soongsil University IT Support Committee, Infra/Backend Engineer</strong> | AUG 2026 - Present</summary>

- Maintaining backend features of the student council homepage
- Owned the student-side features of **PASSU V3**, a digital receipt service, developing and deploying new features
- **Key work**: Revamped u-Saint OCR verification and migrated the legacy monolith to a Go-based serverless architecture
  - **OCR failure rate 32.8% → 0%**: Benchmarked 4 recognition engines under identical conditions and switched to PP-OCRv5 with a structure-based parser
  - **5xx rate 6.67% → 0.29% and 73% higher throughput at 1,000 concurrent users**: Identified the bottleneck as DB connection count rather than DB performance, and resolved it with reserved concurrency
  - **~97% annual cost reduction vs. always-on servers (estimated)**: Serverless design with a self-hosted OCR model — reading 15,000 users costs about $1.6

</details>

<details>
<summary><strong>Hama Lab Co., Ltd., Backend Developer Intern</strong> | SEP 2026 - DEC 2026</summary>

- Completed a 4-month internship on the backend team
- **Overview**: Built backend APIs for two global services (education / dating) serving **62K+ production users**, then owned the event pipeline of a B2B AI monitoring PoC and built a real-time edge AI inference system

<dl><dd>

<details>
<summary><strong>Global services (education / dating)</strong> | SEP - OCT 2026</summary>

- **Core API & data consistency**
  - **0 duplicate processing under concurrency**: CAS-based idempotency and transaction separation (`REQUIRES_NEW`) to keep data consistent across concurrent requests
  - **SG read p95 3.9s → tens of ms (55–77ms measured lag)**: Master-Slave DB routing across the Singapore and Seoul regions, guaranteeing read-after-write consistency on measured latency data
- **Personalized learning-reminder delivery**
  - **Per-user send time instead of a fixed 20:00 broadcast**: Weighted histogram (14-day half-life) over first-party signals (study activity, notification clicks), with safe fallback below confidence thresholds
  - **150K-record load test at ~881 TPS**: Two idempotent schedulers with ShedLock and timezone-slot iteration to spread load over 24h; JDBC batching, N+1 removal, and covering indexes keep query volume proportional to active users
  - **Impact measured in numbers**: Custom metrics + Grafana dashboards and a holdout A/B lift analysis (z-test, auto-generated reports)
- **Observability & incident analysis**
  - **9 SLO metrics, 10-min MTTR target**: Prometheus·Loki-based observability stack visualizing API and DB metrics, driving data-backed performance decisions
  - **Cross-region mail failure root-caused**: Traced intermittent password-reset failures in Loki to 8 errors in a single 50-second window on the SG→Seoul SMTP path, then moved SG to region-local SMTP
- **Content pipeline & QA**
  - **48 units × 6 locales, 49 videos**: Data review and generation pipelines that reduce review and generation time
  - **QA**: Partially automated app testing on emulators and ran Android/iOS sprint QA across the release cycle

</details>

<details>
<summary><strong>B2B real-time AI event monitoring platform (PoC)</strong> | OCT - NOV 2026</summary>

- Owned backend event ingestion, notifications, observability, and device/access control
- **0 duplicate events across 120 concurrent requests**: Serialized per-channel ingestion with a MySQL named lock (`GET_LOCK`) taken as the first statement of the transaction to avoid REPEATABLE READ snapshot misses; verified with a Testcontainers integration test (6 threads × 20 runs)
- **Idempotent device ingestion with commit atomicity**: Event-ID deduplication for device retries, a transactional outbox for notifications, and Redis Pub/Sub → SSE pushes sent only after commit
- **Default-deny access control**: Short-lived Ed25519-signed tokens verified offline by edge devices plus a network allowlist; authored an ADR comparing delivery architectures
- **Requirement changes absorbed safely**: Reworked the event domain model (state model, numbering, multi-step re-notification, test mode) together with Flyway migrations, tests, and spec-ID traceability
- **Latency & resilience**: Micrometer latency timer (p95) for the notification SLA, Resilience4j retry for push delivery, and a Redis cache-aside dashboard with MySQL fallback
- **KC (RF) certification prep**: Consulted designated test labs for the device

</details>

<details>
<summary><strong>Edge AI real-time sports analytics</strong> | NOV - DEC 2026</summary>

- Designed and built a real-time CV inference pipeline on a consumer mini PC with an NPU (DeepX DX-M1)
- **8 channels at full FPS, 6–8ms inference latency**: Offloaded decoding to the iGPU (VAAPI, 13% load) and inference to the NPU; ran inference on the low-res sub-stream while keeping sub-pixel detection accuracy
- **2.01M-frame overnight soak with 0 reconnects and 0 errors**
- **Dual-stream timeline sync**: Mapped sub-stream detections onto the main broadcast timeline using the cameras' shared RTP base (fixed ~33ms offset, zero drift)
- **Real-time trajectory filter**: Causal EMA low-pass with an outlier gate; rejected RDP as non-causal and documented the rationale
- **Tablet ↔ edge protocol (ADR)**: WebSocket for continuous push (30Hz frame data, shot/replay events), REST for one-shot idempotent commands
- **Disk-full incident → independent guard**: Root-caused a 560GB orphan recording buildup (MediaMTX only cleans configured, active paths) and added an age + capacity guard on a systemd timer

</details>

</dd></dl>

</details>

<details>
<summary><strong>CJ OliveNetworks AI CAMPUS — AI CLOUD WAVE (1st Season)</strong> | JUN 2026 - AUG 2026</summary>

- Completed an intensive 10-week, 400-hour tech program focused on enterprise AI cloud infrastructure
- **Learning areas**: Networking · Linux server operations · AWS infrastructure · Container and Kubernetes operations · Observability · AIOps-based anomaly detection · LLM/RAG/Agent utilization for operational automation
- Attended practical lectures by CJ OliveNetworks practitioners and career placement sessions
- **Project**: Completed a 3-week project on AI-based cloud operations analysis and decision support

</details>

<details>
<summary><strong>Illinois Institute of Technology (IIT) Tech Community</strong> | JAN 2026 - MAY 2026</summary>

- **Association for Computing Machinery (ACM)** (Member) : Regular tech seminars and Scarlet Hawks hackathon
- **Google Student Developers** (Member) : Google AI workshop
- **Machine Learning Club** (Member) : LLM workshop and LeetCode problem-solving sessions

</details>

<details>
<summary><strong>UMC (University MakeUs Challenge) — Soongsil Univ. Chapter</strong> | SEP 2024 - FEB 2026</summary>

- **9th (Spring Boot Part Leader)**: Hosted framework study sessions, led backend code reviews, and speaker at chapter tech seminars.
- **8th (Spring Boot Part Senior)**: Completed advanced backend workbooks and participated in core server-side development and studies.
- **7th (Spring Boot Part Challenger)**: Studied production-ready Spring Boot fundamentals and successfully shipped full-cycle team projects.

</details>

<details>
<summary><strong>KUSITMS(Korean University Students IT, Management Society) 32nd, Backend Part</strong> | AUG 2025 - DEC 2025</summary>

- Industry-academia project with LG Electronics (Backend Part)
- Completed a 3-month cross-functional team project across PM, design, and development
- Expert lectures and talks from industry professionals

</details>

<details>
<summary><strong>CES 2025 (Consumer Electronics Show), Las Vegas, USA</strong> | JAN 2025</summary>

- Attended & Report Authored
- `'Exploring Future Trends in AI and FinTech Innovations' (Exhibition Visit, Networking & Report Writing)`

</details>

<details>
<summary><strong>OceanSoft Co., Project Manager</strong> | JUN 2024 - SEP 2024</summary>

- Worked at SI Outsourcing Company.
- Managed development lifecycles, structured client requirements, and scheduled component deliveries.

</details>

<details>
<summary><strong>SSCC (Soongsil Central Computer Club)</strong> | MAR 2024 - AUG 2026</summary>

- Participated in technical book clubs, AWS cloud infrastructure studies, and team software hackathons/competitions.

</details>

<details>
<summary><strong>Soongsil Univ IT College Student Council, Planning Director</strong> | JAN 2024 - DEC 2024</summary>

- Directed major student body activities, organized chapter tech seminars, and managed large-scale community events.

</details>

<details>
<summary><strong>SPLUG (Soongsil Power Linux User Group)</strong> | MAR 2021 - DEC 2021</summary>

- Studied C-based Linux core systems and contributed to academic advancement through seminar presentations.

</details>

---

### 📚 Achievements & Projects

<details open>
<summary><strong>Team ASSU, Full Stack Developer (Android + Spring Boot)</strong> | MAY 2025 - Present</summary>

- **Award**: Soongsil University IT Project Competition (Service Launch & Operation), NOV 2025
- **Overview**: All-in-one partnership management platform between university students and local businesses ([Play Store Link](https://play.google.com/store/apps/details?id=com.ssu.assu))

    > Led the entire lifecycle, from service ideation and development to over a year of live service operation
    > 
    > Developed the Android app based on MVVM architecture
    > 
    > Implemented 4-role RBAC with Spring Security and built a back-office admin environment
    > 
    > Set up production CI/CD with k3s and ArgoCD
    > 
    > Built monitoring with Grafana Alloy and Grafana, with integrated alert rules enabling rollback-based remediation within 10 minutes
    > 
    > Cut per-request SQL from 35 to 2 (fetch join, LAZY + batch fetching, bytecode enhancement), improving p95 from 931ms to 82ms and throughput by 24% under the same load
    > 
    > Moved the dev node to a Spot instance (~$10.7/month) through a cordon/drain cutover, and added external synthetic health checks for prod/dev plus Spot interruption alerts (EventBridge → Discord)
    > 
    > Built a GitHub Actions-based AIOps bot: a prod 5xx alert opens a masked root-cause analysis issue in about 2 minutes, repeats are deduplicated, and fix PRs are generated only after label approval

</details>

<details>
<summary><strong>CJ AI Cloudwave Cohort 1, PM & Full-Stack Developer</strong> | AUG 2026</summary>

- **Award**: CJ Olive Networks AI Cloud Wave Cohort 1 — Excellence Award, AUG 2026
- **Overview**: Designed and built an AIOps pipeline — from observability and ML-based anomaly detection to AI agent diagnosis — on a simulated MSA replica of the Olive Young Global flash-sale service

    > Backend/Frontend · Observability Agent · Load Test Design · ML-based Incident Detection
    >
    > Directed architecture across 8 repositories, tracked through 63 logged design decisions for fully parallel team development
    >
    > Cut recurring alert noise 94% (32 → 2) by rewriting mis-firing monitoring rules
    >
    > Designed a 36-hour load test peaking at 4,250 rps with a region-derived dual-peak traffic curve
    >
    > Raised ML anomaly-detection recall 3x and cut false positives 7x through algorithm tuning
    >
    > Cut repeat-incident diagnosis latency up to 169x with a signature-based verdict cache

</details>

<details>
<summary><strong>Team Starlight, Backend Developer</strong> | OCT 2025 - SEP 2026</summary>

- **Award**: KUSITMS 32nd Best Prize
- **Overview**: Business plan platform for early-stage startups ([Web Link](https://www.starlight-official.co.kr/))

    > Introduced hexagonal architecture
    > 
    > Built supervisor-agent and RAG-based report generation with Spring AI
    > 
    > Contributed to the Spring AI open-source repository ([Issue #4754](https://github.com/spring-projects/spring-ai/issues/4754))
    > 
    > Designed for reliability using the Circuit Breaker pattern
    > 
    > Reduced report generation time by 40% via parallel agent execution with Java threads
    > 
    > Cut API calls by 90% and improved average query speed by 15% through query analysis

</details>

<details>
<summary><strong>Team Clokey, Backend Developer</strong> | JAN 2025 - JUN 2026</summary>

- **When**: UMC 7th Demoday Project
- **Overview**: Smart closet management service ([App Store Link](https://apps.apple.com/kr/app/codive/id6756431150))

    > Built multi-module DDD architecture
    > 
    > Designed Spring Boot APIs with Flyway for database migrations
    > 
    > Provisioned AWS infrastructure with Terraform for easier server migration
    > 
    > Integrated and optimized Elasticsearch and MeiliSearch; tuned search accuracy (reduced zero-result queries by 45% after Nori + synonym tuning)

</details>

<details>
<summary><strong>LG x KUSITMS Industry-Academia Collaboration</strong> | SEP 2025</summary>

- **Award**: Best Practice Award
- **Overview**: LifeZip improvement project — serverless image optimization for a lifestyle platform

    > Designed Spring Boot APIs
    > 
    > Built a serverless image optimization pipeline, reducing resource usage by 90%

</details>

<details>
<summary><strong>Spartan Winning Startup Camp (Unithon), Soongsil University</strong> | AUG 2025</summary>

- **Award**: Excellence Award; Soongsil University 2025 Pre-Startup Incubation Program
- **Overview**: Online attachment doll-based child psychological counseling and care service

    > Full-stack development with Next.js, Spring Boot, and FastAPI
    > 
    > Built real-time communication with STT/TTS (ElevenLabs)
    > 
    > Implemented emotion analysis from video processing (DeepFace v0.0.83)

</details>

<details>
<summary><strong>Team HaRu, Backend Developer</strong> | JUL 2025</summary>

- **Award**: UMC 8th Demoday Project — Special Prize
- **Overview**: All-in-one operation management platform for small teams ([Web Link](http://haru.it.kr))

    > Developed Spring Boot API server
    > 
    > Built Google Forms-style response forms with unauthenticated token-based access
    > 
    > Containerized AI server with Docker and set up CI/CD

</details>

<details>
<summary><strong>Soongsil University Software Competition</strong> | JUL 2025</summary>

- **Award**: 1st Place (Gold Prize)
- **Overview**: Handwriting archiving web service with OCR-based text preservation for personal letters and memories

    > Full-stack development with Next.js and Spring Boot
    > 
    > Implemented async processing between AI and main servers using RabbitMQ

</details>

<details>
<summary><strong>ICT English Project Presentation Contest</strong> | DEC 2024</summary>

- 2nd Place
- `'The Dark Side of Military Artificial Intelligence: Risks and Ethical Concerns' (Presentation)`

</details>

<details>
<summary><strong>SPLUG Seminar Achievement, Soongsil University Linux Computer Science Club</strong> | NOV 2021</summary>

- 2nd Place
- `'Unity: 2D game programming' (Seminar Presentation and Code Cloning)`

</details>

---

### 📜 Certifications
- **Oracle Database Administration 2019 Certified Professional** | DEC 2026
- **AWS Certified CloudOps Engineer – Associate** (SOA-C03) | OCT 2026
- **Engineer Information Processing**, Human Resources Development Service of Korea | SEP 2026
- **AWS Certified Solutions Architect – Associate** (SAA-C03) | AUG 2026
- **TOPCIT(Test of Practical Competency in IT)** — Score 752 • Level 4 (Proficient) • Problem-Solving Track | MAY 2026
- **AWS Certified AI Practitioner** (AIF-C01) | SEP 2026
- **AWS Certified Cloud Practitioner** (CLF-C02) | OCT 2025
- **SQL Developer**, Korea Data Agency | SEP 2025
- **Craftsman Programming**, Human Resources Development Service of Korea | JUN 2023

---

### 🏅 Stats & Badges
<div style="text-align: left; margin-top: 15px; margin-left: 15px;"> 
    <img src="https://github-readme-stats-rickstaa.vercel.app/api?username=2ghrms&show_icons=true&hide_border=true&theme=nord" height="150"/>
    <img src="http://mazassumnida.wtf/api/v2/generate_badge?boj=2ghrms" style="display: inline-block; margin-right: 10px;" height="150"> </br>
    <a href="https://www.credly.com/badges/3f8fc32e-5975-4e8a-ac88-03585e41ed8f/public_url"><img src="https://images.credly.com/size/340x340/images/00634f82-b07f-4bbd-a6bb-53de397fc3a6/image.png" alt="AWS Certified Cloud Practitioner" style="display: inline-block;" height="130"/></a>
    <a href="https://www.credly.com/badges/c15144f8-cf55-472d-abd5-f5d253456ec1/public_url"><img src="https://images.credly.com/size/340x340/images/4d4693bb-530e-4bca-9327-de07f3aa2348/image.png" alt="AWS Certified AI Practitioner" style="display: inline-block; margin-right: 10px;" height="130"/></a>
    <a href="https://www.credly.com/badges/20c77526-14ca-4ba4-8a46-f88cc23b838f/public_url"><img src="https://images.credly.com/size/340x340/images/0e284c3f-5164-4b21-8660-0d84737941bc/image.png" alt="AWS Certified Solutions Architect – Associate" style="display: inline-block; margin-right: 10px;" height="130"/></a>
    <a href="https://www.credly.com/badges/180aae01-ba78-49d1-817b-248b23603397/public_url"><img src="https://images.credly.com/size/340x340/images/88a6405e-0f26-442a-95ed-f9b9db4c857e/blob" alt="AWS Certified CloudOps Engineer â Associate" style="display: inline-block; margin-right: 10px;" height="130"/></a>
    <a href="https://catalog-education.oracle.com/ords/certview/sharebadge?id=09B0EB53F35D23A44B515F8AD746E5D5A6458FB8DBF0276DB10B53910173DD27"><img src="https://brm-workforce.oracle.com/pdf/certview/images/DB19COCP.png" alt="Oracle Database Administration 2019 Certified Professional" style="display: inline-block; margin-right: 10px;" height="130"/></a>
</div>
