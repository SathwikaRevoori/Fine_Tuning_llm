# Llama 2 Fine-Tuning using QLoRA

## Overview

This project demonstrates parameter-efficient fine-tuning of Llama 2 using QLoRA (Quantized Low-Rank Adaptation).

The model is fine-tuned on an instruction-following dataset to improve its ability to generate accurate and context-aware responses while reducing GPU memory requirements.

---

## Features

- Fine-tuning Llama 2
- QLoRA implementation
- 4-bit quantization using BitsAndBytes
- PEFT (Parameter Efficient Fine Tuning)
- Hugging Face Transformers
- Custom instruction tuning
- TensorBoard monitoring

---

## Tech Stack

- Python
- PyTorch
- Hugging Face Transformers
- PEFT
- TRL
- BitsAndBytes
- TensorBoard
- Google Colab

---

## Dataset

Dataset Used:
- OpenAssistant Guanaco Dataset

Dataset Format:

{
    "text": "<instruction-response pair>"
}

---

## Model

Base Model:
- Llama 2

Fine-Tuning Method:
- QLoRA

Configuration:

- Rank (r): 64
- LoRA Alpha: 16
- LoRA Dropout: 0.1
- Quantization: 4-bit

---

## Training Configuration

| Parameter | Value |
|------------|---------|
| Epochs | 1 |
| Batch Size | 4 |
| Learning Rate | 2e-4 |
| Optimizer | AdamW |
| Precision | FP16 |

---

## Project Structure

project/
│
├── dataset/
├── notebooks/
├── outputs/
├── screenshots/
├── README.md
└── requirements.txt

---

## Results

### Before Fine-Tuning

Prompt:
Explain machine learning.

Output:
(Generic response)

### After Fine-Tuning

Prompt:
Explain machine learning.

Output:
(More instruction-following response)

---

## Key Learnings

- Transformer Architecture
- LoRA and QLoRA
- Quantization
- PEFT
- Instruction Tuning
- Model Evaluation

---

## Future Improvements

- Fine-tune on custom datasets
- Experiment with larger models
- Evaluate using benchmark datasets
- Deploy as a chatbot

---

## References

- Hugging Face Transformers
- PEFT
- QLoRA Paper
- Llama 2 Paper
