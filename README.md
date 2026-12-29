# ComfyUI ADN Image Processing

A modular suite of custom nodes for **ComfyUI** designed for Image Restoration & Color Grading applying non-destructive tonal, color, and AI-assisted restoration adjustments.

<br>

## Overview

**Nodes:** `Image Processing (ADN)`

Load single images from `input`, `output`, or custom directories\* with automatic EXIF orientation handling. Perform standard tonal and color adjustments (*exposure, brightness, contrast, gamma, saturation, sharpness, and RGB balance*) directly within your workflow.

<br>

<p align="center">
  <img src="./docs/basic%20image%20correction.jpg?raw=true" width="500" alt="Basic Image Correction" />
</p>

---

### 2. Batch Image Processing & Saving

**Nodes:** `Batch Image Loader (ADN)`, `Image Saver (ADN)`

Iterate through image directories sequentially or in batches, apply consistent processing pipelines across all files, and export results in `PNG`, `JPEG`, or `WebP`. Features include customizable naming tokens, dynamic subfolder routing, non-destructive dry-run previewing, and optional ComfyUI workflow embedding for drag-and-drop retrieval.

<p align="center">
  <img src="./docs/batch%20image%20correction.jpg?raw=true" width="500" alt="Batch Image Correction" />
</p>

---

### 3. Automated Image Restoration & AI Workflows

**Nodes:** `Image Correction Calculator (ADN)`, `Image Processing (ADN)`

Combine objective pixel statistics (*radiometric luminance, percentile levels, RGB balance, Laplacian sharpness, and saturation*) with optional Vision-Language Model (VLM) scene diagnostics. The calculator outputs 13 clamped restoration parameters in JSON format—covering exposure, 6-axis color balance, CLAHE local contrast, denoising, and black/white clipping thresholds—with semantic safeguards for skin tones, sky, and water.

* **Slide Restoration Workflow ([`ADN_Batch_Image_Processing.json`](./workflows/ADN_Batch_Image_Processing.json)):** Combines batch loading, automated correction, VLM description, geolocation, metadata tagging, and saving.

  <p align="center">
    <img src="./docs/batch%20image%20processing.jpg?raw=true" width="500" alt="Batch Slide Restoration Workflow" />
  </p>

* **B&W Photo Colorization Workflow ([`ADN_Slide_Restoration_Krea.json`](./workflows/ADN_Slide_Restoration_Krea.json)):** Combines AI color regeneration (Krea2 Edit) with batch loading, tonal correction, geolocation, and metadata injection.

  <p align="center">
    <img src="./docs/image%20colorisation.jpg?raw=true" width="500" alt="Image Colorization Workflow" />
  </p>

---

<br>

## Installation

### Via ComfyUI-Manager (Recommended)

1. Open **ComfyUI-Manager** from the main ComfyUI menu.
2. Click **Install via Git URL** *(if enabled in your Manager settings)*.
3. Paste the repository URL, install, and restart ComfyUI.

### Manual Installation

1. Navigate to your ComfyUI `custom_nodes` directory:
   ```bash
   cd ComfyUI/custom_nodes
   ```
2. Clone this repository:
   ```bash
   git clone https://github.com/adnovea/comfyui-adn-image-processing
   ```
3. Install Python dependencies:
   ```bash
   cd comfyui-adn-image-processing
   pip install -r requirements.txt
   ```
4. Restart ComfyUI.

> **Important – Upgrading:**  
> In-place updates are not supported. To upgrade to a newer version, delete the existing extension folder inside `custom_nodes` and perform a fresh installation.
