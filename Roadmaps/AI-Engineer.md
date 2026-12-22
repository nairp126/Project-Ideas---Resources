# AI Engineer Roadmap 🤖

*Last Updated: 2026-12-23*

![Level](https://img.shields.io/badge/Level-Intermediate-yellow?style=for-the-badge)
![Duration](https://img.shields.io/badge/Duration-6_Months-blue?style=for-the-badge)

An AI engineer builds products on top of existing models: prompting, retrieval, tool use, evaluation and deployment. If you want to train and tune models yourself, follow the [Machine Learning Engineer](./Machine-Learning-Engineer.md) roadmap instead.

**Before you start:** be comfortable with Python or TypeScript, Git, and calling a REST API.

---

## Month 1: LLM Fundamentals

**Focus:** How language models behave and how to call them.

**Technologies:** Python 3.12+ or Node.js 24+, one model provider's API, or a local model with Ollama.

**Key Concepts:** Tokens, context windows, temperature, system prompts, streaming, rate limits, cost per request.

**Build This:** A command-line chat assistant that streams replies and prints the token count and cost of each one.

**Resources:**
- [Hugging Face LLM Course](https://huggingface.co/learn/llm-course)
- [Ollama](https://ollama.com/)

**Success Criteria:** You can explain why a long conversation costs more, and your app handles a failed or rate-limited request.

---

## Month 2: Prompting and Structured Output

**Focus:** Getting output your code can rely on.

**Technologies:** JSON Schema, Pydantic or Zod.

**Key Concepts:** Clear instructions, examples, structured output, validation, retries.

**Build This:** A tool that turns messy text such as receipts or job adverts into validated JSON.

**Resources:**
- [Prompting Guide](https://www.promptingguide.ai/)
- [Pydantic documentation](https://docs.pydantic.dev/)

**Success Criteria:** Invalid output is caught and retried, and you keep a set of test inputs you rerun after every prompt change.

---

## Month 3: Retrieval-Augmented Generation (RAG)

**Focus:** Answering questions from your own documents.

**Technologies:** An embedding model, PostgreSQL with pgvector or another vector store.

**Key Concepts:** Chunking, embeddings, similarity search, keyword and hybrid search, citations.

**Build This:** A question-and-answer app over your course notes that shows which passage each answer came from.

**Resources:**
- [pgvector](https://github.com/pgvector/pgvector)
- [Hugging Face Cookbook](https://huggingface.co/learn/cookbook)

**Success Criteria:** You measure how often the right passage is retrieved, and the app says so when the documents do not contain the answer.

---

## Month 4: Tools and Agents

**Focus:** Letting a model take actions safely.

**Technologies:** Function calling, the Model Context Protocol (MCP).

**Key Concepts:** Tool definitions, the agent loop, step limits, permissions, human approval, prompt injection.

**Build This:** An assistant that can search your files and draft changes, but asks before writing anything.

**Resources:**
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Hugging Face Agents Course](https://huggingface.co/learn/agents-course)

**Success Criteria:** The agent stops after a set number of steps, and untrusted text cannot make it take an action you did not approve.

---

## Month 5: Evaluation and Safety

**Focus:** Knowing whether a change made things better or worse.

**Technologies:** A test dataset, pytest or Vitest, request logging.

**Key Concepts:** Evaluation sets, automated and human grading, regressions, hallucination, privacy of logged data.

**Build This:** An evaluation script for your RAG app that scores accuracy, cost and speed.

**Resources:**
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
- [pytest documentation](https://docs.pytest.org/)

**Success Criteria:** You can compare two prompts or two models with numbers, not impressions.

---

## Month 6: Production

**Focus:** Running an AI feature that other people use.

**Technologies:** FastAPI or Express, Docker, Redis, a hosting platform.

**Key Concepts:** Caching, timeouts, fallbacks, spending limits, API key handling, monitoring.

**Build This:** Deploy one of your earlier projects with a per-user spending limit and a usage dashboard.

**Resources:**
- [FastAPI documentation](https://fastapi.tiangolo.com/)
- [Docker: Get started](https://docs.docker.com/get-started/)

**Success Criteria:** Real users can use it, you know what each one costs, and no API key is exposed to the browser.

---

## 💰 Salary & Job Market

"AI Engineer" covers quite different jobs, and pay varies widely with country, company and experience. Check current figures for your location:

- [Levels.fyi](https://www.levels.fyi/) for company-level pay
- [U.S. Bureau of Labor Statistics: Software Developers](https://www.bls.gov/ooh/computer-and-information-technology/software-developers.htm) for the wider field

- **Who hires:** AI labs, software product companies, consultancies and startups
- **In-Demand Skills:** Python or TypeScript, API design, RAG, evaluation, deployment

Read several job adverts before choosing what to study. A deployed project you can explain is stronger evidence than a certificate.

---

## ⚠️ Common Mistakes

1. **Starting with a framework.** Call the API directly first, so you understand what a framework does for you.
2. **Judging quality by a few tries.** Build an evaluation set early.
3. **Building an agent when one prompt would do.** Every extra step adds cost and ways to fail.
4. **Trusting model output.** Validate it, and treat retrieved text as untrusted.
5. **Ignoring cost until the bill arrives.** Log tokens and set limits from the start.
