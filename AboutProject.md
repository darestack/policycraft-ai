# About PolicyCraft AI

This project began as a Plotly Studio data-app experiment for OECD wellbeing analysis.

The current repository is an archived export, not a fully packaged application. The original hosted demo is unavailable as of 2026-05-07, and the repo needs dependency files, data setup, tests, and a standalone Dash entrypoint before it can be treated as reproducible portfolio evidence.

## Project Focus

- Transform OECD Better Life Index data into a country-level analysis table.
- Normalize indicators onto a comparable 0-100 scale.
- Compare country strengths and weaknesses against OECD averages.
- Simulate simple changes to wellbeing dimensions.
- Generate rule-based narrative summaries from the calculated gaps and scenario values.

## Useful Code to Review

- `oecd_transform.py` - data filtering, pivoting, normalization, and feature creation.
- `layout.py` - Plotly/Dash layout structure.
- `diagonosis.py` - country diagnosis callback logic. This file should be renamed to `diagnosis.py`.
- `simulator.py` - scenario callback logic.
- `policy.py` - Plotly Studio app bootstrap code.

## What Needs Work

- Add dependency management with `pyproject.toml` or `requirements.txt`.
- Add a standalone `app.py`.
- Include sample data or documented download steps.
- Fix missing module imports from the Plotly Studio export.
- Add tests for transformation and scenario logic.
- Add CI and deployment docs if this becomes a live demo again.
