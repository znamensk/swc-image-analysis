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

3. Put the data file `SFTF_stack_00001.tif` in this folder, next to the notebook.

## Running the notebook

- **VS Code:** open `SWC_image_analysis_tutorial_2026.ipynb` and select the `.venv` kernel.
- **Jupyter Lab:**

  ```bash
  uv run --with jupyterlab jupyter lab
  ```

The notebook uses a CUDA or Apple Silicon (MPS) GPU if it finds one, otherwise the CPU.

## Running on Google Colab

Upload the notebook to Colab and put `SFTF_stack_00001.tif` in `MyDrive/image-analysis/` on your Google Drive. The first cell mounts Drive and finds the data there. Choose a GPU runtime (Runtime → Change runtime type → T4 GPU).
