# stat-tutor

A hand-built retrieval-augmented question-answering system for statistics course material. It ingests PDFs and HTML, retrieves relevant course passages, and answers student questions using a swappable local or hosted language model.

The pipeline uses **pdfplumber** for PDF text extraction, **trafilatura** for HTML extraction, **tiktoken** for token-based chunking, and **sentence-transformers** for local embeddings. Generation can use **Ollama** locally or **Azure OpenAI** through the **OpenAI Python SDK**, selected in one config value.

## Setup

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # fill in Azure keys when using Azure
```

The committed config selects Azure by default. To use Ollama, set `provider: local` in `configs/default.yaml` and pull the configured model:

```bash
ollama pull deepseek-r1:1.5b
```

## Provider

`src/provider.py` is the single seam between local and hosted inference. Everything else in the pipeline calls `get_provider()` and never knows which backend it is using.

```yaml
# configs/default.yaml
provider: azure   # or: local

local:
  model: deepseek-r1:1.5b   # must match `ollama list`

azure:
  deployment: gpt-5
```

Azure credentials live in `.env` (never committed); provider and model selection live in `configs/default.yaml`.

## Pipeline

Each stage is a standalone script — run stages independently or chain them.

| Stage | Script | In → Out | What it does |
|---|---|---|---|
| **Ingest** | `src/ingest.py` | `data/raw/*.pdf,.html` → `data/markdown/*.md` | Extracts PDF text with pdfplumber and HTML content with trafilatura, saving both as Markdown. |
| **Chunk** | `src/chunk.py` | `data/markdown/*.md` → `data/chunks/chunks.jsonl` | Splits Markdown into fixed-size, overlapping chunks using tiktoken (`cl100k_base`). |
| **Embed** | `src/embed.py` | `chunks.jsonl` → `data/embeddings/vectors.npy` + `metadata.jsonl` | Embeds each chunk locally with sentence-transformers (`all-MiniLM-L6-v2`). No network calls after the model is cached. |
| **Retrieve** | `src/retrieve.py` | query → top-k chunks | Computes brute-force cosine similarity in NumPy over saved vectors — no vector database. |
| **Generate** | `src/generate.py` | query → answer | Retrieves context, prompts the model to answer only from course material (and abstain when it is insufficient), and calls the active provider. |

Quickstart:
```bash
python src/ingest.py --in data/raw --out data/markdown
python src/chunk.py --in data/markdown --out data/chunks/chunks.jsonl
python src/embed.py --in data/chunks/chunks.jsonl --out data/embeddings
python src/generate.py --query "What is a p-value?"
```

## Evaluation

`src/eval/harness.py` computes retrieval `recall@k` and MRR against the gold source file and runs each question through retrieval and generation. The current `eval/qa_set.jsonl` contains three **placeholder** rows, including a trap question; replace them with hand-written questions, gold answers, and sources before interpreting scores. Trap questions without a gold source are excluded from retrieval averages.

Answer quality is set up for manual scoring of relevance, groundedness, correctness, uncertainty handling, and citation. The harness writes blank rubric fields for a CSV round-trip because these judgments are not yet automated reliably.

```bash
python src/eval/harness.py --qa eval/qa_set.jsonl
python src/eval/convert_results.py to-csv --file eval/results/run_YYYY-MM-DD.jsonl
# score the CSV by hand, then:
python src/eval/convert_results.py to-jsonl --file eval/results/run_YYYY-MM-DD.csv
```

## Future steps

- **Tools:** wire in web search and R code execution (`src/tools/`) as callable functions, routed by keyword for now — not yet an agentic decision (the model doesn't choose whether to call them).
- **Pre-query check:** rewrite vague/ambiguous student questions into a sharper retrieval query before retrieval runs.
- **Post-answer check:** a critic pass that checks the draft answer against retrieved chunks for faithfulness, and revises or flags low-confidence answers.
- **LLM-judge scorer:** automate the manual rubric half of evaluation, validated against a human-scored sample.
