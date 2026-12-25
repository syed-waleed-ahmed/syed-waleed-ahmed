<h1 align="center">Syed Waleed Ahmed</h1>

<p align="center">
  <strong>AI Software Engineer · LLM Agents, RAG, Model Evaluation & Applied Machine Learning</strong>
</p>

<p align="center">
  <a href="https://www.syedwaleedahmed.me/">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/syed-waleed-ahmed/">LinkedIn</a> ·
  <a href="mailto:syedwaleedahmed9@gmail.com">Email</a> ·
  <a href="https://drive.google.com/file/d/1aYYWTcgosEV3QP3r3O2Hlf3WqqRkBe_x/view?usp=sharing">Resume</a> ·
  <a href="https://huggingface.co/syed-waleed-ahmed">Hugging Face</a>
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white">
  <img alt="Hugging Face" src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black">
  <img alt="LangGraph" src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
</p>

---

I build AI systems around LLMs and machine-learning models, with a focus on the engineering that makes them reliable beyond a demo: evaluation, guardrails, testing and failure handling.

- **LLM agents & RAG**: multi-agent workflows, tool calling, hybrid retrieval and self-correcting answer loops.
- **Evaluation**: LLM-as-a-judge, golden sets, bias mitigation and eval-gated model releases.
- **Fine-tuning & serving**: LoRA fine-tuning, quantization to GGUF, and CPU inference behind OpenAI-compatible APIs.
- **Applied ML & computer vision**: gradient-boosted models, deep learning, adversarial robustness and image processing.

