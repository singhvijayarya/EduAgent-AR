# EduAgent-AR: A Blockchain-Anchored Framework for Cohort-Adaptive Accountability and Reputation of Autonomous Academic AI Agents

> Research prototype (not a commercial deployment, not a public blockchain).
> Hash-chaining proves recorded evidence was not altered afterwards; it does
> **not** prove an answer is educationally correct.

## Abstract & problem

AI tutors are usually judged by answer accuracy or user ratings. That hides
*who* a response served, *whether its claims were supported*, *which errors
repeat*, and *whether reputation came from verified evidence or manipulable
feedback*. EduAgent-AR evaluates academic AI agents with learner context,
source evidence, verified error records, competency progression, transparent
accountability scoring, cohort-relative reputation and tamper-evident
anchoring — reproducibly, with mock results always labelled.

## Research objectives

1. Learner-specific competency/skill alignment (LCAM).
2. Educational error classification, verification, severity, recurrence (EEL).
3. Competency progression from verified evidence only (DCB).
4. Transparent accountability scoring with explained components (EAAPS).
5. Cohort-relative reputation unverified records cannot move (CRRM).
6. Source-grounded tutoring with page-cited textbook evidence (RAG).
7. Tamper-evident, blockchain-inspired local evidence anchoring.
8. Same-input baseline-vs-proposed comparisons and auditable experiments.

## Architecture & end-to-end workflow

```text
Dataset (MathDial disjoint split / MRBench labels)
  → LearnerContext → LCAM signals (+explanations)
  → TF-IDF RAG over OpenStax Prealgebra (page metadata preserved)
  → Tutor provider (mock | HuggingFaceEndpoint via HF router)
  → Response → correctness (deterministic arithmetic / expected answer /
     evidence overlap) → claim verification (SUPPORTED only when checked)
  → error rules → chained ErrorLedger (EEL) + hash-chain anchoring
  → DCB progression (verified-only counting) → EAAPS (explained) → CRRM
  → experiments E1–E9 → JSON/CSV/chart/summary audit outputs
```

