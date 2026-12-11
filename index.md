# Alex Ivantsov — AI Systems & Agentic AI Engineering

**Staff Software Engineer | AI Systems Engineer**
Tampere, Finland

Building reliable, measurable AI systems through LLM applications, MCP, retrieval engineering, multi-agent orchestration, and distributed software architecture.

Open to Senior, Staff, Lead, and Principal AI engineering opportunities, international remote collaboration, and B2B contracts.

## Engineering at a glance

- **1M** synthetic vectors benchmarked in an independent native search experiment.
- **400K** MCP search operations with real embedding inference in a separate independent load test.
- **5M+** monthly active users of Orange TV, a commercial product.
- **26+** years of engineering experience.

## Featured AI engineering projects

Independent projects in retrieval, agent orchestration, persistent memory, speech synthesis, and MCP interfaces.

### Zvec MCP

An open-source MCP server for local semantic code search. It generates MiniLM embeddings locally, stores them in Zvec, and incrementally indexes changed source files.

- Native vector engine: 1 million synthetic 384-dimensional vectors, with 2.152 ms p95 search latency using tuned HNSW.
- Sustained MCP load: 400,000 stdio search operations with real local embedding inference on a separate 18-file fixture, at 363.2 requests/sec and 97.26 ms p95 round-trip latency, with zero errors and zero timeouts.
- Offline retrieval quality: on 120 held-out Django change-localization queries, hybrid reciprocal rank fusion (RRF) improved MRR@10 by 27% relative to dense retrieval (0.503 vs 0.396).
- v1.1.0 provides reproducible benchmarks, automated tests, GitHub Actions CI, and documented limitations for each experiment.
- [Zvec MCP repository](https://github.com/ABIvan-Tech/zvec-mcp)
- [v1.1.0 release](https://github.com/ABIvan-Tech/zvec-mcp/releases/tag/v1.1.0)
- [Benchmark results and limits](https://github.com/ABIvan-Tech/zvec-mcp/blob/v1.1.0/benchmarks/scalable/results/README.md)

### Hive-Mind Copilot Workflows

A governed workflow for GitHub Copilot and VS Code with a user-facing orchestrator, structured planning, and specialist agents.

- Planning tracks and readiness gates guide tasks from scoping to implementation and independent verification.
- Durable project memory and session memory preserve context. Worktrees support isolated execution.
- [Hive-Mind Copilot repository](https://github.com/ABIvan-Tech/copilot-agentic-workflows)

### Mneme

An MCP server for LLM identity continuity. It persists a self-profile, autobiographical memories, and pinned identity anchors across sessions.

- SQLite stores memories and their metadata. Hybrid recall combines FTS5 lexical search and local embeddings with reciprocal rank fusion (RRF).
- The memory lifecycle includes temporal decay, access tracking, deduplication, and structured audit logging.
- [Mneme repository](https://github.com/ABIvan-Tech/Mneme)

### AIFace

A real-time expressive interface driven by a Node.js and TypeScript MCP server.

- The server discovers displays over mDNS and sends Scene DSL updates over WebSocket.
- A passive Kotlin Multiplatform renderer receives scene state and animates the face.
- [AIFace repository](https://github.com/ABIvan-Tech/AIFace)

### CodexAgents

An editable adaptation of Hive-Mind Copilot Workflows for Codex, with TOML agent definitions, reusable skills, and delegation instructions.

- The default workflow routes tasks to explorer, worker, reviewer, and verifier roles. Planner and debugger definitions provide optional specialist roles.
- Configuration is installed manually. Delegation depends on the client, applicable instructions, and session permissions.
- [CodexAgents repository](https://github.com/ABIvan-Tech/CodexAgents)

### OpenCode Agentic Workflows

An OpenCode supervisor-worker workflow with one user-facing orchestrator and specialist agents for planning, implementation, review, and verification.

- Structured planning and readiness gates precede implementation, multi-model review, and independent verification.
- A bounded self-improvement scaffold permits low-risk overlays.
- [OpenCode workflows repository](https://github.com/ABIvan-Tech/opencode-agentic-workflows)

### RuVoice

An open-source text-to-speech system for Russian narration and multi-voice dialogue on Apple Silicon.

- A Python preprocessing pipeline restores ё, expands numbers and dates, and resolves word stress with Silero Stress and a custom pronunciation dictionary.
- A Tauri desktop editor maps speaker roles to voices. Qwen3-TTS and Chatterbox run locally through MLX.
- A stdio MCP server exposes preprocessing, synthesis jobs, and exports through a local daemon. Ren’Py export includes audio clips, SRT subtitles, and manifests.
- [RuVoice repository](https://github.com/ABIvan-Tech/RuVoice)
- [macOS release v0.1.0](https://github.com/ABIvan-Tech/RuVoice/releases/tag/v0.1.0)


## Professional experience

### Viaccess-Orca

- **AI Ambassador | Applied AI & Agentic Systems** (March 2026 – Present). Official internal role alongside Senior Android Developer responsibilities. Focus areas include AI adoption, AI-assisted engineering, agentic workflows, MCP, LLM integrations, engineering productivity, and knowledge sharing.

- **Senior Android Developer** (March 2022 – Present). Lead Android architecture and development for Orange TV, a commercial product with 5M+ monthly active users. Work spans a 300+ module architecture, Kotlin Multiplatform foundations with MVVM, Ktor, and Koin, and Jetpack Compose UI aligned with a Figma design system. Contributed to a 20% reduction in startup and rendering time and to contextual LLM-assisted product features.

### Earlier roles

- **Pochta Technology — Senior Android Developer / Team Lead** (2020–2022). Led a team working on a logistics app, designed online and offline workflows, and established Android engineering standards.
- **Velvetech — Senior Android Developer, part-time contract** (2021–2022). Developed core architecture and features for an EV charging app, including NFC and BLE communication across Android devices.
- **Huawei — Senior Android Developer / Team Lead** (2020). Built and onboarded an Android engineering team and contributed to HMS architecture and client components.
- **Nokia / Beeline — Telecom engineering leadership** (2004–2020). Led engineering teams delivering and operating large-scale mobile network services.

## Technical skills

- **AI systems** · LLM integration, MCP, local embeddings, dense retrieval with HNSW, lexical retrieval with BM25, reciprocal rank fusion, retrieval evaluation, load testing, persistent agent memory, multi-agent orchestration, AI-assisted engineering
- **Architecture and mobile** · Distributed and client/server systems, modular and offline-first architecture, Kotlin Multiplatform, Android SDK, Jetpack Compose, MVVM, MVI, Clean Architecture, BLE and NFC
- **Languages and data** · TypeScript, JavaScript, Node.js, Kotlin, Java, Python, C/C++, SQL, VBA, HTML, CSS, JSON, XML, SQLite, FTS5, Room, SQLDelight, MS SQL, Oracle basics
- **Networking and libraries** · Ktor, Retrofit, OkHttp, Coroutines and Flow, RxJava, REST, GraphQL, Koin, Hilt/Dagger, Firebase, MotionLayout, Coil and Glide
- **Delivery and quality** · Docker, AWS, Azure, Git, Gradle, GitHub Actions, GitLab CI, Fastlane, JUnit, Espresso, MockK, Robolectric, Debian, Apache NiFi, CLI workflows and Kepler.gl
- **Telecom and earlier systems** · GSM, WCDMA, LTE-A, 5G, VoLTE, IoT, Erlang, SIP, Kazoo, network planning and performance analysis, MFC, GDI+, hardware debugging, and Fortran and Assembler migration

## Selected mobile and Android projects

- **FFisher**. A fishing companion for checking local conditions and planning when and where to fish.
- **TV d'Orange**. Android TV streaming product focused on film and media consumption, representing the modern consumer side of the portfolio.
- **Top Choice Financial App**. Financial mobile application built with a current Android stack and a cleaner, more product-oriented UI layer.
- **Intelligent Tire**. Connected mobile project combining Android development with device communication and location-aware workflows.
- **Xeal EV Charging**. Android application in the electric vehicle charging space with connectivity-heavy implementation.
- **Affirmations 365 Days**. Compose-based KMP mobile product in the wellness space, reinforcing the recent modern Android part of the portfolio.
- **IVF Russia**. Mobile support app for women preparing for pregnancy, including IVF. Built with a modern Kotlin-first stack and delivered end-to-end.
- **Bambilla Ride Sharing**. Ride-sharing application for users acting as both passengers and drivers, with strong focus on legacy refactoring and product delivery.
- **Crocodile (Charades)**. Casual family game client for charades with online phrase generation, offline fallback data and analytics.
- **Social Aggregator**. Personal-use app that unified feeds and interactions from several social networks into a single mobile interface.
- **NetMon Radio Network Monitor**. Network monitoring utility for cellular, Wi-Fi and Bluetooth environments with map visualization and export capabilities.
- **Pulse of Tweets DayDream**. Ambient Android DayDream visualization displaying geolocated tweets from around the world in near real time.
- **Equations DayDream**. Experimental DayDream app based on generative motion equations, extended with notification-driven visual states.

## Earlier telecom, scientific, and systems engineering

Telecom work included network planning, optimisation, performance analysis, and engineering leadership for large-scale mobile networks.

- **EAST-2003**. Desktop software for seismic hazard analysis and mapping, based on OSR-97 algorithms and adapted into a Windows application.
- **ARMEKS**. Set of applications for laboratory work in electrical engineering and signal processing, including remote execution workflows.
- **Project TAXI**. Integrated taxi dispatch and accounting software used by operating companies in Krasnoyarsk in the early 2000s.

## Education and certifications

- Siberian Federal University · BSc in Electrical Engineering and Telecommunications
- Recent AI certifications (2026) · Anthropic Academy: Introduction to agent skills
- Recent AI certifications (2026) · Anthropic Education: AI Fluency: Framework & Foundations
- Recent AI certifications (2026) · NGI Academy: AI Literacy based on Anthropic materials
- Recent AI certifications (2026) · Anthropic: Claude Code in Action
- Earlier study · Udacity Android courses, DataCamp, Microsoft Python and AI certificates
- Languages · Russian (native), English (professional working proficiency), French (A1)

## Professional contact

- [LinkedIn](https://www.linkedin.com/in/alekseiivantsov/)
- [GitHub](https://github.com/ABIvan-Tech/)

## Site links

- [Portfolio homepage](https://abivan-tech.github.io/)
- [Markdown profile](https://abivan-tech.github.io/index.md)
- [AI-readable site index](https://abivan-tech.github.io/llms.txt)
- [Sitemap](https://abivan-tech.github.io/sitemap.xml)
