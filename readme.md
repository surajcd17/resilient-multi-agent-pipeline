@"
# Resilient Multi-Agent Pipeline

A fault-tolerant, 4-service **LangGraph** multi-agent pipeline (**Researcher → Writer → Reviewer → Orchestrator**) built with **FastAPI** and **Docker Compose**.

Designed to demonstrate production AgentOps patterns: configurable timeouts, exponential backoff with jitter, graceful degradation for non-critical stages, structured JSONL tracing, and deterministic mock-LLM testing.

## Architecture

- **Orchestrator (`:8000`)** – Coordinates the pipeline via LangGraph, enforces timeouts/retries, handles graceful degradation, and logs run/call events to `logs/events.jsonl`.
- **Researcher (`:8001`)** – Retrieves topic facts via tool calling (`lookup_facts`). *Critical stage (fails pipeline after retries).*
- **Writer (`:8002`)** – Drafts and revises the article based on facts and reviewer feedback. Supports fault injection (`WRITER_FAIL_RATE`). *Critical stage.*
- **Reviewer (`:8003`)** – Counts words and returns `APPROVED` or `REVISE`. *Non-critical stage (degrades gracefully to `status: degraded` if unavailable).*

## Resilience Benchmarks (20 Runs, `WRITER_FAIL_RATE=0.3`)

| Configuration | Success Rate | Rejected | Failed | Degraded | Avg Latency | P95 Latency | Retry Rate |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `MAX_RETRIES = 0` | 50.0% (10/20) | 2 | 8 | 0 | 169 ms | 522 ms | 0.0% (0/56) |
| `MAX_RETRIES = 1` | 80.0% (16/20) | 1 | 3 | 0 | 290 ms | 754 ms | 9.8% (6/61) |
| `MAX_RETRIES = 3` | 90.0% (18/20) | 2 | 0 | 0 | 372 ms | 812 ms | 7.8% (5/64) |
| `MAX_RETRIES = 3 + Jitter` | 90.0% (18/20) | 2 | 0 | 0 | 464 ms | 2046 ms | 12.5% (8/64) |

## Quickstart

Run locally without an API key using mock LLM mode:

```bash
cp .env.example .env
docker compose up --build -d
```
Web UI: http://localhost:8000

Batch test & metrics:

```bash
pip install requests python-dotenv
python run_batch.py 20
python metrics.py --last 20
```
To use a real Groq model, set USE_MOCK_LLM=false and add your GROQ_API_KEY in .env, then run docker compose up -d --force-recreate
