# Evidence-linked bilingual paper translation Skill

Submission for Bohrium challenge **阅读03｜文献翻译** (`product-arena-01-5a9928c1`).

## Contents

- `SKILL.md`: complete Agent workflow, invocation, dependencies, failure handling and illustrative minimal example.
- `scripts/translation_qa.py`: stdlib-first preparation, deterministic QA and editable output packaging; PyMuPDF is optional for PDF extraction.
- `references/quality-checklist.md`: manual completeness, terminology, semantic-relation and evidence checklist.

The skill translates actual supplied papers into page-linked bilingual output. It locks approved terminology, preserves numbers/citations/formula labels, records uncertainty and produces `result.json`, `bilingual.md`, editable block ledgers and QA records. It contains no official case answers, benchmark scores, credentials or pre-generated evaluation outputs.

## Quick start

```bash
python scripts/translation_qa.py selftest
python scripts/translation_qa.py prepare INPUT.pdf --out work/translation.json
# Inspect source pages, repair block order, create glossary.json and translate every target.
python scripts/translation_qa.py validate work/translation.json --glossary work/glossary.json --out work/qa.json
python scripts/translation_qa.py finalize work/translation.json --glossary work/glossary.json --outdir output --status partial
```

Read `SKILL.md` before running an official case. `success` requires semantic review and no unresolved in-scope extraction gaps; automated checks alone do not prove translation correctness.