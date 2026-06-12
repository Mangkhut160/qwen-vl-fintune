# Qwen2.5-VL LoRA Finetuning

Training and dataset-preparation workflows for Qwen2.5-VL vision-language experiments, organized for quick reuse on local GPU or cloud GPU environments.

## Project Snapshot
- Task: supervised fine-tuning for image-text understanding with Qwen2.5-VL
- Training style: LoRA / PEFT
- Assets included: dataset preprocessing scripts, training launcher, sample manifests, and an exploratory notebook
- Typical use case: adapt a base Qwen2.5-VL model to a domain-specific visual QA or captioning dataset

## Workflow
1. Prepare image-text data with `prepare_dataset.py`
2. Organize train / validation JSON manifests
3. Launch LoRA fine-tuning with `run.sh` or `train_lora.py`
4. Inspect outputs and iterate on data quality, hyperparameters, and validation split design

## Repository Layout
- `train_lora.py`: main LoRA training entry point
- `run.sh`: example multi-GPU launch command
- `prepare_dataset.py`: dataset preprocessing pipeline
- `GetQwen.py`: helper script for model setup
- `dataset/`: sample dataset files and augmentation helpers
- `qwen.ipynb`: notebook for exploratory runs and checks
- `train_data.json` / `test_data.json`: example manifest files

## Quick Start
```bash
pip install -r requirement.txt
bash run.sh
```

Update the placeholder paths inside `run.sh` or pass explicit arguments to `train_lora.py` before starting a real run.

## Notes
This repository was flattened from an archive-style upload so the actual project files now live at the repository root instead of inside a nested directory.