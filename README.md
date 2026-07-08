# Face Detection with OpenCV

A simple computer vision project 
built with **Python** and **OpenCV**
that detects human faces in real time using a laptop webcam.

## Screenshot

![Example](./images/example.png)

## Features

- Real-time webcam capture
- Human face detection
- Bounding box around detected faces
- Fast processing with OpenCV

## Technologies

- Python 3.14
- OpenCV 4.11

## Run

```bash
pip install opencv-python
python main.py
```

## Project Structure

```
.
├── images/
│   └── example.png
├── human_face.xml
├── main.py
└── README.md
```

## How It Works

The application captures frames from
the webcam, converts each frame to
grayscale, detects faces using an
OpenCV cascade classifier, and draws
a green rectangle around every
detected face in real time.
