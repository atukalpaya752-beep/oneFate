# OneFate

![Status](https://img.shields.io/badge/status-in%20development-yellow)

A deep learning experiment that transforms arbitrary input images into a single predefined target image using a convolutional neural network.

## Overview

OneFate is an image-to-image learning experiment built using PyTorch. The model is trained on a dataset containing varied input images paired with the same target image.

The objective is to train a neural network to learn this mapping and generate the target image when presented with an input image it has not encountered before.

## Architecture

The project consists of four major components.

### 1. Dataset and Preprocessing

The training dataset contains:

- A collection of varied input images.
- A single predefined target image.
- Each input image is paired with the same target image.

Preprocessing includes:

- Converting images to RGB.
- Resizing images to a fixed resolution of 64 × 64.
- Converting images into PyTorch tensors.
- Normalizing pixel values to the range [-1, 1].

**Training sample:**

$$(X_i, Y)$$

Where:

- $X_i$ represents an input image.
- $Y$ represents the predefined target image.

### 2. Neural Network

The model uses a CNN-based encoder-decoder architecture.

**Encoder**

Extracts progressively higher-level features from the input image while reducing its spatial dimensions.

| Layer        | Output Shape |
|--------------|--------------|
| Input        | (3, 64, 64)  |
| Conv Block 1 | (32, 32, 32) |
| Conv Block 2 | (64, 16, 16) |
| Conv Block 3 | (128, 8, 8)  |
| Conv Block 4 | (256, 4, 4)  |

**Bottleneck**

Processes the compressed feature representation before passing it to the decoder.

**Decoder**

Reconstructs an image by progressively increasing spatial dimensions.

| Layer           | Output Shape |
|-----------------|--------------|
| Decoder Block 1 | (128, 8, 8)  |
| Decoder Block 2 | (64, 16, 16) |
| Decoder Block 3 | (32, 32, 32) |
| Output Layer    | (3, 64, 64)  |

A Tanh activation function is used in the final layer to produce normalized output values in the range [-1, 1].

### 3. Training Pipeline

The model is trained using supervised learning. Each training iteration consists of:

1. Loading a batch of input-target image pairs.
2. Passing input images through the neural network.
3. Comparing predictions against the target images.
4. Calculating the loss.
5. Performing backpropagation.
6. Updating model parameters using an optimizer.

**Initial training configuration:**

| Parameter     | Value                    |
|---------------|--------------------------|
| Optimizer     | Adam                     |
| Learning Rate | 0.001                    |
| Batch Size    | 16                       |
| Epochs        | 100                      |
| Loss Function | Mean Squared Error (MSE) |

These values are initial experimental settings and may change during development.

### 4. Inference and Web Application

After training, the model weights are saved and loaded by the backend during application startup.

The application follows this flow:

1. User uploads an image through the frontend.
2. Frontend sends the image to the FastAPI backend.
3. Backend validates and preprocesses the image.
4. The trained model performs inference.
5. The generated image is converted into a displayable format.
6. Backend returns the result to the frontend.
7. User views and downloads the generated image.

The model is not retrained during inference.

## System Architecture

```text
                 USER
                   |
                   v
          +------------------+
          |   Web Frontend   |
          |  HTML / CSS / JS |
          +------------------+
                   |
             Image Upload
                   |
                   v
          +------------------+
          |  FastAPI Server  |
          +------------------+
                   |
             Preprocessing
                   |
                   v
          +------------------+
          |  PyTorch Model   |
          |                  |
          |     Encoder      |
          |        |         |
          |    Bottleneck    |
          |        |         |
          |     Decoder      |
          +------------------+
                   |
              Prediction
                   |
                   v
          +------------------+
          | Generated Image  |
          +------------------+
                   |
                   v
             Web Frontend
```

## Tech Stack

- **Language:** Python
- **Deep Learning:** PyTorch
- **Image Processing:** Pillow, torchvision
- **Backend:** FastAPI
- **Frontend:** HTML, CSS, JavaScript
- **Deployment:** Render

## Project Status

🚧 **In Development**

The project begins with model implementation and training, followed by backend integration and web deployment.

## Learning Outcomes

- Convolutional neural networks
- Encoder-decoder architectures
- Supervised learning
- Image preprocessing and tensor operations
- Loss functions and optimization
- Model inference and deployment
- ML-powered web application development

## Disclaimer

OneFate is an educational experiment intended for learning and experimentation. Images used for training and testing should be appropriately sourced and used with permission where necessary.

---

**Author:** AtukalPaya
