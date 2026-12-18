# Who’s That Pokémon?

Identify a Pokémon from a full image using a pretrained **ViT-Tiny** encoder and an MLP classifier. The project supports **150 Pokémon classes** and includes the trained model, fixed dataset splits, evaluation results and interactive image demos.

## Requirements

- **Python 3.11 or newer** with a Jupyter kernel.
- **CPU is sufficient**; a GPU is optional.
- Internet access for dependency installation and the initial dataset download (approximately 66 MB).
- Python dependencies are listed in [requirements.txt](requirements.txt).

The trained model and dataset metadata are included. After setup and image retrieval, the default notebook workflow can run offline.

The notebook has been verified in a fresh local CPU environment, including dataset split regeneration, saved evaluation metrics, image uploads and small-scale training checks.

## Install and open

Download the [main-branch ZIP](https://github.com/petrospetrou/pokemon_project/archive/refs/heads/main.zip) and extract it, or clone the repository.

Open a terminal in the project folder containing `requirements.txt`. The following commands create an isolated environment, install dependencies and register a dedicated Jupyter kernel.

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

The Windows and Linux commands install CPU-only PyTorch. If you already have a compatible PyTorch installation, you can keep it and install the remaining dependencies in your existing environment.

Keep the `notebooks/`, `data/` and `evaluation/` folders together.

## Run All

Select the **Pokemon Project** kernel and choose **Run → Run All Cells**.

Leave the following setting in the training section at its default:

```python
SKIP_TRAINING = True
```

The notebook will:

1. Prepare dependencies and retrieve missing dataset images.
2. Verify the fixed dataset splits and model checkpoint.
3. Display the dataset audit and an augmented training batch.
4. Load the trained model.
5. Verify and display the saved test results and evaluation figures.
6. Predict a random image from the full dataset.
7. Display an interactive image upload control.

The notebook does not wait for an upload or repeat full test evaluation when the saved predictions pass verification.

Downloaded images and caches are stored in `data/` and reused on subsequent runs.

### Dataset split regeneration

The notebook reuses the fixed dataset splits by default. If any split record is missing, sections **2.1–2.4** recreate it using the original group-aware 70/15/15 splitting procedure, seed 42 and committed audit/review records.

## Try your own image

After running the notebook, use either:

- **Section 7.2:** Provide a local image path.
- **Section 7.3:** Upload an image directly through the interactive widget.

Both options perform fresh inference and display the image, predicted Pokémon name and three highest softmax scores.

The upload widget requires a live notebook kernel.

### Browser demo

For a standalone demonstration, download and open [evaluation/demo.html](evaluation/demo.html).

The browser demo includes:

- The selected trained model.
- All **1,013 test images**.
- Class filtering and image navigation.
- Random image selection.
- Custom image uploads and predictions.

No Python installation or local server is required. Internet access is needed to load the browser runtime.

See the [demo instructions](evaluation/demo_README.md) for further details.

## Results

The submitted ViT-Tiny model was evaluated on a held-out test set containing **1,013 images across 150 classes**.

| Metric | Result |
| --- | ---: |
| Test accuracy | **79.37%** |
| Top-3 accuracy | **92.20%** |
| Macro-F1 | **0.7907** |
| Macro-precision | 0.8323 |
| Macro-recall | 0.7921 |
| Weighted F1 | 0.7916 |
| Majority-class baseline accuracy | 0.99% |

These results are stored in [test_metrics.json](evaluation/test_metrics.json) and verified against the recorded sample-level predictions.

The selected checkpoint was chosen using validation macro-F1, with validation accuracy breaking ties. The test set was not used for original model selection.

### Learning curves

![Training and validation learning curves](evaluation/learning_curves.png)

### Test performance

![Test performance summary](evaluation/test_summary.png)

### Prediction examples

![Example model predictions](evaluation/prediction_examples.png)

Additional evaluation figures, confusion matrices and per-class metrics are available in the `evaluation/` folder.

## Optional training

To train a new classifier, change the training setting to:

```python
SKIP_TRAINING = False
```

Then run the notebook again.

This resets and trains the MLP classification head while keeping the pretrained ViT-Tiny encoder frozen. The best checkpoint is selected using validation macro-F1, with validation accuracy breaking ties.

New checkpoints, configurations, training histories, evaluation results and figures receive a unique `submission_…_` prefix in `evaluation/`. These files are ignored by Git and do not overwrite the supplied model or official results.

A newly trained model receives a fresh test evaluation. The reason for the evaluation is recorded.

The standalone HTML demo continues to use the original selected model and does not automatically adopt newly trained checkpoints.

## Original development workflow

The notebook preserves the original development methodology alongside the saved results. Optional reproduction functions are defined during Run All but are not executed automatically.

### Dataset audit

Sections **2.8–2.13** contain the original dataset investigation, including:

- Inventory of all 6,991 source images.
- Image corruption, dimensions, colour and blankness checks.
- Exact duplicate detection using MD5.
- Perceptual hashing of original and mirrored images.
- Duplicate grouping and class distribution analysis.
- Image review galleries.

To reproduce the original audit, run the following after the relevant function definitions:

```python
audit_run = reproduce_data_audit()
```

The function retrieves or reuses the original source images and reproduces the recorded audit summary and duplicate-pair table.

New audit evidence is saved under:

```text
data/cache/development_audit_<timestamp>/
```

Official audit, review and split records are not overwritten. Recorded human review decisions remain necessary for determining exclusions.

### Model development and training experiments

Section **3.1** covers validation preprocessing, batch-label alignment and training augmentation.

Sections **4.2–4.7** contain the original training methodology, including gradient checks, pretrained encoder initialization, baseline training, regularization experiments, independent checkpoint reloads and validation-based model selection.

To reproduce the original training comparison, set `SKIP_TRAINING = False` and explicitly call:

```python
development_experiment = reproduce_training_comparison()
```

The experiment compares three configurations:

| Configuration | Dropout | Weight decay |
| --- | ---: | ---: |
| Original baseline | 0.2 | 0.0001 |
| Increased dropout | 0.4 | 0.0001 |
| Increased weight decay | 0.2 | 0.01 |

The baseline trains for 15 epochs without early stopping. The two regularization alternatives use early stopping with patience 4.

Each configuration starts with a fresh classification head and the same frozen pretrained encoder. The complete comparison can require up to 45 training epochs, plus validation and checkpoint reload checks.

The winning configuration is selected using validation metrics and saved separately. The baseline is retained on an exact run tie.

This experiment does not evaluate the test set, replace the submitted model or change the historical comparison and browser demo.

Historical results are not guaranteed to repeat exactly across devices, initialization order or package versions.

## Post-submission experiments

Following the original submission, six additional experiments investigated improvements to the training configuration and encoder architecture.

| Configuration | Test accuracy | Macro-F1 |
| --- | ---: | ---: |
| ViT-Tiny baseline rerun | 78.58% | 0.7817 |
| ViT-Tiny + label smoothing | 77.79% | 0.7737 |
| ViT-Tiny + stronger augmentation | 80.26% | 0.8002 |
| ViT-Tiny + cosine learning rate | 81.64% | 0.8152 |
| ViT-Small | 86.28% | 0.8631 |
| **ViT-Small + cosine learning rate** | **87.07%** | **0.8713** |

The best-performing follow-up configuration achieved:

- **87.07% test accuracy**
- **95.76% top-3 accuracy**
- **0.8713 macro-F1**
- **7.70 percentage points higher accuracy** than the submitted ViT-Tiny model.

Each follow-up checkpoint was selected using validation metrics before being evaluated on the test set.

A ten-seed validation comparison also investigated the consistency of cosine learning-rate scheduling.

Further details are available in notebook section **4.10** and the following files:

- [Follow-up experiment comparison](evaluation/followup_comparison.csv)
- [Ten-seed comparison](evaluation/followup_seed_check.csv)
- [Project walkthrough](evaluation/Project%20Walkthrough.pdf)

These experiments are separate from the original submission. The supplied ViT-Tiny checkpoint, official evaluation results and browser demo remain unchanged. Follow-up model checkpoints are not included in the repository.

## Dataset

Images originate from the pinned [Hugging Face Pokémon classification dataset](https://huggingface.co/datasets/keremberke/pokemon-classification/tree/a0b014ffa0bf56b0a490676d298b3d73ca52b8d6).

The original dataset contained 6,991 images. Following the dataset audit and review process, 90 images were excluded, leaving 6,901 images across 150 classes.

| Split | Images |
| --- | ---: |
| Training | 4,832 |
| Validation | 1,056 |
| Test | 1,013 |
| **Total** | **6,901** |

The dataset was divided using a class-aware, group-based splitting procedure with 70/15/15 targets and seed 42. Related duplicate images remain within the same split to reduce data leakage.

The fixed manifest, class mapping, audit records and exclusion decisions are included in `data/`.

## Repository contents

| Location | Contents |
| --- | --- |
| `notebooks/whos_that_pokemon.ipynb` | Complete project notebook, including development methodology, training, evaluation and demonstrations. |
| `data/` | Fixed dataset manifest, class mapping, audit and exclusion records. |
| `evaluation/best_model.pt` | Selected ViT-Tiny checkpoint containing the frozen encoder and trained classifier. |
| `evaluation/model_config.json` | Model architecture, preprocessing and training configuration. |
| `evaluation/checkpoint_manifest.json` | Checkpoint fingerprints and provenance. |
| `evaluation/training_history.csv` | Selected model's training history. |
| `evaluation/model_comparison.csv` | Original validation-based model comparison. |
| `evaluation/test_metrics.json` | Official test evaluation results. |
| `evaluation/test_predictions.csv` | Sample-level test predictions. |
| `evaluation/per_class_metrics.csv` | Per-class precision, recall, F1 and support. |
| `evaluation/followup_comparison.csv` | Post-submission experiment results. |
| `evaluation/followup_seed_check.csv` | Ten-seed learning-rate schedule comparison. |
| `evaluation/*.png` | Learning curves, confusion matrices, performance summaries and prediction examples. |
| `evaluation/demo.html` | Standalone interactive browser demo. |
| `evaluation/demo_README.md` | Browser demo instructions. |
| `evaluation/Project Walkthrough.pdf` | Project walkthrough and experiment results. |
| `requirements.txt` | Python dependencies. |

Downloaded images, caches and newly generated training artifacts are excluded from Git.

## Limitations

- The model supports 150 dataset classes and always predicts one of those classes, even when given an unfamiliar or unrelated image.
- The model was developed for full Pokémon images. Silhouette recognition has not been verified.
- Performance on independent external datasets has not been established.
- The reported test results apply to the fixed, audited dataset split.

## Preserved development versions

The original development history and submission variants are preserved in the following archives:

- [Team development archive](https://github.com/petrospetrou/pokemon_project/tree/archive/team-development) — Original phased notebook, presentation and PDF export artifacts, training trials and checkpoints.
- [Submission variants archive](https://github.com/petrospetrou/pokemon_project/tree/archive/submission-variants) — Original, submission and standalone notebooks before repository cleanup, alongside experiment artifacts.
- [Selected-model backup release](https://github.com/petrospetrou/pokemon_project/releases/tag/phase3-vit-tiny-v1) — Backup of the selected model.
