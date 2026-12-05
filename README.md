# DocQA

A document Q&A agent with a voice UI. It answers from your files and, when a question needs current or outside facts,
calls a web-search tool over MCP. Answers cite their sources and stream token by token.

**Stack:** React 19 + Vite · Node.js + Express 5 (REST, SSE) · LangChain.js · GPT-5 and `text-embedding-3-small` ·
MCP TypeScript SDK · SerpAPI · TypeScript throughout.

![Demo: a question answered from the handbook, a citation opened, then a question answered from documents and web](docs/demo.gif)

<sub>Recorded in the offline demo mode: no API keys, answers quote the best-matching sentences, web results are mock.</sub>

## How a question is answered

1. The browser transcribes speech (Web Speech API or server-side) or takes typed text and calls `POST /api/chat/stream`.
2. The API embeds the question and searches the document chunks; time-sensitive questions also start a web search.
3. A rule-based router picks the route from the best retrieval score and the question's wording:

   | Situation | Route |
   |---|---|
   | Relevant chunks (score ≥ `RAG_MIN_SCORE`), nothing external needed | documents |
   | Relevant chunks, and the question needs current or outside facts | documents + web |
   | No relevant chunk, or no documents uploaded | web |
   | Web search disabled or MCP server down | documents |

4. GPT-5 streams an answer that cites the numbered context (`[D1]` documents, `[W1]` web); the UI can read it aloud.

Web search is its own MCP server (`apps/mcp-search`): one `web_search` tool backed by SerpAPI with a 10-minute cache. The
API waits at most `WEB_SEARCH_TIMEOUT_MS` for it, then answers from the documents. Claude Desktop or any other MCP host
can use the same server over stdio.

## Quick start

Node.js 22.12+. The OpenAI and SerpAPI keys are optional; without them the app uses an offline demo model and mock search.

```bash
npm install
cp .env.example .env     # add OPENAI_API_KEY and SERPAPI_API_KEY, or leave them empty
npm run dev              # MCP server :8787, API :3000, UI :5173
```

Open <http://localhost:5173>, click **Load sample documents**, and ask "How many PTO days does a new employee get?"
(documents) or "What's the weather in Chicago today?" (web). Also: `npm test` · `npm run typecheck` ·
`npm run ingest -- ~/docs` · `npm run bench` · `docker compose up --build`. Settings are documented in
[.env.example](.env.example).

## Measured results

`npm run bench` asks 27 evaluation questions twice (cold, then warm) against a running API. Run on 2026-12-05 in the
offline mode (hashing embeddings, extractive answers, mock web search):

| Metric | Result |
|---|---|
| Retrieval hit rate (expected document among the retrieved chunks) | 100% (23 of 23 questions with an expected document) |
| Route accuracy | 85% (23 of 27) |

The four misses are web-only questions: the offline embeddings need a low relevance threshold (0.12), so unrelated chunks
pass and the router picks documents + web. Latency and answer quality with GPT-5 and live search are not measured here;
offline timings say nothing about them. Run `npm run bench` with your keys to get them.

## Layout

```
apps/web/          React voice UI
apps/server/       Express API: rag/ (loading, chunking, vector store), agent/ (router, pipeline), mcp/ (client)
apps/mcp-search/   MCP server with the web_search tool
data/samples/      four sample documents (PDF, DOCX, Markdown, RST)
data/eval/         27 benchmark questions with expected route, source and facts
```

`npm test` runs 74 tests with no keys or network: loaders and chunking on the sample files, the router and pipeline
(parallel retrieval and search, failures, cancellation), the REST API against an in-process MCP server, the OpenAI
request format against a fake endpoint, and the UI's SSE parser.

## Limitations

The router is keyword-driven. Vector search is exact and in memory (fine to roughly 100k chunks). There is no
authentication or per-user isolation, and answers are grounded by the prompt, not verified.

MIT, see [LICENSE](LICENSE).
