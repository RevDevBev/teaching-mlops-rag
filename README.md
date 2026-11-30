# Teaching MLOps and Responsible AI with Live RAG Systems

Pedagogic research on using deployed serverless RAG prototypes as live teaching examples: course design, student projects, assessment and learning outcomes.

**Status:** scaffolding · **Author:** Hamzah Al-Zu'bi · **Licence:** MIT (code), data licences as stated in `data/`

## Research questions
1. Does teaching with a live, deployed RAG system improve students' practical MLOps and responsible-AI competence?
2. Which activities and assessment designs best evidence those outcomes?
3. What do students find hard, and how should the module be redesigned?

## Repository layout
```
├── README.md
├── data/            raw/ (git-ignored), interim/, processed/, DATA.md
├── dev/course-materials/
├── dev/analysis/
├── dev/notebooks/
├── dev/tests/
├── manuscript/      LaTeX source, figures, references.bib
├── docs/            protocol, decisions, AI_USAGE.md
├── results/         generated tables and figures (git-ignored by default)
└── .github/workflows/
```

## Data
Student data requires institutional ethics approval and anonymisation. Keep only aggregated, anonymised data here; raw responses stay in approved storage.

## Getting started
```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
pytest
```

## Results
_To be filled as experiments complete: a results table, one headline figure, and the command that reproduces them._

## Citation
See `CITATION.cff`. Preprint/paper link: _TBD_.

## AI assistance
AI tools (Claude) are used for drafting, code scaffolding and review. All claims, results and citations are verified by the author. Details are logged in `docs/AI_USAGE.md`.
