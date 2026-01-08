# Multimodal Emotion Recognition (Audio + Video)

This repository contains a Deep Learning pipeline for recognizing emotions from multimodal data (Audio + Video) using the **CREMA-D** dataset.

## Architecture
- **Audio Branch**: 2D CNN extraction on MFCC spectrograms.
- **Video Branch**: Vision Transformer (ViT) based frame encoder wrapped in TimeDistributed layers to process video sequences.
- **Fusion**: Feature concatenation followed by Dense layers.

## Dataset
This code requires the CREMA-D dataset.
1. Download data.
2. Ensure you have `AudioWAV` and `VideoFlash` folders.
3. Place them inside `data/CREMA/`.
4. audio dataset (https://www.kaggle.com/datasets/ejlok1/cremad)
5. video dataset (https://www.kaggle.com/datasets/stefanogiannini/crema-d-video)
