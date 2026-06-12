# qwen-vl-fintune

LoRA fine-tuning and dataset-preparation scripts for Qwen2.5-VL vision-language experiments.

## Included in this repository
- `qwen-vl-fintune/train_lora.py`: main training script
- `qwen-vl-fintune/run.sh`: example launch command
- `qwen-vl-fintune/prepare_dataset.py`: dataset preprocessing
- `qwen-vl-fintune/dataset/`: example data files and helpers
- `qwen-vl-fintune/qwen.ipynb`: exploration notebook

## Notes
This project prepares image-text data, trains a LoRA adapter, and stores example manifests for Qwen2.5-VL fine-tuning.
The macOS archive artifacts (`__MACOSX`) have been removed so the repository homepage shows the real project entry points first.