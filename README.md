# JupyterNotebook-SKILL

A Codex skill for writing clear, reusable, and maintainable Jupyter notebooks.

It helps organize notebook cells, centralize parameters, improve names and
comments, add useful Markdown explanations, validate inputs, remove dead code,
and make analysis workflows reproducible.

The skill is intentionally domain-independent. It contains no rules specific to
video, computer vision, timelines, or any other scientific field.

## Install

Install this skill directly from GitHub:

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"

git clone \
  https://github.com/GuangpingLiu2024/JupyterNotebook-SKILL.git \
  "${CODEX_HOME:-$HOME/.codex}/skills/clean-notebook-code"

## Trigger examples

- "Clean up this notebook so each cell has one task."
- "Move all parameters to the second cell and make the notebook reusable."
- "Add Markdown explanations and concise comments to this analysis notebook."
- "Refactor this Jupyter notebook without changing its analysis logic."
