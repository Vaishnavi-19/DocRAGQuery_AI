# DocRAGQuery_AI

DocRAGQuery_AI is a Streamlit-based Retrieval-Augmented Generation (RAG) app.
It uses only Tavily Crawl on a provided URL, cuts crawled content into chunks, stores embeddings in Pinecone, and serves answers to the frontend with source citations.

## What This Project Does

1. Collects documentation pages from the web (Tavily crawl workflow).
2. Converts pages into LangChain `Document` objects.
3. Performs document cutting (chunking) with `RecursiveCharacterTextSplitter`.
4. Embeds chunks using OpenAI embeddings.
5. Stores vectors in a Pinecone index.
6. Uses an agent to read retrieved URL content and answer zodiac-traits questions in the chat UI.

## RAG Flow (Tavily Crawl Only)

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
2. An agent calls a retrieval tool to fetch top-k relevant chunks from Pinecone.
3. The agent reads retrieved URL content focused on zodiac traits.
4. The model forms an answer from retrieved context.
5. The app sends that answer and source links to the frontend chat.

## Tavily Crawl Notes

- Current ingestion code uses only `TavilyCrawl` for source collection from the provided URL.
- `TavilyMap` and `TavilyExtract` are initialized, but the current indexing path is crawl-based.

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
2. Deduplicate chunks before indexing.
3. Add index namespace support for multi-source datasets.
4. Add scheduled recrawl for content freshness.