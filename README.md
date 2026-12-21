# Federated Multi-Modal Recommendation System

Graduation research project on federated multi-modal product recommendation using Amazon Reviews 2023, with training, evaluation and demo components.

Academic research implementation (graduation project). The related FederatedLearning repository has substantial overlap; confirm the canonical project before consolidation.

## Key features

- FedPer-style personalized federated recommendation experiments.
- Data preparation and multimodal model training/evaluation.
- API, dashboard and demo workflow.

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

From the repository root, use an isolated development environment and the commands appropriate for your platform.

```bash
python -m venv .venv
# Activate .venv (Windows: .\.venv\Scripts\Activate.ps1; macOS/Linux: source .venv/bin/activate)
python -m pip install -r requirements.txt
python run_pipeline.py --help
python run_quick_test.py
```

Prepare the dataset and follow PROJECT_GUIDE.md before training. Report only reproducible measured metrics; privacy/utility, data splits and generalization require validation. The prior README contained unresolved merge markers and stale links; the clean README replaces it while history remains available.

## Validation and maintenance

The README describes the existing files and documentation. Runtime behavior, dependencies and deployment readiness need to be verified in the target environment before relying on this project.
