# DocQA

A document Q&A agent with a voice UI. It answers from your files and, when a question needs current or outside
facts, calls a web-search tool over MCP. Answers cite their sources and stream token by token.

**Stack:** React 19 + Vite · Node.js + Express 5 (REST, SSE) · LangChain.js · GPT-5 and `text-embedding-3-small` ·
MCP TypeScript SDK · SerpAPI · TypeScript throughout.

![Demo: a question answered from the handbook, a citation opened, then a question answered from documents and web](docs/demo.gif)

<sub>The recording uses the offline demo mode: no API keys, answers quote the best-matching sentences and web
results are mock.</sub>

## How a question is answered

1. The browser transcribes speech (Web Speech API, or server-side transcription) or takes typed text and calls
   `POST /api/chat/stream`.
2. The API embeds the question and searches the document chunks. If the question looks time-sensitive, it starts the
   web search at the same time.
3. A rule-based router picks the route from the best retrieval score and the wording of the question:

   | Situation | Route |
   |---|---|
   | Relevant chunks (score ≥ `RAG_MIN_SCORE`), nothing external needed | documents |
   | Relevant chunks, and the question asks for current facts or compares with the outside world | documents + web |
   | No relevant chunk, or no documents uploaded | web |
   | Web search disabled or MCP server down | documents |

4. GPT-5 streams an answer that must cite the numbered context (`[D1]` documents, `[W1]` web). The UI renders the
   citations as they arrive and can read the answer aloud sentence by sentence.

Web search lives in its own MCP server (`apps/mcp-search`) with one `web_search` tool backed by SerpAPI and a
10-minute cache. The API calls it over Streamable HTTP, stops waiting after `WEB_SEARCH_TIMEOUT_MS` and answers from
the documents. Claude Desktop or any other MCP host can use the same server over stdio.

## Quick start

Node.js 22.12 or newer. The OpenAI and SerpAPI keys are optional: without them the app uses an offline demo model
and mock search results, so everything below works with no key.

```bash
npm install
cp .env.example .env     # add OPENAI_API_KEY and SERPAPI_API_KEY, or leave them empty
npm run dev              # MCP server :8787, API :3000, UI :5173
```

Open <http://localhost:5173>, click **Load sample documents** and ask "How many PTO days does a new employee get?"
(documents) or "What's the weather in Chicago today?" (web).

Other commands: `npm test` · `npm run typecheck` · `npm run ingest -- ~/docs` · `npm run bench` ·
`npm run build && npm start` · `docker compose up --build`

## Layout

```
apps/web/          React voice UI
apps/server/       Express API: rag/ (loading, chunking, vector store), agent/ (router, pipeline), mcp/ (client)
apps/mcp-search/   MCP server with the web_search tool
data/samples/      four sample documents (PDF, DOCX, Markdown, RST)
data/eval/         27 benchmark questions with expected route, source and facts
```

## Measured results

`npm run bench` asks the 27 evaluation questions twice (cold, then warm caches) against a running API. Results from
2026-12-05 in the offline mode (hashing embeddings, extractive answer model, mock web search):

| Metric | Result |
|---|---|
| Retrieval hit rate (expected document among the retrieved chunks) | 100% (23 of 23 questions that have an expected document) |
| Route accuracy | 85% (23 of 27) |

The four misses are the web-only questions: the offline embeddings use a low relevance threshold (0.12), so
unrelated chunks pass and the router chooses documents + web. Latency and answer quality with GPT-5 and live search
are not measured yet; run `npm run bench` with your keys. Offline latency and keyword recall say nothing about
GPT-5, because no model is called.

## REST API

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/health` | Model, MCP connection, index size |
| `GET` / `POST` / `DELETE` | `/api/documents` | List, upload (multipart `files`, up to 10 files of 20 MB), remove by id |
| `POST` | `/api/documents/samples` | Index the bundled samples |
| `POST` | `/api/chat` | Answer as JSON: `{ "question": "...", "mode": "auto", "history": [] }` |
| `POST` | `/api/chat/stream` | Same, as Server-Sent Events (`status`, `meta`, `token`, `done`) |
| `POST` | `/api/voice/transcribe` | Speech to text (multipart `audio`) |

`mode` is `auto`, `docs`, `web` or `hybrid`. Every setting is in one `.env`; [.env.example](.env.example) documents
them.

## Tests

`npm test` runs 74 tests without keys or network: loaders and chunking on the real sample files, router and
pipeline (parallel retrieval and web search, failures, cancellation), the REST API against a real in-process MCP
server, the OpenAI request format against a fake endpoint, the MCP server's SerpAPI handling, and the UI's SSE parser.

## Limitations

- The router is rule-based: instant, but keyword-driven.
- Vector search is exact and in memory; use a vector database beyond roughly 100k chunks.
- No authentication or per-user document isolation.
- Answers are grounded by the prompt, not verified.

## License

MIT, see [LICENSE](LICENSE).
