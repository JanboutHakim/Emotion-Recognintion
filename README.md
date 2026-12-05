# EmoCat Facial Expression Classifier

EmoCat is a Python desktop project that classifies facial expressions from images, a webcam feed, and video files. It uses MediaPipe to locate faces, OpenCV to process frames, and a Keras convolutional network to score seven labels: anger, disgust, fear, happiness, neutral, sadness, and surprise. The interface displays prediction scores and estimates head pose from facial landmarks.

Built by [Janbout Hakim](https://github.com/JanboutHakim) as a Computer Engineering final-year project at the University of Aleppo in 2024.

## Run the desktop app on Windows

Start with 64-bit Python 3.10 with Tkinter available. The [repository requirements](requirements.txt) list the core inference libraries. This setup also supplies the GUI dependencies and keeps MediaPipe on a version with the [legacy `mp.solutions` API](https://github.com/google-ai-edge/mediapipe/issues/6023).

```powershell
git clone https://github.com/JanboutHakim/Emotion-Recognintion.git
Set-Location Emotion-Recognintion
py -3.10 -m venv .venv
.\.venv\Scripts\python.exe -m pip install "tensorflow==2.15.0" "mediapipe==0.10.21" "opencv-contrib-python==4.11.0.86" "jax==0.4.28" "jaxlib==0.4.28" customtkinter Pillow
```

Before launching, update `ICON_PATH` in [`Helper/CONSTANT.py`](Emotion%20recognition%20project/Interface%20application/Helper/CONSTANT.py). The checked-in value points to the original development machine. This replacement finds the icon in your checkout using the existing `os` import.

```python
ICON_PATH = os.path.abspath(
    os.path.join(os.path.dirname(__file__), "..", "assets", "main_icon.ico")
)
```

Run the entry point from the repository root.

```powershell
.\.venv\Scripts\python.exe ".\Emotion recognition project\Interface application\main.py"
```

1. Select **Load Model** and open [`model/augnmented_data_18_v2.h5`](Emotion%20recognition%20project/model/augnmented_data_18_v2.h5) inside `Emotion recognition project`.
2. Select **Predict Image** to open a local image, or choose **WebCam**, enter a camera index such as `0`, and select **Open Camera**.

For **Open Video**, set a writable output path in [`Models/life_camera.py`](Emotion%20recognition%20project/Interface%20application/Models/life_camera.py). The current video loop can reach OpenCV with an empty frame at end of file.

## Model and training

The [training notebook](Emotion%20recognition%20project/training%20codes/Model_Execuation.ipynb) defines a seven-class CNN with 2,286,631 parameters and 224 × 224 grayscale input. Its saved output records **79.36% accuracy** from `model.evaluate(test_batches)` in the original experiment. The [augmentation notebook](Emotion%20recognition%20project/training%20codes/Data_Augmentation.ipynb) covers rotations, horizontal flips, and brightness adjustments for the project’s FER+ and RAF-DB training data. The notebooks use Colab and Drive paths, so rerunning them requires obtaining the datasets separately and updating those paths.

## Repository contents

| Path | Contents |
| --- | --- |
| [`Interface application/`](Emotion%20recognition%20project/Interface%20application/) | Tkinter interface, face detection, model inference, and head-pose display |
| [`model/augnmented_data_18_v2.h5`](Emotion%20recognition%20project/model/augnmented_data_18_v2.h5) | Saved 224 × 224, seven-output Keras model |
| [`Interface application/assets/model6.h5`](Emotion%20recognition%20project/Interface%20application/assets/model6.h5) | Additional saved model with 48 × 48 grayscale input and seven outputs |
| [`training codes/`](Emotion%20recognition%20project/training%20codes/) | Data augmentation and model training notebooks |
