# Perception-Lab
**How Machines Interpret Humans**
An interactive web app where users can see, layer by layer, how different ML models extract meaning from human inputs and where those interpretations fail.

## Motivation

Modern AI systems increasingly make judgments about humans.
Emotion. Intent. Trust. Attention.

Yet these systems are usually deployed as black boxes. We see outputs, but not how the model arrived there or what it focused on.
Perception Lab is built to change that.

This project explores machine perception by allowing users to interactively inspect how computer vision models interpret human faces at multiple stages of the pipeline. Instead of asking “what did the model predict?” we ask: “What did the model see?”

## Project Goals

- Visualize internal model representations, not just predictions
- Make ML perception interpretable and interactive
- Expose failure modes and biases in facial analysis systems
- Bridge the gap between research-grade ML and human-understandable explanations

## Tech Stack
### Machine Learning
- Python
- PyTorch
- CNN / Vision Transformer (pretrained, fine-tuned)
- Grad-CAM for attention visualization

### Backend
- FastAPI
- Model inference APIs
- Tensor logging and processing

### Frontend
- React
- Canvas / SVG overlays
- Interactive toggles and sliders

## Why This Project Is Different
Most facial emotion projects stop at classification accuracy. This project focuses on:
- Interpretability over scores
- Failure analysis over demos
- Understanding model behavior, not just deploying it

The goal is to treat ML models as objects of study, not just tools.
