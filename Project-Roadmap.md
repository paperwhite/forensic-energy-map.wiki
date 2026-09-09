# Project Roadmap

This roadmap reflects the current repository state and feasible next work. It does not claim pretrained models, production readiness, external benchmark results, or pixel-level localization performance.

## Current State

Implemented in the repository:

- Image-folder dataset loader for `real`/`fake` and GenImage-style `nature`/`ai` class folders.
- Toy dataset generator for local smoke tests.
- Patchwise spectral-energy teacher based on luminance residuals and local FFT power.
- Small PyTorch dual-head CNN that predicts a dense map and a binary synthetic-image logit.
- Training CLI with config-driven hyperparameters.
- Inference CLI that renders a heatmap image from a saved checkpoint.
- Unit tests covering dataset loading, teacher-map shape/range, and model forward output.
- Toy smoke-test config for a one-epoch local run.

Not currently implemented:

- Validation metrics beyond unit tests and toy smoke runs.
- Pretrained checkpoints.
- Model card.
- Dataset download or conversion tooling.
- Cross-generator benchmark automation.
- Post-processing robustness benchmark.
- Pixel-level localization metrics.
- Web demo or notebook demo.

## Near-Term Improvements

These are practical next steps for the current codebase:

- Add validation-loop support in `train.py`.
- Report AUROC, average precision, balanced accuracy, and calibration error for image-level classification.
- Save per-epoch metrics as JSON or CSV under `runs/`.
- Add a minimal GitHub Actions workflow for `pytest`, `ruff check`, and package build.
- Add a small README example image generated from the toy smoke run.
- Add a model card template that clearly states limitations before any checkpoint is published.

## Evaluation Work

Feasible evaluation additions:

- Keep generator-specific datasets separated instead of merging every synthetic source into one split.
- Train on one generator family and evaluate on held-out generator families.
- Test JPEG compression, resizing, blur, cropping, screenshots, and recompression as explicit perturbations.
- Track image-level metrics separately from map/localization metrics.

## Localization Work

The current training target is weakly supervised and does not use pixel-level ground-truth masks. To evaluate localization honestly:

- Build a synthetic local-edit dataset with known masks.
- Create real-image plus generated/inpainted-region composites.
- Measure pixel AUROC and IoU only on datasets with known masks.
- Compare the learned map against simple residual/FFT baselines.

## Possible Teacher Ablations

Useful ablations to test:

- Current high-pass residual plus FFT-power teacher.
- Spatial high-pass energy without FFT.
- Radial spectral-band features.
- Laplacian pyramid energy.
- Wavelet energy.
- Learned denoiser residuals.

## Longer-Term Ideas

These are plausible but should wait until the baseline has real validation results:

- Frequency-plus-RGB dual-stream model.
- Teacher ensemble combining multiple residual families.
- Lightweight demo app for uploading one image and visualizing the map.
- Published checkpoint only after cross-generator and perturbation testing.

## Scientific Caution

High-frequency energy is not unique to generated images. Camera pipelines, sharpening, demosaicing, JPEG compression, screenshots, resizing, and editing can all affect residual spectra. The project should be described as a research baseline until it has been evaluated on unseen generators and unseen post-processing conditions.
