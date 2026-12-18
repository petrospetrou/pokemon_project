# Who’s That Pokémon?

Identify a Pokémon from a full image using a pretrained **ViT-Tiny** encoder and an MLP
classifier. This submission supports **150 dataset classes** and includes the trained model,
fixed data splits, verified evaluation results, and image demos.

**Start here:** [the notebook](notebooks/whos_that_pokemon.ipynb). Run it from top to bottom;
no training is required by default.

## Requirements

- **Python 3.11 or newer** and a Jupyter kernel using the installed dependencies.
- **CPU is sufficient**; a GPU is optional.
- Internet for package installation and the first image download. The saved model and data
  metadata are included. After setup and image retrieval, the default notebook can run offline.
- All Python dependencies are listed in [requirements.txt](requirements.txt). The notebook
  also installs missing core dependencies from this file.

The saved configurations record the original training/evaluation versions. The final workflow
is checked on a local CPU environment; Windows, macOS, GPU and Colab execution are not claimed
as verified.

Final checks (2026-12-15): requirements installation and `pip check` passed; dependency
resolution also passed for Python 3.11. Run All passed in a fresh local CPU kernel from a
copy containing only the final project files and no downloaded images/cache. Upload callbacks
and a small optional-training/reload check passed. Full retraining was not repeated.

Split-procedure checks (2026-12-17): all eight combinations of existing/missing manifest,
mapping and exclusion files passed, reproducing the committed bytes without overwriting existing
records. Changed-input checks rejected inconsistent records before writing. Run All passed in a
fresh CPU kernel from a copy with no images/cache and all three split records removed. Saved
metrics were verified; inference checks used validation images. A two-epoch four-train/four-validation
fixture checked head gradients, frozen encoder weights, validation selection and exact reload;
upload checks covered both widget value formats, invalid images and empty input. Official
data/model/results/demo bytes were unchanged. Full training and held-out test inference were not
repeated for this change.

Development-workflow restoration checks (2026-12-17): the full 6,991-image source audit was
recomputed, matching the recorded summary, duplicate pairs/groups and available original
inventory fields. A fresh CPU Run All passed from a copy with no images/cache and missing split
records; the optional audit/experiment runs stayed skipped. Two-epoch four-train/four-validation
fixtures exercised the upstream pretrained initialization, baseline, both regularization trials,
fresh per-run loaders, independent reloads, comparison and protected winner adoption. The ordinary
single-run training path, checkpoint tie-breaking and upload callbacks also passed. Official
data/model/results/demo bytes were preserved. Full 45-epoch experiment training and held-out
test inference were not repeated; all model-inference checks used validation images.

## Install and open

