## 🎯 1) Run Helmet Detection

To start detection using the YOLOv8 model, simply run:

```bash
python helmetvec.py
```

This will activate your **default webcam** and begin real-time detection.

---

## 📖 2) How to Use [`[How-to-Use.md](https://chatgpt.com/How-to-Use.md)`](How-to-Use.md)

This project uses a **YOLOv8m custom-trained model** to detect whether people are wearing helmets in real-time video or media files.

You'll need:

* Python 3.8+
* A webcam or video file
* The `helmetYoloV8_100epochs.pt` model file in your project folder

---

## 📷 3) Webcam & Video/Image Detection Options

### 🎥 Webcam Detection (Default)

To run detection using your system’s **webcam**, use:

```bash
python helmetvec.py
```

> This uses `cv2.VideoCapture(0)` in the code to access the first available camera.

---

### 📂 Video/Image File Detection

To use a **video or image file** instead:

1. Open the file `helmetvec.py`
2. Find this line:

```python
cap = cv2.VideoCapture(0)
```

3. Replace it with:

```python
cap = cv2.VideoCapture("your_video_path.mp4")  # Supports .mp4, .avi, .mov, etc.
```

✅ Now, when you run the script, it will process the video file instead of the webcam stream.

---