Modules: `src/framework/` (lcam, dcb, eel, eaaps, crrm), `src/ledger/`
(hash_chain), `src/agents/provider.py` (mock, HF endpoint + registry,

## Datasets (existing files first; nothing extra downloaded)

| Resource | Location | Status |
|---|---|---|
| MathDial train/test JSONL (2262/599) | `data/raw/mathdial/` | Integrated. Provided splits overlap (318 qids) — always use `question_disjoint_split(seed=42)` (2289/572, 0 question overlap). Fields: qid, scenario, question, ground_truth, student_incorrect_solution, student_profile, teacher_described_confusion, conversation. |
| MRBench V1/V2 annotated (192/200), V3 dev/test (300/191) | `data/raw/mrbench/` | Integrated. V1/V2 carry Expert+LLM annotations; **V3 unannotated** (`annotated=False`, no invented labels). |
| OpenStax Prealgebra PDF (1146 pp., CC BY 4.0) | `data/raw/rag_corpus/openstax/Prealgebra.pdf` | Page-wise → 1173 chunks @512. Attribution: “Download for free at https://openstax.org/details/books/prealgebra”. |
| FoundationalASSIST | `data/raw/foundational_assist/` | **Gated, pending** (cc-by-nc-4.0). Validator: `pending_access`/`present_unvalidated`; no synthetic substitute. |
| Alternatives (**not** downloaded) | GSM8K (mit), ASDiv (cc-by-nc-4.0), AQUA-RAT (apache-2.0), MATH-lighteval (mit) | QA-only; no dialogue/competency/progression. Download only with approval + disk check. |

Machine-readable status: `data/manifests/dataset_status.json`,
`models/model_manifest.json` (JSON data, not docs).

## Hugging Face API configuration (hf-inference embedding/rerank only)

```env
TUTOR_PROVIDER=mock            # or huggingface
HF_TOKEN=<your existing token — code never prints/changes it>
HF_MODEL=sentence-transformers/all-MiniLM-L6-v2
HF_PROVIDER=hf-inference
HF_MULTILINGUAL_EMBEDDING_MODEL=intfloat/multilingual-e5-small
HF_LARGE_EMBEDDING_MODEL=BAAI/bge-m3
HF_RERANK_MODEL=BAAI/bge-reranker-v2-m3
HF_CROSS_ENCODER_MODEL=cross-encoder/ms-marco-MiniLM-L6-v2
HF_ALLOW_UNVERIFIED_HOSTED=false
HF_MAX_REQUESTS=0
HF_BASE_URL=https://router.huggingface.co/v1
LLM_TIMEOUT=120
LLM_RETRIES=3
RAG_ENABLED=true
RAG_PDF_PATH=./data/raw/rag_corpus/openstax/Prealgebra.pdf
RAG_MIN_SIMILARITY=0.05
EMBEDDING_BACKEND=tfidf        # tfidf | hf-inference (402-blocked now) | sentence-transformers | hash (legacy)
EMBEDDING_MODEL=sentence-transformers/all-MiniLM-L6-v2
EXPERIMENT_SEED=42
```

Hosted calls go through `src/rag/hf_inference.py` (tiny payloads, no retries
onto other providers). Free-only gate: `HF_MAX_REQUESTS>0` required locally;
any HTTP 402 surfaces as `billing_error` with **no paid fallback**. Verified
2026-12-12 with this token: chat-router lookup 404 (expected — not chat
models) and **HTTP 402 on all five** hf-inference payloads → **none is
confirmed free**; public weights/license do not imply free hosted inference.
Previous paid chat candidates were removed from active configuration
(`REMOVED_PAID_MODEL_IDS` audit list in `provider.py`). Default backend stays
offline TF-IDF; set `EMBEDDING_BACKEND=hf-inference` only when HF grants
included credits (then rerun `run_hf_smoke.py`).

## Model selection (summary; full table in audit report)

## Installation & execution

```powershell
pip install -r requirements.txt
python -m pytest tests/ -q                                   # 60 passed (offline)
python run_hf_discovery.py --run-id hf-discovery-001         # read-only, no spend
python run_hf_smoke.py --run-id hf-smoke-001                 # needs your budget lines (audit §13)
python run_research.py --run-id exp-final-completion-001 --provider mock --mathdial-n 10
python run_research.py --run-id exp-hf --provider huggingface --hf-model meta-llama/Llama-3.1-8B-Instruct
python run_retrieval_comparison.py --run-id retrieval-final-001 --max-pages 250
python run_all.py --audit
```

Outputs: `results/<run_id>/research_results.json` (config, dataset stats,
MRBench agreement, RAG probes, HF probe, offline E1–E9, mock rows),
`mrbench_agreement.csv/.png`, `summary.md`; retrieval comparison JSON under
its run dir. Full-book TF-IDF indexing took ~6 min in the final run;
`--max-pages 250` is the quick probe.

## Testing

`python -m pytest tests/ -q` — **60 passed, 0 failed** (1 PyMuPDF warning).
Coverage: framework units, hash-chain/EEL tamper drills, provider fake-HTTP
(200/402/free-guard), real-file loaders, disjoint-split determinism, PDF page
preservation, backend honesty, neural `local_files_only` wiring (fake
encoder), workflow claim/EEL/DCB wiring.

## Known limitations (detail in audit report)

- No real HF generation yet (guard blocks paid/no-provider routes); mock-run
  metrics are simulated and labelled.
- LCAM difficulty is a documented length heuristic; prose claims without a
  checker are PARTIALLY_SUPPORTED, never SUPPORTED.
- MathDial provided splits leak — disjoint split mandatory. E4 is exact by
  construction; E3/E5 are plumbing evidence, not learning-gain claims.
- Neural embeddings need user-placed MiniLM weights; TF-IDF is lexical, hash
  is legacy non-semantic. No dashboard (none existed). FA pending.
## Model selection (five configured models; full evidence in audit report)

| Model | Role | Verified 2026-12-12 |
|---|---|---|
| sentence-transformers/all-MiniLM-L6-v2 | Default embedding | Repo OK, sentence-similarity, apache-2.0; hf-inference **HTTP 402** (not free-confirmed) |
| BAAI/bge-m3 | Large multilingual embedding | Repo OK, sentence-similarity, mit; **HTTP 402** |
| intfloat/multilingual-e5-small | Multilingual embedding | Repo OK, sentence-similarity, mit; **HTTP 402** |
| BAAI/bge-reranker-v2-m3 | Reranker | Repo OK, text-classification, apache-2.0; **HTTP 402** (both payload shapes) |
| cross-encoder/ms-marco-MiniLM-L6-v2 | Cross-encoder reranker | Repo OK, text-ranking, apache-2.0; **HTTP 402** (both shapes) |

Chat-router lookup for all five correctly returns 404 (not chat models).
Previous paid chat candidates (Llama/DeepSeek/Qwen/etc.) were removed from
active configuration; see `REMOVED_PAID_MODEL_IDS` in `provider.py`.
No successful hosted API test yet — fake-session tests prove wiring only.

## Installation & execution

```powershell

---
## Update — 2026-12-12 22:24 IST — Phase 1: hardware inspection + local model selection (appended; nothing downloaded)

**Instruction applied:** hosted HF inference strategy is being replaced by local models in five gated phases. This entry only records Phase 1. No model was downloaded, no runtime was installed, and no paid/API inference was called. Existing `.env` HF token was preserved (not printed/changed).

**Verified hardware/environment (2026-12-12 ~22:21 IST):** Windows 11 Home (10.0.26300); Intel Core i5-1240P, 12 cores / 16 threads; RAM 15.71 GB total (≈1.4 GB free at inspection due to other running processes); GPU NVIDIA GeForce RTX 2050, 4096 MiB VRAM (≈3965 MiB free); disk C: 17.68 GB free of 231.53 GB. Python `C:\ProgramData\anaconda3\python.exe` 3.13.9; torch 2.11.0+cpu (**CUDA unavailable** in this build — local inference would be CPU-bound unless a CUDA torch or GGUF runtime is added in Phase 2); transformers 5.27.1 ✓; sentence-transformers 6.3.0 ✓; scikit-learn/PyMuPDF ✓; llama-cpp ✗; Ollama ✗ (not found); `datasets` ✗.

**Candidate metadata verified read-only (HF cards + file sizes, 2026-12-12 22:23 IST):**
- LLM: Qwen2.5-Math-1.5B-Instruct (apache-2.0, safetensors 3.09 GB; GGUF Q4 ≈0.9 GB) · Qwen2.5-Math-7B (15.23 GB; GGUF IQ3 ≈3.35 GB) · Qwen2.5-3B-Instruct (license `other`, 6.17 GB; GGUF ≈1.4 GB) · DeepSeek-R1-Distill-Qwen-1.5B (mit, 3.55 GB; GGUF ≈0.9 GB) · DeepSeek-R1-Distill-Qwen-7B (15.23 GB; GGUF ≈3.6 GB) · Gemma-3-4b-it (`gemma`, manual-gated, 8.6 GB) · Gemma-3-1b-it (manual-gated, 2.0 GB) · Llama-3.2-3B/1B (manual-gated) · Phi-4-mini (mit, 7.67 GB) — gated families excluded from the shortlist because downloads need manual licence acceptance.
- Embeddings: all-MiniLM-L6-v2 (apache-2.0, 0.09 GB weights) · multilingual-e5-small (mit, 0.47 GB) · bge-m3 (mit, ≈2.3 GB weights incl. fp16) · bge-small-en-v1.5 (mit, 0.13 GB, fallback if disk tightens).
- Rerankers: ms-marco-MiniLM-L6-v2 (apache-2.0, 0.09 GB) · bge-reranker-v2-m3 (apache-2.0, 2.27 GB) · bge-reranker-base (mit, 1.11 GB, fallback).

**Proposed Phase 2 shortlist (FOR APPROVAL — not yet downloaded):**
- LLMs (3, GGUF Q4_K_M-class via one runtime): (1) Qwen2.5-Math-1.5B-Instruct-GGUF ≈0.9 GB — math-tutor primary; (2) DeepSeek-R1-Distill-Qwen-1.5B-GGUF ≈0.9 GB — reasoning contrast (extract answer after `</think>`); (3) Qwen2.5-Math-7B-Instruct-GGUF IQ3_M ≈3.35 GB — stronger-but-slower contrast, CPU-offloaded if needed. Optional 4th only if disk allows after measuring real latency: Qwen2.5-3B-Instruct-GGUF ≈1.9 GB (license `other` — verify terms first).

---
## Update — 2026-12-12 22:29 IST — Phase 1: hardware inspection + local model selection (appended; nothing downloaded)

**Instruction applied:** hosted HF inference is being replaced by local models in five gated phases. This entry records Phase 1 only. No model was downloaded, no runtime installed, no paid/API inference called. `.env` HF token preserved (not printed/changed).

**Verified hardware/environment (2026-12-12 ~22:21 IST):** Windows 11 Home (10.0.26300); Intel Core i5-1240P, 12 cores / 16 threads; RAM 15.71 GB total (≈1.4 GB free at inspection — other processes running; close them before Phase 2 benchmarks); GPU NVIDIA RTX 2050, 4096 MiB VRAM (≈3965 MiB free); disk C: 17.68 GB free / 231.53 GB. Python 3.13.9 (Anaconda); torch 2.11.0+cpu (**CUDA unavailable** — CPU-bound unless a CUDA torch or GGUF runtime is added in Phase 2); transformers 5.27.1 ✓; sentence-transformers 6.3.0 ✓; scikit-learn/PyMuPDF ✓; llama-cpp ✗; Ollama ✗; `datasets` ✗.

**Candidate metadata verified read-only (HF cards + file sizes, 2026-12-12 22:23 IST):**
- LLM: Qwen2.5-Math-1.5B-Instruct (apache-2.0, safetensors 3.09 GB; GGUF Q4 ≈0.9 GB) · Qwen2.5-Math-7B (15.23 GB; GGUF IQ3 ≈3.35 GB) · Qwen2.5-3B-Instruct (license `other`, 6.17 GB; GGUF ≈1.4 GB) · DeepSeek-R1-Distill-Qwen-1.5B (mit, 3.55 GB; GGUF ≈0.9 GB) · DeepSeek-R1-Distill-Qwen-7B (15.23 GB; GGUF ≈3.6 GB) · Gemma-3-4b/1b-it (`gemma`, manual-gated — excluded) · Llama-3.2-3B/1B (manual-gated — excluded) · Phi-4-mini (mit, 7.67 GB — deferred).
- Embeddings: MiniLM-L6-v2 (apache-2.0, 0.09 GB) · multilingual-e5-small (mit, 0.47 GB) · bge-m3 (mit, ≈2.3 GB) · bge-small-en-v1.5 (mit, 0.13 GB fallback).
- Rerankers: ms-marco-MiniLM-L6-v2 (apache-2.0, 0.09 GB) · bge-reranker-v2-m3 (apache-2.0, 2.27 GB) · bge-reranker-base (mit, 1.11 GB fallback).

**Proposed Phase 2 shortlist (FOR APPROVAL — not downloaded):**
- LLMs (GGUF via one runtime): (1) Qwen2.5-Math-1.5B-Instruct-GGUF ≈0.9 GB — math-tutor primary; (2) DeepSeek-R1-Distill-Qwen-1.5B-GGUF ≈0.9 GB — reasoning contrast (answer after `</think>`); (3) Qwen2.5-Math-7B-Instruct-GGUF IQ3_M ≈3.35 GB — stronger/slower contrast. Optional 4th only if disk+latency allow: Qwen2.5-3B-Instruct-GGUF (verify `other` licence first).
- Embeddings: MiniLM-L6-v2 (0.09 GB) + multilingual-e5-small (0.47 GB). bge-m3 deferred (≈2.3 GB) unless multilingual quality is required.
- Reranker: ms-marco-MiniLM-L6-v2 (0.09 GB). bge-reranker-v2-m3 deferred (2.27 GB).
- **Estimated download ≈5.8 GB** + runtime; fits 17.68 GB free. Exact GGUF files pinned/recorded at download time.
- Runtime for Phase 2 (confirm at approval): **GGUF + llama.cpp** preferred (CPU-friendly; no CUDA torch rebuild). Ollama only if llama.cpp install fails on Python 3.13.

**Status:** Phase 1 ✅ complete. Phases 2–5 pending approval. Hosted hf-inference removal executes in Phase 2 (datasets/history/token preserved).

- Embeddings: MiniLM-L6-v2 (0.09 GB) + multilingual-e5-small (0.47 GB). bge-m3 deferred (2.3 GB) unless multilingual quality is required — avoids a duplicate download.
- Rerankers: ms-marco-MiniLM-L6-v2 (0.09 GB) primary. bge-reranker-v2-m3 deferred (2.27 GB) as the multilingual-rerank upgrade path.
- **Estimated download total (shortlist): ≈5.8 GB** (0.9 + 0.9 + 3.35 + 0.09 + 0.47 + 0.09) + runtime. Fits 17.68 GB free with headroom; final sizes will be read from the exact GGUF repositories at download time and recorded.
- Runtime decision for Phase 2 (to confirm at approval): prefer **GGUF + llama.cpp** (CPU-friendly, no CUDA torch rebuild) over safetensors+transformers (15 GB/class models too large; 1.5B safetensors viable but slower to wire for chat). Ollama only if `llama-cpp-python` wheel/install fails on Python 3.13.

**Status:** Phase 1 complete (inspection + selection). Phases 2–5 pending approval. Hosted hf-inference code/config removal happens in Phase 2 execution, not yet.

pip install -r requirements.txt
python -m pytest tests/ -q                                   # 67 passed (offline)
python run_hf_discovery.py --run-id hf-inference-discovery-001   # read-only metadata
python run_hf_smoke.py --run-id hf-inference-smoke-001           # free-only; records 402 honestly
python run_research.py --run-id exp-final-completion-001 --provider mock --mathdial-n 10
python run_retrieval_comparison.py --run-id retrieval-final-001 --max-pages 250
python run_all.py --audit
```

Outputs under `results/<run_id>/` (research JSON/CSV/PNG/summary,
discovery/smoke JSON). Full-book TF-IDF indexing took ~6 min in the final
run; `--max-pages 250` is the quick probe.

## Testing

`python -m pytest tests/ -q` — **67 passed, 0 failed** (1 PyMuPDF warning).
Coverage: framework units, hash-chain/EEL drills, fake-HTTP provider tests,
five-model hf-inference client (402/budget/rerank/backend wiring), real-file
loaders, disjoint-split determinism, PDF page preservation, backend honesty.

## Known limitations (detail in audit report)

- Hosted embeddings/reranking are **402-blocked** for this token (no free
  credits confirmed); default retrieval stays offline TF-IDF. Mock-run
  metrics are simulated and labelled.
- LCAM difficulty is a documented length heuristic; prose claims without a
  checker are PARTIALLY_SUPPORTED, never SUPPORTED.
- MathDial provided splits leak — disjoint split mandatory. E4 is exact by
  construction; E3/E5 are plumbing evidence, not learning-gain claims.
- Local sentence-transformers path still needs user-placed weights; hash is
  legacy non-semantic. No dashboard (none existed). FA pending.


---
## Update — 2026-12-12 22:29 IST — Phase 1: hardware inspection + local model selection (appended; nothing downloaded)

**Instruction applied:** hosted HF inference is being replaced by local models in five gated phases. This entry records Phase 1 only. No model was downloaded, no runtime installed, no paid/API inference called. `.env` HF token preserved (not printed/changed).

**Verified hardware/environment (2026-12-12 ~22:21 IST):** Windows 11 Home (10.0.26300); Intel Core i5-1240P, 12 cores / 16 threads; RAM 15.71 GB total (≈1.4 GB free at inspection — other processes running; close them before Phase 2 benchmarks); GPU NVIDIA RTX 2050, 4096 MiB VRAM (≈3965 MiB free); disk C: 17.68 GB free / 231.53 GB. Python 3.13.9 (Anaconda); torch 2.11.0+cpu (**CUDA unavailable** — CPU-bound unless a CUDA torch or GGUF runtime is added in Phase 2); transformers 5.27.1 ✓; sentence-transformers 6.3.0 ✓; scikit-learn/PyMuPDF ✓; llama-cpp ✗; Ollama ✗; `datasets` ✗.

**Candidate metadata verified read-only (HF cards + file sizes, 2026-12-12 22:23 IST):**
- LLM: Qwen2.5-Math-1.5B-Instruct (apache-2.0, safetensors 3.09 GB; GGUF Q4 ≈0.9 GB) · Qwen2.5-Math-7B (15.23 GB; GGUF IQ3 ≈3.35 GB) · Qwen2.5-3B-Instruct (license `other`, 6.17 GB; GGUF ≈1.4 GB) · DeepSeek-R1-Distill-Qwen-1.5B (mit, 3.55 GB; GGUF ≈0.9 GB) · DeepSeek-R1-Distill-Qwen-7B (15.23 GB; GGUF ≈3.6 GB) · Gemma-3-4b/1b-it (`gemma`, manual-gated — excluded) · Llama-3.2-3B/1B (manual-gated — excluded) · Phi-4-mini (mit, 7.67 GB — deferred).
- Embeddings: MiniLM-L6-v2 (apache-2.0, 0.09 GB) · multilingual-e5-small (mit, 0.47 GB) · bge-m3 (mit, ≈2.3 GB) · bge-small-en-v1.5 (mit, 0.13 GB fallback).
- Rerankers: ms-marco-MiniLM-L6-v2 (apache-2.0, 0.09 GB) · bge-reranker-v2-m3 (apache-2.0, 2.27 GB) · bge-reranker-base (mit, 1.11 GB fallback).

**Proposed Phase 2 shortlist (FOR APPROVAL — not downloaded):**
- LLMs (GGUF via one runtime): (1) Qwen2.5-Math-1.5B-Instruct-GGUF ≈0.9 GB — math-tutor primary; (2) DeepSeek-R1-Distill-Qwen-1.5B-GGUF ≈0.9 GB — reasoning contrast (answer after `</think>`); (3) Qwen2.5-Math-7B-Instruct-GGUF IQ3_M ≈3.35 GB — stronger/slower contrast. Optional 4th only if disk+latency allow: Qwen2.5-3B-Instruct-GGUF (verify `other` licence first).
- Embeddings: MiniLM-L6-v2 (0.09 GB) + multilingual-e5-small (0.47 GB). bge-m3 deferred (≈2.3 GB) unless multilingual quality is required.
- Reranker: ms-marco-MiniLM-L6-v2 (0.09 GB). bge-reranker-v2-m3 deferred (2.27 GB).
- **Estimated download ≈5.8 GB** + runtime; fits 17.68 GB free. Exact GGUF files pinned/recorded at download time.
- Runtime for Phase 2 (confirm at approval): **GGUF + llama.cpp** preferred (CPU-friendly; no CUDA torch rebuild). Ollama only if llama.cpp install fails on Python 3.13.

**Status:** Phase 1 ✅ complete. Phases 2–5 pending approval. Hosted hf-inference removal executes in Phase 2 (datasets/history/token preserved).

#   E d u A g e n t - A R  
 