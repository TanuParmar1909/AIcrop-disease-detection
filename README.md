# 🌱 AI CropCare – AI-Powered Crop Disease Detection System

### An Intelligent Multi-Crop Disease Detection and Agricultural Advisory Platform

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Streamlit-red?logo=streamlit)](https://aicrop-disease-detection-mrf9s9kaamcew6dxyxdngc.streamlit.app/)
![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-orange?logo=tensorflow)
![License](https://img.shields.io/badge/License-MIT-green)

## 🌾 About the Project

AI CropCare is an Artificial Intelligence-based platform designed to help farmers identify crop diseases through leaf images.

The system uses a Deep Learning-based Convolutional Neural Network (CNN) model to analyze uploaded crop images and predict possible diseases across multiple crop categories.

Its main objective is to support early disease identification and provide useful agricultural information to farmers.

## ✨ Key Features

- **Image-Based Disease Detection:** Upload crop leaf images for disease prediction.
- **Multi-Crop Support:** Supports multiple crop categories.
- **38 Disease Classes:** CNN model trained to identify 38 disease classes.
- **Disease Information:** Displays information about detected crop conditions.
- **Agricultural Advisory:** Provides relevant disease-related guidance.
- **Interactive Interface:** Easy-to-use Streamlit application.

## 🌿 Supported Crops

The platform supports multiple crop categories, including:

- Apple
- Blueberry
- Cherry
- Corn (Maize)
- Grape
- Orange / Citrus
- And other supported crop categories.

## 🖥️ Application Screenshots

### Home Page
![AI CropCare Home Page](home_page.png)

### Application Interface
![AI CropCare Interface](image.png)

### Disease Detection
![Disease Detection](image-1.png)

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Machine Learning | TensorFlow, Keras |
| Deep Learning | Convolutional Neural Network |
| Image Processing | OpenCV |
| Data Processing | NumPy, Scikit-learn |
| Backend | FastAPI |
| Database | SQLite, SQLAlchemy |
| Frontend | Streamlit |

## 📂 Project Structure

```text
AIcrop-disease-detection/
│
├── backend/
│   └── app/
│       ├── api/
│       ├── schemas/
│       └── services/
│
├── CROP_PREDICTION.ipynb
├── Test_Plant_disease.ipynb
├── disease_data.py
├── main.py
├── modal.py
├── test_model.py
├── requirements.txt
├── README.md
├── home_page.png
├── image.png
└── image-1.png
```

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

**1. Clone the repository**

```bash
git clone https://github.com/TanuParmar1909/AIcrop-disease-detection.git
```

**2. Open the project folder**

```bash
cd AIcrop-disease-detection
```

**3. Create a virtual environment**

```bash
python -m venv venv
```

**4. Activate the virtual environment**

Windows:

```bash
venv\Scripts\activate
```

**5. Install dependencies**

```bash
pip install -r requirements.txt
```

**6. Run the Streamlit application**

```bash
streamlit run main.py
```

## 🌐 Live Application

Try the deployed application here:

[🚀 Open AI CropCare – Live Demo](https://aicrop-disease-detection-mrf9s9kaamcew6dxyxdngc.streamlit.app/)

## 🎯 Project Objective

To use Artificial Intelligence and Deep Learning to make crop disease identification easier, faster, and more accessible for farmers.

## 👩‍💻 Project Contributors

**Developer 1:** Tanu Parmar

GitHub: [TanuParmar1909](https://github.com/TanuParmar1909)

**Developer 2:** Prerna Jiswal

GitHub: [prenakkjaiswal](https://github.com/prenakkjaiswal)

## ❤️ Acknowledgement

This project was developed collaboratively with the aim of supporting smarter agriculture through Artificial Intelligence and Deep Learning.

---

⭐ If you find this project useful, consider giving it a star on GitHub.
