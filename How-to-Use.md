1)Run Detection
Run the main detection file:

bash
Copy
Edit
python helmetvec.py



2)How to Use (`How-to-Use.md`)
markdown
How to Use

This project detects helmets using a YOLOv8m custom-trained model.


3)Webcam Detection

To use the **webcam** (default):
bash
python helmetvec.py


To test with a video/image file instead of a webcam:

Open helmetvec.py

Replace:

python
Copy
Edit
cap = cv2.VideoCapture(0)
With:

python
Copy
Edit
cap = cv2.VideoCapture("your_video_path.mp4")  # or .avi/.mov
