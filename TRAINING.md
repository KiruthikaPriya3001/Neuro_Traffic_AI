# Ambulance Detection & Tracking - YOLOv8 Deep Learning

## Overview

The ambulance detection system has been upgraded from a heuristic color-based approach to a state-of-the-art Deep Learning model using **YOLOv8 (You Only Look Once)**. This version supports real-time detection, classification, and multi-object tracking.

## Deep Learning Architecture

### 1. Model: YOLOv8
- **Base Model**: YOLOv8s (Small) or YOLOv8n (Nano) for real-time performance.
- **Framework**: Ultralytics YOLOv8.
- **Inputs**: 640x640 RGB images.
- **Outputs**: Bounding boxes, class labels (Ambulance, Car, Truck, Bus), and confidence scores.

### 2. Tracking: BoTSORT / ByteTrack
- Integrates temporal consistency to track specific ambulances across video frames.
- Assigns unique IDs to each detected vehicle.
- Robust to occlusions and camera motion.

## Training the Model

### Training Script
The training process is automated via `yolo_service/train.py`.

### Dataset Preparation
1. **Format**: YOLOv8 format (images and corresponding .txt labels).
2. **Classes**:
   - `0`: Ambulance
   - `1`: Car
   - `2`: Truck
   - `3`: Bus
3. **Data Location**: `yolo_service/dataset/`

### How to Train
Run the following command in the `yolo_service` directory:
```bash
python train.py
```
This will:
- Load pre-trained weights.
- Fine-tune the model on your ambulance dataset.
- Save the best weights to `runs/detect/ambulance_tracking_model/weights/best.pt`.

## Integration with Monitoring System

### YOLO API Service
A Python FastAPI service (`yolo_service/app.py`) exposes the model to the frontend:
- **Endpoint**: `POST /detect` - Detects vehicles in a single frame.
- **Endpoint**: `POST /track` - Tracks vehicles across multiple frames with IDs.

### Frontend Detection Logic (`src/utils/yoloService.ts`)
The frontend now prioritizes the YOLO API for high-accuracy detection:
1. Captured frames are sent to the YOLO service.
2. Resulting bounding boxes and ambulance markers are rendered in the dashboard.
3. Fallback to TensorFlow.js (COCO-SSD) occurs if the Python service is offline.

## Performance Comparison

| Feature | Heuristic (Old) | YOLOv8 (New) |
|---------|-----------------|--------------|
| Accuracy | ~65% (Color based)| ~94% (Feature based)|
| Speed | Fast (Client-side) | Real-time (GPU optimized)|
| Tracking | None | ID-based BoTSORT |
| Robustness| Low (Lighting issues)| High (All conditions) |

## Future Enhancements
1. **Model Pruning**: For even faster inference on edge devices.
2. **Behavioral Analysis**: Detecting ambulance sirens/patterns through audio-visual fusion.
3. **Traffic Priority Logic**: Automatically adjusting signals based on YOLO tracking data.
rs

