# Hugging Face Playground
Hands-on experiments with 🤗 Transformers, Datasets, and Spaces.

## Highlights
- Text classification (trainer + PEFT/LoRA)
- Image captioning with Vision Transformers
- Inference via `pipeline()` and `transformers`
- Space demo (Gradio) with GPU toggle

## Quickstart
conda create -n hf python=3.11 -y
conda activate hf
pip install transformers datasets accelerate peft gradio

# run a demo
python demos/text_classification.py
