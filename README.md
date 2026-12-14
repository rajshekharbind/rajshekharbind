# 👋 Hi, I'm Raj Shekhar

### Software Development Engineer | Backend Engineering | Distributed Systems | AI/ML | Cloud & DevOps

\<p align="left">
&#x20; \<a href="[https://github.com/rajshekharbind](https://github.com/rajshekharbind)">
&#x20;   \<img src="[https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white](https://img.shields.io/badge/GitHub-181717?style=for-the-badge\&logo=github\&logoColor=white)" />
&#x20; \</a>
&#x20; \<a href="[https://www.linkedin.com/in/raj-shekhar-92012a298/](https://www.linkedin.com/in/raj-shekhar-92012a298/)">
&#x20;   \<img src="[https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge\&logo=linkedin\&logoColor=white)" />
&#x20; \</a>
&#x20; \<a href="[https://leetcode.com/u/rajshekhar123/](https://leetcode.com/u/rajshekhar123/)">
&#x20;   \<img src="[https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black](https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge\&logo=leetcode\&logoColor=black)" />
&#x20; \</a>
&#x20; \<a href="[https://portfoliowebsitecommit.vercel.app/](https://portfoliowebsitecommit.vercel.app/)">
&#x20;   \<img src="[https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge\&logo=vercel\&logoColor=white)" />
&#x20; \</a>
\</p>

---

## 💫 About Me

Hi! I'm **Raj Shekhar**, a final-year Computer Science & Engineering undergraduate at **Indian Institute of Information Technology, Bhagalpur (IIIT Bhagalpur)**.

I'm passionate about designing and developing scalable software systems, distributed backend architectures, intelligent AI applications, and cloud-native infrastructure.

I enjoy working on complex engineering challenges, optimizing system performance, designing reliable APIs, and building production-oriented applications.

**What I work on:**

- ⚙️ Backend Engineering, REST APIs & Microservices
- 🏗️ Distributed Systems, System Design & Event-Driven Architecture
- 🚀 Cloud Infrastructure, DevOps, CI/CD & Kubernetes
- 🤖 Artificial Intelligence, Machine Learning & Deep Learning
- 🧠 LLMs, RAG Pipelines, LangGraph & Agentic AI
- 💻 Data Structures, Algorithms & Competitive Programming
- ⚡ High-Performance Computing & C++ Systems Engineering

Currently exploring advanced backend architectures, distributed computing, cloud-native technologies, AI agents, and production system reliability.

---

# 🚀 Featured Projects

## 1. [CP Duel](https://cpduel.dev/) — Distributed Real-Time 1v1 Coding & Tournament Platform

\<sub>TypeScript · NestJS · Next.js 16 · React 19 · PostgreSQL · Prisma · Redis · Kafka · BullMQ · Socket.IO · Kubernetes · OpenTelemetry · Prometheus · Sentry · Docker\</sub>

Collaborated with an **8-member engineering team** to architect and ship a horizontally scalable competitive programming platform featuring real-time 1v1 coding battles and multi-round elimination tournaments.

**Core Engineering Contributions**

- **Microservice Architecture:** Separated NestJS API/WebSocket gateway, BullMQ execution workers, and Kafka matchmaking consumers into independent processes.
- **Real-Time Communication:** Implemented horizontally scalable Socket.IO using Redis Adapter, Pub/Sub, and cross-node presence verification.
- **Event-Driven Matchmaking:** Built Kafka matchmaking pipelines with Redis Sorted Sets and dynamic ELO-based matchmaking windows.
- **Asynchronous Processing:** Implemented BullMQ delayed-job state machines, retry strategies, deterministic job IDs, and Judge0 batch execution polling.
- **Distributed Concurrency:** Implemented Redis `SET NX EX` locks, idempotent operations, and atomic PostgreSQL transactions.
- **Performance Optimization:** Used Redis write-behind caching, SHA-256 execution-result caching, and composite-score ZSET leaderboards.
- **Security:** Integrated OAuth 2.0, JWT access/refresh rotation, RBAC, Cloudflare Turnstile, and HMAC-SHA256 webhook verification.
- **Observability:** Integrated OpenTelemetry, Prometheus, Sentry, and graceful application shutdown.
- **Infrastructure:** Deployed with Docker and Kubernetes HPA, supporting 2–10 worker replicas.

**📊 Performance & Engineering Metrics**

