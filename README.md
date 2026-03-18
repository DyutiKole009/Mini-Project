# GAN-Based Image Dehazing for Satellite Imagery

This project implements a **Generative Adversarial Network (GAN)** to remove haze from satellite images. The model learns a mapping from **hazy images to clear images** using paired training data from the **DenseHaze dataset**. The system is trained using an adversarial learning framework consisting of a **Generator** and a **Discriminator**, enabling the model to restore visibility and structural details degraded by atmospheric haze.

---

## Overview

Atmospheric haze significantly reduces the clarity and contrast of satellite imagery, affecting tasks such as environmental monitoring, remote sensing, and terrain analysis. Traditional methods like **Dark Channel Prior (DCP)** rely on handcrafted priors and often fail in dense haze scenarios.

This project proposes a **deep learning based image-to-image translation approach** using **Generative Adversarial Networks (GANs)** to restore clear images from hazy inputs.

Key features of the system include:

- GAN-based haze removal
- Encoder–Decoder generator architecture
- Adversarial and reconstruction losses
- Image quality evaluation using PSNR and SSIM

---

## Model Architecture

### Generator

The generator follows an **Encoder–Decoder convolutional architecture**.

The **encoder** extracts haze-related features from the input image through convolutional layers and downsampling operations. The **decoder** reconstructs the clear image using transposed convolution layers.

Encoder Layers:
- Conv2D → BatchNorm → ReLU
- Downsampling to extract deep haze features

Decoder Layers:
- ConvTranspose2D for upsampling
- BatchNorm + ReLU
- Final **Tanh activation** for output generation

Input:
- Hazy image (3 channels)

Output:
- Dehazed image (3 channels)

---

### Discriminator

The discriminator is a **Convolutional Neural Network (CNN)** that determines whether an image is real or generated.

It learns to classify:

- Real images (ground truth clear images)
- Fake images (generated dehazed images)

Architecture:

- Conv2D layers with LeakyReLU activation
- Batch Normalization
- Fully connected classification layer
- Sigmoid activation for probability output

---

## Training Strategy

Training follows a **standard GAN training procedure**.

---

This ensures:

- Realistic image generation
- Accurate pixel-level reconstruction

---

## Dataset

The model is trained using the **DenseHaze dataset**, which contains paired hazy and clear images.
