# YOLO11x-Ultralytics-YOLO11-extra-large-variant-

<div align="center">

# YOLO11x
### Ultralytics YOLO11 – Extra-Large Object Detection Model

**High-Capacity Deep Learning for Advanced Object Detection**

[![Ultralytics](https://img.shields.io/badge/Framework-Ultralytics-blue)]
![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![PyTorch](https://img.shields.io/badge/Framework-PyTorch-red)
![Model](https://img.shields.io/badge/Model-YOLO11x-green)
![Task](https://img.shields.io/badge/Task-Object%20Detection-orange)

</div>

---

## Overview

# Vehicle Detection and Counting with YOLO11x

**YOLO11x** is the extra-large (X) variant of the Ultralytics YOLO11 object detection model family.

Built for high-capacity visual recognition tasks, YOLO11x provides an advanced deep learning approach for detecting and localizing multiple objects in images and video streams. As the largest standard detection variant in the YOLO11 family, it offers strong detection performance at the cost of greater computational requirements, so a GPU is recommended.

This repository applies YOLO11x to **traffic video**. On top of the detector it adds multi-object tracking (BoT-SORT or ByteTrack) and a counting pipeline that:

- detects cars, motorcycles, buses, trucks and bicycles at high resolution,
- assigns each vehicle a persistent ID and repairs tracks the tracker loses or re-labels,
- counts vehicles crossing a line, by class and by direction,
- produces an annotated video, a per-vehicle CSV, a photo sheet of every counted vehicle and heat maps.

Accuracy depends on the footage: night scenes, glare, heavy occlusion and vehicle types missing from COCO (such as auto-rickshaws) will cause errors. The repository therefore includes tools to **measure** accuracy on your own video and to fine-tune the model when needed, instead of assuming a number.

It also serves as an organized reference for the model, including model information, installation, inference and tracking examples, validation, custom training, and example outputs.

---

## Model Specifications

### Base model (official benchmark)

| Specification | Details |
|---|---|
| Model | YOLO11x |
| Weights file | `yolo11x.pt` (downloaded automatically by Ultralytics on first use) |
| Framework | Ultralytics |
| Architecture family | YOLO11 (released 10 September 2024) |
| Model variant | Extra-Large (X) |
| Primary task | Object Detection |
| Pretraining dataset | COCO (80 classes) |
| Parameters | 56.9 Million |
| FLOPs | 194.9 Billion |
| Benchmark input size | 640 × 640 |
| COCO mAP50-95 (val2017) | 54.7 |
| Speed, CPU (ONNX) | 462.8 ± 6.7 ms per image |
| Speed, T4 GPU (TensorRT10) | 11.3 ± 0.2 ms per image |
| License | AGPL-3.0 (an Ultralytics Enterprise License is available for commercial use) |

*Benchmark figures are from the official Ultralytics YOLO11 detection documentation. They are single-model, single-scale results on COCO val2017 at 640 × 640, and speeds were measured on an Amazon EC2 P4d instance.*

### Configuration used in this project

The benchmark above describes the stock model. This project runs it with different settings, so its speed and accuracy will differ from the table.

| Specification | Details |
|---|---|
| Inference input size | 1280 (the benchmark uses 640). FLOPs and latency grow with input size, so expect it to run noticeably slower than the benchmark speeds |
| Detector confidence (tracking) | 0.10 |
| Detector confidence (plain detection / draft labels) | 0.25 |
| NMS IoU | 0.7, class-agnostic |
| Vehicle classes | car, motorcycle, bus, truck, bicycle (COCO classes 2, 3, 5, 7 and 1) |
| Tracker | BoT-SORT (ByteTrack optional), track buffer of 60 frames |
| Post-processing | Track stitching, class voting and line-crossing counter (`counting_logic.py`) |
| Fallback model | `yolov8x.pt`, used only if `yolo11x.pt` cannot be downloaded |
| Optional fine-tuning | Custom weights trained on labelled frames from your own video, for vehicle types COCO does not have (for example auto-rickshaws) |

*The COCO mAP of 54.7 covers all 80 COCO classes and is not an accuracy figure for vehicle counting on your footage. For that, use the validation steps in `Vehicle_Detection_Upgraded.ipynb`: Step 10 for detection metrics and Step 11 for count accuracy.*

---

## Key Features


**Detection**
- Extra-large YOLO11 model (`yolo11x.pt`) with an automatic YOLOv8x fallback, so the pipeline still runs if the download fails.
- Deep learning-based multi-object detection with bounding boxes for cars, motorcycles, buses, trucks and bicycles.
- High-resolution inference (1280 px) with a low detector confidence floor, so small, distant and partly hidden vehicles are not dropped early.
- Class-agnostic NMS, so one vehicle is not boxed twice under two different classes.
- Image and video inference using the Python API.

**Tracking and counting**
- Multi-object tracking with BoT-SORT (handles a shaky camera) or ByteTrack, using a configuration tuned for traffic.
- Track stitching that re-joins tracks the tracker lost and re-labelled, which prevents double counts and missed counts at the line.
- Confidence-weighted class voting, so a vehicle that flickers between "car" and "truck" gets a single final class.
- Noise filtering that removes one-frame flickers and low-confidence ghost detections.
- Line-crossing counter with direction (up / down), per-class totals and a configurable counting line at any angle. It tests the full path between frames, so fast vehicles cannot skip the line.

**Outputs**
- Annotated video with vehicle IDs, motion trails and a live counter.
- Per-vehicle CSV with class, direction, frame and timestamp.
- Photo sheet of every counted vehicle, for a quick visual check of the count.
- Heat maps showing where vehicles drive, overall and per class.

**Evaluation and improvement**
- Draft YOLO labels generated for sample frames, so you correct them instead of labelling from scratch.
- Detection validation with precision, recall, F1, AP50, a confusion matrix, precision-recall curves and sample predictions.
- Count accuracy checked against your own manual count or a review of the photo sheet, so accuracy is measured on your video rather than assumed.
- Custom dataset training and validation, to teach the model vehicle types COCO does not include, such as auto-rickshaws.
- Inherited from Ultralytics: command-line support and export to deployment formats such as ONNX (not used in the notebook, but available).

---

## Model Demonstration

### 1. Object Detection

![Object Detection](assets/images/heatmaps_video.png)

### 2. Demonstration

https://github.com/user-attachments/assets/1d60185d-24ce-48a9-8577-c67d78c167c1

## Model Evaluation & Visual Results

### 1. Input Images vs. Ground Truth vs. YOLO11x Predictions

![YOLO11x Predictions](assets/images/3_input_groundtruth_predicted_r2.png)

### 2. YOLO11x- Validation Graph

![Validation Graph](assets/images/2_validation_graphs.png)

### 3. YOLO11x- Confusion Matrix

![Confusion Matrix](assets/images/1_confusion_matrix.png)

*Replace the example images and video link with
your actual model outputs.*

---

## Installation

Install the Ultralytics package:

```bash
pip install ultralytics
```

For GPU acceleration, install a compatible
PyTorch version for your CUDA environment.

Official installation guide:
https://docs.ultralytics.com/quickstart/

---

## Model Usage


This project uses **YOLO11x** (Ultralytics, pretrained on COCO) for vehicle detection, with **BoT-SORT** tracking and a custom line-crossing counter on top.

### Installation

```bash
pip install -U ultralytics lap
```

`lap` is needed by the tracker. A GPU is strongly recommended: YOLO11x at an input size of 1280 is slow on CPU.

### Settings used in this project

| Setting | Value | Why |
|---|---|---|
| Model | `yolo11x.pt` (fallback: `yolov8x.pt`) | The extra-large model finds small, distant and partly hidden vehicles much better than the nano model |
| `imgsz` | `1280` | Distant vehicles are only a few pixels wide at 640. Use `1920` for very small vehicles if GPU memory allows |
| `conf` (tracking) | `0.10` | Kept low on purpose. The tracker and clean-up step decide what is real, so weak but genuine vehicles are not discarded early |
| `conf` (plain detection) | `0.25` | Cleaner pictures when you only want to look at detections |
| `iou` (NMS) | `0.7` | High value so vehicles packed close together are not merged into one |
| `agnostic_nms` | `True` | Stops one vehicle being boxed twice, for example as both "car" and "truck" |
| `classes` | car, motorcycle, bus, truck, bicycle | Only vehicle classes are kept. Ids are looked up from `model.names`, not hard-coded |

### Load the YOLO11x Model

```python
import torch
from ultralytics import YOLO

device = 0 if torch.cuda.is_available() else "cpu"
use_half = device != "cpu"          # half precision is only supported on GPU

# Load pretrained YOLO11x weights (downloaded automatically on first use)
try:
    model = YOLO("yolo11x.pt")
except Exception:
    model = YOLO("yolov8x.pt")      # fallback if the download fails

# Keep only vehicle classes. Ids are read from the model so nothing is hard-coded.
VEHICLE_NAMES = {"car", "motorcycle", "bus", "truck", "bicycle"}
vehicle_ids = {i: n for i, n in model.names.items() if n in VEHICLE_NAMES}
print(vehicle_ids)   # COCO: {1: 'bicycle', 2: 'car', 3: 'motorcycle', 5: 'bus', 7: 'truck'}
```

### Run Object Detection on an Image

```python
results = model.predict(
    source="input.jpg",
    imgsz=1280,
    conf=0.25,
    iou=0.7,
    agnostic_nms=True,
    classes=list(vehicle_ids),
    half=use_half,
    device=device,
    save=True,          # annotated image goes to runs/detect/predict*/
)

# Read the detections
for box in results[0].boxes:
    name = model.names[int(box.cls)]
    x1, y1, x2, y2 = box.xyxy[0].tolist()
    print(f"{name:12s} conf={float(box.conf):.2f}  box=({x1:.0f}, {y1:.0f}, {x2:.0f}, {y2:.0f})")
```

### Run Detection on a Video

```python
# stream=True processes the video frame by frame without holding every result in memory.
# With stream=True the results are a generator, so it has to be iterated for the work (and the saving) to happen.
for result in model.predict(
    source="input_video.mp4",
    imgsz=1280,
    conf=0.25,
    iou=0.7,
    agnostic_nms=True,
    classes=list(vehicle_ids),
    half=use_half,
    device=device,
    stream=True,
    save=True,          # annotated video goes to runs/detect/predict*/
):
    pass
```

Plain detection treats every frame on its own. To give each vehicle an ID and count it, use tracking below.

### Track and Count Vehicles in a Video

Counting works in two stages. First the video is run through the tracker and every track is recorded. Then `build_vehicles` (from `counting_logic.py`, which is Step 4 of the notebook) cleans the tracks up and counts line crossings. It:

- removes flicker and low-confidence ghost detections,
- re-joins tracks that the tracker broke and re-labelled, so no vehicle is counted twice or missed at the line,
- picks each vehicle's class by confidence-weighted vote,
- tests the full path between frames against the line, so fast vehicles cannot skip it and a vehicle wobbling on the line is not counted twice.

**1. Tracker configuration** (same keys as the stock Ultralytics YAML, tuned for traffic):

```python
import yaml

tracker_cfg = dict(
    tracker_type="botsort",        # or "bytetrack" (then drop the four botsort-only keys below)
    track_high_thresh=0.30,
    track_low_thresh=0.10,
    new_track_thresh=0.35,
    track_buffer=60,               # frames a hidden vehicle is remembered (60 = 2 s at 30 fps)
    match_thresh=0.8,
    fuse_score=True,
    gmc_method="sparseOptFlow",    # camera-motion compensation, helps with a shaky camera
    proximity_thresh=0.5,
    appearance_thresh=0.8,
    with_reid=False,
    model="auto",
)
with open("botsort_vehicles.yaml", "w") as f:
    yaml.safe_dump(tracker_cfg, f)
```

**2. Run tracking and record every track:**

```python
import cv2
from collections import defaultdict

video_path = "input_video.mp4"

cap = cv2.VideoCapture(video_path)
width = int(cap.get(cv2.CAP_PROP_FRAME_WIDTH))
height = int(cap.get(cv2.CAP_PROP_FRAME_HEIGHT))
fps = cap.get(cv2.CAP_PROP_FPS) or 25.0
cap.release()

tracks = defaultdict(lambda: {"frames": [], "pts": [], "boxes": [], "conf": [], "cls": []})

stream = model.track(
    source=video_path,
    stream=True,
    persist=True,
    tracker="botsort_vehicles.yaml",
    classes=list(vehicle_ids),
    conf=0.10,
    iou=0.7,
    imgsz=1280,
    agnostic_nms=True,
    half=use_half,
    device=device,
    verbose=False,
)

for frame_no, result in enumerate(stream):
    boxes = result.boxes
    if boxes is None or boxes.id is None or len(boxes) == 0:
        continue
    for (x1, y1, x2, y2), tid, conf, cls in zip(
        boxes.xyxy.cpu().numpy(),
        boxes.id.cpu().numpy().astype(int),
        boxes.conf.cpu().numpy(),
        boxes.cls.cpu().numpy().astype(int),
    ):
        t = tracks[int(tid)]
        t["frames"].append(frame_no)
        t["pts"].append(((float(x1) + float(x2)) / 2.0, float(y2)))   # bottom-centre = where the wheels meet the road
        t["boxes"].append((float(x1), float(y1), float(x2), float(y2)))
        t["conf"].append(float(conf))
        t["cls"].append(vehicle_ids[int(cls)])
```

**3. Clean up the tracks and count line crossings:**

```python
from collections import Counter
from counting_logic import build_vehicles

# Counting line as two (x, y) points, as fractions of the frame, left to right.
# "down" means the vehicle moved from above the line to below it.
LINE_START, LINE_END = (0.0, 0.6), (1.0, 0.6)
line_a = (LINE_START[0] * width, LINE_START[1] * height)
line_b = (LINE_END[0] * width, LINE_END[1] * height)

vehicles = build_vehicles(
    tracks, line_a, line_b,
    min_frames=5,        # must appear in at least 5 frames...
    min_peak_conf=0.35,  # ...and be detected with at least 0.35 confidence once, otherwise it is treated as noise
    max_gap=45,          # longest "lost" period (in frames) bridged when re-joining a broken track
    tolerance=0.9,       # how far, relative to vehicle size, a re-appearing vehicle may be from where it is expected
)
counted = [v for v in vehicles if v["crossing"]]

print("Raw tracker IDs:               ", len(tracks))
print("Real vehicles after clean-up:  ", len(vehicles))
print("Vehicles that crossed the line:", len(counted))
for name, n in Counter(v["class"] for v in counted).items():
    print(f"  {name:12s} {n}")
for direction, n in Counter(v["crossing"]["direction"] for v in counted).items():
    print(f"  {direction:12s} {n}")
```

The annotated video, per-vehicle CSV, a photo sheet of every counted vehicle, and heat maps are produced by Steps 7 and 8 of `Vehicle_Detection_Upgraded.ipynb`.

### Train on a Custom Dataset

The stock model only knows the 80 COCO objects, so vehicles such as auto-rickshaws, tuk-tuks or tractors are mislabelled or missed. Fine-tuning on your own labelled frames is the fix.

**`data.yaml`**

```yaml
path: dataset                # dataset root
train: images/train
val: images/val
names:
  0: car
  1: motorcycle
  2: bus
  3: truck
  4: bicycle
  5: auto_rickshaw          # add your own classes here
```

**Dataset layout** (YOLO format, one `.txt` per image with lines `class x_center y_center width height`, all normalised):

```
dataset/
├── images/train/*.jpg
├── images/val/*.jpg
├── labels/train/*.txt
└── labels/val/*.txt
```

**Training**

```python
from ultralytics import YOLO

model = YOLO("yolo11x.pt")

results = model.train(
    data="data.yaml",
    epochs=100,
    imgsz=960,        # larger than 640 so small vehicles stay visible
    batch=4,          # YOLO11x at 960 is memory hungry: adjust to your GPU, or use batch=-1 to pick automatically
    patience=20,      # stop early if validation stops improving
    project="runs",
    name="vehicles",
)
```

*Adjust batch size according to available GPU memory.* If you run out of memory, lower `batch` or `imgsz`, or start from `yolo11l.pt` or `yolo11m.pt` instead.

**Using the trained weights**

```python
model = YOLO("runs/vehicles/weights/best.pt")

# A custom model's classes are all vehicles, so no name filtering is needed
vehicle_ids = dict(model.names)
```

Then run the detection and tracking code above unchanged. Frames taken from a single video look alike, so validation scores on that same video will be higher than on a new one. Test on a different clip before quoting accuracy.

---

## Applications

YOLO11x can be applied to a range of computer
vision workflows, including:

- Urban object detection
- Vehicle detection and traffic monitoring
- Aerial and satellite image analysis
- Infrastructure monitoring
- Land-use and urban environment studies
- Remote sensing image interpretation

These are potential applications, not claims of
validated performance on every dataset.

---

## Repository Structure

```text
YOLO11x-Ultralytics-YOLO11-extra-large-variant/
│
├── assets/images
│   ├── 1_confusion_matrix.png
│   ├── 2_validation_graphs.png
│   ├── 3_input_groundtruth_predicted_r2.png
│   ├── counted_vehicles_016.png
│   ├── counted_vehicles_026.png
│   ├── counted_vehicles_036.png
│   └── heatmaps_video.png
│
│
├── README.md
└── Vehicle_Detection_YOLO11x.ipynb
```

---

## References

- Ultralytics YOLO11 Documentation:
  https://docs.ultralytics.com/models/yolo11/

- Ultralytics YOLO11 GitHub:
  https://github.com/ultralytics/yolo11

- Ultralytics Python Documentation:
  https://docs.ultralytics.com/usage/python/

---

## Author

**Anubhav Mondal**

Urban & Regional Planner | Geospatial Analytics | GIS | Remote Sensing |
Deep Learning | Computer Vision

GitHub: (https://github.com/nbhvmondal-source)

Portfolio: (https://nbhvmondal-source.github.io/workportfolio/)

LinkedIn: (https://www.linkedin.com/in/anubhav-mondal-a76937204/)

---

<div align="center">

**YOLO11x | Deep Learning | Computer Vision**

</div>
