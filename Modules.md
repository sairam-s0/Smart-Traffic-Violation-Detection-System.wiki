## 🚀 Setup Instructions

### 📦 1) Install Required Packages

Install all dependencies listed in `requirements.txt`:

```bash
pip install -r requirements.txt
```

Then install additional packages:

```bash
pip install ultralytics opencv-python numpy
```

---

### 🧪 2) For Google Colab Users

> In Google Colab, prefix pip commands with an exclamation mark:

```python
!pip install ultralytics opencv-python numpy
```

---

### 🧠 3) Check Model File

Make sure the model file `helmetYoloV8_100epochs.pt` exists in your project directory.

* ✅ If it's already there, you're good to go!
* ❌ If it's missing:

  * [ ] Download the trained model manually
  * **OR**
  * [ ] Train your own YOLOv8 model from scratch using Ultralytics

📁 Expected path:

```
/your-project-folder/
    └── helmetYoloV8_100epochs.pt
```

---

