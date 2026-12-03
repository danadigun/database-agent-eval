# DB Agent Evaluation Project
GitHub repository for the database-agent evaluation project.

## Materials
https://ukgovernmentbeis.github.io/inspect_evals/evals/agentdojo/

## Setup

Tested with Python 3.12 on Windows.

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -c "import torch; print(torch.__version__)"
```

PyTorch is pinned to the CPU build. To use an NVIDIA GPU, change both the index URL and the `+cpu` suffix in `requirements.txt` to a CUDA variant, for example `.../whl/cu128` and `+cu128` (see https://pytorch.org/get-started/locally/).
