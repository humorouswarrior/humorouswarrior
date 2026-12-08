### Hi, I'm Vaibhav 👋

I'm a **Routing/IP software engineer at [Ciena](https://www.ciena.com)**, where I build model-driven management and security automation for routers in **Python and Go**, over **gNMI, gNOI, gNSI and OpenConfig**. Outside work I build **AI tools that check their answers against the source** before anyone sees them, running on my own GPU or on open models in the cloud.

**Portfolio:** [humorouswarrior.github.io](https://humorouswarrior.github.io) · **LinkedIn:** [in/humorouswarrior](https://www.linkedin.com/in/humorouswarrior/) · **Email:** khandelwalv971@gmail.com

---

#### Featured projects

| Project | What it does | Stack |
|---|---|---|
| [**llm-mcp**](https://github.com/humorouswarrior/llm-mcp) | One Model Context Protocol server for 16 local AI tools (code Q&A, document Q&A, SQL and regex builders), with per-user API keys, rate limits, TLS and audit logs. Rebuilt its code search: 19 ms → 1.4 ms per query. | Python · MCP · SQLite · Docker |
| [**Cred Support Agent**](https://github.com/humorouswarrior/Cred-Support-Agent) | Multi-agent loan-support assistant: CrewAI agents answer with citations from a ChromaDB knowledge base, guardrails mask PII and block prompt injection, and an Autogen team reviews every draft. | CrewAI · Autogen · ChromaDB · FastAPI |
| [**doc-chat**](https://github.com/humorouswarrior/doc-chat) | Q&A over PDFs (scanned too), Word and HTML where every quoted citation is verified against the document. Prompt-cache read-ahead cut the first answer from 44.6 s to 3.9 s. | Python · llama.cpp · BM25 · OCR |
| [**llamacpp-setup**](https://github.com/humorouswarrior/llamacpp-setup) | A 35B mixture-of-experts model on a 12 GB consumer GPU (Vulkan) at about 50 tokens/s, serving coding assistants and OpenAI-compatible apps; home of the tools above. | llama.cpp · Vulkan · Bash |

More in the same stack: [codebase-guide](https://github.com/humorouswarrior/codebase-guide) (explains any repository with checked file:line citations) · [query-builder](https://github.com/humorouswarrior/query-builder) (plain English to SQL or regex, each query run and cross-checked) · [commit-writer](https://github.com/humorouswarrior/commit-writer) (Conventional Commit messages from staged changes).

#### What I work with

**Languages:** Python, Go, C/C++, SQL, JavaScript<br>
**Networking:** gNMI, gNOI, gNSI, OpenConfig/YANG, TACACS+, Arista EOS, IP routing<br>
**Backend and delivery:** FastAPI, Redis/RQ, Docker, Linux, Jenkins, Azure DevOps, Grafana<br>
**AI:** LLM agents (CrewAI, Autogen), MCP, retrieval-augmented generation, llama.cpp
