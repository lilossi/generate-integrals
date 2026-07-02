# generate-integrals

Automatic generation of exam-style integration problems, comparing four approaches:

- **baseline** — random expression trees (following Lample & Charton, 2019)
- **baseline_solvable** — random expressions differentiated to guarantee a closed-form antiderivative
- **grammar** — a probabilistic context-free grammar over SymPy syntax
- **genetic** — a genetic algorithm with subtree crossover/mutation, guided by a learned fitness function
- **llm** — an LLM agent (via OpenRouter) that iterates against the evaluation pipeline using tool feedback

Every generated integral is scored by a SymPy-based evaluation pipeline: solvability (can
`manualintegrate` find a closed-form antiderivative?), solution-tree depth, a controllability
score, and the integration rules used. An XGBoost model trained on hand-labeled integrals
combines these features into a single desirability score.

Developed as part of my bachelor's thesis.

## Setup

Requires Python >= 3.12 and [uv](https://docs.astral.sh/uv/):

```bash
uv sync
```

For the `llm` method, create a `.env` file in the project root with an
[OpenRouter](https://openrouter.ai/) API key:

```
OPENROUTER_API_KEY=sk-or-...
```

The other methods run fully offline.

## Usage

Generate integrals with the CLI, choosing a method and how many integrals you want:

```bash
uv run -m cli.main generate --method baseline --num-integrals 5
uv run -m cli.main generate --method baseline_solvable --num-integrals 5
uv run -m cli.main generate --method grammar --num-integrals 5
uv run -m cli.main generate --method genetic --num-integrals 1
uv run -m cli.main generate --method llm --num-integrals 5
```

The generated integrals are printed as SymPy expressions, e.g. `x*exp(x**2)*sin(x**2)`.

## Dataset

The labeled training corpus in `test_suite/` consists of integrals drawn from
Yuepeng Alex Yang, *Integration Bee Topics Guide for Problem Writers*, 2nd edition, 2024
(the `chapter_*` lists follow the guide's chapter structure), plus a set of deliberately
undesirable integrals (trivial, mechanical, or inelegant) added as negative examples.

## Retraining the scoring model

A trained model ships in `optimize/optimization_runs/saved_models/`. To retrain it on the
labeled dataset in `test_suite/`:

```bash
uv run -m optimize.optimize_advanced
```
