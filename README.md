CalTriSAR: Anonymous Reproducibility Package
This repository contains the CalTriSAR implementation for tri-label image–text sarcasm detection. It includes model code, experiment configurations, command-line scripts, documentation, tests, reference records, and figure files.
Package contents
Path	Contents
src/caltrisar/	Python modules for the image–text model, low-rank adapters, task heads, residual paths, uncertainty gates, calibration, data loading, grouped splits, training, baselines, metrics, robustness checks, and statistical analysis.
configs/caltrisar.yaml	Main configuration for data paths, frozen backbone, architecture, optimization, calibration, statistics, robustness, and external evaluation.
configs/baselines.yaml	Baseline model configurations.
configs/ablations/	Configuration files for the full model and component ablations.
scripts/	Entry points for data auditing, fold creation, cross-validation training, baseline training, external evaluation, ablations, robustness checks, statistical analysis, figure generation, package validation, and file hashing.
data/README.md	Dataset preparation guidance and manifest requirements.
data/manifests/schema.json	Input manifest schema.
docs/PROTOCOL.md	Description of the analysis and evaluation protocol.
docs/RESULT_SCHEMA.md	Field definitions for output records.
docs/ANONYMITY_CHECKLIST.md	Anonymity checklist for repository review.
tests/	Tests for configuration, calibration selection, identity fallback, metrics, grouped splits, bounded residuals, and reference-record consistency.
artifacts/reference_records/	Manuscript-aligned tabular reference records.
artifacts/figures/	Included PNG and PDF figure files.
logs/	Manuscript-aligned reference transcripts.
REFERENCE_STATUS.md	Provenance and usage status of the included reference records and transcripts.
pyproject.toml and requirements-lock.txt	Python package metadata and dependency specifications.
Makefile	Shortcuts for package tasks.
.github/workflows/ci.yml	Continuous integration workflow.
PACKAGE_SHA256.txt	File checksum list.
CITATION.cff and LICENSE	Citation metadata and software license.


Reference material and data
The files under artifacts/reference_records/ and logs/ are manuscript-aligned reference material. They are not captured outputs from an executed training run. See REFERENCE_STATUS.md for their provenance and intended use.

Source datasets, source images and text, pretrained model weights, and trained checkpoints are not included. The package contains the manifest schema and preparation guidance needed to connect separately obtained data.
