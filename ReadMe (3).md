
# 🎨 Polygon Colorizer using UNet and Color Conditioning

This project implements a deep learning-based solution to **color grayscale polygon images** according to a given color name using a **UNet architecture with color conditioning**.

---

## 📁 Project Structure

```
📦PolygonColorizer
 ┣ 📂dataset
 ┃ ┣ 📂dataset
 ┃ ┃ ┣ 📂training
 ┃ ┃ ┃ ┣ 📂inputs
 ┃ ┃ ┃ ┣ 📂outputs
 ┃ ┃ ┃ ┗ 📄data.json
 ┣ 📄polygoncolorizer.py
 ┣ 📄inference.ipynb
 ┣ 📄README.md
 ┗ 📄requirements.txt
```

---

## 🚀 Features

- UNet model with bottleneck-level color conditioning using embeddings.
- Trains on grayscale polygon images with RGB outputs based on color name.
- Uses `Weights & Biases` for training visualization.
- Supports inference from any grayscale polygon image and selected color.

---

## 📦 Dependencies

Install required packages using pip:

```bash
pip install -r requirements.txt
```

Basic packages:
- `torch`
- `torchvision`
- `Pillow`
- `matplotlib`
- `wandb`

---

## 🧠 Model Architecture

- Encoder-Decoder UNet
- Color embedding passed to bottleneck via `nn.Embedding + FC layer`
- Final layer outputs a 3-channel (RGB) image

---

## 🧪 Training

```python
python polygoncolorizer.py
```

- Optimizer: Adam
- Loss: MSE Loss
- Epochs: 30 (recommended ≥ 50 for better results)
- Device: CUDA if available
- Logs are tracked at [W&B Project](https://wandb.ai/sharmamansi1113-abesit-college-of-engineering/polygon-colorizer)

---

## 🖼️ Inference

Run the `inference.ipynb` notebook to test the model on new polygon images:

```python
infer_polygon_color(
    model=inference_model,
    image_path="path/to/your/image.png",
    color_name="blue",  # red, green, etc.
    transform=transform,
    color_to_idx=color_to_idx
)
```

The output will be an RGB-colored polygon based on the chosen color.

---

## 📊 Example W&B Run

- **Loss** after 30 epochs: ~0.017
- Project link: [View on Weights & Biases](https://wandb.ai/sharmamansi1113-abesit-college-of-engineering/polygon-colorizer)

---

## 📄 Deliverables

✅ UNet model with color embedding  
✅ Training pipeline and logging  
✅ Inference notebook  
✅ W&B training visualization  
✅ Report-ready outputs  

---

## 📌 Notes

- Color prediction might appear blurry with limited training data or inadequate augmentation.
- Ensure your target images are properly aligned and cleaned.
- You can improve results by increasing dataset size, using data augmentation, or applying perceptual loss.

---

## 📬 Contact

For questions or collaboration, feel free to reach out.
