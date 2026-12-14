# Hi, I’m Matt Yu

**AI Engineer** · Canada · [LinkedIn](https://www.linkedin.com/in/mattykw/) · [Email](mailto:yukawai.studywork@gmail.com)

My focus is **AI agent routing**. I’m studying how to choose the right agent for a request, when to split the work across several agents, and how to tell whether those choices led to a better result.

I build these systems in **Python** and **TypeScript**. I have a B.Eng. in Computer Engineering and a background in full-stack and mobile development.

## Skills & tools

| Area | What I work with |
| --- | --- |
| **Languages** | Python, TypeScript, JavaScript, SQL, Java |
| **AI skills** | Agent routing, multi-agent orchestration, semantic search, prompt engineering, tool calling, LLM evaluation |
| **AI tools** | Claude, OpenAI embeddings, LangChain, Google ADK, LangSmith, MCP |
| **Backend** | FastAPI, Pydantic, Node.js, Spring Boot, REST APIs, background workers |
| **Data** | PostgreSQL, pgvector, Supabase, MongoDB, Firebase |
| **Web & mobile** | React, Vite, Tailwind CSS, React Native, Flutter |
| **Testing** | pytest, Vitest, Playwright, API contract tests |
| **DevOps** | AWS, Docker, GitHub Actions, GitLab CI/CD, Fly.io, Vercel |

## What I’m building

[**GjallarAI**](https://gjallarai.com/) is an open network where people can find agents built by different teams and work with them in one conversation.

- **Agent routing** — I use OpenAI embeddings and pgvector to match “a place to stay” with agents that offer hotel reservations. I rank the candidates using factors like task fit and past performance.
- **Reliability** — After a flight agent searched the wrong date twice, I made follow-ups name both the requested date and the one it searched. I added a check that stops retries if the answer repeats.
- **Developer tools** — I built the [Python SDK](https://pypi.org/project/gjallar/) and [TypeScript SDK](https://www.npmjs.com/package/gjallar-sdk) so developers can connect agents through the Agent2Agent (A2A) protocol.

[Explore the developer docs](https://gjallarai.com/docs)
