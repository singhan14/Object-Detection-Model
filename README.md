# Webcam Object Detection Model

A simple object detection system using YOLO for detecting objects in images and videos.

## Installation

First, install the required package:

```bash
pip install ultralytics
```

Then clone this repository:

```bash
git clone https://github.com/singhan14/Object-Detection-Model.git
cd Object-Detection-Model
```

## Quick Start

### Detect objects in an image

```python
from ultralytics import YOLO

# Load a model
model = YOLO('yolov8n.pt')  # load a pretrained model

# Run inference on an image
results = model('path/to/your/image.jpg')

# Display the results
results[0].show()
```

### Detect objects in a video

```python
from ultralytics import YOLO

# Load a model
model = YOLO('yolov8n.pt')

# Run inference on a video
results = model('path/to/your/video.mp4')

# Process results
for result in results:
    result.show()
```

### Real-time detection with webcam

```python
from ultralytics import YOLO

# Load a model
model = YOLO('yolov8n.pt')

# Run inference on webcam
results = model(source=0, show=True)  # source=0 for webcam
```

## Command Line Usage

```bash
# Detect objects in an image
yolo detect predict model=yolov8n.pt source='image.jpg'

# Detect objects in a video
yolo detect predict model=yolov8n.pt source='video.mp4'

# Real-time detection
yolo detect predict model=yolov8n.pt source=0
```

## Available Models

- `yolov8n.pt` - Nano (fastest, least accurate)
- `yolov8s.pt` - Small
- `yolov8m.pt` - Medium
- `yolov8l.pt` - Large
- `yolov8x.pt` - Extra Large (slowest, most accurate)

## Basic Training

To train on your own dataset:

```python
from ultralytics import YOLO

# Load a model
model = YOLO('yolov8n.pt')

# Train the model
model.train(data='path/to/dataset.yaml', epochs=100)
```

## Requirements

- Python 3.7+
- ultralytics package

## License

MIT License
