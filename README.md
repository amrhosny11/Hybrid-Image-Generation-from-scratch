# Hybrid Image Generator

Create hybrid images that change appearance based on viewing distance by combining high-frequency and low-frequency components from different images.

## 📋 Overview

This project implements a hybrid image generator that blends:
- **High-frequency details** from a cat image (visible up close)
- **Low-frequency components** from a dog image (visible from afar)

The resulting hybrid image exploits how human visual perception processes different spatial frequencies, creating an image that appears different when viewed from various distances.

## 🚀 Features

- **Image Processing Pipeline**: Complete from loading to hybrid generation
- **Custom Convolution**: Implemented from scratch without external libraries
- **Interactive Visualization**: Adjust blending parameters in real-time
- **Multi-scale Display**: View how the hybrid image appears at different scales
- **Dark Theme Visualization**: All plots use a dark background for better contrast

## 🛠️ Installation & Requirements

### Python Dependencies
```bash
pip install matplotlib 