Download the [main-branch ZIP](https://github.com/petrospetrou/pokemon_project/archive/refs/heads/main.zip)
and extract it, or clone the repository. Open a terminal in the extracted project folder,
where `requirements.txt` is located. These commands create an isolated environment, install
the dependencies, and register an explicit notebook kernel. Windows/Linux commands use
CPU PyTorch to avoid requiring a GPU installation.

**Windows — PowerShell:**

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install "torch>=2.6,<3" "torchvision>=0.21,<1" --index-url https://download.pytorch.org/whl/cpu
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m ipykernel install --prefix .venv --name pokemon-project --display-name "Pokemon Project"
.\.venv\Scripts\python.exe -m jupyter lab notebooks/whos_that_pokemon.ipynb
```

**Linux — terminal:**

```bash
python3 -m venv .venv
.venv/bin/python -m pip install --upgrade pip
.venv/bin/python -m pip install "torch>=2.6,<3" "torchvision>=0.21,<1" --index-url https://download.pytorch.org/whl/cpu
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m ipykernel install --prefix .venv --name pokemon-project --display-name "Pokemon Project"
.venv/bin/python -m jupyter lab notebooks/whos_that_pokemon.ipynb
```

**macOS — terminal:**

```bash
python3 -m venv .venv
.venv/bin/python -m pip install --upgrade pip
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m ipykernel install --prefix .venv --name pokemon-project --display-name "Pokemon Project"
.venv/bin/python -m jupyter lab notebooks/whos_that_pokemon.ipynb
```

If you already have a compatible PyTorch installation, keep it and skip the CPU-PyTorch
command. The remaining packages can be installed with `python -m pip install -r requirements.txt`
in that environment. Keep the three project folders together.

## Run All

Select the **Pokemon Project** kernel, then choose **Run → Run All Cells**. Leave this setting
in the training section at its default:

```python
SKIP_TRAINING = True
```

The notebook will prepare dependencies, retrieve missing images, verify the fixed splits and
checkpoint, display the recorded audit and an augmented training batch, load the trained model,
verify/display saved test results, draw the figures, predict
a random image from the full dataset, and display an upload control. It does not wait for an upload and does
not repeat full test evaluation when the saved predictions pass their checks.

The first image download retrieves about 66 MB of pinned source archives. Images and caches
stay in `data/` and are reused. Dataset sections **2.1–2.4** include the original split-generation
procedure: apply the recorded duplicate/label reviews and assign whole groups within each class
to 70/15/15 targets using seed 42. Existing split records are reused. If the manifest, class mapping
or exclusions file is missing, the notebook recreates it from the pinned archive listings and
committed audit/review records. Recreated manifest/mapping hashes must match the selected model,
and existing records must agree before any missing file is written. Existing files are never
overwritten; the recorded audit and human decisions remain required inputs.

## Try your own image

After Run All, use **7.2** to set a local image path, or **7.3** to upload a picture directly.
Both run fresh inference with the loaded model and show the image, predicted name and three
highest softmax scores. The upload control requires a live notebook kernel.

For a separate browser demo, download/open [evaluation/demo.html](evaluation/demo.html).
It includes the selected model and all **1,013 test images**, with class filtering, navigation,
random selection and upload. No Python or local server is needed; internet is required to load
the browser runtime. See [demo instructions](evaluation/demo_README.md). The file is about
43 MB because it contains the model and sample images.

## Optional training

Set `SKIP_TRAINING = False` and run the notebook again. This resets and trains the MLP head;
the pretrained encoder remains frozen. The best checkpoint is chosen using **validation
macro-F1**, with validation accuracy breaking ties. Test data is not used for model selection.

New model/configuration/history, evaluation and figure files receive a unique `submission_…_`
prefix in `evaluation/`. They are ignored by Git and do not overwrite the supplied model or
official results. A new model receives a fresh test evaluation with its reason recorded.
The HTML demo contains the fixed selected model and does not automatically adopt new runs.

## Original development workflow

The notebook includes executable code and explanations for the original work, alongside the
saved evidence. Run All defines the optional reproduction functions without calling them.

- **Dataset sections 2.8–2.13:** original source README/ZIP download, full 6,991-image inventory,
  corruption/dimension/colour/blankness checks, MD5 checks, plain/mirrored perceptual hashes,
  duplicate grouping, source class balance and review galleries. The recorded human decisions
  still determine exclusions; a computer rerun does not replace those judgements.
- **Model section 3.1:** deterministic validation preprocessing, batch-label alignment and a
  displayed augmented training batch.
- **Training sections 4.2–4.7:** forward/backward gradient probe, original baseline initialization
  from upstream pretrained weights, baseline training, dropout/weight-decay trials, independent
  validation reload checks, candidate comparison and selection of a winning artifact triple.
- **Training section 4.10:** six follow-up runs made after submission (label smoothing, stronger
  augmentation, cosine learning rate, a ViT-Small encoder, and ViT-Small with cosine), each
  selected on validation and then evaluated once on the test set, plus a ten-seed check of the
  cosine schedule. ViT-Small with cosine reaches 87.07% test accuracy and 0.8713 macro-F1. The
  submitted model and its results are unchanged.

To repeat the raw-image audit after its definitions, call:

```python
audit_run = reproduce_data_audit()
```

It reuses or downloads all original images and source statements, reproduces the recorded
summary/pair table, and saves new evidence under ignored `data/cache/development_audit_<timestamp>/`.
It never overwrites official audit, review or split records. ImageHash 4.3.2 is included in
`requirements.txt` for the original perceptual-hash computation.

To repeat the original model experiment after the training definitions, set the existing
`SKIP_TRAINING = False` and explicitly call:

```python
development_experiment = reproduce_training_comparison()
```

This separate experiment trains the original baseline (dropout 0.2, weight decay 0.0001, 15 epochs
without early stopping), then dropout 0.4 and weight-decay 0.01 alternatives with patience 4.
Each alternative changes one baseline setting and starts with a fresh head and the same frozen
encoder. It can take up to 45 training epochs, plus validation/reload checks. It may download
upstream pretrained weights. The ordinary Run All with `SKIP_TRAINING = False` still performs
only the single selected-setting run described above.

The experiment compares validation metrics, retains the baseline on an exact run tie, and
copies the winner into new `submission_…_comparison_selected_…` files. Candidate checkpoints,
histories, configurations, comparison and selection records stay directly in `evaluation/`
and are ignored by Git. It returns the chosen paths without changing the model used by the
remaining notebook cells. It does not evaluate the test split or replace the submitted model,
historical comparison or HTML demo. Fresh scores are new-run results; historical scores are
not claimed to repeat exactly across initialization order, devices or package versions.

## Results and files

The selected checkpoint achieved **79.37% test accuracy**, **0.7907 macro-F1** and **92.20%
top-3 accuracy** on 1,013 images across 150 classes. The majority-training-class baseline
achieved 0.99% accuracy. These are the saved results, checked against their recorded predictions.

| Location | Contents |
| --- | --- |
| `notebooks/whos_that_pokemon.ipynb` | The single complete notebook. |
| `data/` | Fixed manifest/mapping, audit and exclusion records; downloaded images/cache are ignored. |
| `evaluation/best_model.pt` | Selected checkpoint, including the frozen encoder and trained head. |
| `evaluation/model_config.json`, `training_history.csv`, `checkpoint_manifest.json` | Architecture/preprocessing/settings, history, and model/provenance hashes. |
| `evaluation/model_comparison.csv` | Historical validation comparison supporting model selection. |
| `evaluation/followup_comparison.csv`, `followup_seed_check.csv` | Follow-up runs made after submission with validation and test scores, and the ten-seed schedule check (notebook section 4.10). They do not change the selected model. |
| `evaluation/test_metrics.json`, `per_class_metrics.csv`, `test_predictions.csv` | Final scores, per-class results and sample-level predictions. |
| `evaluation/*.png` | Final learning curves, test summary, confusion matrices and error examples. |
| `evaluation/demo.html`, `demo_README.md` | Independent browser demo and usage instructions. |

Images originally came from the pinned
[Hugging Face dataset](https://huggingface.co/datasets/keremberke/pokemon-classification/tree/a0b014ffa0bf56b0a490676d298b3d73ca52b8d6).
The audit corrected the original splits and excluded 90 files, leaving 4,832 training,
1,056 validation and 1,013 test images. Related duplicate groups stay within one split.

The model always chooses one of its 150 supported names, even for unfamiliar images. Softmax
scores are not calibrated certainty. Independent-source and silhouette performance are unverified.
References and limitations are explained in the notebook. The pretrained-weight licence is
retained in [evaluation/pretrained_encoder_LICENSE.txt](evaluation/pretrained_encoder_LICENSE.txt).

## Preserved development versions

The complete development record is preserved in the archives below:

- [Team development archive](https://github.com/petrospetrou/pokemon_project/tree/archive/team-development):
  original phased notebook, full presentation/PDF export code and artifacts, training trials and checkpoints.
- [Submission variants archive](https://github.com/petrospetrou/pokemon_project/tree/archive/submission-variants):
  the original, submission and standalone notebooks before this cleanup, plus all experiment artifacts.
- [Selected-model backup release](https://github.com/petrospetrou/pokemon_project/releases/tag/phase3-vit-tiny-v1).

Use the main branch for assessment; the archives preserve the development record and the
standalone notebook for notebook-only sharing.
