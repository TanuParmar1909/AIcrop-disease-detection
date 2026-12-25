# 🌱 AI CropCare – AI-Powered Crop Disease Detection System

**An Intelligent Multi-Crop Disease Detection and Agricultural Advisory Platform**

## 🌾 About the Project

AI CropCare is an AI-powered platform designed to help farmers identify plant diseases using crop leaf images.

The system uses a Deep Learning-based Convolutional Neural Network (CNN) model to analyze uploaded images and predict crop diseases across multiple crop categories.

Its main objective is to support farmers in early disease identification and improve agricultural decision-making.

## ✨ Key Features

- **Image-Based Disease Detection:** Upload a crop image to predict possible diseases.
- **Multi-Crop Support:** Supports multiple crop categories.
- **38 Disease Classes:** Deep Learning CNN model supporting 38 classes.
- **Disease Information:** Displays information about detected crop conditions.
- **Agricultural Advisory:** Provides relevant disease-related guidance.
- **Interactive Interface:** Easy-to-use Streamlit application.
- **Online Accessibility:** Available through a deployed web application.

## 🌿 Supported Crops

The platform includes multiple crop categories, such as:

- Apple
- Blueberry
- Cherry
- Corn (Maize)
- Grape
- Orange / Citrus

See the application for the complete supported crop list.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| TensorFlow / Keras | Deep Learning model |
| CNN | Image classification |
| Streamlit | Web application interface |
| FastAPI | Backend API components |
| Jupyter Notebook | Model development and testing |
| Git & GitHub | Version control and collaboration |

## 🚀 Live Demo

**Try AI CropCare here:**

https://aicrop-disease-detection-mrf9s9kaamcew6dxyxdngc.streamlit.app/

## 💻 Run the Project Locally

### 1. Clone the Repository

```bash
git clone https://github.com/TanuParmar1909/AIcrop-disease-detection.git
```

### 2. Open the Project Folder

```bash
cd AIcrop-disease-detection
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Environment

Windows:

```bash
venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Application

```bash
streamlit run main.py
```

## 📁 Project Structure

```text
AIcrop-disease-detection/
│
├── backend/
│   └── app/
│       ├── api/
│       ├── schemas/
│       └── services/
│
├── main.py
├── modal.py
├── disease_data.py
├── test_model.py
├── CROP_PREDICTION.ipynb
├── Test_Plant_disease.ipynb
├── requirements.txt
└── README.md
```

## 👩‍💻 Team Members

- **Tanu Parmar** – Developer
- **Prerna Jaiswal** – Developer

## 🔮 Future Improvements

- Regional language support for farmers.
- Voice-based agricultural assistance.
- Crop disease severity analysis.
- More crop disease categories.
- Improved agricultural recommendations.

## 🎯 Project Objective

To use Artificial Intelligence and Deep Learning to make crop disease identification easier, faster, and more accessible for farmers.

---

**Developed with ❤️ to support smarter agriculture.**

## 📸 Application Screenshots

### Home Page
![AI CropCare Home Page](home_page.png)

### Application Interface
![AI CropCare Interface](image.png)

### Disease Detection
![Disease Detection](image-1.png)

## 🌐 Live Application

[Click here to use AI CropCare](https://aicrop-disease-detection-mrf9s9kaamcew6dxyxdngc.streamlit.app/)
