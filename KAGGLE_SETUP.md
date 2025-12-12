# 🚀 Kaggle Training Setup Guide

Complete guide for training your YOLOv8 model on Kaggle using this repository.

---

## 📋 Prerequisites

1. **Kaggle Account** - Sign up at [kaggle.com](https://www.kaggle.com)
2. **Dataset Upload** - Upload your `dataset-9` to Kaggle Datasets
3. **GitHub Code** - This repository cloned to Kaggle Notebook

---

## 📦 Step 1: Upload Dataset to Kaggle

### Option A: Web Interface
1. Go to [kaggle.com/datasets](https://www.kaggle.com/datasets)
2. Click **"New Dataset"**
3. Upload your `dataset-9` folder (compress as `.zip` first)
4. Set dataset name: `5th-sem-mini-dataset9` (or your preferred name)
5. Make it **Public** or **Private**
6. Click **"Create"**

### Option B: Kaggle API (Faster for large datasets)
```bash
# Install Kaggle API
pip install kaggle

# Create dataset metadata
kaggle datasets init -p dataset-9

# Edit dataset-metadata.json with your info
# Upload dataset
kaggle datasets create -p dataset-9
```

**Note the dataset path!** It will be `/kaggle/input/your-dataset-name/dataset-9`

---

## 🔧 Step 2: Create Kaggle Notebook

1. Go to [kaggle.com/code](https://www.kaggle.com/code)
2. Click **"New Notebook"**
3. **Settings** (right sidebar):
   - **Accelerator**: GPU T4 x2 (or P100)
   - **Persistence**: Files only
   - **Internet**: On

---

## 📥 Step 3: Clone GitHub Repository

In your Kaggle notebook, run:

```python
!git clone https://github.com/sumit-XP/yolov8.git
%cd yolov8
```

---

## 🔗 Step 4: Add Dataset to Notebook

1. Click **"+ Add Data"** (right sidebar)
2. Search for your dataset name: `5th-sem-mini-dataset9`
3. Click **"Add"**
4. Dataset will be available at `/kaggle/input/5th-sem-mini-dataset9/`

---

## ⚙️ Step 5: Update Dataset Path (If Needed)

If your dataset name is different, update `yolov8_kaggle.yaml`:

```python
# Check your actual dataset path
!ls /kaggle/input/

# If different from '5th-sem-mini-dataset9', edit the config
# Example: if your dataset is 'cow-behavior-dataset'
!sed -i 's|5th-sem-mini-dataset9|cow-behavior-dataset|g' yolov8_kaggle.yaml
```

---

## 🏋️ Step 6: Install Dependencies

```python
!pip install -r requirements.txt
```

---

## 🚀 Step 7: Start Training

### Quick Test (1 epoch)
```python
!python train_yolov8.py --data yolov8_kaggle.yaml --epochs 1 --batch 16 --model yolov8n
```

### Recommended Training (Small Model)
```python
!python train_yolov8.py --data yolov8_kaggle.yaml --epochs 100 --batch 16 --model yolov8s --img 416
```

### Full Training (Medium Model)
```python
!python train_yolov8.py --data yolov8_kaggle.yaml --epochs 150 --batch 8 --model yolov8m --img 640
```

### Training Options

| Parameter | Description | Recommended |
|-----------|-------------|-------------|
| `--data` | Dataset config | `yolov8_kaggle.yaml` |
| `--epochs` | Training epochs | `100-200` |
| `--batch` | Batch size | `8-16` (GPU dependent) |
| `--model` | Model variant | `yolov8s` or `yolov8m` |
| `--img` | Image size | `416` or `640` |
| `--device` | Device | `cuda` (auto) |

---

## 💾 Step 8: Save Results

Training outputs are saved to `runs/train_yolov8/`. Download them:

### Download Best Model
```python
from IPython.display import FileLink
FileLink('runs/train_yolov8/weights/best.pt')
```

### Download All Results
```python
!zip -r training_results.zip runs/train_yolov8/
FileLink('training_results.zip')
```

---

## 📊 Step 9: Monitor Training

YOLOv8 automatically displays:
- **Loss curves** (train/val)
- **mAP metrics** (mAP@0.5, mAP@0.5:0.95)
- **Precision/Recall**
- **Confusion matrix**

Access plots at: `runs/train_yolov8/*.png`

```python
# View training results
from IPython.display import Image
Image('runs/train_yolov8/results.png')
```

---

## 🔍 Step 10: Run Inference (Optional)

After training, test your model:

```python
!python detect_yolov8.py --weights runs/train_yolov8/weights/best.pt --source /kaggle/input/5th-sem-mini-dataset9/dataset-9/test/images --conf 0.25
```

---

## ⚡ Tips for Kaggle Training

### GPU Memory Optimization
If you get **CUDA Out of Memory** errors:
```python
# Reduce batch size
!python train_yolov8.py --data yolov8_kaggle.yaml --batch 4 --model yolov8s

# Or use smaller image size
!python train_yolov8.py --data yolov8_kaggle.yaml --img 320 --batch 16
```

### Speed Up Training
```python
# Use mixed precision (already enabled in config)
# Use smaller model for faster training
!python train_yolov8.py --data yolov8_kaggle.yaml --model yolov8n --epochs 100
```

### Session Management
Kaggle notebooks timeout after **9 hours** (with GPU). To avoid losing progress:
1. Enable **checkpointing** (already enabled - saves every 10 epochs)
2. Download weights periodically
3. Use **early stopping** (patience=50 in config)

---

## 📝 Complete Training Script

Copy-paste this entire block into a Kaggle notebook cell:

```python
# Clone repository
!git clone https://github.com/sumit-XP/yolov8.git
%cd yolov8

# Install dependencies
!pip install -q -r requirements.txt

# Verify dataset path
!ls /kaggle/input/

# Start training
!python train_yolov8.py \
    --data yolov8_kaggle.yaml \
    --epochs 100 \
    --batch 16 \
    --model yolov8s \
    --img 416 \
    --device cuda

# Download results
!zip -r results.zip runs/train_yolov8/
from IPython.display import FileLink
FileLink('results.zip')
```

---

## 🐛 Troubleshooting

### "Dataset not found" error
```python
# Check dataset path
!ls /kaggle/input/5th-sem-mini-dataset9/dataset-9/

# If path is different, update yolov8_kaggle.yaml
```

### "CUDA out of memory"
```python
# Reduce batch size or image size
!python train_yolov8.py --batch 4 --img 320
```

### "No labels found"
```python
# Verify labels exist
!ls /kaggle/input/5th-sem-mini-dataset9/dataset-9/train/labels/ | head
```

---

## 📧 Need Help?

If you encounter issues:
1. Check Kaggle logs for specific errors
2. Verify dataset structure matches YOLO format
3. Ensure GPU is enabled in notebook settings
4. Check dataset path in `yolov8_kaggle.yaml`

---

## 🎯 Expected Results

After training, you should see:
- **Best weights**: `runs/train_yolov8/weights/best.pt`
- **mAP@0.5**: ~0.70-0.85 (depending on epochs and model)
- **Training plots**: Loss curves, precision/recall
- **Validation results**: Predictions on validation set

Good luck with your training! 🚀
