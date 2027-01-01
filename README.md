# ComfyUI ADN Image Processing

A modular suite of **ComfyUI** custom nodes built for non-destructive image correction, color grading, and AI-assisted restoration. Check each node's info panel directly inside the ComfyUI interface for full documentation and details.

<br>

### 1. Single Image Processing

**Nodes:** `Image Processing (ADN)`

Load single images directly from your `input` or `output` directories and apply standard tonal and color adjustments (*exposure, brightness, contrast, gamma, saturation, sharpness, and RGB balance*) inside your workflow. It also preserves source file metadata in the saved output, with an option to embed the workflow.

<br>

<p align="center">
  <img src="./docs/corrections.jpg?raw=true" width="500" alt="Image Correction" />
</p>

---

### 2. Batch Processing & Automated Correction Pipeline

**Nodes:** `Image Correction Calculator (ADN)`, `Image Metrics (ADN)`

Use the **Batch Image Loader** node to iterate through directories sequentially (`TEST` mode) or in full batches (`BATCH` mode), applying consistent processing pipelines across all files. Export results in `PNG`, `JPEG`, or `WebP` formats with preserved metadata, customizable naming tokens, dynamic subfolder routing, non-destructive dry-run previews, and optional ComfyUI workflow embedding for drag-and-drop retrieval.

How the Nodes Work Together:

- **Image Metrics:** Analyzes and computes the current visual values of the source image.
- **Image Correction Calculator:** Determines the optimal adjustments needed for better rendering. It can also ingest output from a Vision-Language Model (VLM, such as Ollama) for content-aware parameter correction.
- **Image Processing:** Receives the calculated adjustments and applies them non-destructively to the image.

**Image Saver:** Exports the final image while preserving existing metadata and optionally embedding the workflow.

> **Example Workflow:** Refer to `ADN_Batch_Image_Processing.json` for a complete implementation example using a VLM.

<br>

<p align="center">
  <img src="./docs/batch-optimisation.jpg?raw=true" width="500" alt="Image Correction" />
</p>

---

## Installation

### Via ComfyUI-Manager

First, check if the nodes are available via **ComfyUI Manager**.

 If not, try the GIT URL or the manual installation steps below:

### Via ComfyUI-Manager GIT URL

1. Open **ComfyUI-Manager** from the main ComfyUI menu.
2. Click **Install via Git URL** *(shall be enabled in your Manager settings)*.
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
> GIT or manual installation updating is not supported. To upgrade to a newer version, delete the existing extension folder inside `custom_nodes` and perform a fresh installation.
