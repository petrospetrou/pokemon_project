# Who’s That Pokémon? — Team Project Guide

## Project

Build a model that identifies a Pokémon from a full image. A pretrained Vision Transformer (ViT) extracts visual features, and an MLP classification head predicts a name from the dataset's classes.

- **People:** Person 1 — Data; Person 2 — Model training; Person 3 — Evaluation; Person 4 — Presentation.
- **Timeline:** 10 days from the agreed start date.
- **Environment:** Local Jupyter preferred; free Google Colab GPU as a fallback.
- **Scope:** Full images first. Silhouette recognition is optional after the core work is complete.
- **Dataset (accepted with corrections in Phase 1):** https://huggingface.co/datasets/keremberke/pokemon-classification, revision `a0b014ffa0bf56b0a490676d298b3d73ca52b8d6`

The Phase 1 audit verified 6,991 images in 150 classes (not the 110 shown on the dataset page). The published splits are not used because they divide the classes almost alphabetically; Phase 2 built new stratified 70/15/15 splits over all 150 classes (4,832 train / 1,056 validation / 1,013 test images after 90 documented exclusions) and keeps duplicate groups together. Images are stored as `data/images/<class name>/<file>`; only the `split` column of `data/split_manifest.csv` says which split an image belongs to. Details are in the notebook's Phase 1 audit summary and Phase 2 decision table, `data/audit_summary.json`, and `data/split_decisions.json`. Supported Pokémon names come from these verified classes, not every existing Pokémon. Team names, exact deadline, local GPU specifications, and course requirements remain to be confirmed.

## Simple structure

| Location | What goes here |
| --- | --- |
| `AGENTS.md` | This guide |
| `notebooks/whos_that_pokemon.ipynb` | The single shared notebook, containing every phase |
| `data/` | Downloaded images/cache, audit notes, split manifest, and class mapping |
| `evaluation/` | Checkpoint/configuration, training history, predictions, metrics, plots, and any exported slides |

Use these three folders only. Keep model files in `evaluation/` so evaluation and demonstration can reload them. Do not add separate training notebooks, source folders, model folders, or presentation folders. Do not commit large datasets/checkpoints to Git; document how teammates obtain them.

## Phases and ownership

These phase numbers match the headings in the notebook.

| Phase | Main owner | Support | Work and handoff | Days |
| --- | --- | --- | --- | --- |
| 0 — Shared setup | Person 2 | Everyone | Common imports, paths, settings, seeds, device, and helper definitions | 1; maintain throughout |
| 1 — Inspect and approve data | Person 1 | Person 3 | Audit source, images, labels, balance, and duplicates; record the dataset decision | 1–2 |
| 2 — Prepare data | Person 1 | Person 2 | Finalize splits, class mapping, transforms, and loaders | 2–3 |
| 3 — Build and train | Person 2 | Person 1 | Train frozen pretrained ViT + MLP; select checkpoint using validation; save model/config/history | 3–6 |
| 4 — Evaluate and plot | Person 3 | Person 2 | Reload model, compute held-out test metrics, save predictions and figures | 7–8 |
| 5 — Explain and demonstrate | Person 4 | Everyone | Explain the project and findings; assemble a demo and any required slides | 8–9 |
| 6 — Final review | Everyone | Each checks their section | Fresh-kernel checks, artifact reload, rehearsal, references, contributions | 9–10 |

Person 3 should prepare evaluation code earlier using validation data. Person 4 starts the narrative on Day 1 and adds verified results later. The table gives handoff targets, not a requirement to wait before starting.

## Working in one notebook

1. Run Phase 0 on every fresh kernel. Put common imports, configuration, and reusable function definitions here.
2. Add your implementation in your assigned phase, with short Markdown explanations above it.
3. Keep downloads, training, and evaluation inside their own phases; do not trigger them from shared setup.
4. Save outputs to disk. Notebook variables do not transfer between teammates or Colab sessions.
5. For full reproduction, run the implemented phases in order. Evaluation/demo must also support running Phase 0 followed by their own saved-artifact loading cells, without retraining.
6. Coordinate edits to avoid conflicting notebook copies. Each owner records the files produced, required cells, and unfinished work before handing off.

Ownership is responsibility, not isolation. Everyone should understand the dataset split, architecture, key results, and limitations.

## Phase 0 — Shared setup

**Person 2 maintains; everyone contributes.** Keep installation guidance, imports, relative paths, seed, device selection, shared settings, and reusable helpers here. Add model construction and saved-model loading functions here so evaluation/demo can rebuild the model without running training.

Phase 0 implements shared imports, paths, seeds, device selection, experiment settings, and reusable data/model helpers, including saved-model loading. Tested local package versions are recorded in the notebook and captured in saved model configurations. Dataset approval, training, and evaluation remain in their assigned phases. In Colab, mount/copy the project, set the root override, and save important outputs to persistent storage before the session ends. Free GPU access is not guaranteed; CUDA execution and Colab remain unverified.

## Phase 1 — Inspect and approve data

**Person 1 owns; Person 3 reviews leakage checks.** Verify source/revision, usage terms, actual class/split counts, labels, image quality, corruption, and class balance. Inspect exact and near-duplicates across splits, including augmented versions of the same original. Save audit notes/figures in `data/`. Record acceptance, corrections, or a proposed replacement; do not silently change the dataset.

**Handoff:** accepted dataset, audit summary, known issues, and data access instructions.

## Phase 2 — Prepare data

**Person 1 owns; Person 2 agrees on preprocessing.** Prefer provided splits if they pass the audit; otherwise document corrections and keep related images together. Stratify where feasible. Save `data/split_manifest.csv` and `data/class_to_idx.json`. Use stable IDs and contiguous integer labels. Document changes after experiments begin and rerun affected work.