| | |
| --- | --- |
| **Focus** | AI Software Engineering, LLM Applications, Applied Machine Learning |
| **Recent Experience** | AI Software Engineer (Master's thesis internship) at **MemorAIz S.r.l.**, Bologna |
| **Education** | MSc Automation Engineering, University of Bologna, **2026** |
| **Looking for** | Early-career AI, backend and ML engineering roles across Europe |
| **Based in** | Bologna, Italy · open to relocation within the EU |
| **Work authorisation** | No visa sponsorship required in Italy |
| **Languages** | Urdu (native) · English (fluent) · Italian (elementary, A1) |

## Featured AI/ML Projects

### LLM Agents & RAG

| Project | What it does | Stack |
| --- | --- | --- |
| [**Self-Correcting RAG**](https://github.com/syed-waleed-ahmed/Self-Correcting-RAG) | Hybrid BM25 + vector retrieval with a guardrail agent that filters off-topic chunks and an evaluator that grades each answer against its sources and corrects weak ones in a bounded loop. Adds a tool-using agent with read-only SQL; load-tested locally to 300 simulated users (model stubbed). **385 tests**. [Live demo](https://scrag-web.onrender.com/) | Python · FastAPI · PostgreSQL / pgvector · Next.js · Groq · Docker |
| [**Campaign Forge**](https://github.com/syed-waleed-ahmed/Campaign-Forge) | Turns a product brief into a reviewed, evidence-backed marketing campaign: 28 agents, 14 workflow templates, checkpointed runs that pause and resume, citations checked against retrieved evidence, and an Evaluation Lab for prompt injection. **901 tests, 97% branch coverage**. [Live demo](https://campaign-forge.streamlit.app/) | Python · Pydantic · FastAPI · Streamlit · Groq · SQLite |
| [**AI Workflow Assistant**](https://github.com/syed-waleed-ahmed/AI-Workflow-Assistant) | AI data analyst for spreadsheets: a LangGraph agent plans the analysis and calls deterministic pandas tools, and the figures in the report's findings are checked against the computation behind them, with untraced ones flagged. Model output is never executed as code. **639 tests**. [Live demo](https://ai-workflow-assistant-app.vercel.app) | Python · FastAPI · LangGraph · pandas · PostgreSQL · Next.js |
| [**Multi-Agent Research Team**](https://github.com/syed-waleed-ahmed/Multi-Agent-Research-Team) | Research, coding and manager agents search the web and deliver a cited Markdown report, streaming every step live. Links are checked against the URLs actually retrieved; provider fallbacks and restart recovery keep it running on free tiers. **462 tests** (pytest, Vitest, Playwright). [Live demo](https://multi-agent-research-team-aasz.onrender.com) | Python · CrewAI · LiteLLM · FastAPI · React · Groq · Serper · PostgreSQL |

### Evaluation & Fine-Tuning

| Project | What it does | Stack |
| --- | --- | --- |
| [**LLM-as-Judge**](https://github.com/syed-waleed-ahmed/LLM-as-Judge) | Evaluation platform that grades LLM outputs with an LLM judge: pairwise, pointwise, reference-based, ranking, RAG faithfulness and agent trajectories, with optional judging in both orders to offset position bias. In a first check on 30 public MT-Bench pairs, its default judge matched 72% of the human votes (95% CI 54% to 85%), too few pairs to rank it against other judges. Published on PyPI as a library, CLI and REST API, with a Streamlit dashboard; **98% line coverage** of the library. [Live demo](https://llm-as-judge.streamlit.app/) | Python · Pydantic · FastAPI · Streamlit · Groq · Ollama |
| [**FastAPI Niche Assistant**](https://github.com/syed-waleed-ahmed/Niche-Finetuned-Model) | Qwen2.5-Coder-1.5B fine-tuned with LoRA on FastAPI questions, quantized to a 1 GB GGUF and served on CPU behind an OpenAI-compatible streaming API, with an eval gate on every release. Beats its base model by **+0.096** on 108 held-out items (95% CI 0.051 to 0.141; +0.114 with the training run's scorer) on a lexical composite score; training and evaluation data came from the same partly model-drafted process, and no human has graded the answers. [Hugging Face Hub](https://huggingface.co/syed-waleed-ahmed/fastapi-assistant-gguf) · [Live demo](https://fastapi-assistant-edge.fastapi-assistant-edge.workers.dev) | Python · PEFT / LoRA · llama.cpp · FastAPI · Cloudflare Workers · Google Cloud Run |

### Machine Learning, Computer Vision & Robotics

| Project | What it does | Stack |
| --- | --- | --- |
| [**Adversarial Attacks & Defenses**](https://github.com/syed-waleed-ahmed/celeba-adversarial-attacks-defenses) | Group project: FGSM and PGD attacks on a ResNet-18 smile classifier trained on CelebA, with FGSM adversarial training as the defense. PGD cut test accuracy from 93% to 0.05% at ε = 4/255, and FGSM adversarial training did not defend against it (0.77%). | Python · PyTorch · torchvision |
| [**Visual Inspection of Connecting Rods**](https://github.com/syed-waleed-ahmed/Visual-Inspection-of-Motorcycle-Connecting-Rods) | Group project: classical computer-vision pipeline that classifies motorcycle connecting rods and measures their position, orientation, size and hole diameters (Otsu thresholding, contours, image moments), robust to distractor objects and iron powder. | Python · OpenCV · NumPy · SciPy |
| [**TIAGo Autonomous Pick-and-Place**](https://github.com/syed-waleed-ahmed/tiago-autonomous-pick-and-place) | Team project: a mobile manipulator maps an unknown environment, localizes globally, finds workstations via ArUco markers and completes an ordered pick-and-place task with no teleoperation. | ROS 2 Humble · Nav2 · SLAM · AMCL · ArUco · Gazebo · Python |

Case studies with the architecture, evaluation and limits of five of these, and of RemindrAI, are on [www.syedwaleedahmed.me](https://www.syedwaleedahmed.me/#work).

### Open-Source Contributions

Fixes sent upstream to LLM observability tools, Google's Agent Development Kit, ByteDance's DeerFlow, the AWS MCP servers, the Agent2Agent (A2A) Python SDK, Strands Agents, TensorPass's AI Connect SDK, Dreamshift and the document parser Docling. Six are merged, in Google ADK, AI Connect and Dreamshift. The others below are open and under review.

| Project | Contribution | Status |
| --- | --- | --- |
| [**Google ADK**](https://github.com/google/adk-python/pull/8690) | Discovery Engine search tool (Python): extractive answers from Vertex AI Search reached the model as an object repr instead of their text. Each answer now passes its text, with a regression test. The crash on nested document fields that I reported in the same issue was fixed on `main` separately. | Merged on 23 December 2026 as [3cd1696](https://github.com/google/adk-python/commit/3cd1696fea4e88784780f22ae6ce5bac94703ee2). Google imports pull requests, so GitHub shows it as closed. |
| [**TensorPass AI Connect**](https://github.com/tensorpass/aiconnect/pull/916) | `AiConnect.fetch` (TypeScript): an Anthropic SDK request that set `speed` was refused with a 400 before it reached the wallet, although `speed` only changes how fast the answer comes and what it costs. The reader now accepts and ignores it, like `service_tier`, with a test through the Anthropic SDK and the Vercel AI SDK. | Merged on 24 December 2026 as [9d59192](https://github.com/tensorpass/aiconnect/commit/9d591926dd04dc1ffa152272264cd18ecf8db58e). |
| [**TensorPass AI Connect**](https://github.com/tensorpass/aiconnect/pull/917) | Web Components loader (TypeScript): when a search bar or an inline chat loaded the components script, a side panel or popup chat showed two "Ask AI" buttons, the loader's stand-in and its own. The stand-in now leaves once the chat has drawn its button, whatever loaded the script, with a test and a check in Chromium. | Merged on 24 December 2026 as [e7e5ab7](https://github.com/tensorpass/aiconnect/commit/e7e5ab7f91656327480927ec15308ee7a578c7a3). |
| [**Dreamshift**](https://github.com/dreamshiftdev/dreamshift/pull/7821) | Dev servers (TypeScript): when two chats in one project started an `autoPort` server shortly after each other, both got the same port, so the second chat's preview showed the first chat's app. A port that another running server holds in the registry now counts as taken, with a regression test and a check on Linux with real servers that boot slowly. Two starts within the same few milliseconds can still pick the same port. | Merged on 24 December 2026 as [af9f72d](https://github.com/dreamshiftdev/dreamshift/commit/af9f72de0394a038ab47bcadc6fd3e22f3b05483). |
| [**Dreamshift**](https://github.com/dreamshiftdev/dreamshift/pull/7834) | Dreamshift's own agent loop (TypeScript): an OpenRouter model id with a routing variant, such as `:nitro` or `:floor`, ran with a 128,000 token fallback window instead of the model's real one. It now takes the window of the plain id, with a regression test and a check against OpenRouter's public model list. | Merged on 24 December 2026 as [c54950c](https://github.com/dreamshiftdev/dreamshift/commit/c54950c50f977d7ee240a419e1835befb47b173e). |
| [**Dreamshift**](https://github.com/dreamshiftdev/dreamshift/pull/7838) | Dreamshift's own agent loop (TypeScript): when a model declined a request, the chat ended empty, because OpenAI and OpenRouter send those words in `refusal` and not in `content`. They are now the turn's answer, also in the history for the next turn, with a regression test. | Merged on 24 December 2026 as [0f4c2f3](https://github.com/dreamshiftdev/dreamshift/commit/0f4c2f3ad846945d0f75b138274fc7c307ed4e2b). |
| [**Arize Phoenix**](https://github.com/Arize-ai/phoenix/pull/18744) | TypeScript evals: code evaluators silently ignored a bound input mapping. The fix applies it, with regression tests, and re-keys a shared metrics cache the change would otherwise have bypassed. | Open, under review |
| [**OpenInference**](https://github.com/Arize-ai/openinference/pull/4707) | Bedrock agent runtime (TypeScript): a stream left early never ended its trace span. It now ends in a `finally` block, with eight new tests. | Open, under review |
| [**OpenInference**](https://github.com/Arize-ai/openinference/pull/4703) | Strands Agents (Python): tool spans stored the call id outside the spec's `tool.id` attribute. | Open, under review |
| [**OpenInference**](https://github.com/Arize-ai/openinference/pull/4709) | Vercel AI SDK (TypeScript): in the legacy `ai.prompt.messages` path, every message part wrote empty tool-call keys and a provider-executed tool result was recorded as a tool call. Tool calls and results now map as they do for `gen_ai.input.messages`. | Open, under review |
| [**OpenInference**](https://github.com/Arize-ai/openinference/pull/4711) | Bedrock agent runtime (TypeScript): action group invocation details overwrote the function's `tool.parameters`, and the invocation metadata was never exported. Parameters and metadata now land where the Python instrumentor puts them. | Open, under review |
| [**OpenInference**](https://github.com/Arize-ai/openinference/pull/4714) | Agent Framework (Python): the span processor rewrote spans from other tracers, so OpenInference LLM and TOOL spans, and the application's own spans, became CHAIN. It now converts only Agent Framework's own spans. | Open, under review |
| [**OpenInference**](https://github.com/Arize-ai/openinference/pull/4825) | pydantic-ai (Python): when a model's answer was split over several text parts (Anthropic returns one per cited span), the LLM span kept only the last part, often just ".". It now joins them the way pydantic-ai does. | Open, under review |
| [**OpenInference**](https://github.com/Arize-ai/openinference/pull/4827) | Google ADK instrumentation (Python): an app that stopped reading `Runner.run_async` at the final response kept the finished run's span current, so the next run nested under it and took the previous user's session id. The span's context is now attached only while ADK's own code runs. | Open, under review |
| [**Google ADK**](https://github.com/google/adk-python/pull/8698) | Spanner similarity search (Python): with `distance_type="DOT_PRODUCT"`, the tool sorted the dot product ascending, like a distance, so `top_k` returned the least similar rows. Dot product is a similarity, so it now sorts descending, in exact, approximate and PostgreSQL queries. Rows without an embedding, which came back ahead of the nearest ones, are now skipped. Regression tests, plus a check on the Spanner emulator. | Open, under review |
| [**Google ADK**](https://github.com/google/adk-python/pull/8700) | Remote sandbox paths (Python): on Windows, a `Path` given to the E2B, Daytona, OpenSandbox or Agent Engine environment reached the sandbox with backslashes, so `notes/hello.txt` became one file named `notes\hello.txt`, and a `..` in such a path slipped past the escape check. Path objects are now read with forward slashes, with regression tests that also run on Linux. | Open, under review |
| [**Google ADK**](https://github.com/google/adk-python/pull/8778) | LiteLLM models (Python): a response that used the older OpenAI `function_call` field instead of `tool_calls` lost its function call, so the agent got an empty reply and never ran the tool. Legacy calls now become normal tool calls, streamed or not, with regression tests. | Open, under review |
| [**Google ADK**](https://github.com/google/adk-python/pull/8868) | Agent2Agent client (Python): when a `RemoteA2aAgent` ran in parallel with another agent, its next request also sent that agent's reply to the remote server. Events from other parallel branches are now left out, as they already are for `LlmAgent`, with regression tests and a check against an in-process A2A server. | Open, under review |
| [**ByteDance DeerFlow**](https://github.com/bytedance/deer-flow/pull/9479) | Config loading (Python): a UTF-8 byte-order mark at the start of the default `.env`, as some Windows editors write it, stayed on the first key, so that setting was silently missing when the backend started outside `serve.sh`. The default `.env` is now read with `utf-8-sig`, like the custom env file and the secret files, with regression tests. | Open, under review |
| [**ByteDance DeerFlow**](https://github.com/bytedance/deer-flow/pull/9521) | Uploaded-files tool (Python): the `list_uploaded_files` extension filter compared each token with `Path.suffix`, so a multi-part extension such as `tar.gz` never matched and the agent was told the archive was not there. A multi-part token now matches the end of the file name, with regression tests. | Open, under review |
| [**AWS MCP Servers**](https://github.com/awslabs/mcp/pull/5355) | AWS HealthOmics MCP server (Python): six run batch tools sent `id` and `maxResults` where the `omics` API takes `batchId` and `maxItems`, so botocore rejected every call and none of the tools could be used. They now send the API's parameter names and return its response fields, with tests that validate the requests and sample responses against the botocore model. | Open, under review |
| [**A2A Python SDK**](https://github.com/a2aproject/a2a-python/pull/1724) | FastAPI routes (Python): the OpenAPI document keyed request-body properties by proto field names such as `message_id` instead of the camelCase JSON names the A2A spec requires (`messageId`), so Swagger UI examples and generated clients sent names that other A2A servers reject. It now uses each field's protobuf `json_name`, for REST bodies and JSON-RPC params alike, with tests. | Open, under review |
| [**Strands Agents**](https://github.com/strands-agents/harness-sdk/pull/7489) | Sandbox (TypeScript): after a command timed out, a child process that ignored SIGTERM and wrote to a file kept running, because SIGKILL was skipped once the shell had closed. SIGKILL is now sent in that case too, with a regression test and a check on Linux with a real server started by the `shell` tool. | Open, under review |
| [**Docling**](https://github.com/docling-project/docling/pull/6231) | Structured extraction (Python): the API engine sent `max_tokens` even when `max_completion_tokens` was set, and OpenAI's reasoning models reject that with HTTP 400, so no data was extracted. `max_completion_tokens` now replaces it, with a regression test and a check against a local server. | Open, under review |
| [**Dreamshift**](https://github.com/dreamshiftdev/dreamshift/pull/7842) | Dreamshift's own agent loop (TypeScript): OpenRouter also answers 403 when a guardrail or a provider's filter blocks a request, and the chat then told people to check a key that was fine. It now says that the request was blocked, with regression tests. | Open, under review |
| [**TensorPass AI Connect**](https://github.com/tensorpass/aiconnect/pull/1364) | Popup sign-in (TypeScript): two tabs of a site that signed in at the same time shared one mark in `localStorage`, so the popup of one stayed open and its tab never connected. Each sign-in now keeps its own mark, with regression tests and a check in Chromium, Firefox and WebKit. | Open, under review |

I also review pull requests on OpenInference, Google ADK, Strands Agents and TensorPass AI Connect, running each one locally before approving or commenting. The current list of my pull requests, with their status, is on [OpenInference](https://github.com/Arize-ai/openinference/pulls?q=is%3Apr+author%3Asyed-waleed-ahmed), [Phoenix](https://github.com/Arize-ai/phoenix/pulls?q=is%3Apr+author%3Asyed-waleed-ahmed), [Google ADK](https://github.com/google/adk-python/pulls?q=is%3Apr+author%3Asyed-waleed-ahmed), [DeerFlow](https://github.com/bytedance/deer-flow/pulls?q=is%3Apr+author%3Asyed-waleed-ahmed), [AWS MCP Servers](https://github.com/awslabs/mcp/pulls?q=is%3Apr+author%3Asyed-waleed-ahmed), [A2A Python SDK](https://github.com/a2aproject/a2a-python/pulls?q=is%3Apr+author%3Asyed-waleed-ahmed), [Strands Agents](https://github.com/strands-agents/harness-sdk/pulls?q=is%3Apr+author%3Asyed-waleed-ahmed), [TensorPass AI Connect](https://github.com/tensorpass/aiconnect/pulls?q=is%3Apr+author%3Asyed-waleed-ahmed), [Dreamshift](https://github.com/dreamshiftdev/dreamshift/pulls?q=is%3Apr+author%3Asyed-waleed-ahmed) and [Docling](https://github.com/docling-project/docling/pulls?q=is%3Apr+author%3Asyed-waleed-ahmed).

## Experience

### AI Software Engineer (Master's Thesis Internship) · MemorAIz S.r.l.

*Bologna, Italy · February–September 2026*

Built **RemindrAI**, an embeddable, multi-tenant reminder and multi-channel communication capability that AI assistants can integrate instead of rebuilding.

- Conversational reminder scheduling and delivery across Email, WhatsApp, Telegram and Discord, packaged as a reusable Mastra capability.
- Retry-safe delivery with atomic database claims, a per-channel record of what was already sent, database-owned retries and backoff, dead-letter handling, and WhatsApp delivery-status reconciliation.
- Identity and ownership kept outside model-controlled tool arguments, reducing the risk of cross-user reminder redirection through prompt injection.
- A 92-case LLM evaluation set that caught real prompt regressions, and **670 backend tests**, including 25 failure-injection tests against real SQL.
- Tenant isolation, per-organization API keys, quotas, audited data export and erasure, and a Next.js operator console; packaged as a Mastra capability and integrated into the H-FARM Student Assistant as its **first pilot tenant**.

I also built the **MemorAIz Onboarding Assistant**, a Mastra agent that interviews new clients and fills in a company profile while they chat.

The RemindrAI and onboarding repositories are proprietary to MemorAIz. I'm happy to discuss the architecture and engineering decisions within appropriate confidentiality boundaries.

### Machine Learning Intern (part-time) · Fruugle SIA

*Latvia · Remote, part-time, about 240 hours · January–April 2026*

- An XGBoost model that decides whether two listings are the same grocery product, across seven supermarket chains in Italy: **97.5% accuracy** and **0.995 ROC-AUC** on a balanced held-out set of product pairs, from engineered text, brand, quantity and price features.
- Processed **81K product records**, validated with 5-fold cross-validation (97.6% against 95.8% for a logistic-regression baseline) and feature ablations.
- A batch inference pipeline, a TF-IDF shortlist with brand and similarity guardrails, that scored **24K unlabelled products** and proposed candidate matches for 9.2K of them for review.

### Technology Trainee, Software and Data · Jubilee Life Insurance Co. Ltd.

*Karachi, Pakistan · January–October 2024*

- ETL pipelines processing **100K+ records**, SQL query and stored-procedure optimization (reported response-time reductions of about **40%**), and **15+ SSRS reports and Power BI dashboards**.
- Internal full-stack applications with React, ASP.NET Core, PHP and MySQL.

## Education

**MSc Automation Engineering** — Alma Mater Studiorum – Università di Bologna, Italy · *October 2024 – October 2026*  
Thesis: *RemindrAI: An Embeddable, Multi-Tenant Reminder and Multi-Channel Communication Capability for Conversational Applications*

**Erasmus+ Exchange** — University of Twente, Netherlands · *September 2025 – January 2026*  
Coursework: Machine Learning I & II, Deep Learning.

**BE Electrical Engineering** — NED University of Engineering and Technology, Karachi, Pakistan · *October 2019 – August 2023*

**Certificates:** AWS Training and Certification, course completions · *December 2026*

- Building Generative AI Applications Using Amazon Bedrock
- AWS AI Practitioner learning plan, 8 courses: Fundamentals of Machine Learning and Artificial Intelligence; Exploring Artificial Intelligence Use Cases and Applications; Developing Machine Learning Solutions; Developing Generative Artificial Intelligence Solutions; Optimizing Foundation Models; Essentials of Prompt Engineering; Responsible Artificial Intelligence Practices; Security, Compliance, and Governance for AI Solutions
- AWS ML Engineer Associate Curriculum Overview
- AWS Cloud Practitioner Essentials

## Technical Skills

**LLM & Agent Engineering**  
`RAG` `Multi-Agent Systems` `Tool Calling` `LangChain` `LangGraph` `CrewAI` `Mastra` `Vercel AI SDK` `OpenAI SDK` `LiteLLM` `Groq` `Hugging Face` `PEFT / LoRA` `llama.cpp / GGUF` `LLM Evaluation`

**Machine Learning & Computer Vision**  
`PyTorch` `scikit-learn` `XGBoost` `OpenCV` `pandas` `NumPy` `SciPy` `Feature Engineering` `Model Evaluation`

**Languages**  
`Python` `TypeScript` `JavaScript` `SQL`

**Data & Storage**  
`PostgreSQL` `pgvector` `Turso / libSQL` `Redis (Upstash)` `MySQL` `SQL Server` `ETL`

**Serving, Backend & MLOps**  
`FastAPI` `Next.js` `React` `Node.js` `Streamlit` `REST APIs` `Server-Sent Events` `Docker` `Vercel` `Google Cloud Run` `Cloudflare Workers` `GitHub Actions` `CI/CD`

**Testing & Quality**  
`pytest` `Vitest` `Playwright` `ruff` `mypy` `Git`

---

<p align="center">
  <sub>Building reliable AI systems, one test and one failure mode at a time. Open to early-career AI, backend and ML engineering roles.</sub>
</p>
