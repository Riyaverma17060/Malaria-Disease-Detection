# Malaria Disease Detection using Deep Learning

## Project Overview

This project aims to detect malaria-infected cells from microscopic blood cell images using a Convolutional Neural Network (CNN). The model learns visual patterns from cell images to accurately classify infected and uninfected samples.

## Tech Stack

Programming Language: Python

Framework: TensorFlow, Keras

Model Type: Convolutional Neural Network (CNN)

Libraries: NumPy, Matplotlib

## Dataset Information

Dataset contains 27,560 labeled cell images

Two classes:

Parasitized (infected cells)

Uninfected (healthy cells)

Images are preprocessed using:

Normalization

Batching

## Model Architecture

Custom CNN built from scratch using TensorFlow

Consists of:

Convolutional layers for feature extraction

Pooling layers to reduce spatial dimensions

Fully connected layers for classification

Final output layer uses Sigmoid activation for binary classification

## Training Configuration

Optimizer: Adam

Loss Function: Binary Cross-Entropy

Callbacks Used:

EarlyStopping (to prevent overfitting)

## Results & Performance

Achieved 95% test accuracy

Model generalizes well on unseen test images

Visualized:

Predictions on test samples

Actual vs predicted labels for evaluation

## Sample Outputs

Model predictions on test images

Comparison plots of actual vs predicted classes
