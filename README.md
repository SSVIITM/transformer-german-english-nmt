# Transformer NMT: German-to-English Neural Machine Translation

## Overview
Implemented a Transformer-based Neural Machine Translation (NMT) system for translating German text into English using PyTorch. The Transformer architecture was implemented from scratch.

## Key Features
- Scaled Dot-Product Attention
- Multi-Head Attention
- Positional Encoding
- Causal Masking
- Encoder-Decoder Transformer Architecture
- Teacher Forcing
- Noam Learning Rate Scheduling
- Label Smoothing
- Weights & Biases Experiment Tracking

## Tech Stack
- Python
- PyTorch
- Deep Learning
- Natural Language Processing (NLP)
- Weights & Biases

## Model Performance

**BLEU Score: 33.18**

Benchmarked different positional encoding and embedding-scaling configurations through ablation experiments.

## Project Structure

| File | Description |
|---|---|
| model.py | Transformer model implementation |
| model_no_scale.py | Alternative model implementation |
| dataset.py | Dataset processing |
| train.py | Training pipeline |
| inference.py | Translation inference |
| evaluate_checkpoint.py | Model checkpoint evaluation |
| ablations.py | Ablation experiments |
| loss.py | Loss implementation |
| scheduler.py | Learning rate scheduling |
| lr_scheduler.py | Learning rate scheduler |

## Training Techniques
- Teacher Forcing
- Noam Scheduling
- Label Smoothing
- Experiment Tracking

## Installation

```bash
git clone https://github.com/SSVIITM/transformer-german-english-nmt.git
cd transformer-german-english-nmt
pip install -r requirements.txt
```

## Author
Shreya Vare
