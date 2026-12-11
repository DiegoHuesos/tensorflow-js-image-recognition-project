# Browser Image Recognition

An ITAM machine learning team project that classifies a sample image in the browser and lets users train a classifier for custom categories using webcam examples.

## Requirements

- A modern browser with JavaScript enabled.
- An internet connection to load the JavaScript libraries from jsDelivr, download the pretrained model, and retrieve sample images from Picsum.
- Python 3 to use the local server in the steps below. The app itself consists of static HTML and JavaScript and requires no npm install or build.
- A webcam and browser camera permission for the live demo and custom classes. The sample image can be classified without a camera.

## Run locally

```sh
git clone https://github.com/DiegoHuesos/tensorflow-js-image-recognition-project.git
cd tensorflow-js-image-recognition-project
python -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000/` and wait for the predictions to appear below **Random Image**. Click **Cambiar imagen** to request another sample. To try the webcam demo, select **Allow** in the camera permission prompt and click a class button while the object or gesture is visible. Repeat to collect examples for each category.

![Edge asking for camera access on localhost](docs/screenshots/camera-permission.png)

## Webcam demo

The live demo shows the pretrained MobileNet prediction and the custom KNN class for the same frame. In this capture, MobileNet predicted **sunscreen** and KNN predicted **OK**. The sample image and its predictions appear on the left.

![Sample image predictions beside live MobileNet and KNN webcam predictions](docs/screenshots/webcam-classification.png)

## How classification works

- **TensorFlow.js** runs the machine learning operations in the browser. The app also uses its webcam API to capture frames as tensors and disposes of each captured frame after processing it.
- **MobileNet** is the pretrained image model. The app calls `net.classify()` to get labels and probabilities for the sample image and for webcam frames. It also calls `net.infer()` to extract features from webcam frames for the custom classifier.
- **K-nearest neighbors (KNN)** compares features from the live webcam frame with those from labeled examples captured through the class buttons. This lets users teach the demo categories such as **Lentes** or **Botella** while keeping MobileNet's pretrained weights unchanged.

## Clean-clone verification

The original app ran on localhost in Microsoft Edge using TensorFlow.js 4.22.0. MobileNet loaded and displayed these predictions for the initial Picsum sample.

| Prediction | Model probability |
| --- | ---: |
| Dome | 13.9% |
| Cliff, drop, drop-off | 10.9% |
| Palace | 7.3% |

The test verified model loading and inference without camera access. The sample had no reference label, so the scores do not measure accuracy. Live webcam classification and custom KNN training were outside this test.

## Team

- Carlos Delgado
- Andres Quevedo
- Diego Hernández
- Mariano Franco
