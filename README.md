# DocRAGQuery_AI

DocRAGQuery_AI is a Streamlit-based Retrieval-Augmented Generation (RAG) app.
It ingests web documentation with Tavily, cuts the content into chunks, stores embeddings in Pinecone, and answers user questions with source citations.

## What This Project Does

1. Collects documentation pages from the web (Tavily crawl workflow).
2. Converts pages into LangChain `Document` objects.
3. Performs document cutting (chunking) with `RecursiveCharacterTextSplitter`.
4. Embeds chunks using OpenAI embeddings.
5. Stores vectors in a Pinecone index.
6. Retrieves top matching chunks at query time and generates answers in the chat UI.

## RAG Flow (Tavily + Chunking)

### Ingestion flow

The ingestion pipeline in `injestion.py` follows this sequence:

1. Tavily crawl is invoked for a seed URL and depth.
2. Crawl results are transformed into LangChain documents with `source` metadata.
3. Documents are split into chunks using:
	- `chunk_size=4000`
	- `chunk_overlap=200`
4. Chunks are written to Pinecone in batches.
5. Batch writes are retried to avoid transient connection/session errors.

### Query flow

The runtime flow in `backend/core.py` is:

1. User asks a question in Streamlit.
2. A retrieval tool fetches top-k relevant chunks from Pinecone.
3. The LLM uses retrieved content to generate the answer.
4. The app displays answer + source links.

## Tavily Search / Crawl Notes

- Current ingestion code uses `TavilyCrawl` as the primary source collection method.
- `TavilyMap` and `TavilyExtract` are initialized and can be used to expand or refine ingestion strategy.
- If you want explicit Tavily Search integration, add `TavilySearch` in the ingestion stage and merge those results into the same chunking/indexing path.

## Required Environment Variables

Create a `.env` file with:

- `OPENAI_API_KEY`
- `PINECONE_API_KEY`
- `TAVILY_API_KEY`
- `INDEX_NAME` (optional, defaults to `langchain-doc-index` in current code)

## Install

```bash
uv sync
```

If you are not using `uv`, install from `pyproject.toml` dependencies with your preferred Python package manager.

## Run Ingestion

```bash
python injestion.py
```

This crawls pages, performs document cutting/chunking, and indexes chunks into Pinecone.

## Run the App

```bash
streamlit run main.py
```

Do not run Streamlit with `python main.py`; session state and chat UI behavior require `streamlit run`.

## Project Structure

- `main.py`: Streamlit chat interface.
- `backend/core.py`: retrieval tool + agent logic (`run_llm`).
- `injestion.py`: Tavily ingestion, chunking, and Pinecone indexing.
- `logger.py`: styled logging helpers used by ingestion.

## Next Improvements

1. Replace the sample crawl URL with your target docs domain.
2. Add Tavily Search as an additional ingestion input.
3. Deduplicate chunks before indexing.
4. Add index namespace support for multi-source datasets.