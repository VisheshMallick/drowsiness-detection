# 🛌 Drowsiness Detection System



A real-time drowsiness detection system built using Python, OpenCV, and Deep Learning (Keras).  

This application monitors eye states through a webcam feed and triggers an alarm if the person appears drowsy for a prolonged time.



---



## 📌 Features



\- Real-time eye tracking using Haar Cascade Classifiers.

\- Deep Learning CNN model to classify eyes as "Open" or "Closed".

\- Alarm trigger when drowsiness score exceeds the threshold.

\- Score-based logic to avoid false alarms.



---



## 🛠 Tech Stack



\- Language: Python  

\- Libraries: OpenCV, NumPy, Keras, TensorFlow, Pygame  

\- Model: Convolutional Neural Network (CNN) trained on custom eye dataset  

\- Hardware: Works with any standard webcam



---



## 🧠 Model Details



The CNN model consists of:

\- 3 convolutional layers (32, 32, 64 filters)

\- MaxPooling layers to reduce dimensionality

\- Dropout layers to prevent overfitting

\- Dense fully connected layers

\- Softmax output with 2 classes: `Open` and `Closed`



The model takes \*\*24×24 grayscale eye images\*\* as input.



---



## 📂 Project Structure



drowsiness-detection/

│

├── drowsiness\_detection.py # Main detection script

├── model.py # CNN model training script

├── haar cascade files/ # Haar Cascade XML files for face \& eye detection

│ ├── haarcascade\_frontalface\_alt.xml

│ ├── haarcascade\_lefteye\_2splits.xml

│ └── haarcascade\_righteye\_2splits.xml

├── models/ # Trained model storage

│ └── cnnCat2.h5

├── alarm.wav # Alarm sound file

├── data/ # Dataset folder (train/valid images)

├── requirements.txt # Python dependencies

└── README.md # Project documentation





