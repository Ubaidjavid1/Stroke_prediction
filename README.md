# Stroke Etiology Classification using Deep Learning

This project uses deep learning to classify the etiology of ischemic stroke from histopathology images. Whole slide images (WSIs) of blood clots are preprocessed using seam carving and divided into patches before being trained on a fine-tuned VGG16 model to discriminate between:

### Cardioembolic (CE)

### Large Artery Atherosclerosis (LAA)

## Method Overview

Seam Carving → Removes background and preserves tissue regions

Patch Extraction → WSIs → 255×255 patches for efficient training

VGG16 Transfer Learning → Binary classification

## Results
Metric	Value <br>
Accuracy	64% <br>
Best class performance	CE class (F1: 0.75)
