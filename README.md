# Hi, I’m Matt Yu

**AI Engineer** · Toronto, Canada · [LinkedIn](https://www.linkedin.com/in/mattykw/) · [Email](mailto:yukawai.studywork@gmail.com)

I founded [GjallarAI](https://gjallarai.com/), an open network that routes requests to independently run AI agents. People can work with several agents in one conversation. As the sole engineer, I built the FastAPI backend, React app, and Python and TypeScript SDKs.

## AI agent routing at GjallarAI

“Find me a hotel in Tokyo” and “Plan my trip to Tokyo” sound similar. One calls for a hotel search. The other might involve a flight agent, a hotel agent, and a few follow-up questions.

- **Finding agents.** I use OpenAI embeddings and pgvector to match requests to the capabilities each agent advertises. I rank candidates by how well they fit the task and how they’ve performed on past requests.
- **Sharing context.** I give each agent its own conversation history. The hotel agent can follow up about check-in without receiving the flight agent’s entire conversation.
- **Handling mistakes.** When a flight agent searched the wrong date twice, I changed the follow-up to include both the requested date and the date it searched. If the reply repeats, the system stops retrying.

**What the tests caught.** I labelled 25 requests by whether they needed one capability, several, or something the network couldn’t do. The router agreed on **24 of 25**. It misread a hotel search in Shinjuku as a request to plan an entire trip because one agent’s “trip planning” description was too broad.

You can see how a [restaurant agent describes its capabilities](https://github.com/mattyu122/gjallar-sdk/blob/main/examples/reference-agent/main.py) using the Python SDK.

[SDK source](https://github.com/mattyu122/gjallar-sdk) · [Python package](https://pypi.org/project/gjallar/) · [TypeScript SDK](https://github.com/mattyu122/gjallar-sdk/tree/main/typescript) · [Developer docs](https://gjallarai.com/docs)

## Other AI work

- **Locoround** — I built semantic search for a neighbourhood app so people could ask for “coffee shops with live music nearby.” I shipped the app on iOS, Android, and the web.
- **Retail** — I built an agent that uses sales data to recommend which products a marketing team should promote.
- **Flowclass** — I built an AI chat feature with streaming replies and a system for buying chat credits.

## Skills & tools

| Area | What I work with |
| --- | --- |
| **Languages** | Python, TypeScript, JavaScript, SQL, Java |
| **AI systems** | Multi-agent orchestration, semantic search, tool calling, LLM evaluation, Agent2Agent (A2A), MCP |
| **AI tools** | Claude, OpenAI embeddings, LangChain, Google ADK, LangSmith |
| **Backend & data** | FastAPI, Pydantic, Node.js, Spring Boot, PostgreSQL, pgvector, Supabase |
| **Web & mobile** | React, Next.js, React Native, Flutter |
| **Testing & deployment** | pytest, Vitest, Playwright, AWS, Docker, GitHub Actions, GitLab CI/CD, Fly.io |

I have a B.Eng. in Computer Engineering from The Chinese University of Hong Kong.
