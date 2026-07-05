# ml-flight-delay

Flight delay prediction project built with Python and a small scientific Python stack.

This repository is currently at an early scaffold stage. The dependency setup is in place, but the application logic and machine learning pipeline have not been implemented yet.

## Goal

The intended goal of this project is to predict flight delays using historical flight data and machine learning models built with `scikit-learn`.

## Current Status

- Project metadata is defined in `pyproject.toml`.
- Runtime dependencies include `numpy`, `pandas`, `matplotlib`, and `scikit-learn`.
- Development tooling includes `pytest`, `ruff`, and `mypy`.
- The current `main.py` entrypoint is a placeholder.

## Requirements

- Python `3.12+`
- `uv` recommended for dependency and environment management

## Setup

Install dependencies:

```bash
uv sync
```

Run the current entrypoint:

```bash
uv run python main.py
```

## Development

Run tests:

```bash
uv run pytest
```

Run linting:

```bash
uv run ruff check .
```

Run type checking:

```bash
uv run mypy .
```

## Project Structure

```text
.
├── main.py
├── pyproject.toml
├── README.md
└── uv.lock
```

## Planned Next Steps

- Define the dataset and ingestion workflow
- Add exploratory data analysis
- Build a training and evaluation pipeline
- Track baseline metrics
- Add tests around data preparation and model behavior
