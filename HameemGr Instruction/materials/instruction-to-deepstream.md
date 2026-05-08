# DeepStream SDK Migration Guide

This guide details how to transition our pure-Python surveillance pipeline (`apps.multi_pipeline.main`) to NVIDIA DeepStream hardware acceleration.

## 1. Model Conversion (Mandatory)
DeepStream cannot run raw PyTorch (`.pt` or `.pth`) files efficiently. 
Our models in `core/` (Detection and Face Recognition) must be exported to ONNX format.
* **Action:** Run the export scripts to generate `detector.onnx` and `recognizer.onnx`.
* **Crucial Step:** When exporting, set the **Batch Size to Dynamic** or specifically to **2** (since we have 2 cameras). If batch size 1, DeepStream cannot process the streams in parallel.

## 2. Label Mapping (Mandatory)
DeepStream requires strict text files to map neural network outputs (integers) to human-readable strings (labels) for the bounding boxes.
* **Action:** Create `labels_primary.txt` and `labels_secondary.txt` inside the `configs/` folder.
* **Format:** List exactly one class name per line. The line number corresponds to the ID (Line 1 = ID 0, Line 2 = ID 1).
    * *Primary (Detector):* Should likely just contain the word `Face` or `Person` on the first line.
    * *Secondary (Recognizer):* Must contain the exact names of the 512 IDs mapped in your gallery database (e.g., `Employee_01`, `Employee_02`).

## 3. Replacing the Python Pipeline
We will no longer use `apps.multi_pipeline.main` to read RTSP streams using OpenCV. OpenCV uses CPU decoding, which bottlenecks the system.
* **Action:** The video ingestion, multiplexing, and tracking will now be handled entirely by `configs/ha_meem_master_config.txt`. DeepStream will use the GPU's NVDEC chip to decode the streams without blocking.

## 4. Integrating the WhatsApp Bot and API
To trigger our existing WhatsApp bot (`apps.alert_bot.whatsapp_bot`), we do not need to rewrite the bot. 
* **Action:** We will use DeepStream Python Bindings to attach a "Probe" to the pipeline. The GPU will do the math, and the Probe will intercept the text output (e.g., "Unknown Face Detected"). The Probe will then send an HTTP POST request to our existing `apps.api_server.main`, triggering the WhatsApp alert instantly.