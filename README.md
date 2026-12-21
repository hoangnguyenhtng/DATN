# Federated Multimodal Recommender — Thesis

Graduation research project on federated multi-modal product recommendation using Amazon Reviews 2023, with training, evaluation and demo components.

**Repository:** `federated-multimodal-recommender-thesis`  
**Technology:** Python, Amazon Reviews 2023, federated personalization, multimodal learning, experiments and demo  
**Visibility:** Public  

Academic research implementation (graduation project). The related federated-recommender-research repository has substantial overlap; confirm the canonical project before consolidation.

## Key features

- FedPer-style personalized federated recommendation experiments.
- Data preparation and multimodal model training/evaluation.
- API, dashboard and demo workflow.

## Project workflow

Prepare dataset → partition clients → configure local training and aggregation → evaluate recommendation metrics → demo.

## Repository structure

| Path | Purpose |
| --- | --- |
| [`PROJECT_GUIDE.md`](PROJECT_GUIDE.md) | Authoritative setup, training, evaluation and demo guide |
| [`src/federated/`](src/federated/) | Federated learning implementation |
| [`src/models/`](src/models/) | Model components |
| [`src/data_generation/`](src/data_generation/) | Dataset construction |
| [`configs/`](configs/) | Experiment configuration |
| [`demo/`](demo/) | Presentation demo |

## Getting started

Use the GitHub **Code** menu to copy the current clone URL, clone the repository, and open its root folder. Follow the environment and project-specific instructions below.

From the repository root, use an isolated development environment and the commands appropriate for your platform.

```bash
python -m venv .venv
# Activate .venv (Windows: .\.venv\Scripts\Activate.ps1; macOS/Linux: source .venv/bin/activate)
python -m pip install -r requirements.txt
python run_pipeline.py --help
python run_quick_test.py
```

Prepare the dataset and follow PROJECT_GUIDE.md before training. Report only reproducible measured metrics; privacy/utility, data splits and generalization require validation. The current project guide is the source for detailed commands and experiment configuration.

## Verification checklist

Begin with quick test and documented data preparation. Record dataset split, seed, client count and configuration; compare baselines under identical conditions. No new performance claim is made.

These are recommended verification steps, not a claim that this README update executed builds, tests or device integration. Record the environment, inputs and observed results before relying on the project.

## License and attribution

No root-level license file was found during this review. Do not assume permission to redistribute; retain original credits and check licenses in nested projects, external libraries and assets.
