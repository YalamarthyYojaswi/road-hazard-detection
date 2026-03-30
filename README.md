# Road Hazard Detection

Fine-tuning YOLOv8 for real-time pothole and road surface damage 
detection, deployed as a live interactive demo.

## Live Demo

Try it here: https://huggingface.co/spaces/Yojaswi/road-hazard-detection

## Results

| Model | mAP@50 |
|---|---|
| Baseline YOLOv8 (no fine-tune) | 0.37% |
| Fine-tuned YOLOv8 (+ Pothole Dataset) | 11.6% |

**+3043% improvement** after fine-tuning on 3642 road hazard images.

## Qualitative Results

![Predictions](results/pothole_predictions.png)

## mAP Results

![Results](results/map_results.png)

## What this project does

- Downloads a labelled pothole dataset from Roboflow (3642 images)
- Fine-tunes YOLOv8-nano for 30 epochs on road hazard detection
- Evaluates mAP@50 before and after fine-tuning
- Deploys a live Gradio demo on HuggingFace Spaces

## Dataset

[Pothole Detection Dataset](https://universe.roboflow.com) via Roboflow
3642 train / 51 val / 98 test images with bounding box annotations.

## Model

YOLOv8-nano (Ultralytics) fine-tuned on pothole detection dataset.
Training: 30 epochs, image size 640, batch size 16, Google Colab T4 GPU.

## Tech Stack

- Python, PyTorch
- YOLOv8 (Ultralytics)
- Gradio, HuggingFace Spaces
- Roboflow, Google Colab

## How to run

Open the live demo: https://huggingface.co/spaces/Yojaswi/road-hazard-detection

Upload any road image and click Submit to detect potholes.