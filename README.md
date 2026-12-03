# SWC image analysis tutorial

## Setup

1. Install [uv](https://docs.astral.sh/uv/getting-started/installation/):

   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```

2. Create the environment (from this folder):

   ```bash
   uv sync
   ```

   This creates `.venv/` with Python ≥ 3.12 and all dependencies (including the dev group with `ipykernel`).

## Data

The tutorial uses an example two-photon recording from mouse visual cortex, published on Zenodo: [doi:10.5281/zenodo.24777082](https://doi.org/10.5281/zenodo.24777082) (CC-BY-4.0). The first cell of the notebook downloads it (2.5 GB) into `data/` on first run.

## Running the notebook

- **VS Code:** open `SWC_image_analysis_tutorial_2026.ipynb` and select the `.venv` kernel.
- **Jupyter Lab:**

  ```bash
  uv run --with jupyterlab jupyter lab
  ```

The notebook uses a CUDA or Apple Silicon (MPS) GPU if it finds one, otherwise the CPU.

## Running on Google Colab

Upload the notebook to Colab and choose a GPU runtime (Runtime → Change runtime type → T4 GPU). The data is downloaded into the Colab session, so it is downloaded again in each new session.