Use training augmentation only for training. Evaluation/demo preprocessing must be deterministic and match the pretrained encoder's requirements. Put reusable transform/loader definitions in Phase 0 and call them here.

**Handoff:** stable splits, mapping, data location, preprocessing configuration, and loaders that can be recreated from saved files.

## Phase 3 — Build and train

**Person 2 owns; Person 1 supports data integration.** Start with a manageable pretrained ViT, freeze the encoder, and train an MLP: linear → activation → dropout → class logits. Keep the frozen encoder in evaluation mode. Use cross-entropy on raw logits. Select the checkpoint by validation macro-F1, with accuracy as a secondary metric. Never tune using test results.

Save `evaluation/best_model.pt`, `evaluation/model_config.json`, and `evaluation/training_history.csv`. Record encoder/checkpoint ID, MLP shape, preprocessing, class order, settings, seed, and package versions. Verify model reload. Partial fine-tuning is optional if time and compute allow.

**Handoff:** selected model/config/history and precise loading instructions for Persons 3 and 4.

Phase 3 code is implemented in notebook cells 3.1–3.3, with reusable epoch-metric and data-provenance helpers in Phase 0. Run Phase 0 → 3.1 → 3.2 → 3.3; existing Phase 2 files are loaded without rerunning the audit/split assignment. Cell 3.1 downloads pretrained weights on first use; 3.2 trains only the head and saves validation-selected artifacts; 3.3 also works directly after Phase 0 to verify a saved run without retraining. Existing artifacts are protected unless `ALLOW_TRAINING_OVERWRITE` is explicitly enabled after archiving a previous run. Person 2 completed the 15-epoch CPU baseline: epoch 12 was selected with validation accuracy 0.798295 and macro-F1 0.791215 on 1,056 images; reload matched in the training session. Optional block 3.4 compares dropout 0.4 and weight decay 0.01 in separate fresh-head trials, with validation-only selection and early stopping. It archives the baseline, saves separate trial triples, and adopts the reviewed winner at the standard paths only in 3.4d. Person 2 completed both 15-epoch trials and verified their reloads in 3.4c. Weight decay 0.01 won at epoch 12 with validation accuracy 0.802083 and macro-F1 0.794710, a modest single-seed gain over the baseline. Dropout 0.4 gave validation accuracy 0.799242 and macro-F1 0.791636 at epoch 11. Overfitting remains. Cell 3.4d adopted the winning triple at the standard paths. On 2026-12-10, Phase 0 → 3.3 ran independently in a fresh Python process with network access blocked and reproduced validation loss 0.834228, accuracy 0.802083 and macro-F1 0.794710 on all 1,056 images. The notebook was reconciled with the saved editor copy without changing code; teammate Jupyter verification, held-out evaluation and artifact sharing remain pending. Phase 3 remains unchecked pending the final handoff and independent verification. After training, share the ignored checkpoint outside Git alongside its matching configuration/history and record the actual access location in the notebook handoff.

## Phase 4 — Evaluate and plot

**Person 3 owns; Person 2 helps with loading.** Reload the selected checkpoint, mapping, and test manifest. Use validation data while developing evaluation; run final held-out evaluation after model selection. Report top-1 accuracy, macro-F1, per-class precision/recall/F1/support, and a most-frequent-training-class baseline. Top-3 accuracy is optional.

Save `test_metrics.json`, `per_class_metrics.csv`, `test_predictions.csv`, confusion matrix, learning curves from saved history, and correct/incorrect examples directly in `evaluation/`. Verify label alignment, explain common confusions and rare-class performance, and document any test rerun and its reason.

**Handoff:** verified metrics/figures, error examples, and limitations for Person 4. Do not invent results or tune against the test score.

## Phase 5 — Explain and demonstrate

**Person 4 owns; everyone contributes; Person 2 helps with inference.** Complete the notebook's problem, dataset, method, results, errors, limitations, references, and contributions. Use saved Phase 4 figures. Add a one-image demo that reloads the model without retraining and shows the predicted name, optionally with top-three scores. Scores are not guaranteed certainty; unfamiliar images may still receive a known-class prediction.

Export slides to `evaluation/` only if required. Silhouettes remain optional and need suitable silhouette data; full-image results do not establish silhouette performance.

**Handoff:** presentation narrative, working demo, and any required exported slides.

## Phase 6 — Final review

**Everyone owns.** Each member verifies their phase. Run the implemented workflow from a fresh kernel. Separately test Phase 0 → Phase 4 and Phase 0 → Phase 5 without retraining. Verify saved metrics, access to data/model files, version notes, references, contributions, and the final presentation. Record unresolved issues honestly.

## Definition of done

- [ ] Audited data, stable splits, shared class mapping.
- [ ] Trained pretrained ViT + MLP and reloadable checkpoint/configuration.
- [ ] Verified test results, predictions, plots, and error analysis.
- [ ] One clearly divided notebook with shared setup and a no-retraining demo.
- [ ] Narrative, limitations, references, and contributions complete.
- [ ] Fresh-kernel workflow and artifact access checked by the team.

## Instructions for coding assistants

Preserve the three-folder structure and single notebook. Work within the requested phase and keep common definitions in Phase 0. Do not add a web app or extra project folders without a request. Never fabricate results or train/download merely to fill a template. Validate notebook format and Python syntax for template changes; use small data/model checks once implementation begins.

## Phase checklist

- [x] Phase 0 — Shared setup
- [x] Phase 1 — Inspect and approve data
- [x] Phase 2 — Prepare data
- [ ] Phase 3 — Build and train
- [ ] Phase 4 — Evaluate and plot
- [ ] Phase 5 — Explain and demonstrate
- [ ] Phase 6 — Final review
