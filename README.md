# Qwen2.5-VL LoRA Finetuning

<p align="right">
  <a href="#english">English</a> | <a href="#chinese">中文</a>
</p>

<a id="english"></a>
<details open>
<summary><strong>English</strong></summary>

## Overview
Training and dataset-preparation workflows for Qwen2.5-VL vision-language experiments, organized for quick reuse on local GPU or cloud GPU environments.

## Highlights
- Focuses on supervised fine-tuning for image-text understanding with Qwen2.5-VL.
- Uses a LoRA / PEFT style training setup.
- Includes dataset preprocessing scripts, training launchers, sample manifests, and an exploratory notebook.
- Fits common workflows where a base Qwen2.5-VL model is adapted to a domain-specific visual QA or captioning dataset.

## Repository Layout
- `train_lora.py`: main LoRA training entry point.
- `run.sh`: example multi-GPU launch command.
- `prepare_dataset.py`: dataset preprocessing pipeline.
- `GetQwen.py`: helper script for model setup.
- `dataset/`: sample dataset files and augmentation helpers.
- `qwen.ipynb`: notebook for exploratory runs and checks.
- `train_data.json` / `test_data.json`: example manifest files.

## Getting Started
```bash
pip install -r requirement.txt
bash run.sh
```

Update the placeholder paths inside `run.sh` or pass explicit arguments to `train_lora.py` before starting a real run.

</details>

<a id="chinese"></a>
<details>
<summary><strong>中文</strong></summary>

## 项目简介
这是一个面向 Qwen2.5-VL 视觉语言实验的数据准备与训练工作流仓库，方便在本地 GPU 或云端 GPU 环境中快速复用。

## 项目亮点
- 聚焦于 Qwen2.5-VL 的图文理解监督微调任务。
- 使用 LoRA / PEFT 风格的训练方案。
- 包含数据预处理脚本、训练启动脚本、示例 manifest，以及探索性 notebook。
- 适合将基础 Qwen2.5-VL 模型适配到特定领域的视觉问答或图像描述数据集。

## 仓库结构
- `train_lora.py`：LoRA 训练主入口。
- `run.sh`：多 GPU 启动示例命令。
- `prepare_dataset.py`：数据预处理流程。
- `GetQwen.py`：模型准备辅助脚本。
- `dataset/`：示例数据文件和增强辅助逻辑。
- `qwen.ipynb`：实验与检查用 notebook。
- `train_data.json` / `test_data.json`：示例 manifest 文件。

## 快速开始
```bash
pip install -r requirement.txt
bash run.sh
```

正式训练前请先把 `run.sh` 中的占位路径替换掉，或者直接给 `train_lora.py` 传入明确参数。

</details>