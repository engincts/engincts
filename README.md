# Hi, I'm Engin 👋

🇬🇧 English · [🇹🇷 Türkçe](#-türkçe)

[![Website](https://img.shields.io/badge/Website-engincts.vercel.app-111827?logo=vercel&logoColor=white)](https://engincts.vercel.app) [![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Engincts-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/Engincts) [![Kaggle](https://img.shields.io/badge/Kaggle-enginetinta-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/enginetinta)

AI engineer based in Istanbul. I work as an Assistant Specialist in AI at a bank, where I build LLM-powered services and the platform they run on.
I like taking AI from a notebook to a reliable service: clean APIs, evaluation, observability and deployment.

### What I work on

- LLM services and gateways, RAG pipelines with hybrid search, and agentic workflows
- On-prem model serving, speech-to-text and speaker diarization
- Backend and platform engineering: APIs, containers, logging, monitoring and CI

### Tech stack

- **Languages:** Python, C#, SQL
- **AI / ML:** LangChain, LangGraph, Hugging Face, PyTorch, vLLM, faster-whisper, pyannote, scikit-learn, ML.NET
- **Retrieval:** pgvector, Milvus, Qdrant, FAISS
- **Backend:** FastAPI, Gradio, Streamlit, ASP.NET Core
- **Platform:** Docker, Kafka, Redis, PostgreSQL, Prometheus, Grafana, OpenTelemetry, Langfuse, Linux

### Graduation project: [AI-Powered OS Hardening](https://github.com/os-hardening-ai)

A RAG + LLM security assistant that turns CIS Benchmarks, NIST 800-207 and ISO 27001 into grounded hardening advice and ready-to-run scripts, built as a three-person team.

- 4-layer pipeline: safety classification, ML intent detection (93.5% accuracy), routing and generation
- Rule engine for Ubuntu 24.04 (312 rules) and Windows 11 (516 rules) that generates bash, PowerShell, Ansible, REG and GPO artifacts
- Advanced RAG: hybrid BM25 + dense search with RRF, MMR, query planning (HyDE, sub-queries, step-back), groundedness 0.81
- Multi-provider LLM load balancing, JWT + RBAC, SSE streaming, 791 unit tests, Prometheus, Grafana and Jaeger monitoring

My part: the data pipeline, the RAG system and observability.

### Featured projects

| Project | What it does |
|---|---|
| [ai-orchestrator](https://github.com/engincts/ai-orchestrator) | Runs Claude Code, Gemini CLI and Codex CLI as one team on a repo: plans tasks, cross-reviews code, and only marks work done when tests pass. |
| [Finside-AI](https://github.com/engincts/Finside-AI) | Credit decision support from audit reports: multi-model structured outputs, map-reduce over long documents and a LangGraph multi-agent pipeline with grounding. |
| [tutorial-bot](https://github.com/engincts/tutorial-bot) | Adaptive tutoring assistant with hybrid RAG (pgvector + trigram, RRF), knowledge tracing, hallucination checks and SSE streaming. |
| [ImageClassifier-mlnet](https://github.com/engincts/ImageClassifier-mlnet) | Invoice brand classifier with ML.NET transfer learning (92.5% micro accuracy), served by an ASP.NET Core API. |
| [drug-consumption-prediction](https://github.com/engincts/drug-consumption-prediction) | Team project predicting substance use risk for 18 substances from personality and demographic data (UCI dataset): Ridge Classifier tuned with Bayesian optimization, class imbalance and feature effect analysis, up to 0.87 accuracy on caffeine and heroin. |

More: [whisper-service](https://github.com/engincts/whisper-service) · [speaker-diarization-service](https://github.com/engincts/speaker-diarization-service)

### Currently learning

LLM evaluation, agents and context engineering, and fine-tuning (LoRA / QLoRA). Next up: an agentic RAG demo on Hugging Face Spaces. I write about what I learn on [my blog](https://engincts.vercel.app/blog/).

### Education

B.Sc. in Computer Engineering, Marmara University. Planning an AI/ML master's.

---

## 🇹🇷 Türkçe

Merhaba, ben Engin. İstanbul'da yaşayan bir AI mühendisiyim. Bir bankada Yapay Zeka alanında Uzman Yardımcısı olarak çalışıyor, LLM tabanlı servisleri ve bu servislerin çalıştığı platformu geliştiriyorum.
Yapay zekayı notebook'tan güvenilir bir servise taşımayı seviyorum: temiz API'ler, değerlendirme, gözlemlenebilirlik ve deployment.

### Neler üzerinde çalışıyorum

- LLM servisleri ve gateway'ler, hibrit aramalı RAG pipeline'ları ve agentic iş akışları
- On-prem model servisleme, konuşmadan metne (STT) ve konuşmacı ayrıştırma (diarization)
- Backend ve platform mühendisliği: API'ler, container'lar, loglama, izleme ve CI

### Bitirme projesi: [AI-Powered OS Hardening](https://github.com/os-hardening-ai)

CIS Benchmark, NIST 800-207 ve ISO 27001 dokümanlarından kaynağa dayalı sıkılaştırma önerileri ve çalıştırılabilir script'ler üreten RAG + LLM tabanlı güvenlik asistanı; üç kişilik ekiple geliştirdik.

- 4 katmanlı pipeline: güvenlik sınıflandırma, ML ile niyet tespiti (%93,5 doğruluk), yönlendirme ve üretim
- Ubuntu 24.04 (312 kural) ve Windows 11 (516 kural) için bash, PowerShell, Ansible, REG ve GPO çıktısı üreten kural motoru
- Gelişmiş RAG: RRF ile hibrit BM25 + dense arama, MMR, sorgu planlama (HyDE, alt sorgular, step-back), groundedness 0,81
- Çok sağlayıcılı LLM yük dengeleme, JWT + RBAC, SSE streaming, 791 birim testi, Prometheus, Grafana ve Jaeger ile izleme

Benim kısmım: veri pipeline'ı, RAG sistemi ve gözlemlenebilirlik.

### Öne çıkan projeler

- [ai-orchestrator](https://github.com/engincts/ai-orchestrator): Claude Code, Gemini CLI ve Codex CLI'ı aynı repo üzerinde tek ekip olarak çalıştırır; görevleri planlar, kodu çapraz review ettirir ve testler geçmeden işi bitmiş saymaz.
- [Finside-AI](https://github.com/engincts/Finside-AI): Bağımsız denetim raporlarından kredi karar desteği; çoklu model yapılandırılmış çıktı, uzun belgelerde map-reduce ve grounding'li LangGraph multi-agent pipeline.
- [tutorial-bot](https://github.com/engincts/tutorial-bot): Hibrit RAG (pgvector + trigram, RRF), bilgi takibi, halüsinasyon kontrolü ve SSE streaming içeren adaptif öğrenci asistanı.
- [ImageClassifier-mlnet](https://github.com/engincts/ImageClassifier-mlnet): ML.NET transfer learning ile fatura marka sınıflandırıcı (%92,5 micro accuracy), ASP.NET Core API ile sunuluyor.
- [drug-consumption-prediction](https://github.com/engincts/drug-consumption-prediction): Kişilik ve demografik verilerden 18 madde için kullanım riski tahmini yapan ekip projesi (UCI veri seti); Bayesian optimizasyonla ayarlanmış Ridge Classifier, sınıf dengesizliği ve özellik etkisi analizi, kafein ve eroinde 0,87'ye varan doğruluk.

### Şu an öğrendiklerim

LLM değerlendirmesi, agent'lar ve context engineering, fine-tuning (LoRA / QLoRA). Sıradaki adım: Hugging Face Spaces üzerinde agentic bir RAG demosu. Öğrendiklerimi [blogumda](https://engincts.vercel.app/blog/) yazıyorum.

### Eğitim

Marmara Üniversitesi Bilgisayar Mühendisliği mezunuyum, yapay zeka / makine öğrenmesi alanında yüksek lisans planlıyorum.
