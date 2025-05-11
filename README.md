# Tracing Ideology in Large Language Models: Proposal

## Description

This project investigates how large language models (LLMs) represent and express political ideology in the context of U.S. politics. The study compares LLM-generated responses to public opinion data and evaluates the effects of prompt framing on ideological expression.

We evaluate alignment with real-world ideological distributions using:

- Direct simulation of political identities via prompts
- Retrieval-augmented prompting from an ideologically-labeled news corpus
- Task-framed prompting pipelines to investigate model inconsistency

This repository includes code for data preparation, model prompting, analysis, and figure generation, as well as the LaTeX source of the research paper.

## Directory Structure

```bash

.
├── slides/                      # Presentation slides
├── src/
│   ├── data/                    # Input datasets (ANES, Ground News, etc.)
│   ├── figs/                     # Generated plots and visualizations
│   ├── labels/                  # Output from ideological labeling pipeline
│   ├── anes.ipynb               # Notebook for analyzing ANES survey data
│   ├── ideology.ipynb           # Core notebook for prompting and simulation
│   └── ideology_template.md     # Prompt templates used in the study
├── tex/                         # LaTeX source files for the proposal
├── requirements.txt             # Python dependencies

```

## Requirements

This project uses Python 3.12.10. To install dependencies:

```bash
pip install -r requirements.txt
```

## Citation

If you use this project in your research, please cite it as:

```bibtex
@misc{zhang2025ideology,
  author = {Tianyi Zhang},
  title = {Tracing Ideology in Large Language Models: Initial Results},
  year = {2025},
  note = {Working paper, University of Chicago}
}
```

## Reproducibility

To reproduce the main results and figures:

1. Load and run `src/anes.ipynb` to prepare and visualize ideological trends in ANES 2024 data.
2. Run `src/ideology.ipynb` to simulate LLM responses across prompt types and compare to survey baselines.
3. Figures will be saved to `src/figs/`.

## License

This project is distributed for academic research use. Contact the author for redistribution or reuse beyond that context.
