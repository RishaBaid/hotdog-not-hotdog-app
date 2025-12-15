# Hot Dog or Not Hot Dog – Streamlit App

This project builds an interactive image classification application inspired by the *Silicon Valley* “Hot Dog / Not Hot Dog” sketch. A pretrained **ResNet18** model from `torchvision` is fine-tuned on a hotdog image dataset and deployed using **Streamlit**.

The application allows users to upload an image or take a picture with their camera and returns both a classification result (“Hot dog” or “Not hot dog”) and an audio response stating the prediction.

---

## Project Overview

The goal of this project is to demonstrate how pretrained computer vision models can be fine-tuned and deployed in a user-facing application with minimal overhead.

The workflow includes:
1. Loading a pretrained ResNet18 model from `torchvision.models`
2. Fine-tuning the final classification layer on a hotdog / not-hotdog dataset
3. Saving the trained model weights
4. Deploying the model in a Streamlit application with image input and voice output

---

## Model Description

- **Base model:** ResNet18 pretrained on ImageNet
- **Fine-tuning approach:**  
  - The pretrained convolutional backbone is frozen  
  - The final fully connected layer is replaced with a 2-class classifier  
  - Only the final layer is trained on the hotdog dataset
- **Loss function:** Cross-entropy loss
- **Optimizer:** Adam
- **Output:** Binary classification (hotdog vs nothotdog) with confidence score

---

## Streamlit Application Features

The Streamlit app includes the following functionality:
- Image upload via file selection
- Image capture via webcam
- Display of the uploaded image
- Model prediction with confidence score
- Text-to-speech output announcing the result using `gTTS`
- Model caching for improved performance

---

## Improvements over the Original Demo

Compared to a basic “Hot Dog / Not Hot Dog” demo, this version improves usability and user experience by:
- Supporting both image uploads and live camera input
- Displaying confidence scores for transparency
- Adding audio feedback for accessibility
- Caching the model to reduce inference latency

---

## How to Run the App

### Install dependencies
```bash
pip install -r requirements.txt
streamlit run app.py
