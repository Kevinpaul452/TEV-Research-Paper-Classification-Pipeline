# TEV Research Paper Classification Pipeline

This project uses the **TEV model** as a fast decision model for assigning research-paper summaries to a single primary topic area.

The current workflow is implemented in [`tev_pdf_sorting.ipynb`](./tev_pdf_sorting.ipynb):

1. Extract text and metadata from PDF papers.
2. Generate concise summaries with an NVIDIA-hosted LLM.
3. Send each summary to TEV for topic classification.
4. Save the classification results as JSON.

## TEV model features

### Single-label topic classification

TEV selects exactly one primary topic based on the paper's central contribution rather than secondary techniques mentioned in the summary.

The current topic taxonomy contains:

- **Reasoning** — reasoning methods, planning, mathematical or logical reasoning, chain-of-thought, reinforcement learning, and distillation for reasoning.
- **Agents** — AI agents, tool use, agentic workflows, multi-agent systems, and orchestration.
- **Multimodal** — systems and benchmarks involving combinations of text, images, audio, and visual perception.
- **Video and spatial AI** — video generation or understanding, temporal dynamics, 3D scenes, spatial reasoning, and physically consistent motion.
- **Systems and efficiency** — inference optimization, quantization, speculative decoding, compression, KV cache techniques, retrieval infrastructure, deployment, and scalable systems.

### Confidence and probability scores

For every classification, TEV can return:

- the selected topic;
- a confidence score;
- probabilities for all available topic areas.

These values make it possible to review uncertain classifications or apply a confidence threshold in downstream workflows.

### Structured responses

The classifier requests a structured choice response rather than free-form text. The pipeline validates that the returned choice is one of the configured topic areas and records malformed or unexpected responses as classification errors.

### Resume-friendly processing

Results are written after every document. Documents that already have a valid topic are skipped on later runs, allowing an interrupted batch to continue without reclassifying completed documents.

### Failure tracking

If the TEV endpoint is unavailable, returns an HTTP error, times out, or produces an invalid category, the document is recorded as `Unclassified` with:

- `topic_confidence: null`
- an empty `topic_probabilities` object
- a `classification_error` message

## TEV endpoint configuration

The notebook currently uses an OpenAI-style JSON endpoint:

```text
http://10.20.2.255:11434/v1/systemone
```

The configured model name is:

```text
tev1:latest
```

These values are defined in the notebook and should be changed to environment variables before deploying the pipeline to another machine or environment.

## Request shape

The pipeline sends TEV a payload similar to:

```json
{
  "model": "tev1:latest",
  "state": "Research paper title: ...\nResearch paper summary: ...",
  "questions": {
    "topic_classification": {
      "type": "choice",
      "instructions": "Choose exactly one primary Topic Area...",
      "criteria": {
        "Reasoning": "...",
        "Agents": "...",
        "Multimodal": "...",
        "Video and spatial AI": "...",
        "Systems and efficiency": "..."
      }
    }
  },
  "keep_alive": "5m"
}
```

The expected response contains the selected topic under:

```text
answers.topic_classification.choice
```

Confidence and per-topic probabilities are read from the corresponding fields in the same answer object.

## Output format

A classified document has this general structure:

```json
{
  "id": "doc_1",
  "metadata": {
    "file_name": "paper.pdf",
    "pdf_title": "Paper title"
  },
  "summary": "One-paragraph research summary...",
  "topic_area": "Multimodal",
  "topic_confidence": 0.996,
  "topic_probabilities": {
    "Reasoning": 0.001,
    "Agents": 0.001,
    "Multimodal": 0.996,
    "Video and spatial AI": 0.001,
    "Systems and efficiency": 0.001
  }
}
```

## Current example results

The existing sample papers are classified as follows:

| Paper | TEV topic |
|---|---|
| DAPD | Reasoning |
| AskChem | Systems and efficiency |
| PerceptionBench | Multimodal |
| VideoCoCo | Video and spatial AI |
| Gemma 4 | Multimodal |

## Limitations and next steps

- TEV currently chooses only one topic, so papers spanning multiple areas lose secondary labels.
- The topic taxonomy is hard-coded in the notebook.
- The TEV endpoint and model name are hard-coded rather than loaded from `.env`.
- The pipeline depends on a reachable TEV service at the configured network address.
- Output paths should be standardized under `results/` to avoid creating files in different working directories.
- Classification quality depends on the quality and completeness of the generated summary.

## Related files

- [`tev_pdf_sorting.ipynb`](./tev_pdf_sorting.ipynb) — PDF extraction, summarization, and TEV classification workflow.
- [`data/`](./data) — source research-paper PDFs.
- [`results/`](./results) — generated summary and classification JSON files.
- [`.env`](./.env) — local API configuration; keep credentials private.
