# RAG-Based Profile Matching

A resume-to-job matching system using semantic search and hybrid retrieval.

## Stack

| Component | Tool |
|---|---|
| Embeddings | `sentence-transformers` (`all-MiniLM-L6-v2`) |
| Vector DB | `ChromaDB` (local, persisted) |
| File I/O | `fs_tools.py` (sandboxed to `data/`) |
| Scoring | Hybrid: 60% semantic · 25% skill overlap · 15% must-have |

## Project Structure

```
RagBasedProfileMatching/
├── data/
│   ├── resumes/          # 30 resume .txt files
│   ├── jobs/             # 10 job description .txt files
│   └── vector_db/        # Auto-generated Chroma index
├── fs_tools.py           # Safe file system tools (sandboxed to data/)
├── resume_rag.py         # index builder
├── job_matcher.py        # matching engine
├── requirements.txt
└── notebook_experiments.ipynb
```

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate       # Windows
pip install -r requirements.txt
```

## Usage

### 1. Build the vector index
```bash
python resume_rag.py --rebuild
```

### 2. Match a job description
```bash
python job_matcher.py --job-file jobs/19_ml_engineer_saas.txt
```

Pass raw text directly:
```bash
python job_matcher.py --job-text "Looking for a Python backend engineer with 3+ years..."
```

### CLI options

| Flag | Default | Description |
|---|---|---|
| `--job-file` | — | Job file path relative to `data/` |
| `--job-text` | — | Raw JD text |
| `--top-k` | `10` | Max candidates returned |
| `--rebuild` | `false` | Wipe and rebuild Chroma index |
| `--model` | `all-MiniLM-L6-v2` | SentenceTransformer model |

## Output Format

```json
{
  "job_description": "...",
  "top_matches": [
    {
      "candidate_name": "Rahul Kulkarni",
      "resume_path": "resumes/13_rahul_kulkarni_business_analyst.txt",
      "match_score": 72,
      "matched_skills": ["SQL", "Excel", "Requirements Gathering"],
      "relevant_excerpts": ["..."],
      "reasoning": "Matched core skills: SQL, Excel. Experience profile: 4.0 years vs required 3.0 years."
    }
  ]
}
```

## Scoring Logic

```
final_score = 0.60 × semantic_similarity
            + 0.25 × skill_overlap_ratio
            + 0.15 × must_have_satisfaction
```

- **Strict mode**: candidates missing any must-have skill are hard-filtered.
- **Fallback mode**: if strict returns 0 results, reruns with soft penalties and marks results with `"fallback_mode": true`.
- Experience is always a soft penalty, never a hard filter.

## Supported Resume Formats

`.txt`, `.pdf`, `.docx` — all routed through `fs_tools.py`.
