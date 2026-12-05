# 🥦 Smart Bridge: AI-Powered Produce Classifier

A web app that tells you whether a fruit or vegetable is **fresh or rotten** from a single photo. It uses a VGG16 transfer-learning model served through Flask.

[**Live demo**](https://smartsort-backend.onrender.com) · [Demo video](https://drive.google.com/file/d/1EcAr1ilwNYb5LmQCAqHbLeSSfQie_aP0/view?usp=drive_link)

> The demo runs on a free Render instance, so the first load can take about a minute. Refresh once it wakes up.

![Home page](Executablefiles/static/image/home.png.PNG)

## What it does

- Upload an image of a fruit or vegetable
- The model classifies it into one of **28 classes**: 14 produce types × healthy / rotten
- Shows the predicted class with a confidence score
- Responsive dark-theme UI

**Produce covered:** apple, banana, bell pepper, carrot, cucumber, grape, guava, jujube, mango, orange, pomegranate, potato, strawberry, tomato.

## How it works

1. **Data**: Kaggle *Fruit and Vegetable Diseases* dataset, 224×224 images, 80/20 train/validation split, with augmentation (rotation, zoom, horizontal flip).
2. **Model**: VGG16 (ImageNet weights) as a frozen feature extractor, with a custom dense classifier head. The last 4 VGG16 layers were then unfrozen and fine-tuned at a low learning rate (`1e-5`).
3. **Result**: about **82% validation accuracy** after the first 10 training epochs (before fine-tuning). See `SmartSorting_Training.ipynb`.
4. **Serving**: Flask app (`app.py`) that downloads the trained `.h5` model on first start, preprocesses the upload and returns the top prediction.
5. **Deployment**: Docker + Gunicorn on Render.

## Screenshots

| Predict | Result |
|---|---|
| ![Predict](Executablefiles/static/image/predict.png.PNG) | ![Result](Executablefiles/static/image/result.png.PNG) |

## Tech stack

Python · Flask · TensorFlow / Keras · VGG16 · NumPy · HTML / CSS / JavaScript · Docker · Gunicorn · Render

## Run locally

```bash
git clone https://github.com/ShaikThasmiya26/AI-Powered-Produce-Classifier.git
cd AI-Powered-Produce-Classifier/Executablefiles

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt

python app.py
```

Open http://127.0.0.1:5000. The model file is downloaded automatically on first run.

## Repository layout

```
Executablefiles/
├── app.py                      # Flask backend
├── SmartSorting_Training.ipynb # Model training and fine-tuning notebook
├── Templates/                  # HTML pages (home, predict, output, about, contact)
├── static/                     # CSS and images
├── Dockerfile, render.yaml     # Deployment config
└── requirements.txt
Video Demo/                     # Project demo video
```

## Use cases

- **Food factories**: automated sorting of fresh vs rotten produce
- **Supermarkets**: quality checks at delivery docks
- **Smart homes**: alerts to use produce before it spoils

## Team

Built as a team project. Developer: **Shaik Thasmiya** ([@ShaikThasmiya26](https://github.com/ShaikThasmiya26)).

## Acknowledgements

Kaggle dataset authors · TensorFlow/Keras · VGG16 (Simonyan & Zisserman) · Flask

## License

MIT. See [LICENSE](LICENSE).
