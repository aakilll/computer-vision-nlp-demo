# computer-vision-nlp-demo
A Python project demonstrating object detection using YOLOv8 and sentiment analysis using Hugging Face Transformers.

# 🤖 Computer Vision & NLP with YOLOv8 and Transformers

This project demonstrates the integration of Computer Vision and Natural Language Processing (NLP) using two popular AI frameworks.

- **YOLOv8** is used for object detection in images.
- **Hugging Face Transformers** is used for sentiment analysis on text.

The project highlights how multiple AI domains can be combined in a single Python application.

---

## 🚀 Features

- Object detection using YOLOv8
- Image inference on supermarket images
- Automatic object localization
- Sentiment analysis using a pre-trained transformer model
- Positive/Negative text classification
- Beginner-friendly implementation

---

## 🛠️ Technologies Used

- Python
- Ultralytics YOLOv8
- Hugging Face Transformers
- PyTorch
- OpenCV (optional for image processing)

---

## 📂 Project Structure

```
computer-vision-nlp-demo/
│
├── main.py
├── supermarket.jpg
├── requirements.txt
├── README.md
└── .gitignore
```

---

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/computer-vision-nlp-demo.git
```

Move into the project:

```bash
cd computer-vision-nlp-demo
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Project

```bash
python main.py
```

---

## 📊 Workflow

1. Load the YOLOv8 pre-trained model
2. Perform object detection on an input image
3. Display detected objects
4. Load a pre-trained sentiment analysis pipeline
5. Analyze the sentiment of the input text
6. Display the predicted label and confidence score

---

## 📈 Sample Output

### Object Detection

- Detects objects such as people, bottles, fruits, shelves, and shopping items in the image.

### Sentiment Analysis

Input:

```
The bread is very fresh and tasty
```

Output:

```
Label : POSITIVE
Confidence : 0.9998
```

---

## 🚀 Future Improvements

- Real-time webcam object detection
- Image caption generation
- OCR integration
- Emotion detection
- Multi-language sentiment analysis
- Web interface using Streamlit or Flask
- Deploy as a web application

---

## 📚 Learning Outcomes

- Computer Vision fundamentals
- Object Detection with YOLOv8
- Natural Language Processing
- Hugging Face Transformers
- AI model inference
- Python AI development

---

## 📄 License

MIT License

## requirements.txt
ultralytics
transformers
torch
opencv-python
pillow

## .gitignore
__pycache__/
*.pyc
venv/
.env
.idea/
.vscode/
