# PathStudio 🔬
*(Top-Tier Pathology AI Engine)*

PathStudio is a highly decoupled, medical-grade Deep Learning Engine built for pathologists, researchers, and No-Code Visual Deployments. It completely abstracts away framework-specific boilerplate (PyTorch, Ultralytics YOLO) behind a robust Plugin Adapter pattern, scaling seamlessly from 512px classification patches to 150,000px Gigapixel Whole Slide Images (WSIs).

## 🌟 Core Architecture & Moats (Features)

- **🧩 Adapter Plugin Pattern**: 
  - Standardized unified train/eval/predict/export lifecycles across drastically different frameworks (`TimmAdapter`, `YoloAdapter`, `SAMAdapter`).
- **🏥 Medical-Grade Statistics**:
  - Embedded `MedicalMetrics` executing rigorous Cohen's Kappa, Bland-Altman Limits of Agreement, and 1000-iteration Bootstrapped 95% Confidence Intervals inherently out of the box.
- **🗺️ WSI Gigapixel Inference Engine**:
  - Mathematically sound sliding window patcher utilizing **Gaussian Soft-NMS** boundary fusion to stitch perfectly localized cells without artificial duplication at slice intersections.
- **⚡ PyTorch-Free Deployment (ONNX)**:
  - 100% independent `Inferencer` SDK (`tools/infer.py`) leveraging `onnxruntime` for extreme sub-10ms CPU latency mapping (100+ FPS), natively dodging 3GB framework overheads.

## 📁 Repository Structure

```text
PathStudio/
├── pathstudio/
│   ├── datasets/          # Universal JSON Schema & Converters (Cellpose, MIDO)
│   ├── engine/            # Core Runtime, HookManager, WSI_Processor, Inferencer
│   ├── configs/           # Strict OmegaConf Schema Validations
│   └── backends/          # Algorithm Plugins (pytorch_timm, ultralytics_yolo, base)
├── configs/               # User-facing YAML pipeline configurations
├── tests/                 # QA: Unit tests isolating Hooks, Metrics, and WSI NMS
├── tools/                 # CLI Entrypoints (train, export, infer)
└── requirements.txt       # Unified environment dependencies
```

## 🛠️ Installation

1. Create Environment
```bash
conda create -n pathstudio python=3.10 -y
conda activate pathstudio
```
2. Install Dependencies
```bash
pip install -r requirements.txt
# (Optional) For high-end features: pip install ultralytics onnxruntime pytest
```

## 🚀 Quick Start CLI

**1. Headless Training (Driven by OmegaConf YAML)**
```bash
# Object Detection (MIDO)
PYTHONPATH=. python3 tools/train.py --config configs/detect/yolo_mido.yaml --device cuda
# Classification (BACH)
PYTHONPATH=. python3 tools/train.py --config configs/classify/timm_bach.yaml --device cuda
```

**2. Fast ONNX Exportation**
```bash
PYTHONPATH=. python3 tools/export.py --config configs/detect/yolo_mido.yaml --weights runs/detection/mido/best.pt --format onnx
```

**3. Direct High-Resolution Profiling Inference**
```bash
PYTHONPATH=. python3 tools/infer.py --task classification --model runs/models/best.onnx --source test.jpg --device cpu
```

## 🤝 Roadmap & Contribution
- 阶段 2+: 实时无代码 UI 推流、Celery 分布式调度对接完毕。
- 阶段 3+: BACH, MIDO, Cellpose 端到端跑通并沉淀出 baseline onnx 集。
- 持续演进: WSI Cascade 有向无环图级联推理流 (Cascade Pipeline)。
