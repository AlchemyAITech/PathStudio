# PathStudio 用户手册 (User Manual)

欢迎使用 **PathStudio**！本手册将指导您如何快速启动系统，并详细罗列服务端（Server）和算法端（Engine）的核心 API 接口调用方式。

## 一、系统形态与运行架构
PathStudio 是一个 **混合异构微服务平台 (Hybrid Microservices)**：
- **Web 端** (`web/`): Vue 3 无代码可视化交互界面。
- **业务中台** (`server/`): Java Spring Boot (或 FastAPI)，负责提供标准的 RESTful API。
- **算法引擎 Worker** (`engine/`): Python 节点，处理高密度的 GPU 病理切片张量运算。

## 二、快速入门 (Quick Start)

### 1. 本机开发环境一键启动
只需在项目根目录运行 Docker Compose（需确保已安装 Docker 与 NVIDIA 驱动）：
```bash
docker-compose up -d
```
系统将拉起：
- 前端面板：`http://localhost:3000`
- 业务网关 API：`http://localhost:8080`
- 算法引擎独立 API（调试用）：`http://localhost:8000`

### 2. 算法引擎独立调试 (Python CLI)
如果您是算法研究员，可以直接进入 `engine` 目录使用纯脚本方式：
```bash
cd engine/

# 进行目标检测训练
PYTHONPATH=. python3 tools/train.py --config configs/detect/yolo_mido.yaml --device cuda

# 模型极速 ONNX 导出
PYTHONPATH=. python3 tools/export.py --config configs/detect/yolo_mido.yaml --weights runs/detection/mido/best.pt --format onnx

# 极速推理
PYTHONPATH=. python3 tools/infer.py --task classification --model runs/models/best.onnx --source test.jpg --device cpu
```

---

## 三、完整的服务接口调用 (API Reference)

以下 API 由 **业务网关 (`server/`)** 统一暴露给 Web 客户端。所有的耗时分析任务，网关均会转交给底层的 **AI 引擎 (`engine/`)** 异步执行。

### 1. 通用系统接口
#### 1.1 系统健康检查
- **接口**: `GET /api/v1/health`
- **描述**: 检查 Database, Redis, 以及内部挂载的各 GPU Worker 节点状态。
- **返回示例**:
  ```json
  {
    "status": "UP",
    "components": {
      "database": "UP",
      "engine_workers_available": 3
    }
  }
  ```

### 2. 大图 (WSI) 切片与预览
#### 2.1 获取 WSI 金字塔切片 (DeepZoom/OSD 兼容)
- **接口**: `GET /api/v1/wsi/{slide_id}/dzi/{level}/{x}_{y}.jpg`
- **描述**: 用于前端 OpenSeadragon 等组件流畅滚动渲染超大分辨率视场。
- **返回**: 对应层级和坐标的 JPG 切图。

### 3. AI 分析与预测任务
由于病理图像极大，分析时间可能长达数十秒甚至几分钟，任务采用**异步派发 + 轮询 (或 Websocket)** 设计。

#### 3.1 提交分析任务 (Submit Inference Task)
- **接口**: `POST /api/v1/tasks/analyze`
- **请求体**:
  ```json
  {
    "slide_id": "M100234.svs",
    "task_type": "detection",    // enum: classification, detection, segmentation
    "model_version": "v2.0-mido", // 选择平台已部署的模型
    "roi_box": [1000, 2000, 5000, 6000] // 可选：指定感兴趣区域。留空则扫描全图
  }
  ```
- **返回示例**:
  ```json
  {
    "job_id": "c8a4b3d2-7e81...",
    "status": "QUEUED"
  }
  ```

#### 3.2 轮询/获取任务进度与结果 (Get Task Result)
- **接口**: `GET /api/v1/tasks/{job_id}`
- **返回示例**:
  ```json
  {
    "job_id": "c8a4b3d2-7e81...",
    "status": "COMPLETED", // "QUEUED", "RUNNING", "COMPLETED", "FAILED"
    "progress": 100,
    "eta_seconds": 0,
    "result": {
      "total_cells_detected": 142,
      "bounding_boxes": [
         {"box": [100, 200, 150, 250], "score": 0.98, "class": "malignant"}
      ],
      "metrics": {
         "latency_ms": 420.5
      }
    }
  }
  ```

#### 3.3 实时日志回调 (WebSocket Streaming)
- **接口**: `WS /ws/tasks/{job_id}/logs`
- **描述**: 引擎层的 `HookManager` 产出的进度（如当前滑动窗口扫到的行数）将直接打穿至此信道。

### 4. 数据标注与提效 (SAM Zero-shot Plugin)
#### 4.1 交互式点击生成掩码 (Interactive SAM Mask)
- **接口**: `POST /api/v1/annotations/predict-mask`
- **描述**: 客户端点击医生视野中的某个细胞，系统实时返回细胞边界多边形结构 (Polygon)。
- **请求体**:
  ```json
  {
    "image_crop_base64": "iVBO...",
    "click_points": [
      [250, 300] // 点击坐标
    ],
    "point_labels": [1] // 1 为前景(正例)，0 为背景(负例)
  }
  ```
- **返回示例**:
  ```json
  {
    "polygon": [ [240, 290], [260, 290], [260, 310], [240, 310] ],
    "confidence": 0.992
  }
  ```
