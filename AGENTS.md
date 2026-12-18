# Who’s That Pokémon? — Submission Guide

## Purpose and layout

The main branch is the final project submission. Keep exactly one notebook:
`notebooks/whos_that_pokemon.ipynb`. It contains the complete explanation, reproducible
workflow, evaluation and image demos. Keep the three project folders `notebooks/`,
`data/` and `evaluation/`; no separate source, model, app or presentation folders.

`README.md` is the entry point. `requirements.txt` lists Python dependencies, including
JupyterLab, the kernel and upload controls. Keep the notebook's automatic missing-package
installation aligned with this file. Do not add extra execution switches: the only user
training switch is `SKIP_TRAINING`, which defaults to `True`.

Keep the original dataset-audit and baseline/regularization experiment procedures visible as
documented executable notebook functions. `reproduce_data_audit()` writes new evidence under
ignored `data/cache/`; `reproduce_training_comparison()` writes separate `submission_…_` runs.
Run All defines these optional functions and displays historical evidence without calling them.
The ordinary `SKIP_TRAINING = False` path still trains one head with the selected settings.

## Data and model invariants

- Use `keremberke/pokemon-classification`, revision
  `a0b014ffa0bf56b0a490676d298b3d73ca52b8d6`, with the committed corrected splits.
- Retain 150 classes and 6,901 images: 4,832 train / 1,056 validation / 1,013 test.
  The 90 exclusions and grouped-duplicate decisions remain recorded in `data/`.
- Images are `data/images/<class>/<file>`; only the manifest assigns splits. Preserve
  contiguous class indices, stable sample IDs and duplicate-group split boundaries.
- Do not silently rewrite audit, split, mapping or exclusion records. Several metadata
  files are fingerprinted in the selected configuration.
- `evaluation/best_model.pt` is the sole versioned checkpoint. Preserve its matching
  `model_config.json`, `training_history.csv`, and `checkpoint_manifest.json`.
- The checkpoint includes the frozen pretrained ViT encoder and trained MLP. Keep the
  encoder frozen and in evaluation mode. Train with cross-entropy on raw logits.
- Select new checkpoints using validation macro-F1, then validation accuracy, retaining
  the earliest exact tie. Never tune using test results.

## Execution and outputs

Run All must finish from a fresh kernel without manual cell selection. The default loads
and verifies saved artifacts, displays evaluation/figures, predicts a validation example,
and displays upload controls without waiting for input. Missing images come from pinned
source archives. Downloaded images, caches, virtual environments and optional training
runs stay ignored by Git.

`SKIP_TRAINING = False` resets the head, keeps the encoder fixed, and saves a unique
`submission_…_` run in `evaluation/`. Never overwrite official model/results. New-run
evaluation records its reason and environment. Document any further test rerun honestly.

Keep the small historical `evaluation/model_comparison.csv` as validation-selection
context. Official metrics, per-class results, predictions and final figures remain directly
in `evaluation/`. Do not fabricate scores or present demo outputs as a new benchmark.

`evaluation/followup_comparison.csv` records six runs made after submission (notebook section
4.10). Each was selected on validation and then evaluated once on the test set on 2026-12-18;
`evaluation/followup_seed_check.csv` holds the ten-seed, validation-only check of the cosine
schedule on cached features. Their checkpoints are not versioned and the official checkpoint is
unchanged. Do not tune further against these test scores.

`evaluation/demo.html` is the optional browser-only demo with all 1,013 test images,
filtering/navigation, upload, and an embedded ONNX copy of the selected model. Its runtime
loads from a CDN. Uploaded images stay in the browser. Instructions and browser-validation
notes are in `evaluation/demo_README.md`. Keep generation code out of the main notebook.

## Preserved development history

Do not rewrite Git history or delete the archive branches:

- `archive/team-development` at `7ba9043374bd73247928c67fb688f384742ee015` preserves the
  complete phased notebook, full presentation code/PDF/HTML and trial artifacts.
- `archive/submission-variants` at `2d0a8bdc8ee2b4cd3e49b46b3854ce1d63cc3368` preserves
  all three earlier notebooks, the standalone version, and experiment artifacts.
- The optional selected-model backup remains at the `phase3-vit-tiny-v1` GitHub release.
  The previous ignored local ZIP is retained in `data/cache/development-backup/`.

The metadata in `checkpoint_manifest.json` records these archive commits. Archive
standalone notebooks retain their immutable download revision and must remain usable.

## Validation

Validate notebook format/Python syntax after edits. For workflow changes, execute Run All
in a fresh kernel from a copy of the final project with no downloaded images/cache. Check
that model/provenance hashes and all saved metrics still agree. Use validation images for
inference development. Check the optional training path on a small train/validation fixture
and verify reload, frozen encoder weights and separation from official artifacts.

Browser checks must cover upload/invalid input and compare predictions/preprocessing with
the notebook. Test browsing is for inspecting the fixed model; record the reason for any
verification inference on test images. No full held-out metrics need repeating for cleanup.

Cleanup verification (2026-12-15) passed: requirements installed, `pip check` reported no
broken dependencies, Python 3.11 dependency resolution succeeded, and the named kernel
registration/JupyterLab entry point were checked. A fresh copy of the final tracked tree,
with one notebook/checkpoint and no images/cache, completed Run All and upload checks in
a fresh CPU kernel. Two-epoch training on four train/four validation images checked head
gradients, frozen encoder weights, validation selection and exact reload; new evaluation/cache
paths used validation fixtures only. Official data/model/results and HTML bytes are unchanged.
Full training, held-out test inference and other platforms were not rerun for cleanup.

A wording-only update of two `main` commit messages was explicitly approved on 2026-12-15. Archive commits and all functional notebook/model/data/demo files were preserved. The general restriction on further unapproved history rewrites still applies.
