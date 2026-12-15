# Who’s That Pokémon? — Team Project Guide

## Submission edition

At the user's explicit request, this branch keeps **three notebooks** in `notebooks/`:
the original `whos_that_pokemon.ipynb` and the independent professor-facing
`whos_that_pokemon_submission.ipynb`, plus `whos_that_pokemon_standalone.ipynb`.
This is an exception to the single-notebook rule
below; those phase/ownership instructions describe the original notebook.

The standalone edition starts with only its notebook in a working folder. Its added
bootstrap creates the three standard folders and downloads the required model/metadata
from public project revision `3480d46c6c92d8c753128f7e4f6db8ac4e20d894`, checking embedded
SHA-256 digests. Dataset images still use the pinned Hugging Face revision. Internet is
required on first use; completed, verified files are reused afterward. Keep both existing
notebooks unchanged when updating this edition, and preserve the same one-switch workflow.

Keep the original notebook unchanged when editing the submission edition. The submission
notebook has a sequential Run All workflow, no team-management narrative, and one training
switch: `SKIP_TRAINING = True` by default. It reloads the supplied checkpoint, verifies the
fixed metadata and saved test predictions, draws the results, and runs an image demo.
Missing dependencies/images are retrieved automatically. Setting the switch to `False`
trains a fresh head with the frozen encoder and saves a separate timestamped run in
`evaluation/`. Evaluation for a new run records its reason and does not tune on test data.
Keep all other folder and artifact-integrity rules below.

Both professor-facing notebooks implement the explanation/demo part of Phase 5 as a
compact Section 7: **7.1** prepares shared inference, **7.2** predicts a local image
(a validation example by default), and **7.3** displays a direct image-upload control.
Path and uploaded-byte inputs share the loaded model, deterministic preprocessing and
top-three display. Setup installs `ipywidgets` when missing. Run All finishes without
waiting for an upload; callbacks perform inference only when a file is selected. Uploads
do not alter the dataset or saved evaluation. PDF/HTML generation remains outside these
two editions, and the standalone bootstrap is unchanged.

Demo verification (2026-12-15): both default workflows passed in fresh local CPU Jupyter
kernels, including a standalone run starting with only its notebook in a temporary folder.
Path and in-memory predictions matched exactly. Actual widget callbacks, repeated uploads,
legacy dictionary payloads, empty selections and invalid-image handling passed using
validation images only. No full training or held-out test inference was performed. Colab
and browser-side widget rendering remain unverified.

The separate `evaluation/demo.html` is a compact browser demo, with upload/drop, all 1,013
embedded test images, preview and top-three scores. The test selector provides a Pokémon
filter, an image chooser, previous/next arrows and random selection within the filter.
It embeds the selected model
converted to ONNX and loads ONNX Runtime Web 1.22.0 from a CDN, so prediction requires
internet access for the runtime. No Python/server is needed and images stay in the browser.
Usage and limitations are in `evaluation/demo_README.md`. Neither submission notebook
contains HTML/PDF generation, and neither depends on this optional page.

Browser-demo checks (2026-12-15): the embedded ONNX model matched PyTorch top-1 on 20
validation images (maximum logit difference 0.000048). In Chromium, all 20 top-three
predictions agreed with the notebook, with maximum score difference below 0.000026.
Additional portrait, landscape, grayscale, opaque PNG and EXIF-rotated JPEG checks passed.
Upload, repeat selection, invalid input, drag/drop, responsive layout and blocked-runtime
recovery passed; network requests were limited to CDN runtime GETs. No test-set inference,
model training or notebook edits were involved.

The subsequent full-test-catalogue update (2026-12-15) checked every embedded test ID,
class label and original image byte against the fixed manifest. Browser checks covered
first/last samples, navigation boundaries, class filtering, filtered random selection and
upload recovery. A few fixed-model test-image inferences were performed specifically to
verify the user-requested test browser; no aggregate test evaluation was repeated, no
metrics files were changed and no tuning was performed. Model and preprocessing are
unchanged from the previously validated HTML demo.

Submission validation (2026-12-14): every default code cell executed successfully in a
fresh local CPU Jupyter kernel, including the charts and one-image demo. The saved
1,013-image test results were verified without repeating held-out inference. A temporary
two-epoch check on four training and four validation images verified the enabled training
branch, frozen encoder, head gradients, validation selection and exact checkpoint reload.
Temporary validation-image fixtures exercised new report generation, cache reuse, checksum
rejection and missing-image archive restoration. Full retraining and CUDA/Windows/Colab
execution were not performed. The original notebook and existing published artifacts were
preserved; the submission adds `evaluation/test_summary.png`.

