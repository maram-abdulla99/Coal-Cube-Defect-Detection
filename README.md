# Coal Cube Detection Project

Lightweight repository for coal defect detection and quality classification using PyTorch models and a small Flask web app for demo and uploads.

## Repository overview

Root files:
- `coal_classified_defect.ipynb` — Notebook for defect classification exploration and results.
- `project2_coal.ipynb` — Project notebook with experiments.
- `Test_coal_model_via_camera.ipynb` — Notebook demonstrating running model against a camera stream.
- `Test_defect_classification.ipynb` — Notebook for testing defect classification flows.

`coal_detection_app/` — Web demo and supporting assets:
- `app.py` — Flask web app (development/demo entrypoint).
- `app_fixed.py` — Alternative or patched version of the app (use if `app.py` shows issues).
- `requirements.txt` — Python dependencies for the web app and model runtime.
- `models/` — Saved model weights (.pth files):
  - `coal_defect_classification_best.pth`
  - `coal_quality_model.pth`
- `static/` — CSS/JS and other static assets.
- `templates/` — Flask HTML templates (e.g. `index.html`).
- `uploads/` — Uploaded images by the web app (created at runtime).

## Quick start (Windows PowerShell)

Prerequisites:
- Python 3.8+ installed and on PATH.
- (Optional) GPU + CUDA if you plan to run large models — PyTorch should be installed with appropriate CUDA support.

1) Create and activate a virtual environment (from the repo root):
# Project for inspecting coal cubes for defects and classifying defects

This project was specially designed for the Scientific Foundation for the Care of Creators - Women's Sector (SFIC) to provide the coal cube production line (MY MOOD) with artificial intelligence technology to classify coal quality.

The system inspects images of coal cubes (uploaded or captured directly from a camera), decides whether a cube is intact, and—when defects are present—classifies them into the following categories: cracks, fractures, or surface deformities.

Why this project matters
- It helps automate quality control on charcoal cube production lines by excluding damaged cubes based on defect type.
- It reduces human inspection load and enables consistent, fast decisions on large production volumes.
- The models were trained using transfer learning on a custom dataset of intact and damaged coal cube images collected specifically for this project.

Core technologies
- Deep learning (PyTorch) for model training and inference
- Flask for the lightweight demo web application and image upload interface
- Camera integration for live capture and inspection (notebooks include examples)

Repository layout (important files)
- `coal_classified_defect.ipynb` — Notebook exploring defect classification and results.
- `detect quality of coal.ipynb` — Primary notebook for running the quality inspection pipeline (interactive).
- `Test_coal_model_via_camera.ipynb` — Example notebook demonstrating live camera inference.
- `Test_defect_classification.ipynb` — Notebook for testing defect classification routines.
- `coal_detection_app/` — Flask demo app and related assets:
  - `app.py` — Flask app (development/demo entrypoint).
  - `app_fixed.py` — Alternative or patched version of the app.
  - `requirements.txt` — Python dependencies for the web demo.
  - `models/` — Pretrained model weights (PyTorch `.pth` files):
    - `coal_defect_classification_best.pth`
    - `coal_quality_model.pth`
  - `static/` — CSS, JS, and other static assets used by the web UI.
  - `templates/` — Flask HTML templates (e.g., `index.html`).
  - `uploads/` — Directory where uploaded images are stored at runtime.

Quick start (Windows PowerShell)

Prerequisites
- Python 3.8 or newer
- Git (for pushing to GitHub)
- (Optional) GPU + CUDA if you plan to run inference or training with CUDA-enabled PyTorch

1) Create and activate a virtual environment (from the repo root):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2) Install dependencies for the web app:

```powershell
pip install --upgrade pip
pip install -r .\coal_detection_app\requirements.txt
# If PyTorch is not included in the requirements file, install an appropriate PyTorch build for your platform.
```

3) Run the Flask demo app (from the repo root or `coal_detection_app`):

```powershell
cd .\coal_detection_app
python app.py
```

Open http://127.0.0.1:5000 in your browser and use the upload or camera interface to test images.

Models

Pretrained model weights are stored in `coal_detection_app/models/` as PyTorch `.pth` files. When loading these weights in notebooks or the app, ensure the model class definition matches the saved state dict shape. Notebooks include example loading and preprocessing steps.

Example (minimal) model load snippet:

```python
import torch
# from your_model_module import YourModelClass  # replace with the actual model class
model = YourModelClass()
model.load_state_dict(torch.load('coal_detection_app/models/coal_quality_model.pth', map_location='cpu'))
model.eval()
```

Usage notes
- Use the `uploads/` folder for testing image uploads — the app writes files there at runtime.
- If you use live camera inference, check `Test_coal_model_via_camera.ipynb` for a sample pipeline.
- If you want to retrain or fine-tune models, open the notebooks and adapt the dataset paths and training hyperparameters.

Contributing and extending
- To contribute: fork the repository, create a feature branch, make changes, and open a pull request with a description and test steps.
- Suggested improvements:
  - Add automated tests and a CI workflow (GitHub Actions)
  - Containerize the app with a Dockerfile for reproducible deployment
  - Add clearer instructions for retraining and dataset format

License

This repository has no license file by default. If you want an explicit open-source license (for example, MIT), I can add one.

Author and acknowledgements

This project was prepared specifically for the Scientific Foundation for the Care of Creators - Women's Sector (SFIC) to supply the MY MOOD coal cube production line with AI-based quality classification. The dataset, training, and app were created to meet that objective.

How to push the updated README to GitHub (Windows PowerShell)

If your local folder is already a Git repo and connected to a GitHub remote, you can push the README update using the commands below. If you don't have a remote configured, create a repository on GitHub first and add it as `origin`.

```powershell
git add README.md
git commit -m "Update README: add SFIC project description and usage"
git push origin main
```

If your default branch is `master` or another name, replace `main` with that branch name. If push fails due to authentication, use a personal access token or configure GitHub CLI for authentication.

Contact / next steps

If you'd like, I can also:
- Add an MIT `LICENSE` file to the repo
- Create a small `requirements-notebooks.txt` listing packages used in the notebooks
- Add a Dockerfile and a GitHub Actions workflow for CI and deployment

Tell me which of those you'd like next or if you want me to proceed and push this README update to the repo for you.
