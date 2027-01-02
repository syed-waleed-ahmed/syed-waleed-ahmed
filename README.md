<h1 align="center">Syed Waleed Ahmed</h1>

<p align="center">
  <strong>AI Software Engineer</strong><br>
  LLM applications, AI agents, RAG and model evaluation in Python and TypeScript
</p>

<p align="center">
  <a href="https://www.syedwaleedahmed.me/">Portfolio</a> ·
  Resume in <a href="https://drive.google.com/file/d/1vpBkN9QZ8j5KovhrcS45EFwFmFAXeA1w/view?usp=sharing">English</a> and <a href="https://drive.google.com/file/d/1DS_xHFVAXvodxKPrnErfGY63_6f6TJe6/view?usp=sharing">Italian</a> ·
  <a href="https://www.linkedin.com/in/syed-waleed-ahmed/">LinkedIn</a> ·
  <a href="mailto:syedwaleedahmed9@gmail.com">Email</a> ·
  <a href="https://huggingface.co/syed-waleed-ahmed">Hugging Face</a> ·
  <a href="https://www.kaggle.com/syedwaleedahmedd">Kaggle</a> ·
  <a href="https://dev.to/syed-waleed-ahmed">DEV</a> ·
  <a href="https://medium.com/@syedwaleedahmed">Medium</a>
</p>

I build LLM applications and the backend systems that keep them reliable. At MemorAIz, an AI startup in Bologna, I designed, built and deployed a multi-tenant service that lets AI assistants schedule reminders and deliver them by Email, WhatsApp, Telegram and Discord. The six AI projects below each have automated tests, and a live demo or an app preview.

| | |
| --- | --- |
| **Open to** | Early-career AI, backend and ML engineering roles across Europe |
| **Location** | Bologna, Italy · open to relocation within the EU |
| **Work authorisation** | No visa sponsorship required in Italy |
| **Education** | MSc Automation Engineering, University of Bologna, 2026 |
| **Languages** | English (fluent) · Urdu (native) · Italian (A2, verso B1) |

## Highlights

