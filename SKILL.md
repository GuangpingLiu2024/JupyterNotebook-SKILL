---
name: clean-notebook-code
description: >
  Write clear, reusable, and maintainable Jupyter notebooks and code-analysis
  workflows. Use this skill whenever the user asks to organize a notebook,
  refactor notebook cells, make analysis code reusable, move parameters to one
  place, add Markdown explanations, improve variable names, remove unnecessary
  code, or make a notebook suitable as teaching or reusable material. Keep the
  guidance domain-independent: do not invent rules for a specific scientific
  domain unless the user explicitly asks for them.
---

# Clean Notebook Code

Organize notebooks so a reader can understand the analysis from top to bottom,
change inputs in one place, and reuse the workflow on another dataset or task.

## Workflow

1. Read the whole notebook before editing it.
2. Identify the notebook's inputs, outputs, parameters, reusable functions, and
   execution order.
3. Preserve the existing analysis intent and results unless the user asks for a
   behavior change.
4. Make the smallest complete edit: remove dead code, fix broken references,
   and avoid adding abstractions that are not needed.
5. Run a static syntax check and, when practical, run the notebook from top to
   bottom or execute the smallest meaningful self-check.
6. Report what changed, what was checked, and any environment limitation.

## Cell layout

Use this order when it fits the notebook:

1. Title and short purpose statement.
2. Imports and library configuration.
3. User-adjustable parameters and paths.
4. Input validation and output-directory setup.
5. Small reusable helper functions.
6. Main processing steps, one task per code cell.
7. Validation, diagnostics, and visualizations.
8. Export of reusable results and a concise final summary.

Keep the first code cell for imports and the second code cell for adjustable
parameters when restructuring an existing notebook. Later cells should not
require manual edits for ordinary runs.

## Markdown before code

Put a Markdown cell before every substantive code cell. Explain briefly:

- what the next cell does;
- which inputs it uses;
- what it produces;
- what is checked or tested;
- the relevant equation, assumption, or algorithm when it helps understanding.

Use Markdown to explain reasoning and code comments to explain local intent.
Do not duplicate the same explanation in both places.

## Comments and code blocks

Group consecutive commands by purpose. Add one concise comment before each
functional group when the purpose is not obvious from the code. For example:

```python
# Validate inputs before creating derived results.
if not input_path.exists():
    raise FileNotFoundError(input_path)
```

Avoid comments that merely restate individual statements. Prefer comments that
explain why a step exists, what assumption it makes, or why a non-obvious choice
is safe.

## Parameters and paths

- Put user-adjustable values in one parameter cell.
- Give parameters descriptive names and include units in names when useful.
- Keep processing functions independent of notebook-only magic values.
- Build paths with `pathlib.Path`.
- Use a task, run, or experiment name when outputs from different runs could
  overwrite one another.
- Create output directories explicitly and validate important input paths before
  processing.

Example:

```python
TASK_NAME = "example-run"
INPUT_DIRECTORY = Path("data")
RESULTS_DIRECTORY = Path("results") / TASK_NAME
```

## Naming

- Use `snake_case` for variables and functions.
- Use `UPPER_SNAKE_CASE` for user-adjustable constants.
- Prefer names that describe meaning rather than implementation details.
- Include units or coordinate systems when ambiguity is possible, such as
  `duration_seconds`, `image_width_pixels`, or `sampling_rate_hz`.
- Use consistent names for the same concept throughout the notebook.

## Functions

- Give each function one clear responsibility.
- Make inputs and outputs explicit.
- Validate inputs at the function boundary when invalid data could produce a
  misleading result.
- Avoid hidden dependence on variables created by unrelated cells.
- Do not create a helper function for a one-line operation used only once unless
  it improves readability or testability.
- Keep reusable logic in functions and keep notebook cells focused on orchestration,
  inspection, and presentation.

## Validation and errors

- Check required files, columns, shapes, lengths, ranges, and types where they
  matter to the analysis.
- Fail early with a specific error message when an input is invalid.
- Do not silently discard malformed data or failed calculations.
- Add one small assertion or self-check for non-trivial transformations,
  parsers, loops, or numerical logic.
- Distinguish warnings that allow processing to continue from errors that make
  results unreliable.

## Reproducibility

- Make the notebook runnable from top to bottom in a fresh kernel.
- Avoid relying on hidden execution order or stale variables.
- Keep random seeds and deterministic settings in the parameter cell when they
  affect results.
- Record important parameter values with exported results.
- Save intermediate results only when they are useful for inspection, reuse, or
  recovery; do not generate unnecessary files.
- Remove exploratory cells, unused imports, stale outputs, and duplicated logic
  before presenting the notebook as reusable material.

## Output and handoff

At the end of the notebook, print or display:

- the task or run name;
- the main output directory;
- the important files created;
- a short validation summary.

When handing the notebook to the user, state whether it was syntax-checked,
executed end-to-end, or only inspected statically. Mention missing dependencies,
missing data, or other limitations instead of implying that an unexecuted result
was verified.

## Avoid

- Do not add domain-specific terminology that the user did not request.
- Do not scatter adjustable parameters across processing cells.
- Do not make readers infer units, input formats, or output locations.
- Do not preserve dead code merely because it was in the original notebook.
- Do not add frameworks, dependencies, or abstractions for a small local task.
