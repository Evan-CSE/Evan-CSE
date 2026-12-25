# Hi, I'm Hasibur Rahman (Evan)

**AI Systems Engineer · Backend & AI Infrastructure · Dhaka, Bangladesh (UTC+6)**

I build the plumbing that makes AI work in production: retrieval design, speech pipelines, inference cost, concurrency and observability. Most of my last three years went into Bangla ASR, Go microservices and RAG pipelines that hold up under real call-center traffic.

[![Portfolio](https://img.shields.io/badge/Portfolio-evan--cse.github.io-111827?style=flat&logo=githubpages&logoColor=white)](https://evan-cse.github.io/Evan_Shareef/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-evan--shareef-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/evan-shareef/)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Noobbbbb-FFD21E?style=flat&logo=huggingface&logoColor=black)](https://huggingface.co/Noobbbbb)
![Profile views](https://komarev.com/ghpvc/?username=Evan-CSE&label=Profile%20views&color=0e75b6&style=flat)

## What I'm doing now

- **AI Engineer L-II at [Vivasoft Limited](https://vivasoftltd.com/)**, leading a 4-engineer team on a call-center analytics platform that transcribes and analyses 125+ hours of calls every day.
- Fine-tuned Bangla ASR for low-bitrate telephony audio. 13 days of call audio now processes in 1 day, and a custom Bengali tokenizer cut token count by 64%.
- Designed 6 Golang microservices on GCP with RabbitMQ (DLX/DLQ), Redis, Terraform and Prometheus/Grafana.
- Merged the fine-tuned speech model with its base model. It beats the previous production speech-to-text by about 10 WER points at no extra inference cost.
- Built an analyst agent and a self-correcting knowledge base that trusts a finding only after it repeats on later calls.
- Built an MCP server with OAuth 2.0 and header-based authorization that works with OpenCode, Cline and other MCP clients.
- Before this: backend at **Chaldal** (YC-backed e-commerce, 1.2M+ users).

**Open to AI Systems, LLM, Agentic AI, Platform and Backend roles in the Gulf, Europe and APAC** (relocation and visa sponsorship).

## Featured projects

| Project | What it is | Stack |
|---|---|---|
| [**whisper-small-bn-ctc-lite**](https://huggingface.co/Noobbbbb/whisper-small-bn-ctc-lite) | Bangla speech-to-text in 56 MB. Runs offline on a phone CPU (1 minute of speech in 3.5 s on a Snapdragon 680) and writes punctuation | PyTorch, Whisper, CTC, ONNX Runtime, int8 |
| [**booking-voice-agent**](https://github.com/Evan-CSE/booking-voice-agent) | Self-hosted real-time voice agent that checks Google Calendar, books meetings and emails attendees | LiveKit, Gemini, Faster-Whisper, Piper, Docker |
| [**rag-for-legal-docs**](https://github.com/Evan-CSE/rag-for-legal-docs) | Multi-agent RAG for legal analysis and drafting, with hybrid vector + knowledge-graph retrieval | Python, Qdrant, Neo4j, Langfuse |
| [**smart-recruiter**](https://github.com/Evan-CSE/smart-recruiter) | Multi-agent CV search: a planner agent splits the query and delegates to expert sub-agents | FastAPI, Gemini, Weaviate, PostgreSQL, Redis |
| [**llm-context-copy**](https://github.com/Evan-CSE/llm-context-copy) | VS Code extension that copies a file plus everything it imports as one prompt-ready block ([Marketplace](https://marketplace.visualstudio.com/items?itemName=evanshareef.import-context-copy)) | TypeScript |
| [**video_streaming_playground**](https://github.com/Evan-CSE/video_streaming_playground) | Event-driven video pipeline: upload, FFmpeg chunking in background workers, HLS streaming | Go, Gin, RabbitMQ, MinIO, MySQL, Grafana |
| [**ai-based-ticket-management**](https://github.com/Evan-CSE/ai-based-ticket-management) | Support ticketing with AI triage, analytics dashboard, audit trail and role-based access | FastAPI, React, SQLite |

More Bangla speech models: [huggingface.co/Noobbbbb](https://huggingface.co/Noobbbbb)

## Stack

| Area | Tools |
|---|---|
| Languages | Python, Go, C#, TypeScript, C++ |
| AI / ML | PyTorch, Hugging Face Transformers, ONNX Runtime, vLLM, LangChain, DeepEval, NeMo, FairSeq, Gemini, LiveKit |
| Backend & data | FastAPI, ASP.NET Core, Gin, PostgreSQL, MySQL, Redis, Qdrant, Neo4j, Weaviate, RabbitMQ |
| Infra | GCP, AWS, Azure, Docker, Terraform, OpenTelemetry, Prometheus, Grafana |
| Systems | RAG, multi-agent systems, MCP, ASR/TTS, on-device inference, int8 quantization, event-driven architecture, multi-tenant design |

## Recognition

- ICPC Asia Dhaka Regional 2021, Divisional Champion
- HackerEarth ML Challenge 2025 (World Water Day), top 6% (42 of 1,244)
- Speaker at GDG Dhaka "Build with AI" 2026, on combining Gemini and GCP for scalable AI
- 1,200+ DSA problems solved; ICPC trainer at JKKNIU

## Get in touch

Best places to reach me: [LinkedIn](https://www.linkedin.com/in/evan-shareef/) or the contact section on my [portfolio](https://evan-cse.github.io/Evan_Shareef/).