| Metric                        |     Result |
| ----------------------------- | ---------: |
| Engineering Team              |  8 Members |
| Concurrent Virtual Users      |      1,000 |
| p50 Latency                   |   < 500 ms |
| p95 Latency                   |   < 800 ms |
| Error Rate                    |       < 1% |
| Worker Concurrency            |          5 |
| Worker Replicas               |       2–10 |
| Initial ELO Search Window     |       ±200 |
| Match Disconnect Grace Period | 60 Seconds |

**🔗 Links:** [Live Platform](https://cpduel.dev/) · [Admin Dashboard](https://duel-admin.vercel.app/)

---

## 2. [NEXPLAY](https://nexplay-jade.vercel.app/) — Unified Entertainment Platform

\<sub>Next.js · React · TypeScript · Tailwind CSS · FastAPI · Python · PostgreSQL · SQLAlchemy · Redis · LangGraph · MCP · Playwright · TMDB · Spotify API · YouTube API\</sub>

Building a unified entertainment discovery platform that brings streaming services, music, video, anime, audiobooks, and personal media into one intelligent ecosystem.

**Core Features**

- **Universal Identity:** One account and universal profile to discover entertainment across global and regional providers.
- **Platform Directory:** Pre-seeded directory containing **43+ entertainment services across 6 categories**.
- **Content Discovery:** Unified discovery across OTT & Movies, Music & Audio, Video & Creators, Anime & Animation, Audiobooks & Podcasts, and Personal Media.
- **Where to Watch & Listen:** Streaming availability resolution with Subscription, Free, Rent, and Buy options.
- **Official Deep Links:** Direct navigation to verified official streaming platforms.
- **AI Entertainment Copilot:** Natural-language recommendations and contextual content discovery.
- **MCP Integration:** Model Context Protocol integration for standardized AI tool interactions.
- **Subscription Intelligence:** Subscription tracking and monthly entertainment spending insights.
- **Credit Wallet:** Usage-based billing for premium AI features.

**🏗️ Six-Layer Modular Architecture**

| Layer | Responsibility           | Technologies                             |
| ----- | ------------------------ | ---------------------------------------- |
| 1     | Frontend Web Application | Next.js, React, TypeScript, Tailwind     |
| 2     | API & Gateway            | FastAPI, Pydantic v2, SlowAPI            |
| 3     | Core Domain Services     | Content, Watchlist, Platforms, Wallet    |
| 4     | AI & Automation          | LangGraph, MCP, Playwright               |
| 5     | Database & Cache         | PostgreSQL 15+, SQLAlchemy 2.0, Redis 7+ |
| 6     | External Integrations    | TMDB, Spotify, YouTube, Razorpay, Stripe |

**📊 Platform Metrics**

| Metric                   |          Value |
| ------------------------ | -------------: |
| Entertainment Services   |            43+ |
| Entertainment Categories |              6 |
| Architectural Layers     |              6 |
| API Versioning           |      `/api/v1` |
| Database                 | PostgreSQL 15+ |
| Cache                    |       Redis 7+ |

**🔗 Links:** [Live Application](https://nexplay-jade.vercel.app/)

---

## 3. [TnP AI Platform](https://github.com/HacktopiaTnp/hackto) — AI-Powered Placement Management System

\<sub>TypeScript · Node.js · Express.js · PostgreSQL · Redis · Apache Kafka · React · AI Integration\</sub>

A full-stack placement and training management platform designed for colleges and universities to centralize student profiles, recruiters, job opportunities, placement activities, and analytics.

**Core Features**

- **Centralized Placement Management:** Unified management of students, companies, recruiters, and placement activities.
- **Student Profiles:** Structured student profiles with placement-related information and career details.
- **Recruiter Management:** Company and recruiter onboarding and management workflows.
- **Job Management:** Centralized job postings, opportunities, and application workflows.
- **Analytics & Dashboards:** Real-time placement analytics and management dashboards.
- **Authentication:** Secure authentication and authorization using Clerk.
- **Backend Architecture:** REST APIs developed using Node.js and Express.js.
- **Database Design:** Relational PostgreSQL database architecture.
- **Caching:** Redis-based caching for performance optimization.
- **Event-Driven Workflows:** Kafka-based asynchronous event processing.

**📊 Engineering Metrics**

| Metric                 |      Value |
| ---------------------- | ---------: |
| Backend API Endpoints  |        25+ |
| Database Models        |        10+ |
| Redis Cache Operations |         3+ |
| Kafka Workflows        |         5+ |
| Backend Framework      | Express.js |
| Database               | PostgreSQL |

**🔗 Links:** [GitHub Repository](https://github.com/HacktopiaTnp/hackto)

---

## 4. [Smart Agriculture Query & Advisory System](https://smart-agriculture-query-and-advisor.vercel.app/) — AI-Powered Agriculture Platform

\<sub>Python · FastAPI · React 19 · Vite · Tailwind CSS · LangGraph · LangChain · Gemini 2.5 Flash · FAISS · PostgreSQL · Scikit-learn · OpenCV\</sub>

Developed an intelligent agriculture advisory platform that combines machine learning, generative AI, and agricultural knowledge retrieval to help farmers make informed decisions.

**Core Features & Contributions**

- **AI Agriculture Assistant:** Developed multilingual conversational assistance using Gemini and LangGraph.
- **RAG Architecture:** Integrated agricultural knowledge retrieval using FAISS, embeddings, and LangChain.
- **Crop Recommendation:** Built a Random Forest classification model for crop recommendations using soil and environmental parameters.
- **Fertilizer Recommendation:** Implemented fertilizer prediction using Random Forest and One-Hot Encoding.
- **Plant Disease Analysis:** Integrated image-based disease analysis workflows.
- **Soil Intelligence:** Implemented NPK, pH, and nutrient analysis.
- **Weather Information:** Integrated weather-based agricultural insights.
- **Report Generation:** Developed downloadable PDF reports.
- **Backend:** Built REST APIs using FastAPI and Uvicorn.
- **Conversational State:** Implemented persistent conversation workflows using LangGraph and SQLite checkpointing.

**📊 Machine Learning Dataset & Performance**

| Metric            | Crop Recommendation | Fertilizer Recommendation |
| ----------------- | ------------------: | ------------------------: |
| Dataset Records   |               2,200 |                        99 |
| Classes           |            22 Crops |             7 Fertilizers |
| Reported Accuracy |              99.55% |                       95% |
| Algorithm         |       Random Forest |             Random Forest |
| Encoding          |  Numerical Features |          One-Hot Encoding |

**Dataset & Resources**

- [Project Repository & Dataset Files](https://github.com/rajshekharbind/Smart-Agriculture-Query-and-Advisory-System)
- Crop dataset: `crop_recommendation.csv`
- Fertilizer dataset: `fertilizer_prediction.csv`
- Crop nutrient reference: `crop_npk_reference.csv`

**🔗 Links:** [Live Application](https://smart-agriculture-query-and-advisor.vercel.app/) · [GitHub Repository](https://github.com/rajshekharbind/Smart-Agriculture-Query-and-Advisory-System)

---

## 5. CloudVault — Secure Cloud File Storage Platform

\<sub>Python · Django · Django REST Framework · SQLite · AWS S3 · Celery · Redis · JWT · REST APIs\</sub>

Developed a secure cloud-based file storage and management platform with authentication, file sharing, versioning, and asynchronous background processing.

**Core Features & Contributions**

- Developed secure file upload, download, and management workflows.
- Implemented JWT authentication and authorization.
- Designed file-sharing and access-control mechanisms.
- Built file versioning, trash, and recovery workflows.
- Integrated AWS S3-compatible object storage.
- Implemented asynchronous tasks using Celery and Redis.
- Designed relational database entities and REST APIs.
- Developed storage quotas and file management functionality.

**📊 Engineering Metrics**

| Metric                |                Result |
| --------------------- | --------------------: |
| Major Workflows       |                   10+ |
| Database Entities     |                    7+ |
| Backend Framework     | Django REST Framework |
| Background Processing |        Celery + Redis |
| Object Storage        |                AWS S3 |

---

## 6. [Online Cyber Café Management System](https://github.com/rajshekharbind/Online-Cyber-Cafe) — Android & Backend Application

\<sub>Kotlin · Jetpack Compose · Retrofit · Room · Spring Boot · PostgreSQL · Cloudinary · JWT\</sub>

Developed an Android-based cyber café management application with dedicated workflows for students, employees, and administrators.

**Core Features & Contributions**

- Developed Android application using Kotlin and Jetpack Compose.
- Implemented Student, Employee, and Admin role-based access control.
- Built backend APIs using Spring Boot and Kotlin.
- Integrated JWT authentication and authorization.
- Implemented local persistence using Room.
- Integrated Retrofit for API communication.
- Used PostgreSQL for relational data management.
- Integrated Cloudinary for cloud-based image storage.

**📊 Application Architecture**

| Component        | Technology               |
| ---------------- | ------------------------ |
| Android Frontend | Kotlin + Jetpack Compose |
| Networking       | Retrofit                 |
| Local Database   | Room                     |
| Backend          | Spring Boot + Kotlin     |
| Database         | PostgreSQL               |
| Authentication   | JWT + RBAC               |
| Media Storage    | Cloudinary               |

**🔗 Links:** [GitHub Repository](https://github.com/rajshekharbind/Online-Cyber-Cafe)

---

# 🛠️ Technical Skills & Technology Stack

### Programming Languages

\<p>
&#x20; \<img src="[https://skillicons.dev/icons?i=python,cpp,c,java,kotlin,js,ts,bash](https://skillicons.dev/icons?i=python,cpp,c,java,kotlin,js,ts,bash)" />
\</p>

### Backend Engineering & Frameworks

\<p>
&#x20; \<img src="[https://skillicons.dev/icons?i=django,fastapi,flask,nodejs,nestjs,express,spring](https://skillicons.dev/icons?i=django,fastapi,flask,nodejs,nestjs,express,spring)" />
\</p>

REST APIs · Microservices · WebSockets · gRPC · OAuth 2.0 · JWT · RBAC · Event-Driven Architecture · API Design · Authentication & Authorization

### Frontend Development

\<p>
&#x20; \<img src="[https://skillicons.dev/icons?i=react,nextjs,redux,tailwind,html,css,bootstrap,vite](https://skillicons.dev/icons?i=react,nextjs,redux,tailwind,html,css,bootstrap,vite)" />
\</p>

### AI / ML / Generative AI

\<p>
&#x20; \<img src="[https://skillicons.dev/icons?i=tensorflow,sklearn,opencv](https://skillicons.dev/icons?i=tensorflow,sklearn,opencv)" />
\</p>

- Machine Learning & Deep Learning
- Generative AI & Large Language Models
- Retrieval-Augmented Generation (RAG)
- LangChain & LangGraph
- AI Agents & Multi-Agent Systems
- Vector Search & Semantic Retrieval
- FAISS & Sentence Transformers
- Computer Vision & Image Processing

### Databases, Caching & Messaging

\<p>
&#x20; \<img src="[https://skillicons.dev/icons?i=postgres,mysql,mongodb,redis,kafka](https://skillicons.dev/icons?i=postgres,mysql,mongodb,redis,kafka)" />
\</p>

PostgreSQL · MySQL · MongoDB · SQLite · Redis · Apache Kafka · Prisma · Sequelize · SQLAlchemy

### Cloud, DevOps & Infrastructure

\<p>
&#x20; \<img src="[https://skillicons.dev/icons?i=aws,docker,kubernetes,jenkins,githubactions,linux,nginx,terraform](https://skillicons.dev/icons?i=aws,docker,kubernetes,jenkins,githubactions,linux,nginx,terraform)" />
\</p>

AWS EC2 · S3 · IAM · VPC · Lambda · API Gateway · CloudFormation · AWS SAM · Docker · Kubernetes · Terraform · HashiCorp Packer · Nginx · CI/CD · GitHub Actions

### Systems Engineering & Computer Science

C++17 · STL · OOP · DSA · Templates · RAII · Multithreading · Atomics · Lock-Free Data Structures · Memory Management · Custom Allocators · Cache Optimization · Thread Pools · Win32 API · IOCP · Operating Systems · Computer Networks · DBMS · System Design

### Testing, Monitoring & Security

\<p>
&#x20; \<img src="[https://skillicons.dev/icons?i=git,github,gitlab,postman,linux](https://skillicons.dev/icons?i=git,github,gitlab,postman,linux)" />
\</p>

GoogleTest · Playwright · k6 · Artillery · OpenTelemetry · Prometheus · Sentry · GDB · WinDbg · ASan · UBSan · Postman · Nmap · Nessus · Metasploit

---

# 🏆 Achievements & Competitive Programming

- **ICPC Asia West Regionalist:** Qualified for dual Regionals at Kanpur (Rank 65) and Amritapuri (Rank 138); prelims rank 368.
- **Jane Street Ascent:** National Semi-Finalist (Rank 57).
- **WorldQuant BRAIN:** Gold Level with 20,000+ points; researched and backtested 200+ quantitative alphas.
- **HFT University Latency Challenge:** Achieved 2.3x latency reduction (633 to 278 cycles/op).
- **TnP Hackathon:** Top 10 finalist.
- **IIIT Gwalior Ideathon:** Finalist.
- **Zindi IBM Hydropower ML Challenge:** Global Rank 122.
- **Open Source:** Contributions to cp-algorithms and IM Arpa Bigint Library.

---

# 👨‍💻 Leadership & Community

- **Technical Head — IIIT Bhagalpur:** Coordinating technical communities, college initiatives, and engineering events.
- **Club-in-Charge — Quant Club:** Led workshops on probability, stochastic finance, optimization, algorithms, and low-latency C++.
- **Network Lead — Adhyaay:** Guided 300+ students through technical and academic initiatives.
- **Open Source & College Development:** Contributed to open-source initiatives, college website development, and technical communities.

---

# 📚 Certifications

- Oracle Cloud Infrastructure Generative AI Professional
- ServiceNow Certified Application Developer (CAD)
- TryHackMe & TCM Security Hands-On Labs

---

# 🌱 Currently Learning & Exploring

- Advanced System Design & Distributed Systems
- Backend Architecture & Microservices
- High-Performance Computing & Modern C++
- Cloud-Native Development & Kubernetes
- AWS Infrastructure & Production Deployment
- Data Engineering, Machine Learning & Deep Learning
- LLMs, RAG & Agentic AI
- Competitive Programming & Advanced DSA

---

# 📊 GitHub Statistics

\<p align="center">   \<img width="49%" src="[https://github-readme-stats.vercel.app/api?username=rajshekharbind&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github](https://github-readme-stats.vercel.app/api?username=rajshekharbind\&show_icons=true\&theme=tokyonight\&hide_border=true\&rank_icon=github)" />   \<img width="49%" src="[https://github-readme-stats.vercel.app/api/top-langs/?username=rajshekharbind&layout=compact&theme=tokyonight&hide_border=true](https://github-readme-stats.vercel.app/api/top-langs/?username=rajshekharbind\&layout=compact\&theme=tokyonight\&hide_border=true)" /> \</p>

\<p align="center">   \<img width="70%" src="[https://streak-stats.demolab.com?user=rajshekharbind&theme=tokyonight&hide_border=true](https://streak-stats.demolab.com?user=rajshekharbind\&theme=tokyonight\&hide_border=true)" /> \</p>

---

# 🐍 Contribution Activity

\<p align="center">   \<img src="[https://raw.githubusercontent.com/rajshekharbind/rajshekharbind/output/github-contribution-grid-snake-dark.svg](https://raw.githubusercontent.com/rajshekharbind/rajshekharbind/output/github-contribution-grid-snake-dark.svg)" alt="GitHub Contribution Snake Animation" /> \</p>

---

# 🤝 Let's Connect

I'm always interested in collaborating on challenging engineering projects, contributing to open source, and exploring opportunities in Software Development Engineering, Backend Engineering, Distributed Systems, AI/ML, and Cloud Infrastructure.

\<p align="left">   \<a href="[https://github.com/rajshekharbind](https://github.com/rajshekharbind)">     \<img src="[https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white](https://img.shields.io/badge/GitHub-181717?style=for-the-badge\&logo=github\&logoColor=white)" />   \</a>   \<a href="[https://www.linkedin.com/in/raj-shekhar-92012a298/](https://www.linkedin.com/in/raj-shekhar-92012a298/)">     \<img src="[https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge\&logo=linkedin\&logoColor=white)" />   \</a>   \<a href="[https://leetcode.com/u/rajshekhar123/](https://leetcode.com/u/rajshekhar123/)">     \<img src="[https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black](https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge\&logo=leetcode\&logoColor=black)" />   \</a>   \<a href="[https://portfoliowebsitecommit.vercel.app/](https://portfoliowebsitecommit.vercel.app/)">     \<img src="[https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge\&logo=vercel\&logoColor=white)" />   \</a> \</p>

**⚡ Building scalable systems. Engineering intelligent solutions. Solving real-world problems.**