- **Industry experience:** built RemindrAI, a multi-tenant LLM-agent backend with 670 backend tests, and integrated it with its first pilot tenant, the H-FARM Student Assistant.
- **Machine learning:** built a product-matching model with 97.5% accuracy and 0.995 ROC-AUC on balanced held-out pairs, from 81K product records.
- **Published software:** [LLM-as-Judge](https://pypi.org/project/llm-as-judge-platform/), an LLM evaluation library on PyPI with 1,850+ tests and 98% line coverage.
- **Open source:** eight fixes merged in Google ADK, TensorPass AI Connect, Dreamshift and ModelScope EvalScope, more than 20 pull requests open in other projects, and 60 by others reviewed (January 2027).

## Experience

### AI Software Engineer (Master's Thesis Internship) · MemorAIz S.r.l.

*Bologna, Italy · February to September 2026*

- Designed, built and deployed **RemindrAI**, a reminder and messaging backend that conversational apps embed instead of building their own (TypeScript, Next.js, Mastra, Vercel AI SDK, Turso/libSQL).
- Made delivery safe to retry with atomic database claims, deduplication, backoff and a dead-letter queue, covered by 670 backend tests, including 25 failure-injection tests.
- Kept user and tenant identity out of model-controlled tool arguments, which reduces the risk that a prompt injection redirects someone else's reminders.
- Built a 92-case LLM evaluation set that caught real prompt regressions.
- Built the **MemorAIz Onboarding Assistant**, an agent that interviews new clients and fills in their company profile while they chat.

Both codebases are proprietary. The [RemindrAI case study](https://www.syedwaleedahmed.me/work/remindrai/) explains the architecture and the main decisions.

### Machine Learning Intern (part-time) · Fruugle SIA

*Latvia, remote · January to April 2026 · about 240 hours*

- Built an XGBoost model that decides whether two listings are the same grocery product across seven supermarket chains in Italy: **97.5% accuracy** and **0.995 ROC-AUC** on balanced held-out product pairs.
- Compared it with a logistic-regression baseline in 5-fold cross-validation: 97.6% against 95.8% accuracy.
- Built the batch pipeline that scored 24K unlabelled products and proposed matches for 9.2K of them for review.

### Technology Trainee, Software and Data · Jubilee Life Insurance

*Karachi, Pakistan · January to October 2024*

- Built ETL pipelines over 100K+ records, and 15+ SSRS reports and Power BI dashboards.
- Tuned SQL queries and stored procedures, with reported response-time reductions of about 40%.
- Built internal web applications with React, ASP.NET Core, PHP and MySQL.

## AI projects

**[LLM-as-Judge](https://github.com/syed-waleed-ahmed/LLM-as-Judge)** · [Demo](https://llm-as-judge.streamlit.app/) · [Case study](https://www.syedwaleedahmed.me/work/llm-as-judge/) · [PyPI](https://pypi.org/project/llm-as-judge-platform/)<br>
Evaluates LLM answers, RAG systems and agents with an LLM as the judge, measures that judge against people, and can judge in both orders to offset position bias. On 200 public pairs, its judge matched 66% of human votes (95% CI 60% to 72%), about as often as two people agree with each other.<br>
*Python, Pydantic, FastAPI, Streamlit · 1,850+ tests, 98% line coverage*

**[Self-Correcting RAG](https://github.com/syed-waleed-ahmed/Self-Correcting-RAG)** · [Demo](https://scrag-web.onrender.com/) · [Case study](https://www.syedwaleedahmed.me/work/self-correcting-rag/)<br>
Answers questions from documents with hybrid keyword and vector search and checks every claim of the answer against its sources. If the evidence is not enough it searches again, and it can say that the documents don't have the answer. On 40 public questions over several articles, it gets 31 right with the second search and 23 without it; one plain generation gets 25. On 40 questions about one paragraph, the second search makes no difference (30 with and without it). Load-tested locally to 300 simulated users with the model stubbed.<br>
*Python, FastAPI, PostgreSQL/pgvector, ONNX Runtime, Next.js, Docker, Prometheus · 800+ tests*

**[FastAPI Niche Assistant](https://github.com/syed-waleed-ahmed/Niche-Finetuned-Model)** · [Demo](https://fastapi-assistant-edge.fastapi-assistant-edge.workers.dev) · [Case study](https://www.syedwaleedahmed.me/work/fastapi-niche-assistant/) · [Model](https://huggingface.co/syed-waleed-ahmed/fastapi-assistant-gguf)<br>
Qwen2.5-Coder-1.5B fine-tuned with LoRA on FastAPI questions, then compressed to a 1 GB file and served on CPU; an evaluation gate decides each release. Before compression it scored 0.672 against 0.576 for its base model on 108 held-out questions (95% CI of the gain: 0.051 to 0.141). The score is automatic; no human has graded the answers. An MCP server gives coding agents its documentation search and a check for FastAPI names that do not exist.<br>
*Python, PyTorch, PEFT/LoRA, llama.cpp, FastAPI, MCP, Google Cloud Run, Cloudflare Workers, Redis, PostgreSQL, Prometheus, Grafana, Sentry*

**[AI Workflow Assistant](https://github.com/syed-waleed-ahmed/AI-Workflow-Assistant)** · [Demo](https://ai-workflow-assistant-app.vercel.app) · [Case study](https://www.syedwaleedahmed.me/work/ai-workflow-assistant/)<br>
Analyses spreadsheets: an agent plans the work and calls fixed pandas tools, and the figures in its findings are checked against the computed values. Model output is never run as code.<br>
*Python, LangGraph, FastAPI, pandas, SQLAlchemy, PostgreSQL, Next.js · 2,700+ tests*

**[Campaign Forge](https://github.com/syed-waleed-ahmed/Campaign-Forge)** · [App preview](https://syed-waleed-ahmed.github.io/Campaign-Forge/)<br>
Turns a product brief into a marketing campaign that a person checks and approves in a web app. 30 agents run on its own workflow engine, which can pause and resume. Code compares prices and dates with a fact sheet, and citations are checked against the evidence that was retrieved.<br>
*Python, Pydantic, FastAPI, React, TypeScript, SQLite · 4,200+ tests, 99% coverage*

**[Multi-Agent Research Team](https://github.com/syed-waleed-ahmed/Multi-Agent-Research-Team)** · [Demo](https://multi-agent-research-team-aasz.onrender.com) · [Case study](https://www.syedwaleedahmed.me/work/multi-agent-research-team/)<br>
Agents search the web and write a cited report, with every step shown live. Links are checked against the pages the search returned, and a run survives a restart or the failure of a model provider. An evaluation on 12 topics found no gain over a single agent.<br>
*Python, CrewAI, LiteLLM, FastAPI, React, PostgreSQL · 800+ tests*

## Machine learning, computer vision and robotics

Group projects:

- **[TIAGo Autonomous Pick-and-Place](https://github.com/syed-waleed-ahmed/tiago-autonomous-pick-and-place):** a simulated mobile robot maps an unknown space, finds its workstations by visual markers and moves objects between them without remote control. *ROS 2, Nav2, SLAM, Gazebo, Python*
- **[Adversarial Attacks and Defenses](https://github.com/syed-waleed-ahmed/celeba-adversarial-attacks-defenses):** shows how small image changes cut a smile classifier's accuracy from 93% to 0.05%, and that training on simple attacks did not protect it from stronger ones. *PyTorch, torchvision*
- **[Visual Inspection of Connecting Rods](https://github.com/syed-waleed-ahmed/Visual-Inspection-of-Motorcycle-Connecting-Rods):** classifies motorcycle parts in images and measures their position, angle, size and holes. *OpenCV, NumPy, SciPy*

## Open-source contributions

Eight of my fixes are merged, each with a regression test:

| Project | What the fix does | Merged |
| --- | --- | --- |
| [Google ADK](https://github.com/google/adk-python/pull/8690) | Search answers from Vertex AI Search reach the model as text, not as a printed object | [3cd1696](https://github.com/google/adk-python/commit/3cd1696fea4e88784780f22ae6ce5bac94703ee2) |
| [Google ADK](https://github.com/google/adk-python/pull/8700) | Windows paths reach remote sandboxes correctly and can't slip past the escape check | [ff01fdb](https://github.com/google/adk-python/commit/ff01fdb2cb895c4dcf43f6e133f67e1319c7cd37) |
| [TensorPass AI Connect](https://github.com/tensorpass/aiconnect/pull/916) | Requests that set Anthropic's `speed` option are no longer refused with an error | [9d59192](https://github.com/tensorpass/aiconnect/commit/9d591926dd04dc1ffa152272264cd18ecf8db58e) |
| [TensorPass AI Connect](https://github.com/tensorpass/aiconnect/pull/917) | Pages with several chat components no longer show the "Ask AI" button twice | [e7e5ab7](https://github.com/tensorpass/aiconnect/commit/e7e5ab7f91656327480927ec15308ee7a578c7a3) |
| [Dreamshift](https://github.com/dreamshiftdev/dreamshift/pull/7821) | Two chats that start a dev server shortly after each other no longer get the same port | [af9f72d](https://github.com/dreamshiftdev/dreamshift/commit/af9f72de0394a038ab47bcadc6fd3e22f3b05483) |
| [Dreamshift](https://github.com/dreamshiftdev/dreamshift/pull/7834) | OpenRouter models with a routing suffix run with their real context window | [c54950c](https://github.com/dreamshiftdev/dreamshift/commit/c54950c50f977d7ee240a419e1835befb47b173e) |
| [Dreamshift](https://github.com/dreamshiftdev/dreamshift/pull/7838) | When a model declines a request, the chat shows its answer instead of ending empty | [0f4c2f3](https://github.com/dreamshiftdev/dreamshift/commit/0f4c2f3ad846945d0f75b138274fc7c307ed4e2b) |
| [ModelScope EvalScope](https://github.com/modelscope/evalscope/pull/2703) | Three vision benchmarks use the configured prompt instead of always sending the default one | [92f133e](https://github.com/modelscope/evalscope/commit/92f133e657d739ffe43532a22e09a947f3301510) |

Google imports pull requests into its own repository, so GitHub shows the two ADK ones as closed.

I also review pull requests in OpenInference, Google ADK, Strands Agents, TensorPass AI Connect, AWS MCP Servers, IBM ContextForge and Uber CausalML, and run the change locally before I approve or comment. Where I could not, the review says so.

<details>
<summary><strong>Open pull requests in other projects (January 2027)</strong></summary>

<br>

**OpenInference** (Python and TypeScript)

- [#4703](https://github.com/Arize-ai/openinference/pull/4703) Strands Agents: tool spans store the call id where the specification expects it
- [#4707](https://github.com/Arize-ai/openinference/pull/4707) Bedrock agent runtime: a stream that is left early still ends its trace span
- [#4709](https://github.com/Arize-ai/openinference/pull/4709) Vercel AI SDK: tool results in the older prompt format are no longer recorded as tool calls
- [#4711](https://github.com/Arize-ai/openinference/pull/4711) Bedrock agent runtime: action group details no longer overwrite a tool's parameters
- [#4714](https://github.com/Arize-ai/openinference/pull/4714) Agent Framework: spans from other tracers are left unchanged
- [#4825](https://github.com/Arize-ai/openinference/pull/4825) pydantic-ai: answers split over several text parts are recorded in full
- [#4827](https://github.com/Arize-ai/openinference/pull/4827) Google ADK: a run no longer takes the session id of the run before it

**Google ADK** (Python)

- [#8698](https://github.com/google/adk-python/pull/8698) Spanner search by dot product returns the most similar rows, not the least similar
- [#8778](https://github.com/google/adk-python/pull/8778) LiteLLM replies in the older `function_call` format run their tool instead of being lost
- [#8868](https://github.com/google/adk-python/pull/8868) A remote agent no longer receives the replies of agents that run in parallel

**ByteDance DeerFlow** (Python)

- [#9479](https://github.com/bytedance/deer-flow/pull/9479) An `.env` file saved with a byte-order mark no longer loses its first setting
- [#9521](https://github.com/bytedance/deer-flow/pull/9521) The filter for uploaded files finds multi-part extensions such as `tar.gz`

**Other projects**

- [Arize Phoenix #18744](https://github.com/Arize-ai/phoenix/pull/18744) Code evaluators apply their input mapping instead of ignoring it
- [Microsoft Semantic Kernel #15127](https://github.com/microsoft/semantic-kernel/pull/15127) The Chroma connector's `upsert` updates a record that already exists
- [AWS MCP Servers #5355](https://github.com/awslabs/mcp/pull/5355) Six HealthOmics batch tools send the parameter names the API expects, so their calls are no longer rejected
- [A2A Python SDK #1724](https://github.com/a2aproject/a2a-python/pull/1724) The OpenAPI document uses the field names the A2A specification requires
- [Strands Agents #7489](https://github.com/strands-agents/harness-sdk/pull/7489) A child process that ignores the stop signal is ended after a timeout
- [Docling #6231](https://github.com/docling-project/docling/pull/6231) Structured extraction works with OpenAI's reasoning models
- [Mozilla any-llm #1871](https://github.com/mozilla-ai/any-llm/pull/1871) Gemini receives the nested and optional parameters of a tool instead of an empty object or a string
- [Spotify Luigi #3537](https://github.com/spotify/luigi/pull/3537) Task processes read the command line options again on Linux with Python 3.14
- [Redis RedisVL #953](https://github.com/redis/redis-vl-python/pull/953) An index migration removes the options that the target schema leaves out
- [NVIDIA garak #2846](https://github.com/NVIDIA/garak/pull/2846) Command line options with broken JSON stop the scan instead of being dropped

</details>

The [full list with its current status](https://github.com/search?q=author%3Asyed-waleed-ahmed+is%3Apr+-user%3Asyed-waleed-ahmed&type=pullrequests) is on GitHub.

## Skills

| | |
| --- | --- |
| **Languages** | Python, TypeScript, JavaScript, SQL |
| **LLMs and agents** | RAG, tool calling, MCP, multi-agent systems, LLM evaluation, prompt-injection defences, LangGraph, LangChain, CrewAI, Mastra, Vercel AI SDK, LiteLLM, Ragas, Ollama, OpenAI, Groq and Gemini APIs |
| **Machine learning** | PyTorch, Hugging Face, PEFT/LoRA, llama.cpp, ONNX Runtime, sentence-transformers, FastEmbed, FAISS, scikit-learn, XGBoost, OpenCV, pandas, NumPy |
| **Backend and web** | FastAPI, Pydantic, REST APIs, Server-Sent Events, Node.js, Express, Next.js, React, Vite, Tailwind CSS, TanStack Query, React Flow, React Router, Radix UI, Recharts, Plotly, Zod, Streamlit, Gradio, Resend and HubSpot APIs |
| **Data** | PostgreSQL, pgvector, SQLAlchemy, Alembic, Supabase, Neon, Turso/libSQL, SQLite, Redis, Upstash QStash, MySQL, SQL Server, object storage (S3 API), ETL |
| **Cloud and delivery** | Google Cloud (Cloud Run, Artifact Registry, Secret Manager, IAM), Cloudflare (Workers, Durable Objects, Turnstile, Workers AI), Vercel, Render, Docker, Docker Compose, GitHub Actions, MkDocs, Git, Linux |
| **Quality and monitoring** | pytest, Hypothesis, Vitest, Playwright, mypy, Ruff, load testing (Locust, k6), Trivy, CodeQL, pip-audit, OpenTelemetry, Prometheus, Grafana, Sentry |
| **Robotics** | ROS 2, Nav2, Gazebo |

## Education

- **MSc Automation Engineering**, University of Bologna, Italy · October 2024 to October 2026<br>
  Thesis: *RemindrAI: An Embeddable, Multi-Tenant Reminder and Multi-Channel Communication Capability for Conversational Applications*
- **Erasmus+ Exchange**, University of Twente, Netherlands · September 2025 to January 2026<br>
  Machine Learning I and II, Deep Learning
- **BE Electrical Engineering**, NED University of Engineering and Technology, Karachi, Pakistan · October 2019 to August 2023

**AWS Training and Certification, completed courses (December 2026):** Building Generative AI Applications Using Amazon Bedrock · AWS AI Practitioner learning plan (8 courses) · AWS ML Engineer Associate Curriculum Overview · AWS Cloud Practitioner Essentials

---

<p align="center">
  Hiring for an AI, backend or ML role? <a href="mailto:syedwaleedahmed9@gmail.com">Send me an email</a> or message me on <a href="https://www.linkedin.com/in/syed-waleed-ahmed/">LinkedIn</a>.
</p>
