# 🚀 DeepStream SDK Enterprise Mapping & Integration Hub

Welcome to the **DeepStream Integration Hub**. This repository serves as the bridge between standard Python-based computer vision models and highly optimized, hardware-accelerated NVIDIA DeepStream pipelines. 

By migrating our inference workloads to DeepStream, we utilize the GPU's **NVDEC hardware decoder** and **NVMM Zero-Memory Copy** architecture to eliminate CPU bottlenecks, enabling real-time, multi-stream surveillance.

## 🛠️ Environment Prerequisites
1. **Host System:** Ubuntu with NVIDIA Drivers installed.
2. **Container:** NVIDIA DeepStream 9.0 Docker Container.

## 🏢 Ha-Meem AI Surveillance Integration
Located in `HameemGr_Instruction/`. This hybrid architecture transitions the old Python/OpenCV CPU-heavy pipeline to a GPU-accelerated pipeline while maintaining the WhatsApp Bot and API business logic.

**Quick Start:**
1. Convert PyTorch models (`.pt`) to `.onnx` with a **Dynamic Batch Size** (or batch size = 3).
2. Execute the pipeline:
   `deepstream-app -c HameemGr_Instruction/configs/ha_meem_master_config.txt`