Standalone validation (2026-12-14): every default cell passed in a fresh CPU Jupyter kernel
whose working folder initially contained only the standalone notebook. It fetched all 18
model/metadata files through public download URLs and restored all 6,901 manifest images,
then verified saved results, generated figures and completed the image demo. The existing
Python environment supplied the packages. Additional checks disabled download calls to
verify cached reuse, simulated an interrupted transfer to check retry/temporary-file cleanup,
and verified checksum rejection and preservation of conflicting existing files. Both older
notebooks and the repository's existing model/data/evaluation files remained unchanged.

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

Use these three folders only. Keep model files in `evaluation/` so evaluation and demonstration can reload them. Do not add separate training notebooks, source folders, model folders, or presentation folders. Do not commit downloaded datasets. At Person 2's explicit request, the four agreed Phase 3 checkpoints are versioned in `evaluation/` alongside their existing configurations/histories; their paths and SHA-256 hashes are in `evaluation/checkpoint_manifest.json`. Other experiment weights and release ZIPs stay ignored. This is the agreed exception to the earlier checkpoint-outside-Git policy.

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

Saved-model users obtain the four checkpoints and matching metadata by cloning/pulling the model-sharing branch (or main after merge), obtain images via Phase 1.1 if needed, then run **Phase 0 → 3.3**. The original baseline and both trial weights are also in Git, so saved comparison uses **Phase 0 → 3.4a → 3.4c**; 3.4b remains a training cell that protects existing runs and needs a new experiment prefix for retraining. The discarded optional-skip branch is not included. The selected-model release remains an optional backup.

## Phase 4 — Evaluate and plot

**Person 3 owns; Person 2 helps with loading.** Reload the selected checkpoint, mapping, and test manifest. Use validation data while developing evaluation; run final held-out evaluation after model selection. Report top-1 accuracy, macro-F1, per-class precision/recall/F1/support, and a most-frequent-training-class baseline. Top-3 accuracy is optional.

Save `test_metrics.json`, `per_class_metrics.csv`, `test_predictions.csv`, confusion matrix, learning curves from saved history, and correct/incorrect examples directly in `evaluation/`. Verify label alignment, explain common confusions and rare-class performance, and document any test rerun and its reason.

**Handoff:** verified metrics/figures, error examples, and limitations for Person 4. Do not invent results or tune against the test score.

Person 3's Phase 4 handoff is integrated in the shared notebook and `evaluation/`. The saved
held-out results cover 1,013 images across 150 classes: top-1 accuracy 79.37%, macro-F1
0.7907, and top-3 accuracy 92.20%. `test_metrics.json` records checkpoint/prediction
checksums and the saved evaluation environment. Run **Phase 0 → 4.1 → 4.3** to reload
and plot saved predictions without repeating inference; 4.2 performs inference and must
have a documented reason before any test rerun. Use validation while developing changes.

Integration verification (2026-12-14) checked notebook format/Python syntax, artifact
checksums, manifest/class alignment, all eight overall metrics and all 150 per-class rows.
Fresh Phase 0 → 4.1 loading and all 4.3 plotting cells passed locally; plots were regenerated
in temporary storage to preserve the original handoff files. A two-image validation
inference check passed. No training, downloads, or held-out test inference were repeated.
The full fresh-kernel workflow, Phase 5, CUDA, and Colab remain for final review.

The subsequent notebook recovery (2026-12-14) preserved local execution outputs,
including an additional 1,013-image test evaluation, and refreshed audit/split/evaluation
figures. The reason for that test rerun was not recorded. Its accuracy, macro-F1, and
top-3 accuracy agree with Person 3's original handoff; the current saved report captures
the rerun's environment, timing, prediction checksum, and slightly different loss.
Saved-artifact verification reconfirmed all eight overall metrics, all 150 per-class
rows, and checkpoint/data/prediction hashes without running inference again. The notebook
also retains the expected Phase 3.4b `FileExistsError` protecting existing trials.

## Phase 5 — Explain and demonstrate

**Person 4 owns; everyone contributes; Person 2 helps with inference.** Complete the notebook's problem, dataset, method, results, errors, limitations, references, and contributions. Use saved Phase 4 figures. Add a one-image demo that reloads the model without retraining and shows the predicted name, optionally with top-three scores. Scores are not guaranteed certainty; unfamiliar images may still receive a known-class prediction.

Export slides to `evaluation/` only if required. Silhouettes remain optional and need suitable silhouette data; full-image results do not establish silhouette performance.

The agreed presentation plan is a four-page landscape visual walkthrough PDF for the
professor's large screen, followed by the notebook's live image demo. Phase 5 Markdown
specifies the four pages: task/data, model pipeline, verified results, and errors/limitations
with references/contributions. Export the PDF to `evaluation/` (suggested filename:
`project_walkthrough.pdf`). The PDF and demo implementation remain pending.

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
- [x] Phase 4 — Evaluate and plot
- [ ] Phase 5 — Explain and demonstrate
- [ ] Phase 6 — Final review
